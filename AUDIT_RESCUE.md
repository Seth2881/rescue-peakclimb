# Rapport d'Audit & Rescue Mobile - PeakClimb
 
* **Membre(s) du groupe :** Pierre Paquet-Deom
* **URL GitHub Pages :** https://...
---
 
## 1. Enquête : Défauts cachés identifiés
 
| # | Fichier concerné | Symptôme observé (DevTools / Lighthouse / Mobile) | Cause racine dans le code | Correction appliquée |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `index.html` | En vue téléphone, les media queries n'avaient aucun effet : les éléments de la page ne bougeaient pas. | La balise `<meta name="viewport">` était absente du `<head>` : le navigateur mobile rendait la page à une largeur de bureau et la réduisait, sans appliquer les règles responsive. | Ajout de `<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">`. |
| 2 | `style.css` | Le héros restait sur une seule ligne (image et texte côte à côte) : sur téléphone l'image rétrécissait jusqu'à disparaître et le texte devenait minuscule. | La grille du héros avait des colonnes côte à côte définies sans aucune media query de repli pour les petits écrans. | Ajout d'une media query (en dessous de 1100 px) qui passe la grille du héros en une seule colonne : l'image se place sous le texte. |
| 3 | `style.css` | Header beaucoup trop petit en vue téléphone : impossible de cliquer correctement sur les liens et les boutons. | Tailles fixes (en pixels) pour les éléments du header, sans adaptation à la largeur de l'écran. | Grille pour superposer le logo et les liens sur mobile, et `clamp()` pour adapter la taille du texte à la résolution de l'écran. |
| 4 | `style.css` | Dans la section sous le héros, le bloc « blog de la semaine » avait le même format que les secteurs (image à gauche, texte à droite) et sortait de la page. | Le format en ligne était défini dans la classe commune `.wall-card`, donc appliqué à toutes les cartes, y compris celle du bloc de la semaine. | Sur `.wall-card` : `display: flex` et `flex-wrap: wrap`. La direction reste en ligne, mais les éléments passent en dessous au lieu de sortir de la page. |
| 5 | `style.css` | À très petite largeur, le `body` et le contenu semblaient s'écraser vers la gauche, avec un scroll horizontal. | Plusieurs éléments étaient plus larges que leur parent (héros, secteurs d'escalade, formulaire, tableau des formules) : ils débordaient du `body` au lieu de s'adapter. | Media query en dessous de 686 px pour empiler le bloc de la semaine et les cartes, et grille des 4 secteurs qui passe de 1 à 2 colonnes selon la résolution. |
| 6 | `style.css` | Le formulaire de rappel dépassait de son conteneur sur petit écran. | Champs et bouton alignés sur une seule ligne, sans possibilité de retour à la ligne. | Formulaire en `display: flex` avec `flex-wrap: wrap` : il reste toujours dans son parent. |
| 7 | `style.css` | Le tableau des formules d'accès débordait de la page et créait un scroll horizontal sur tout le site. | Un tableau ne peut pas rétrécir en dessous de la largeur de son contenu : avec sa largeur fixe, il dépassait son parent. | Section du tableau en `overflow-x: scroll` : le défilement horizontal reste dans cette section et n'affecte plus le reste de la page. |
| 8 | `style.css` | Sur mobile, le contenu du héros (puis des autres sections) remontait par-dessus le header : les éléments sortaient de leur parent. | Hauteur fixe sur la section (`height: 100vh`) avec un contenu centré plus haut que l'écran : l'excédent débordait vers le haut et vers le bas. | Suppression de la hauteur fixe pour que le parent grandisse avec ses enfants, et ajout d'un `padding` au-dessus pour que les sections ne soient plus collées. |
| 9 | `style.css` | Scroll horizontal sur toute la page, et blocs principaux (`.page-shell`, `.header-inner`) collés à gauche, non centrés. | `width: 100vw` combiné à `padding: 0 20px` sans `box-sizing: border-box` : la largeur dépassait celle de l'écran et `margin: 0 auto` n'avait plus d'espace libre pour centrer. | Remplacement de `100vw` par `100%` (ou suppression de la largeur, un bloc remplissant déjà son parent), avec `max-width` pour centrer proprement. |
| 10 | `style.css` | La bande promotionnelle étirait la colonne du héros au-delà de l'écran, et l'image la suivait. | Largeurs fixes en pixels (`.promo-strip` à 460 px, champ du formulaire à 220 px) qui empêchaient la colonne de rétrécir. | Ajout de `max-width: 100%` sur ces éléments pour qu'ils se compressent avec leur conteneur. |
 
---
 
## 2. Preuves mesurées (Lighthouse Mobile & Smartphone réel)
 
* **Scores Lighthouse Mobile AVANT :** Performance `...` / Accessibilité `...` / Bonnes Pratiques `...`
* **Scores Lighthouse Mobile APRÈS (sur GitHub Pages) :** Performance `...` / Accessibilité `...` / Bonnes Pratiques `...` *(joindre capture si possible)*
* **Test sur smartphone réel :** modèle + OS + navigateur + constat après déploiement
---
 
## 3. Deux arbitrages techniques justifiés (2 à 4 lignes chacun)
 
### Arbitrage 1 - Ergonomie mobile (navigation, tableau des tarifs ou formulaire)
*(Expliquez votre choix et pourquoi il fonctionne mieux sur smartphone que les autres options)*
 
### Arbitrage 2 - Performance ou CSS avancé (images/CLS, `@container`, mode sombre ou PWA)
*(Expliquez votre choix technique et l'impact concret mesuré)*
