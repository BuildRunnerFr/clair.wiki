# Sécurité et données

Une application qui lit des comptes bancaires se juge d'abord sur ce qu'elle s'interdit. Cette page décrit ces interdits, et comment le code les fait respecter plutôt que de compter sur la vigilance.

## Le cloisonnement est dans la base

Chaque table porte la sécurité par ligne (RLS) de PostgreSQL. Les droits du rôle anonyme sont retirés, et les politiques ne visent que les sessions authentifiées, avec la condition `auth.uid() = user_id`. Le code applicatif utilise la clé publique de Supabase **avec la session de l'utilisateur** : il ne contourne jamais ces politiques, et un bug dans une page ne peut pas afficher les données d'un autre compte.

Trois filets pour qu'aucune table n'échappe à la règle :

- **Un déclencheur** active d'office le RLS sur toute table créée dans le schéma public.
- **Un test lit toutes les migrations** (`tests/schema-rls-coverage.test.ts`) et exige, pour chaque table créée, la ligne de RLS, le retrait des droits anonymes et au moins une politique. Il existe parce que le contrôle précédent ne lisait que la première migration : il attestait la sécurité du schéma initial et de rien d'autre, pendant que vingt-neuf migrations ajoutaient des tables. Le test vérifie aussi qu'il trouve bien des tables : un garde-fou qui ne trouverait rien passerait au vert sans rien vérifier.
- **Les écritures d'opérations vérifient** que le compte visé appartient bien à l'appelant, ce qui empêche les références croisées entre utilisateurs.

Les fonctions SQL de calcul ne reçoivent jamais d'identifiant d'utilisateur ; elles le lisent dans la session (voir [Architecture](Architecture#les-calculs-se-font-en-sql)).

## Les jetons bancaires

- Chiffrés en **AES-256-GCM**, et stockés dans un schéma `private` que l'API de Supabase n'expose pas. Les fonctions qui les lisent ne sont accordées qu'au rôle de service, jamais à une session d'utilisateur.
- **Les clés sont versionnées**, et l'identifiant de clé voyage dans la valeur chiffrée plutôt que dans une colonne. Une clé unique ne se change pas : la remplacer rendrait tous les jetons illisibles et obligerait chaque utilisateur à reconnecter sa banque. Autant dire qu'en cas de fuite, on ne la changerait pas. Avec des clés versionnées, la première chiffre, toutes déchiffrent, et `npm run rotate:key` réécrit les jetons existants avec la clé courante, ce qui permet enfin de retirer l'ancienne.
- **L'état OAuth** n'est jamais stocké en clair : seule son empreinte SHA-256 est gardée, dix minutes, et consommée de façon atomique.
- La table des connexions ne contient aucun jeton, seulement l'état et les dates de synchronisation.

## La connexion à Clair

- Les décisions d'autorisation reposent sur `auth.getUser()`, qui revalide l'identité auprès du serveur d'authentification, et jamais sur la session lue dans le cookie.
- **Le lien magique ne se consomme pas à l'ouverture.** Il mène à une page intermédiaire, et c'est le bouton de cette page qui valide le jeton. Sans ce deuxième geste, les antivirus de messagerie qui préchargent les liens consommaient le jeton à la place de l'utilisateur. La page n'est ni indexée ni mise en cache.
- Les messages d'erreur de connexion restent génériques, pour ne pas révéler si une adresse a un compte.
- Seuls les fournisseurs réellement activés dans Supabase sont proposés : un bouton qui mène à une erreur est pire qu'un bouton absent.

## Les routes d'API

- Une mutation venue d'une autre origine est refusée : l'en-tête `Origin` et `Sec-Fetch-Site` sont vérifiés sur toute route qui agit avec un cookie de session.
- Les corps JSON sont plafonnés à 16 Ko en cours de lecture, même quand la requête n'annonce pas sa taille.
- Les secrets restent côté serveur. Seules trois variables portent le préfixe `NEXT_PUBLIC_`, et elles sont publiques par construction : l'adresse du projet, la clé publiable (qui n'ouvre rien sans les politiques) et l'adresse du site.

## Ce qui sort vers le modèle de langage

Pour la catégorisation comme pour l'assistant, le principe est le même : ne transmettre que ce qui sert à répondre. Pas de jeton, pas de numéro de compte, pas d'identité d'utilisateur. Les IBAN, adresses, liens, longues références et noms de tiers dans les virements sont masqués avant l'envoi. Les appels se font avec `store: false`. Le détail est dans [Analyses](Analyses#catégorisation) et [L'assistant](Assistant#ce-qui-part-chez-le-fournisseur-du-modèle).

Le masquage s'applique à ce qui **part**, pas à ce qui est **stocké**. Le libellé complet reste en base, où l'utilisateur doit pouvoir le lire pour reconnaître son opération : c'est sa donnée, et la lui amputer ne protégerait personne.

## Ce que le journal a le droit de contenir

Un journal se relit des mois plus tard, souvent par quelqu'un qui n'avait pas à voir les données de qui que ce soit. Le filtre des événements est donc une **liste blanche de formes**, pas une liste noire de mots. On ne peut pas énumérer ce qui est sensible, mais on peut décider que seuls entrent les nombres, les booléens et les chaînes courtes, sans espace ni longue suite de chiffres. `reauthorization_required` entre ; un libellé de virement ou une référence à quinze chiffres n'entrent pas.

## Supprimer son compte

L'ordre compte :

1. **révoquer** le consentement auprès de chaque banque, tant que les jetons sont encore lisibles ;
2. **supprimer** l'utilisateur, ce qui emporte en cascade comptes, opérations, budgets, abonnements, conversations et jetons chiffrés.

Dans l'ordre inverse, l'accès resterait ouvert côté banque sans plus aucun moyen de le fermer. Si une banque refuse la révocation, la suppression se fait quand même, mais l'écran suivant le dit et indique comment retirer l'accès depuis la banque. La suppression est aussi exposée en HTTP, et pas seulement en Server Action : l'App Store exige qu'une application qui permet de créer un compte permette de le supprimer (règle 5.1.1(v)), et une Server Action n'est pas appelable depuis une application native.

## Publier le code

Avant que ce dépôt ne devienne public, tout l'historique de travail a été passé au crible : chaque version de chaque fichier, les messages de commit, le reflog. Aucun secret n'y figurait. En revanche, des **données personnelles** s'y trouvaient, et pas là où on les attendait. Pour tester le masquage, la détection d'abonnements ou le calcul de revenus, des libellés et des montants avaient été recopiés tels quels depuis de vrais relevés : nom d'un tiers dans un virement, fin d'IBAN, loyer, montants de salaire.

Ils ont été remplacés par des valeurs fictives de même forme, puisque c'est la forme que les tests éprouvent. Et le dépôt public est un **instantané sans historique**, parce qu'un historique réécrit n'est jamais tout à fait sûr d'avoir tout attrapé. La leçon : un jeu d'essai tiré du réel est une copie de données personnelles, et il faut le traiter comme tel dès qu'on l'écrit.
