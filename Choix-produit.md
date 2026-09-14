# Choix produit

Les décisions qui ne relèvent ni de la base ni de l'API, mais de ce que l'utilisateur voit.

## Pas de fausse preuve sociale

La page d'accueil n'a ni compteur d'utilisateurs, ni témoignages, ni logos de presse. Clair n'en a pas, et les fabriquer serait exactement le genre de mensonge qu'un service qui lit des comptes bancaires ne peut pas se permettre.

À la place, de la **preuve vérifiable** : le régime d'accès (lecture seule, au travers d'un agrégateur), le lieu d'hébergement, le prix, et un aperçu du tableau de bord. Ses valeurs sont d'illustration, mais sa forme ne l'est pas : même lissage, même dégradé que le vrai graphique, parce qu'une vitrine qui montre autre chose que le produit ment sur le produit.

L'ordre des sections suit celui des questions qu'on se pose. De quoi s'agit-il ? À quoi ça ressemble ? En quoi est-ce différent de l'application de ma banque ? Que sait-on faire ? Est-ce sûr ? Comment commence-t-on ? Combien ça coûte ? Le prix, en particulier, n'avait d'abord aucune réponse sur la page.

La troisième question se règle par un contraste plutôt que par une liste de fonctionnalités : à gauche, le relevé tel qu'une banque le donne (`CARREFOUR MARKET 4412 −47,50 €`) ; à droite, ce que Clair en fait : « Courses · 391 € », « 8 % de moins que votre mois ordinaire », « 129 € restants sur votre budget ».

La section sécurité est écrite **par la négative**, et c'est voulu. Sur un service qui lit des comptes bancaires, ce qu'il s'interdit rassure davantage que ce qu'il promet.

## Des contrastes vérifiés par des tests

Les couleurs sont des variables CSS, et un test (`tests/landing-stylesheet.test.ts`) lit la feuille de style pour vérifier :

- que l'encre discrète (`--muted`) atteint le contraste WCAG requis **sur chaque surface, dans les deux thèmes** : le test calcule le rapport à partir des valeurs réelles des variables ;
- qu'aucune encre blanche n'est écrite en dur sur la couleur d'accent : en thème sombre, l'accent s'éclaircit, et le blanc y tombait à 2,5:1 ;
- que chaque classe posée dans le balisage a une règle, et que chaque section reste dans la colonne commune.

Le test a été éprouvé à l'envers : en rétablissant l'ancienne valeur de `--muted`, il échoue.

## Des couleurs par famille, pas par catégorie

Il y a vingt-deux catégories. Au-delà de huit teintes, l'œil ne les distingue plus de façon fiable, et une palette de vingt-deux produirait des voisines indiscernables, a fortiori pour un daltonien. Les catégories sont donc regroupées en **cinq familles**, plus un neutre pour « Autre ».

- **L'appartenance est fixe.** Une catégorie garde sa couleur quel que soit le mois ou le filtre. Colorer selon le rang ferait changer les couleurs à chaque période, et ruinerait toute reconnaissance.
- **Chaque thème a sa palette.** Les teintes du thème sombre sont choisies, pas calculées à partir du clair : éclaircir uniformément détruit l'étagement de luminosité qui, justement, sépare le bleu-vert du rose en vision deutéranope.
- **La couleur n'est jamais seule.** Une pastille est toujours suivie du nom écrit de la catégorie.

Les couleurs d'état (bon, attention, dépassé) forment une échelle à part. Réemployer l'accent pour « bon » ferait passer une barre de progression ordinaire pour un verdict.

## Des graphiques sans bibliothèque

Les courbes sont tracées en SVG, à la main. Le solde était d'abord dessiné en segments droits sous un aplat, ce qui donnait à une suite de mesures l'allure d'un relevé sismique. Il est maintenant lissé par **interpolation monotone de Fritsch et Carlson**. Une spline ordinaire dépasse les extrêmes pour arrondir les angles : sur un solde, elle inventerait un creux sous le point le plus bas. L'interpolation monotone lisse sans jamais sortir de l'intervalle entre deux points.

Les étiquettes d'axe donnent l'ordre de grandeur, la bulle au survol le montant exact. La précision des étiquettes est choisie d'après l'**écart** entre graduations, pas d'après leur valeur. Sur un solde qui varie de cinquante euros autour de 1 200 €, la notation compacte réduisait les trois graduations à « 1,2 k € » : trois étiquettes identiques n'apprennent rien, et laissent croire à une échelle plate.

## Des listes de choix faites maison

Clair remplace les menus déroulants natifs par un composant maison. Ce n'était pas un caprice : sur plusieurs systèmes, le menu natif oblige à garder le doigt appuyé pour parcourir les options, et il ne prend ni le thème clair ni le sombre.

Remplacer le natif oblige à refaire ce qu'il donnait gratuitement, sans quoi on échange une gêne contre une régression :

- **le clavier** : flèches, Origine et Fin, Entrée, Échap, et la saisie au vol (taper « res » atteint Restaurants) ;
- **le focus reste sur le bouton**, et l'option courante est désignée par `aria-activedescendant` : déplacer le focus dans la liste, c'est là que les lecteurs d'écran décrochent ;
- **la valeur part dans un champ caché**, parce que les filtres sont des formulaires GET ordinaires.

Le même travail a réglé un problème de libellés. Revolut ouvre un portefeuille par devise, tous au nom du titulaire, ce qui donnait quatre lignes identiques. Un compte s'affiche donc « nom · devise » et, seulement si deux comptes partagent jusqu'à leur devise, avec les derniers caractères de l'identifiant fourni par la banque.

## La marque

Le logotype est l'initiale de « clair. » en Source Serif 4 semi-grasse, avec un point carré. Il existe en deux états, qui ne sont pas interchangeables :

- **pleine** : sur fond clair, la lettre agrandie jusqu'à déborder du cadre. On lit une forme avant de lire une lettre, et c'est ce recadrage qui distingue un monogramme d'une initiale posée dans une boîte ;
- **contenue** : lettre claire sur fond marine, entière, avec une marge. Certaines consoles de tiers exigent un fond coloré et une marge, soit exactement ce qui interdit le caractère de la version pleine. Plutôt que de la dénaturer, on l'inverse.

Les sources SVG et leurs rendus sont dans `brand/`.

## Français d'abord

L'interface existe en français et en anglais ; les pages guides, écrites pour la recherche en français, n'existent qu'en français. L'assistant tutoie, parle à la première personne, répond en texte brut plutôt qu'en Markdown, et s'interdit toute morale sur les dépenses.
