# Architecture

## La pile

| Rôle | Choix | Pourquoi celui-là |
|---|---|---|
| Application | Next.js 16, App Router | Les pages sont rendues côté serveur, là où vivent la session et les secrets ; le navigateur ne reçoit que du HTML et des montants déjà calculés |
| Base et authentification | Supabase (PostgreSQL) | La sécurité par ligne (RLS) cloisonne les comptes dans la base elle-même, pas dans le code applicatif |
| Hébergement | Vercel, région `dub1` (Dublin) | La base est en `eu-west-1`, en Irlande. Sans cette contrainte, Vercel déploie aux États-Unis, et chaque affichage du tableau de bord payait sept allers-retours transatlantiques |
| Banques | TrueLayer, Data API v1 | Lecture seule ; voir [Open banking](Open-banking) |
| Langage naturel | OpenAI, Responses API | Catégorisation des commerçants inconnus et assistant ; voir [L'assistant](Assistant) |
| Taux de change | Frankfurter (taux de la BCE) | Taux historiques datés, sans clé |
| Alertes | Resend | Un courriel à l'exploitant quand une synchronisation échoue |
| Mobile | Expo et React Native (`mobile/`) | Réutilise le code métier du web sans le dupliquer |

Au total, sept dépendances d'exécution. Les graphiques sont dessinés à la main en SVG, et les menus déroulants sont un composant maison ([Choix produit](Choix-produit)).

## Le trajet d'une opération

```mermaid
flowchart LR
  B[Banque] -->|lecture seule| T[TrueLayer]
  T -->|jetons chiffrés| S[Synchronisation]
  S --> DB[(PostgreSQL)]
  S --> C[Catégorisation<br/>règles puis IA]
  C --> DB
  DB -->|fonctions SQL<br/>SECURITY INVOKER| P[Pages serveur]
  DB -->|mêmes fonctions| A[Assistant]
```

1. L'utilisateur autorise sa banque chez TrueLayer. Au retour, l'application échange le code contre des jetons, les chiffre, puis lance aussitôt la reprise d'historique : elle n'est possible que dans les minutes qui suivent l'autorisation ([Open banking](Open-banking#la-profondeur-dhistorique-est-une-question-de-moment)).
2. La synchronisation récupère les comptes, les soldes et les opérations. Une contrainte d'unicité `(user_id, account_id, provider_transaction_id)` et un *upsert* la rendent rejouable sans créer de doublon.
3. Chaque opération est catégorisée : d'abord par des règles, puis par un modèle pour les commerçants encore inconnus ([Analyses](Analyses#catégorisation)).
4. Les pages et l'assistant lisent la base au travers de **fonctions SQL** : totaux, catégories, budgets, commerçants, mois typique, totaux depuis l'origine.

## Les calculs se font en SQL

Aucun montant n'est agrégé dans le navigateur, et aucun par le modèle de langage. Les fonctions SQL :

- sont `SECURITY INVOKER` : elles s'exécutent avec les droits de la session, donc sous les politiques RLS ;
- ne reçoivent **jamais** d'identifiant d'utilisateur en paramètre : l'identité vient de `auth.uid()`, et un appelant ne peut pas demander les chiffres d'un autre ;
- ne sont exécutables que par le rôle `authenticated`.

Une limite a imposé ce choix au-delà du principe : l'API REST de Supabase désactive les agrégats et plafonne une lecture à mille lignes. Une question comme « combien de virements depuis le début » ne peut donc pas se calculer côté application sans pagination fragile. Elle se calcule dans la base, en une fonction (`finance_all_time_totals`).

## Les tâches planifiées

Deux tâches Vercel par jour, en UTC :

| Heure | Route | Rôle |
|---|---|---|
| 06:00 | `/api/cron/sync` | Resynchronise les connexions bancaires |
| 06:30 | `/api/cron/categorize` | Vide la file des opérations restées sans catégorie |

Quelques règles, chacune pour une raison précise :

- **Un secret absent refuse tout.** Vercel envoie `Authorization: Bearer <CRON_SECRET>`. Si la variable manque, la route répond non plutôt que de s'ouvrir : une variable oubliée doit faire échouer la tâche de façon visible, jamais la rendre publique en silence. La comparaison se fait à durée constante.
- **Dix connexions au plus par exécution**, de la plus ancienne à la plus récente. Au-delà, la fonction risquerait d'être interrompue en plein travail et de laisser un verrou posé. Les connexions laissées de côté passent en tête à l'exécution suivante.
- **Rien sous six heures.** Une connexion synchronisée récemment n'est pas réinterrogée : ce serait dépenser le quota de l'agrégateur pour rien.
- **Un verrou par connexion**, qui expire tout seul au bout de dix minutes, empêche deux synchronisations simultanées.
- **La catégorisation a sa propre tâche.** Celle qui suit une synchronisation traite le delta du jour, une poignée de commerçants. Une reprise de deux ans en a fait découvrir 369 d'un coup, et l'utilisateur voyait « 679 non catégorisé » sans rien pouvoir y faire. La tâche dédiée boucle par passes de 40 commerçants, dans un budget de 45 secondes. Elle s'arrête dès qu'une passe ne trouve plus rien à tenter, pour ne pas redemander au modèle ce qu'il vient de ne pas savoir.
- **Un courriel récapitulatif** part vers l'exploitant quand des connexions ont échoué ou demandent une réautorisation. Il ne contient que des nombres. Sans clé Resend, rien n'est envoyé et rien ne casse.

## Les limites d'usage

Par compte et par jour civil UTC : 40 questions à l'assistant, 5 catégorisations manuelles, 20 synchronisations. Les plafonds sont hauts à dessein. Ils ne rationnent pas un usage normal ; ils bornent ce qu'une boucle ou un script peut coûter. Le message affiché dit ce qui reste et quand le compteur repart, jamais seulement « refusé ».

## Où se trouve quoi

```
app/                 pages et routes (App Router)
components/          composants d'interface
lib/banking/         synchronisation, TrueLayer, fenêtres d'historique
lib/ai/              catégorisation, masquage, assistant et ses outils
lib/analytics/       mois typique, prévision, alertes de budget
lib/db/              accès à la base, un dépôt par agrégat
supabase/migrations/ schéma, politiques RLS, fonctions SQL
tests/               Vitest, dont des tests qui lisent le CSS et les migrations
scripts/             santé, rotation de clé, contrôle de configuration, rétro-test de la prévision
mobile/              application Expo
```
