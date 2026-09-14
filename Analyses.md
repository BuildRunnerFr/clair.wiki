# Analyses

Tout ce que Clair affiche au-delà du relevé brut : une catégorie par opération, un repère pour dire si un mois est inhabituel, la liste des abonnements, une prévision de solde. Chaque fois, la question a été la même : ce chiffre est-il assez juste pour qu'on le montre ?

## Catégorisation

Une opération reçoit sa catégorie de la première source qui sait répondre :

1. une règle posée par l'utilisateur, en corrigeant une opération ;
2. une règle mémorisée après une réponse sûre du modèle ;
3. une règle intégrée à l'application (`LOYER` → Logement, etc.) ;
4. le modèle de langage, pour les commerçants encore inconnus ;
5. à défaut, « Non catégorisé ».

Le modèle répond avec un indice de confiance, et ce qu'on en fait dépend de sa valeur :

| Confiance | Effet |
|---|---|
| ≥ 0,90 | Appliquée, et mémorisée comme règle pour ce commerçant |
| 0,70 à 0,90 | Appliquée à l'opération seulement |
| < 0,70 | L'opération reste « Non catégorisé » |

Les opérations sont regroupées par commerçant normalisé : un commerçant vu cinquante fois ne coûte qu'un appel. Une correction manuelle réécrit la règle du commerçant et ses opérations passées, et elle prime sur tout ce que le modèle pourra dire ensuite.

Ce qui part chez le fournisseur du modèle est réduit au nécessaire : le commerçant normalisé, un libellé nettoyé et tronqué à 120 caractères, la valeur absolue du montant, la devise et la liste des catégories permises. Adresses, liens, IBAN (même tronqués par la banque), longues suites de chiffres et nom de la contrepartie d'un virement sont masqués avant l'envoi. Une nuance compte pour la qualité du classement : sur un **prélèvement**, la contrepartie est un organisme, et c'est justement le signal utile (« PRET … » dit qu'il s'agit d'une mensualité de crédit). Seule la contrepartie d'un **virement**, qui est une personne, est masquée.

Les appels se font avec `store: false`, une réponse contrainte par un schéma JSON strict puis revalidée par Zod, un délai de 12 secondes et un seul nouvel essai. Une erreur du modèle ne fait jamais échouer la synchronisation bancaire.

Un jeu de référence de 30 cas fictifs mesure la qualité (`npm run test:ai-eval`). Il doit dépasser 85 % de bonnes catégories, 75 % de bonnes catégories et sous-catégories, et 90 % de décisions justes parmi celles appliquées automatiquement. Il est exclu de `npm test`, parce qu'il appelle l'API et consomme des crédits.

## Le mois typique

« Vous avez dépensé 30 % de moins que le mois dernier. » Comparer au seul mois précédent fait passer pour une tendance ce qui n'est qu'un écart entre deux mois : un août calme après un juillet de vacances donne −30 % sans rien dire de personne.

Clair compare donc le mois en cours, **arrêté au même jour**, à la **médiane** des mois passés au même jour. Surtout, il renvoie l'**étendue** observée avec. Sur des données réelles, la dépense au même jour du mois varie de 19 à 72 % d'un mois à l'autre. Un écart de 20 % à la médiane n'est pas un signal ; tant qu'il reste dans l'étendue déjà vue, le mois est qualifié d'« ordinaire », quelle que soit la taille de l'écart.

Un détail qui a son importance : la requête n'énumère que les mois que le relevé couvre. Un zéro qui arrive au calcul est donc une vraie absence de dépense (fréquente en début de mois), pas un trou de données. Seule la requête peut distinguer les deux cas.

## Abonnements et revenus réguliers

Une dépense est un abonnement si elle revient **à cadence régulière** et **pour un montant stable**. Les deux conditions sont nécessaires : la régularité seule confondrait les courses de la semaine avec un abonnement, la stabilité seule confondrait deux cafés au même prix.

Deux régimes de preuve :

- **trois occurrences ou plus**, avec une tolérance ordinaire : 25 % d'amplitude sur le montant, et *chaque* intervalle dans la tolérance de sa cadence, pas seulement leur médiane ;
- **deux occurrences**, seulement si la preuve est nette : 5 % d'amplitude et un intervalle resserré. Au centime et au jour près, deux prélèvements ne doivent rien au hasard. Sans ce second régime, trois abonnements évidents des données réelles étaient manqués.

L'amplitude se mesure entre le plus petit et le plus grand montant, et non comme un écart à la médiane : ce dernier divise l'écart réel par deux, et un seuil de 5 % en tolérait alors 10.

Un abonnement disparaît de la liste dès qu'un prélèvement attendu manque. Trois abonnements résiliés en juillet figuraient encore comme actifs en septembre. Le montant affiché est le **dernier** prélevé, pas la moyenne : quand un loyer augmente, la moyenne affiche un montant qui n'a jamais été prélevé et ne le sera jamais, et la hausse devient invisible.

Les **revenus** passent par le même détecteur, en sens inverse, avec une différence de fond. Sur des données réelles, un salaire est un métronome par sa cadence (des écarts de 28 à 33 jours) mais varie de plus de 100 % en montant, avec les primes, les congés ou un changement de poste. Jugés comme des prélèvements, salaires et allocations étaient tous rejetés. Un revenu ne se juge donc que sur sa régularité : une cadence reconnaissable, et au moins 70 % d'intervalles qui la respectent.

## Prévision de solde

Une première prévision a été écrite puis **retirée**. Elle extrapolait le rythme de dépense du début de mois, et se trompait de **89 % en erreur médiane au dixième jour**.

La prévision actuelle part du solde réel, qui est mesuré, et lui applique trois termes de natures différentes :

1. les prélèvements récurrents, à leur date attendue : connus au montant et au jour près ;
2. les encaissements récurrents, comme le salaire : connus de la même façon ;
3. les dépenses du quotidien, qui seules s'estiment.

Le troisième terme est **mesuré** plutôt que déduit. On regarde ce qui a réellement été dépensé, hors récurrent, sur la même fin de mois les mois précédents : la médiane donne la courbe, l'étendue donne une **bande** d'incertitude. Les deux premiers termes donnent sa forme à la courbe, le décrochement du loyer puis la remontée du salaire ; une droite descendante n'aurait rien appris à personne.

Un script de rétro-test (`scripts/backtest-forecast.ts`) rejoue la prévision sur l'historique réel en excluant le mois testé de ses propres comparaisons. Sans cette exclusion, on mesurerait la capacité du calcul à se souvenir, pas à prévoir. Le script ne sort que des statistiques, aucun libellé.

Un garde-fou est venu de l'usage. Quand aucun revenu régulier n'est détecté (un salaire versé sous un libellé changeant, une activité payée irrégulièrement), le calcul ne peut décrire qu'un appauvrissement continu. Il annonçait −4 700 € pour un compte à 301 €. Ce n'était pas une échelle mal choisie mais un modèle incomplet. Dans ce cas, Clair ne garde que les échéances datées, qui sont exactes, et renonce à la courbe : mieux vaut ne rien dire que d'annoncer la ruine à quelqu'un qui sera payé demain.

## Plusieurs devises

Les montants gardent leur devise d'origine. La conversion dans la devise principale de l'utilisateur utilise les taux publiés par la BCE (via Frankfurter) **à la date de l'opération**. La BCE ne publie rien le week-end ni les jours fériés : on prend alors la publication précédente, et la date réellement utilisée est conservée. Jamais deux devises ne sont additionnées sans conversion : ce serait un nombre sans unité.
