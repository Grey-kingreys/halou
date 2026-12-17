# Refonte visuelle : écran des langues

Écran concerné : `pwa/src/app/langue/page.tsx` (route `/langue`), maquettes `docs/design2.0/Langue.dc.html` (bureau) et `LangueMobile.dc.html`. Règles communes et valeurs : `docs/refonte-visuelle/00-regles-communes.md` (les sections citées ci-dessous sont les siennes). Décision D86. Aucune ligne de code n'est écrite avant validation de cette fiche.

Objectif : garder la disposition de la PWA (micro au centre, langues autour, allumage vocal tour à tour) et lui donner le traitement de couleur de la maquette (teintes pâles, bordures fines, disque de couleur, pastille de points pâle).

Captures (hors dépôt, dans le scratchpad `scratchpad/r1/`) : voir la liste en fin de fiche. Elles montrent l'état actuel de la PWA (copie du dépôt compilée, api simulée à 4 langues) et la maquette. Aucune capture « après » n'existe : la maquette est la seule référence visuelle.

## 1. Ce qui diffère aujourd'hui

| | PWA actuelle (vu sur capture) | Maquette |
|---|---|---|
| Langues | tuile pleine de la couleur de la langue (vert, jaune, orange, vert clair), texte et haut-parleur dessus (`page.tsx` lignes 25 à 30 et 214) | carte blanche, bordure fine, disque de couleur avec haut-parleur, nom en encre foncée (`Langue.dc.html` lignes 41 à 55) |
| Langue allumée | contour encre épais 4px autour de la tuile pleine, barres de son sous le nom (lignes 214 à 219) | fond vert très pâle, bordure verte 2px, ombre, barres dans le disque, coche en haut à droite (lignes 56 à 60, 95 à 97) |
| « Gagner des points » | pastille jaune pleine (`challenger-button.tsx` ligne 15) | pastille jaune pâle, texte foncé (`Langue.dc.html` ligne 29) |
| Disposition | micro au centre dans un cercle, langues sur un anneau (lignes 153 à 224) | grille de cartes, pas de micro |

## 2. On garde de la PWA / on prend de la maquette

**On garde de la PWA**
- Micro au centre dans son disque à anneau vert épais (`page.tsx` lignes 183 à 199), ondes qui partent du micro pendant qu'un nom est dit (lignes 188 à 193), taille `size-hub`.
- Disposition en anneau : `ring-layout.ts` entier, tailles `--kk-size-pad` et `--kk-size-language` (`sizes.css` lignes 45 à 46, 64 et 98 à 99), cercle vrai à partir de 768px.
- Trait qui relie le micro à la langue allumée (lignes 157 à 182).
- Barres de son animées sur la langue allumée (`SoundBars`, `waves.tsx`), immobiles si l'animation est réduite.
- Titre « Choisissez votre langue » (ligne 151).
- En-tête commun : logo à gauche, pastille de points à droite (`AppHeader`), barre flottante sur le web.
- Couleurs de langue par position et lues de l'api (`config/languages.ts` lignes 11 à 17).

**On prend de la maquette**
- La carte à bordure fine et fond blanc pour chaque langue, en tuile de l'anneau (jeton `--kk-radius-card`).
- Le disque de couleur avec haut-parleur : il porte la couleur de la langue (par position, `languageColorAt`), le nom en encre à côté.
- Langue allumée : fond `primary-soft` et bordure 2px `primary`, sans ombre ni coche permanente (section 4).
- Barres de son dans le disque (au lieu de sous le nom).
- « Gagner des points » en pastille jaune pâle, texte encre, étoile `accent-text` (règles section 5).
- Le ton de fond et d'encre de la maquette, avec les couleurs de la charte (règles section 1).
- Rien d'autre : pas la grille, pas le sous-titre, pas le Retour (section 5).

### Traitement proposé de la tuile (une langue sur l'anneau)

Les dimensions de la tuile ne changent pas (largeur `pad`, hauteur `language` : 7,5rem par 3,75rem à partir de 360px de large, 7rem par 3,5rem sous 360px et à partir de 768px, `sizes.css` lignes 45 à 46, 98 à 99 et 125 à 126). Contenu empilé comme aujourd'hui (`flex-col`), le nom d'abord puis le disque à la place de l'icône seule.

| État | Clair | Sombre |
|---|---|---|
| Repos | fond blanc, bordure 1px `border-strong` `#6B7D73` (4,37:1), nom encre, rayon de carte | fond `#0F1713`, bordure `#6F8A7B` (4,86:1), nom `#F2F6F3` |
| Disque | petit disque plein de la couleur de langue, de la taille `size-icon` (1,5rem téléphone, 1,25rem web), haut-parleur dedans en blanc sur vert foncé (6,72:1), encre sur jaune, orange, vert clair (10,09 / 7,59 / 5,06) | vert `#3FBF4A` avec encre (6,25:1), autres inchangés |
| Allumée | fond `primary-soft` `#EAF4EA`, bordure 2px `primary` (6,72:1), barres animées dans le disque, trait vers le micro | fond `#153A1B`, bordure 2px `#3FBF4A` (7,60:1), barres animées |
| Focus clavier | anneau encre 4px décalé de 4px, distinct de l'allumage | anneau blanc |

Place disponible (calculée, non vue) : téléphone à partir de 360px de large (`sizes.css` lignes 93 à 102), nom 24px de haut (20px x 1,2) plus écart 4px plus disque 24px = 52px, plus 4px de bordure = 56px pour 60px ; sous 360px (tuile de 3,5rem, texte 18px, disque 20px : 21,6 + 4 + 20 + 4 = 49,6px) et web (tuile de 3,5rem), 20,4 + 4 + 20 + 4 = 48,4px pour 56px. Serré mais tenable. Si la capture après n'est pas satisfaisante, on ne peut pas changer la hauteur seule : le rayon de l'anneau suppose `language = pad / 2` (`sizes.css` lignes 59 à 64), il faudrait retoucher `pad`, `language` et l'orbite ensemble.

Le disque est le seul porteur de la couleur de langue : la bordure d'allumage est toujours `primary`, quelle que soit la langue. Ainsi aucun indice important ne repose sur un jaune ou un orange à 1,48:1 et 1,98:1 sur blanc. Le nom de la langue, lu et dit, identifie la tuile, pas la couleur.

L'état « allumé » se reconnaît à plus que la couleur : bord plus épais, barres qui bougent, trait vers le micro.

## 3. Comportements à ne pas toucher

Cette refonte ne change que des classes de couleur, de bordure, de rayon et d'ombre. Elle ne touche à aucune des lignes suivantes.

| Comportement | Où | Décision |
|---|---|---|
| Allumage tour à tour, 2 secondes par langue (`litDurationMs`, ligne 33, minuteur lignes 55 à 61) | `page.tsx` | D60 : seul cet écran parle automatiquement |
| Le nom dit par la langue allumée : guide `choisir_langue` (`language-invite`) dans la langue, sinon audio du nom (lignes 63 à 76) | `page.tsx`, `config/voice.ts` ligne 31 | D78 (4 guides par langue) |
| Aucune voix de synthèse : sans audio enregistré, rien n'est dit, le texte reste visible | `voice.auto.speak` ligne 75 | D85 |
| Aucune voix automatique pour une personne connectée ; l'animation reste | lignes 84 à 93 | D60 |
| La voix s'arrête au tap, à la sortie de l'écran, onglet caché (`voice.stop()` ligne 106, `chosen`) | lignes 42 à 53, 103 à 117 | D60 |
| Tap : première visite vers `/consentement`, session existante vers `/mission` en gardant la session | lignes 103 à 117 | D35 (écran « Commencer » avant), D42 |
| Liste des langues lue de l'api, gardée hors ligne, jamais écrite en dur ; 4 langues dont le kpelé | `features/languages/languages.ts` | D55, D43 |
| Message « Cette langue n'est plus proposée » | ligne 147, `voice.ts` ligne 46 | D55 (liste lue de l'api) |
| Aucune langue : « Aucune langue n'est encore proposée. Revenez un peu plus tard. » avec Réessayer ; hors ligne : « Pas de connexion. Connectez-vous à internet pour choisir votre langue. » avec Réessayer (lignes 100, 101 et 119 à 139, `voice.ts` lignes 42 et 44) | `page.tsx` | audience non-développeur (`docs/ORCHESTRATOR.md` section 1 : erreurs humaines, empty states qui guident) |
| Un seul bouton de points dans l'en-tête, aucune voix dessus, mène à `/challenger` | `challenger-button.tsx` | D69 |
| Couleurs de langue par position, noms de jetons non liés à une langue | `config/languages.ts` lignes 11 à 17 | D43 |
| Géométrie de l'anneau et du trait (formules `calc`, `ringOffsetX`, `ringOffsetY`, `ringHeight`) | `ring-layout.ts`, lignes 160 à 181 | inchangée |

## 4. États à couvrir

Chaque état est capturé en clair et en sombre avant et après le code. Constats de l'état actuel :

| État | Comment il se voit aujourd'hui | Ce que la refonte change |
|---|---|---|
| Chargement (liste pas encore reçue, rien sur le téléphone) | le titre et le micro seuls, sans langue ni message (capture `pwa-langue-mobile-clair-chargement.png`). Aucun état de chargement dédié dans le code : `noList` ne vaut que lorsque l'api a répondu (`settled`, ligne 100) | rien. Constat à signaler : un écran sans message pendant le chargement ; hors périmètre de la refonte |
| Hors ligne, aucune liste sur le téléphone | message hors connexion et bouton Réessayer (captures `...hors-ligne` clair et sombre) | bouton Réessayer en pilule aplat `primary` ; le message garde son style |
| Aucune langue proposée par l'api | message et bouton Réessayer (captures `...aucune`) | idem |
| Langue allumée | tuile à contour épais, barres sous le nom | tuile `primary-soft` à bordure `primary`, barres dans le disque |
| Langue choisie | **aucun état visible aujourd'hui** : le tap arrête la voix et change de page (lignes 103 à 117). Dans la maquette, « sélectionnée » et « allumée » sont la même chose (la carte Soussou est présélectionnée, lignes 82 et 89) | proposé : au tap, la tuile touchée reste dans le style « allumée », barres à l'arrêt (`SoundBars` accepte `active={false}`), et une petite coche pleine `primary` apparaît en coin le temps du changement de page. Cela demande un état local en plus dans la page : à valider avant (question 2) |
| 3 langues, 4 langues (captures `...3langues` et `pwa-langue-bureau-clair`) | anneau en triangle ou en carré | inchangé : `ring-layout.ts` |

Mode sombre : capturé (`pwa-langue-bureau-sombre.png`, `pwa-langue-mobile-sombre.png`, `...-aucune`, `...-hors-ligne`). Constats hors périmètre : le logo reste dans une tuile blanche en sombre ; sur 390px, « Gagner des points » passe sur deux lignes (`ChallengerButton`, légende en `text-caption`), alors que la maquette tient sur une ligne.

## 5. Éléments de la maquette volontairement écartés

| Élément | Où dans la maquette | Écarté par |
|---|---|---|
| Grille de cartes en colonnes (bureau) et liste verticale de cartes (mobile), sans micro | `Langue.dc.html` ligne 39, `LangueMobile.dc.html` ligne 39 | D86 (garder l'écran des langues autour du micro) |
| Cercle vide à droite de chaque carte non choisie | `LangueMobile.dc.html` ligne 62 | une rangée de choix à cocher laisse croire qu'il faut valider ensuite : ici un tap choisit |
| Bouton Retour (lien sur bureau, flèche ronde sur mobile) | `Langue.dc.html` ligne 66, `LangueMobile.dc.html` ligne 26 | la PWA n'en a pas sur cet écran (`page.tsx` ligne 143, `AppHeader` sans `back`) ; en ajouter un est un changement de parcours que D86 exclut. Question 3 |
| Sous-titre « Touchez votre langue pour continuer. » | `Langue.dc.html` ligne 37, `LangueMobile.dc.html` ligne 37 | écran d'abord vocal pour des personnes peu lettrées, le titre est déjà dit par le guide (`voice.ts` ligne 31). Question 1 |
| Ombre colorée sous la carte choisie | `Langue.dc.html` ligne 97 | règles communes, section 2 (pas trois délimitations à la fois) |
| Coche permanente sur la carte choisie | `Langue.dc.html` ligne 57 | seulement pendant le changement de page (section 4) |
| Couleur du disque fixée par identifiant de langue (`pular` vert, `soussou` jaune, `malinke` orange) | `Langue.dc.html` lignes 83 à 87 | D55 et D43 : la liste vient de l'api, couleurs par position ; le kpelé et toute langue ajoutée doivent avoir leur couleur |
| Texte d'accessibilité « Continuer en Pular » | `Langue.dc.html` lignes 41 et 91 (`label`) | texte nouveau non fourni par la décision ; non importé sans validation |
| Pied de page sans soulignement, fond `#FAFAF7`, ink `#0B3B1C`, focus jaune, lien Google Fonts, `<title>` avec tiret cadratin | `Langue.dc.html` lignes 5, 13, 17, 24, 74 | règles communes, section 1 |

## 6. Questions ouvertes pour l'utilisateur

1. Sous-titre « Touchez votre langue pour continuer. » : l'ajouter (texte d'appoint en français sous le titre) ou le laisser de côté ? Recommandé : le laisser de côté.
2. État « choisie » : ajouter le retour visuel au tap (tuile qui reste allumée avec coche, barres arrêtées) ou garder le comportement actuel sans retour visuel ? Recommandé : l'ajouter, c'est un changement de style seulement, mais il ajoute un état local à la page.
3. Bouton Retour sur l'écran des langues : en ajouter un (retour à l'écran « Commencer ») ou non ? Recommandé : non, hors périmètre de D86.
4. Le disque de micro au centre : garder son fond blanc (recommandé, rien ne change) ou le teinter en `primary-soft` pour reprendre la teinte pâle de la maquette ?
5. Marquer la langue actuelle d'une personne qui revient par l'onglet « Langue » : aujourd'hui la première langue est allumée au départ, quelle que soit sa langue en cours ; la refonte ne change pas cela. À ouvrir en tâche séparée si souhaité.
6. Questions 1 à 5 de la fiche 00 (fond blanc ou blanc cassé, ombre sur l'état choisi, jetons de rayon, sombre, logo en sombre).
7. Taille du disque de couleur : avec les tuiles actuelles (120 x 60px), le disque ne fait que 24px (20px sur le web), alors qu'il est grand dans la maquette (84px sur bureau, 58px sur mobile, `Langue.dc.html` ligne 42, `LangueMobile.dc.html` ligne 42) et porte l'essentiel du rendu. Deux choix :
   - A. Garder les tailles : rien d'autre ne bouge, le rendu reste discret, la couleur n'est qu'un petit repère.
   - B. Agrandir tuiles et anneau ensemble pour un vrai disque (environ 40px) : il faut retoucher `--kk-size-pad`, `--kk-size-language` (qui doit rester `pad / 2`) et `--kk-size-orbit` dans `sizes.css` (blocs petit téléphone, téléphone et web), puis revérifier le dégagement autour du micro (`--kk-size-hub-reach`), la hauteur de l'anneau (`ringHeight` dans `ring-layout.ts`) et que 4 langues tiennent sur 360px sans se chevaucher. Le micro rétrécit ou l'écran défile sur petit téléphone.
   Recommandation : A pour le premier lot de code, avec capture après ; passer à B seulement si le rendu est jugé trop pâle, car B touche la géométrie de l'anneau (risque de régression sur 3 et 4 langues).

## 7. Captures (scratchpad, aucune image dans le dépôt)

Dossier : `scratchpad/r1/`

- `maquette-langue-bureau.png`, `maquette-langue-mobile.png`
- `pwa-langue-bureau-clair.png`, `pwa-langue-bureau-sombre.png`, `pwa-langue-mobile-clair.png`, `pwa-langue-mobile-sombre.png`
- `pwa-langue-bureau-clair-3langues.png`, `pwa-langue-mobile-clair-3langues.png`
- `pwa-langue-mobile-clair-aucune.png`, `pwa-langue-mobile-sombre-aucune.png`
- `pwa-langue-mobile-clair-hors-ligne.png`, `pwa-langue-mobile-sombre-hors-ligne.png`
- `pwa-langue-mobile-clair-chargement.png`

Chaque capture de la PWA montre aussi la carte « Installer » (D77), qui s'affiche dans le navigateur de test.
