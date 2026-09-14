# L'assistant

On pose une question en français (« où ai-je trop dépensé ce mois-ci ? », « combien de virements depuis le début ? ») et l'assistant répond à partir des données du compte.

Sa règle première tient en une ligne de sa consigne :

> N'avance jamais un chiffre sans l'avoir obtenu par un outil.

Le modèle de langage ne calcule rien. Il choisit quelles requêtes lancer, avec quels paramètres, puis rédige à partir de ce qu'elles renvoient. Les additions, les conversions et les classements sont faits en SQL, par les mêmes fonctions que le tableau de bord (voir [Architecture](Architecture#les-calculs-se-font-en-sql)).

## La boucle

1. La question et l'historique de la conversation partent vers l'API Responses d'OpenAI, avec `store: false`.
2. Le modèle répond par du texte, ou par des appels d'outils. Chaque appel est validé par un schéma Zod puis exécuté sous la session de l'utilisateur, donc sous RLS.
3. Le résultat retourne au modèle, qui peut rappeler un outil. **Six tours au plus** : un modèle peut boucler, et chaque tour est un appel facturé.
4. Le texte est diffusé au fil de son écriture.

Pendant que les outils tournent, l'interface affiche ce que fait l'assistant, à la première personne : « Je compare chaque poste à ton habitude… ». Sur une question un peu large, le modèle passe environ deux tiers du temps à décider et à interroger la base, sans écrire un mot. Diffuser seulement le texte aurait laissé ces deux tiers muets.

Un outil qui échoue ne lève pas d'exception : l'erreur est renvoyée au modèle, qui peut corriger ses arguments. La consigne précise qu'une erreur n'est pas une absence de données, et que « aucune transaction » ne se conclut jamais sur un échec.

## Les outils

| Outil | Répond à |
|---|---|
| `get_spending_summary` | Le total d'un mois |
| `get_spending_by_category` | La répartition par catégorie sur une période |
| `get_top_merchants` | Les principaux commerçants d'un mois |
| `get_spending_between` | Le total d'une période libre, éventuellement filtré par catégorie |
| `get_recent_transactions` | Le détail des opérations d'une période |
| `get_accounts` | Les comptes et leurs soldes |
| `get_budget_status` | Les budgets, le consommé et le reste |
| `get_month_position` | Ce mois est-il vraiment inhabituel ? |
| `get_unusual_spending` | Quels postes dépassent leur habitude ? |
| `get_subscriptions` | Les prélèvements récurrents, leur coût annuel, les hausses de tarif |
| `get_month_flows` | Ce qui est entré, ce qui est sorti, ce qui reste |
| `get_all_time_totals` | Les totaux par catégorie depuis la première opération |
| `show_transactions` | Affiche une liste d'opérations cliquable sous la réponse |
| `show_largest_transactions` | Les plus grosses dépenses de tout l'historique |
| `set_budget` | Propose un budget, que l'utilisateur confirme d'un bouton |

L'assistant ne peut rien modifier. `set_budget` n'enregistre rien : il prépare une proposition, et c'est le bouton affiché dans l'interface qui l'enregistre.

## Ce qu'il a fallu corriger

### Retirer un paramètre plutôt qu'ajouter une consigne

« Quelle est ma plus grosse dépense depuis la création du compte ? » `show_transactions` couvre tout l'historique quand on omet ses dates. Prié de les omettre, le modèle inventait pourtant une plage : d'abord « toutes périodes confondues » comme valeur de mois, puis une fourchette sur l'année en cours. Il répondait donc à côté, sur des données qui, elles, étaient justes. Trois formulations successives de la consigne n'y ont rien changé.

La solution a été un outil **sans aucune date** : `show_largest_transactions`. Il avait d'abord un filtre par catégorie ; voyant l'énumération des vingt-deux catégories, le modèle l'appelait une fois par catégorie avec une limite de 1, puis recomposait. Chaque appel remplaçait la liste affichée, et la réponse annonçait un montant près de quatre fois inférieur à la vraie plus grosse dépense. Deux consignes explicites n'y ont rien fait ; retirer le paramètre, si. `get_all_time_totals` n'a aucun paramètre, pour la même raison.

La règle qui en est sortie est écrite dans le code : quand un modèle se trompe de paramètre de façon répétée, la correction n'est pas une consigne de plus, c'est de lui retirer le paramètre.

### Rendre les erreurs d'arguments inoffensives

- Le modèle demandait `limit=100`, se faisait rejeter, réessayait six fois à l'identique, puis annonçait « aucune transaction ». Une limite trop grande est maintenant ramenée au maximum au lieu d'être refusée.
- Une catégorie vide filtrait sur `category = ''` et ne renvoyait rien. Une chaîne vide signifie maintenant « pas de filtre ».
- Une borne de date mal formée est ignorée plutôt que rejetée.

### Montrer les opérations au lieu de les écrire

Une liste recopiée en texte n'est ni cliquable ni vérifiable. Dès qu'une réponse énumérerait des opérations, l'assistant appelle `show_transactions`, et les lignes apparaissent sous la réponse, chacune ouvrant les opérations correspondantes. Un seul affichage par réponse : un second remplacerait la liste, et le texte ne correspondrait plus à ce qu'on voit.

Deux défauts ont été trouvés en posant la question sur de vraies données. La réponse annonçait des totaux en livres pendant que les lignes s'affichaient en euros, parce que l'application avait deux notions de devise de base. Et un même prélèvement vu sur plusieurs comptes remplissait le bloc de lignes indiscernables. Les montants s'affichent maintenant dans la devise du relevé, et les doublons sont regroupés.

### Analyser, pas seulement répondre

- **Avant de dire qu'un mois est fort**, l'assistant situe le mois parmi les précédents. Sur des données réelles, la dépense arrêtée au même jour varie de 19 à 72 % d'un mois à l'autre : un écart de 20 % à la médiane n'est pas une information.
- **« Qu'est-ce qui n'était pas nécessaire ? »** Ce n'est pas au modèle d'en juger. Chaque catégorie appartient à une famille fixée par le produit : les *Plaisirs* sont le discrétionnaire, les *Essentiels* le subi. L'assistant cite les postes qui dépassent le plus leur habitude, chiffres à l'appui, et laisse l'utilisateur juger.
- **Avant de conseiller une économie**, il regarde ce qui reste en fin de mois. Un mois qui dégage trois cents euros et un mois qui finit à découvert n'appellent pas les mêmes mots.
- **Un conseil est une action chiffrée** : « tes deux abonnements de streaming font 214 € par an » se fait ; « fais attention aux dépenses superflues » ne se fait pas.
- **Pas de morale.** L'utilisateur sait ce qu'il a acheté. Le rôle de l'assistant est de lui montrer ce qu'il ne voyait pas.

## Ce qui part chez le fournisseur du modèle

Les libellés de virement portent le nom de personnes qui ne sont pas l'utilisateur. Leur nom n'aide en rien à répondre à une question financière, et le transmettre exposerait des tiers qui n'ont rien accepté. Avant d'atteindre le modèle, une contrepartie devient donc « Virement émis », « Virement reçu » ou « Virement à un particulier ». Trois formes sont reconnues : le format britannique (`TO Nom`, `FROM Nom`), le format français structuré (`VIR … POUR: Nom IBAN: …`), et une civilité suivie d'un nom.

Cette troisième forme vient d'un cas vu en interrogeant l'assistant : `MR JOHN SMITH` avait traversé le masquage et se retrouvait cité dans une réponse. La règle est volontairement serrée, et elle a un coût assumé. Une enseigne comme `MRS FIELDS COOKIES` sans numéro de magasin sera masquée à tort. Sur-masquer coûte le nom d'un commerçant dans une réponse ; sous-masquer enverrait l'identité d'une personne à un tiers.

Le journal ne garde que le nom de chaque outil appelé et ses arguments (des mois, des catégories, des limites), jamais ses résultats, qui sont le relevé de quelqu'un. C'est pourtant ce qui a permis de comprendre la plupart des défauts ci-dessus : une question sur tout l'historique à laquelle le modèle répondait sur l'année en cours ne s'est expliquée qu'en voyant ce qu'il demandait.

## Les conversations

Elles sont conservées par utilisateur, sous RLS comme le reste : une question comme « combien j'ai dépensé chez mon psychiatre » en dit autant que la ligne bancaire correspondante. L'insertion d'un message vérifie que la conversation appartient à l'appelant. La page de l'assistant rouvre la dernière conversation ; « Nouvelle » en commence une autre.

Chaque compte dispose de 40 questions par jour. L'assistant appelle le modèle plusieurs fois par question, et c'est le seul poste qu'on peut faire tourner sans limite en tapant.
