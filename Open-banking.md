# Open banking

Clair lit les comptes au travers de **TrueLayer** (Data API v1), avec les portées `info`, `accounts`, `balance`, `transactions` et `offline_access`. C'est de la lecture seule : aucune de ces portées ne permet d'initier un paiement, et Clair ne voit jamais les identifiants bancaires de l'utilisateur, qui les saisit chez sa banque.

L'essentiel de cette page raconte deux erreurs. Elles avaient la même conséquence : des connexions valides tombaient en échec, et l'utilisateur ne pouvait rien y faire.

## La profondeur d'historique est une question de moment

La directive européenne (DSP2) oblige une banque à fournir 90 jours d'historique sans nouvelle authentification forte (SCA), et davantage juste après. L'erreur a été de croire que ce « juste après » durait. Il ne vaut que pendant la **fenêtre SCA**, qui suit immédiatement l'authentification et dure de cinq à quarante-cinq minutes selon l'établissement.

Passé ce délai, une demande qui dépasse 90 jours ne renvoie pas moins de données. Elle renvoie `access_denied`, que TrueLayer transmet en **403**.

La suite était mécanique :

1. une synchronisation demandait deux ans hors de la fenêtre ;
2. elle recevait un 403, que le code lisait comme un consentement révoqué ;
3. la connexion, parfaitement valide, était marquée « à réautoriser » ;
4. l'historique ne pouvant jamais atteindre deux ans, la synchronisation suivante redemandait deux ans, et la scène se rejouait. Se reconnecter n'y changeait rien.

Désormais, la profondeur dépend du moment et non de ce qui manque (`lib/banking/history-window.ts`) :

| Situation | Date de départ demandée |
|---|---|
| Moins de **4 minutes** après l'autorisation | 24 mois en arrière : c'est la reprise d'historique |
| Hors fenêtre, première synchronisation | 89 jours |
| Hors fenêtre, synchronisation ordinaire | Dernier passage moins 3 jours de recouvrement, sans jamais remonter au-delà de 89 jours |

Chaque valeur a sa raison :

- **4 minutes**, parce que la fenêtre la plus courte en vaut cinq et que l'horloge qui compte est celle de la banque. La dépasser d'une seconde ne coûterait pas quelques jours d'historique : cela condamnerait la connexion.
- **89 jours et non 90**, parce que les 90 jours se comptent chez la banque, à l'instant où elle traite la requête. Une demande posée pile sur la borne bascule du mauvais côté au moindre décalage d'horloge.
- **3 jours de recouvrement**, parce qu'une opération peut être modifiée après avoir été enregistrée.

La reprise complète n'a lieu qu'une fois, dans les secondes qui suivent l'autorisation. C'est pourquoi le retour d'OAuth la déclenche lui-même au lieu d'attendre un geste de l'utilisateur. Et elle a un **repli** : si la banque la refuse malgré tout, la synchronisation recommence sur 89 jours. Une reprise refusée doit coûter de l'historique, jamais la connexion.

Une migration (`028`) ajoute la date d'autorisation qui manquait pour décider. Pour les connexions antérieures, elle reste nulle, ce qui est traité comme une fenêtre fermée : on perd un rattrapage, on ne condamne personne. La même migration corrige un second défaut. Le verrou, en se libérant, écrasait l'état « à réautoriser » par « erreur ». L'utilisateur perdait ainsi le bouton « Reconnecter », le seul qui pouvait le sortir de là, et gardait « Synchroniser », le seul qui ne pouvait pas réussir.

## Un an par requête, pas un jour de plus

La reprise demandait ses vingt-quatre mois en une seule requête. L'API plafonne une plage de dates à un an : au-delà, elle répond `400 invalid_date_range` et la synchronisation entière échoue. La borne a été mesurée contre le fournisseur : 365 jours passent, 366 sont refusés.

Toute première synchronisation d'une banque neuve échouait donc. L'utilisateur voyait « en erreur » juste après avoir donné son consentement, et les minutes de la fenêtre SCA étaient consommées pour rien.

La période est maintenant découpée en fenêtres d'un an. Le test écrit pour ce découpage l'a aussitôt pris en défaut : une inégalité stricte perdait les opérations du jour quand la longueur de la période tombait juste sur un multiple de la fenêtre. Corrigé avant la mise en production, puis vérifié en réel sur deux ans d'historique.

Les opérations **en attente** sont demandées sans dates : elles n'ont pas de date de règlement, et l'API rend la même chose avec ou sans bornes, ce qui a été mesuré. Quand une opération existe dans les deux états, la version réglée l'emporte.

## Quelles banques

Le paramètre `TRUELAYER_PROVIDERS` filtre la liste présentée à l'utilisateur. Laissée vide, elle affichait les 90 fournisseurs de tous les pays, dont une quinzaine de « Revolut » identiques à l'œil.

Le piège est dans le format `<pays>-<type>-<fournisseur>` : le type n'est pas une catégorie mais le préfixe de l'identifiant, et la France en a **deux**.

| Type | Couvre |
|---|---|
| `ob` | Revolut, Wise : les néobanques en Open Banking |
| `stet` | Banque Populaire, BNP Paribas, Caisse d'Épargne, Crédit Agricole, Crédit Mutuel, Hello bank!, Société Générale : la norme DSP2 française |

`fr-ob-all` seul ne proposait donc que Revolut et Wise. La valeur retenue est `fr-ob-all fr-stet-all`. Plusieurs banques courantes restent absentes du catalogue, LCL, La Banque Postale, Boursorama, Fortuneo et ING France entre autres, et aucun filtre ne les fera apparaître. La page d'accueil le dit, avec une adresse pour signaler une banque manquante.

## Garde-fous de configuration

- Les adresses des API viennent de la configuration, jamais de constantes. Les hôtes du bac à sable et de la production diffèrent, et en coder un en dur est la façon la plus sûre de viser le mauvais environnement en croyant l'autre.
- Passer en production exige, en plus de `TRUELAYER_ENV=live`, une variable de confirmation explicite, `TRUELAYER_LIVE_CONFIRMED=i-understand-this-reads-real-bank-accounts`, et une adresse de retour en HTTPS : un code d'autorisation qui transite en clair est lisible en chemin.
- `npm run check:production` valide la configuration de l'environnement cible avant un déploiement.

La conservation des jetons et la révocation à la suppression du compte sont décrites dans [Sécurité et données](Sécurité-et-données).
