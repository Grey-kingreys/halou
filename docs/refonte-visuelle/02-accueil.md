# Refonte visuelle : écran d'accueil

Écran concerné : `pwa/src/app/page.tsx` (route `/`, bouton « Commencer »), maquettes `docs/design2.0/Main.dc.html` (bureau) et `AccueilMobile.dc.html`. Règles communes et valeurs : `docs/refonte-visuelle/00-regles-communes.md` (les sections citées ci-dessous sont les siennes) ; modèle de la fiche : `01-langue.md`. Décisions D86 et D87. Aucune ligne de code n'est écrite avant validation de cette fiche.

Objectif : garder l'écran tel qu'il fonctionne (un seul gros bouton, logo, devise, langues proposées, lien pour changer de langue) et lui donner le traitement de la maquette : bouton en pilule, pastille de points pâle, titre en encre, ton blanc et doux.

Captures (hors dépôt, dans le scratchpad `scratchpad/r3/`) : liste en fin de fiche. Elles montrent l'état actuel de la PWA (copie du dépôt à jour au 17 décembre, compilée, api simulée à 4 langues) et la maquette. Aucune capture « après » n'existe : la maquette est la seule référence visuelle.

## 1. Ce qui diffère aujourd'hui

| | PWA actuelle (vu sur capture) | Maquette |
|---|---|---|
| Bouton « Commencer » | vert foncé plein, coins peu arrondis, sans ombre, icône triangle vide (`page.tsx` lignes 104 à 111, `big-button.tsx` lignes 5 et 16) | pilule vert plein, ombre portée verte, triangle plein (`Main.dc.html` ligne 55) |
| Titre | vert `primary`, gras 700, 20 à 24px (`page.tsx` lignes 89 à 91) | encre `#0B3B1C`, 600, de 30px (mobile) à 56px (bureau) (`AccueilMobile.dc.html` ligne 46, `Main.dc.html` ligne 46) |
| Logo | logo complet (micro, ondes, mot) centré, 12 à 18rem de large (`page.tsx` ligne 88) ; en sombre, dans une tuile blanche (`brand-logo.tsx` ligne 19) | mot « Koumakaan » en haut à gauche, et au centre un dessin des seules ondes et du micro, sans le mot (`Main.dc.html` lignes 23 et 32 à 44) |
| En-tête phone | seule la pastille de points, en haut à droite (`AppHeader hideBrand`, ligne 86) | mot « Koumakaan » à gauche et points à droite (`AccueilMobile.dc.html` lignes 21 à 29) |
| Barre du haut (bureau) | barre flottante à bordure, avec Parler, Écouter (compte), pastille de langue, points (`web-navbar.tsx` lignes 31 à 75, captures `...bureau-clair-retour`) | simple bandeau : logo et points, rien d'autre (`Main.dc.html` lignes 21 à 29) |
| Points | pastille jaune pleine, étoile contour (`challenger-button.tsx` ligne 15) | pastille jaune pâle `#FFF4CC`, texte brun, étoile pleine (`Main.dc.html` lignes 25 à 28) |
| Langues proposées | une phrase en texte atténué : « Pular, soussou, malinké, kpelé », lue de l'api (`page.tsx` ligne 92, `joinLanguageLabels`) | trois langues en dur, chacune avec un point de couleur (vert, jaune, orange) (`Main.dc.html` lignes 48 à 52) |
| « Langue : X. Changer » | un seul lien souligné vert, une seule phrase (lignes 113 à 121) | « Langue : » atténué, le nom en gras encre, « Changer » vert souligné (`Main.dc.html` lignes 59 à 63) |
| Placement vertical (bureau) | le bloc est poussé vers le bas de l'écran, vide au-dessus (`web:mt-auto`, ligne 87 ; vu sur capture) | centré dans la hauteur (`Main.dc.html` ligne 31) |
| Pied de page | liens soulignés, en flux (`site-footer.tsx` lignes 7 et 10) | liens sans soulignement, en bas |
| Fond | blanc `#FFFFFF` | blanc cassé `#FAFAF7` (`Main.dc.html` ligne 20) |
| Carte « Installer » | présente dans les captures du navigateur de test | absente |

## 2. On garde de la PWA / on prend de la maquette

**On garde de la PWA**
- Le logo complet officiel (micro, ondes, mot) au centre, image WebP déjà dans le bundle (`brand-logo.tsx`, D54). Sur phone il n'y a pas de logo dans l'en-tête : il serait doublon avec celui du centre.
- La devise « La voix de nos langues, la mémoire de notre peuple. » (`page.tsx` lignes 89 à 91).
- La liste des langues lue de l'api, 4 langues dont le kpelé, jamais en dur (D55, D43).
- Un seul gros bouton principal, plein largeur sur phone, centré sur le web (forme `main`).
- Le lien « Langue : X. Changer » en un seul lien, sa cible de 48px (`min-h-touch`), apparaît seulement quand une langue est retenue sur le téléphone.
- La barre web flottante avec Parler, Écouter (compte), pastille de langue, points (parcours des autres écrans, fiche 00 section 8). La maquette ne la montre pas parce qu'elle a été dessinée sans la navigation.
- Les liens du pied de page soulignés (fiche 00 section 1).
- Les messages d'erreur du micro et leur style (`page.tsx` lignes 19 à 23, 99 à 103).
- Fond blanc (D52, D87), anneau de focus encre (fiche 00 section 6).

**On prend de la maquette**
- « Commencer » : pilule, aplat `primary`, ombre `md` (fiche 00 sections 3 et 4), icône triangle plein.
- « Gagner des points » : pastille pâle `accent-soft`, texte encre, étoile pleine `accent-text` (fiche 00 section 5). Elle suit le composant partagé `ChallengerButton`, donc change sur tous les écrans d'un coup.
- Titre en encre au lieu de vert (voir question 1), plus d'espace autour de lui.
- Nom de la langue en gras encre dans « Langue : X. Changer », « Changer » en `primary` (le lien reste d'un seul tenant, voir question 2).
- Contenu centré dans la hauteur sur le web comme les autres écrans (voir question 3).
- Rien d'autre : pas de langues en dur, pas de dessin de logo, pas de bandeau sans navigation (section 5).

## 3. Comportements à ne pas toucher

Cette refonte ne change que des classes de couleur, de forme, d'ombre et de placement. Elle ne touche à aucune des lignes suivantes.

| Comportement | Où | Décision |
|---|---|---|
| Le tap sur « Commencer » débloque le son d'abord, dans le geste de l'utilisateur (`unlockSound()` ligne 56) | `page.tsx` | D35 : les navigateurs bloquent le son autrement |
| Demande du micro seulement si besoin, rien demandé quand il est déjà accordé (`requestMicrophoneAccess`, lignes 62 à 67) | `page.tsx`, `recorder.ts` | D35 |
| Pendant que le navigateur demande le micro : texte « autorisez le micro » affiché, et dit si la langue est connue et a cet audio (lignes 64 à 66, 94 à 98) | `page.tsx`, `voicePhrases["allow-microphone"]` | D78, D85 : rien dit sans audio enregistré |
| Messages micro : « Le téléphone n'entend pas votre voix. Dans le navigateur, touchez le cadenas... puis appuyez sur Réessayer. » et « Le micro ne marche pas sur ce téléphone. Essayez avec un autre téléphone. » ; bouton et icône deviennent « Réessayer » | `page.tsx` lignes 19 à 23, 70 à 73, 107 à 108 | audience non-développeur (erreurs humaines et actionnables) |
| Après le micro : `voice.stop()`, puis `nextRoute()` : pas de session vers `/langue`, session avec consentement à jour vers `/mission`, sinon `/consentement` ; la session est restaurée depuis Dexie si la copie rapide a disparu | `page.tsx` lignes 78 à 81, `contributor.ts` lignes 137 à 146 | D35, D42 |
| L'écran de départ se remet à zéro quand on le quitte : requête annulée, état « occupé » levé (`useLayoutEffect`) | `page.tsx` lignes 42 à 52 | le bouton doit refonctionner à la visite suivante |
| Liste des langues lue de l'api et gardée hors ligne, jamais en dur ; la ligne n'apparaît que s'il y a des langues | `page.tsx` ligne 92, `features/languages/languages.ts` | D55, D43 |
| « Langue : X. Changer » mène à `/langue`, n'apparaît que si une langue est retenue | lignes 113 à 121 | D55 |
| Un seul bouton de points, aucune voix dessus, mène à `/challenger` | `challenger-button.tsx` | D69 |
| Carte « Installer / Plus tard » : en bas à gauche sur le web, bloc entre l'écran et les onglets sur phone, seulement si le navigateur permet l'installation, rien sur iPhone | `install-popup.tsx` | D77 |
| Aucune voix automatique sur cet écran avant le tap ; la voix des écrans suivants (langues, consentement) est inchangée | `page.tsx`, `use-screen-voice` | D60, D78, D85 |
| Lenteur corrigée par L1 : logos en WebP (`brand/koumakaan-logo.webp`, `koumakaan-wordmark.webp`), accueil et ses fichiers à adresse hachée mis en cache au démarrage par le service worker (`APP_SHELL`, `precacheHomeAssets`, `sw.js` lignes 21 à 39). Le nouveau rendu ne doit ajouter aucun nouveau fichier image ou police hors du précache (un SVG intégré au code est haché dans `/_next/static`, donc précaché) | `brand-logo.tsx`, `public/sw.js` | L1 |
| Poppins hébergé avec l'app, jamais chargée depuis Google Fonts | `layout.tsx` | fiche 00 section 1 |

## 4. États à couvrir

Chaque état est capturé en clair et en sombre avant et après le code. Constats de l'état actuel (captures du scratchpad) :

| État | Comment il se voit aujourd'hui | Ce que la refonte change |
|---|---|---|
| Premier passage (pas de langue retenue, api répond) | logo, devise, phrase des 4 langues, « Commencer ». Pas de « Langue : X. Changer », pas de Parler ni de pastille de langue dans la barre web (captures `...premier-passage`) | bouton en pilule, points pâles, titre en encre |
| Retour (langue retenue) | ajoute « Langue : Soussou. Changer » ; barre web avec Parler et pastille « Soussou » (captures `...retour`) | idem, nom en gras dans le lien |
| Micro refusé | message d'erreur rouge sous la ligne des langues, le bouton devient « Réessayer » (captures `...micro-refuse`, clair et sombre, bureau clair) | bouton « Réessayer » en pilule aplat `primary`, message gardé |
| Micro en cours de demande (texte « autorisez le micro » + voix) | **non vu** : le Chrome de test sans fenêtre refuse l'invite aussitôt, l'état attendu n'apparaît pas ; seulement lu (lignes 94 à 98). La capture `pwa-accueil-mobile-clair-micro-demande.png` montre en fait le micro refusé | le texte garde son style `text-muted`, à vérifier sur un vrai téléphone avant et après |
| Hors ligne, rien en mémoire sur le téléphone | pas de ligne des langues, pas d'autre message : le bouton « Commencer » mène à `/langue`, qui porte le message « Pas de connexion » (captures `...hors-ligne`). L'accueil lui-même s'affiche grâce au précache | rien |
| Liste de langues absente (l'api répond une liste vide) | identique au cas précédent : la ligne n'apparaît pas (`...liste-vide`) | rien ; le message « Aucune langue n'est encore proposée » est sur `/langue` (fiche 01) |
| Trois langues | la phrase n'a que trois noms (`...3langues`) | rien |
| Sombre | fond `#0F1713`, titre vert clair, bouton `#3FBF4A` texte encre, logo dans sa tuile blanche (D87), points jaune plein (captures `...sombre`) | mêmes valeurs que les règles communes ; titre en `#F2F6F3` (question 1) |

Constat hors périmètre : sur le bureau, « Commencer » est plus étroit que dans la maquette (192px contre une pilule de 235px environ) ; c'est `--kk-size-button` (12rem) qui le fixe, laissé tel quel.

## 5. Éléments de la maquette volontairement écartés

| Élément | Où dans la maquette | Écarté par |
|---|---|---|
| Trois langues écrites en dur (Pular, Soussou, Malinké) avec un point vert, jaune, orange fixé par nom | `Main.dc.html` lignes 48 à 52, `AccueilMobile.dc.html` lignes 48 à 52 | D55 (4 langues lues de l'api, dont le kpelé) et D43 (couleurs par position, pas par nom) |
| « Langue : Soussou » en dur | lignes 59 à 63 | la langue vient de ce que la personne a choisi (`useStoredLanguage`) |
| Dessin des ondes et du micro (SVG fait main, couleurs `#FFC72C` et `#0F6E25`) à la place du logo | `Main.dc.html` lignes 32 à 44 | D54 : logo officiel, couleurs officielles ; L1 : on ne remplace pas les images WebP déjà mises en cache |
| Mot « Koumakaan » en en-tête sur phone, en plus du logo central | `AccueilMobile.dc.html` ligne 23 | doublon avec le logo complet du centre ; `hideBrand` est volontaire (`app-header.tsx` lignes 18 et 54) |
| Bandeau du haut sans la navigation (Parler, langue, Écouter) | `Main.dc.html` lignes 21 à 29 | parcours existants (fiche 00 section 8) ; la barre web est une pièce partagée |
| Fond `#FAFAF7`, vert `#0F6E25`, jaune `#FFC72C`, orange `#FF9F1C`, encre `#0B3B1C`, étoile `#E5A800` (1,92:1 sur `#FFF4CC`), texte de points `#5A4300` | `Main.dc.html` lignes 16, 20, 25 à 28 | fiche 00 section 1 et 9 |
| Ombre colorée sous « Commencer » (`rgba(15,110,37,0.6)`) | `Main.dc.html` ligne 55 | fiche 00 section 1 : on prend l'ombre `md` neutre |
| Focus jaune 3px | ligne 17 | fiche 00 section 1 (1,49:1) |
| Pied de page sans soulignement | lignes 67 à 70 | fiche 00 section 1 |
| Poppins chargée depuis Google Fonts | ligne 13 | fiche 00 section 1 |
| `<title>` « Koumakaan » + tiret cadratin + « Accueil » | ligne 5 | règle typographique |
| Gros titre jusqu'à 56px, interligne 1,12 | `Main.dc.html` ligne 46 | l'échelle de textes de la PWA est commune à tous les écrans (`--kk-text-title`) ; question 4 |

## 6. Questions ouvertes pour l'utilisateur

1. Titre « La voix de nos langues, la mémoire de notre peuple. » : le passer du vert (aujourd'hui, `primary`) à l'encre foncée comme la maquette, ou le laisser vert ? Et le poids des lettres : 600 (maquette, un peu moins gras) ou 700 (actuel) ? Recommandé : encre et garder 700. Le 700 est celui de tous les titres de la PWA (la police n'est chargée qu'en 400, 600 et 700), et pour des lecteurs peu lettrés un titre bien marqué se lit mieux. Le vert est réservé à l'action principale (D52), le bouton « Commencer » ressort mieux seul en vert, et le contraste est meilleur (14,98:1 contre 6,72:1).
2. « Langue : Soussou. Changer » : mettre le nom en gras comme la maquette, ou ne rien changer ? Recommandé : gras sur le nom, le reste du lien identique et souligné. La phrase reste d'un seul lien pour qu'un lecteur d'écran la lise en entier.
3. Sur ordinateur, le bloc (logo, titre, bouton) est collé en bas de l'écran, avec un grand vide au-dessus, alors que les autres écrans (Mission, Langue) sont centrés et que la maquette centre aussi. Le centrer ? Recommandé : oui. C'est probablement un oubli : `mt-auto` (marge automatique en haut seulement) vient du commit initial c836d5b, et `my-auto` (en haut et en bas, donc centré) a été posé sur les autres écrans ensuite (d007c67). À confirmer sur capture avant et après.
4. Taille du titre : la maquette le fait beaucoup plus grand (30px sur mobile, jusqu'à 56px sur ordinateur), la PWA le garde à 20 à 24px comme les autres écrans. L'agrandir sur cet écran seulement, ou garder ? Recommandé : garder. Il faudrait inventer une taille qui ne servirait qu'ici (un nouveau jeton de taille de texte), et ce sont le bouton et la voix qui portent l'écran, pas le texte (personnes peu lettrées).
5. Points de couleur devant chaque langue (comme dans la maquette, mais lus de l'api, couleurs par position) : les ajouter, ou garder la phrase simple « Pular, soussou, malinké, kpelé » ? Recommandé : garder la phrase simple. Les points jaune et orange sont difficiles à voir sur blanc (1,48:1 et 1,98:1), ils ne diraient rien de plus que le nom, et il faudrait remplacer la phrase par une liste qui peut se couper sur deux lignes sur petit téléphone.
6. Carte « Installer » sur phone : elle prend environ 150px en bas et pousse le contenu (vu sur capture). La refonte ne la change que par ses jetons (arrondi, bouton en pilule). La réduire (une ligne) ? Recommandé : non, hors périmètre de D86 ; à ouvrir en tâche séparée si elle gêne.
7. Sur ordinateur, le bouton « Commencer » est plus étroit que dans la maquette (192px contre environ 235px) : l'élargir ? Recommandé : non. Sa largeur est la même pour tous les gros boutons du web (jeton `--kk-size-button`), l'élargir ici changerait aussi les autres écrans.
8. Questions 1 à 5 de la fiche 00 (fond blanc, ombre sur l'état choisi, jetons de rayon, sombre, logo en sombre) : déjà répondues par D87, rien à rouvrir ici.

## 7. Captures (scratchpad, aucune image dans le dépôt)

Dossier : `scratchpad/r3/`

Maquettes (clair seulement, les maquettes n'ont pas de mode sombre) :
- `maquette-accueil-bureau.png`, `maquette-accueil-mobile.png`

PWA actuelle, bureau 1440 x 900 et mobile 390 x 844 :
- Premier passage : `pwa-accueil-bureau-clair-premier-passage.png`, `pwa-accueil-bureau-sombre-premier-passage.png`, `pwa-accueil-mobile-clair-premier-passage.png`, `pwa-accueil-mobile-sombre-premier-passage.png`
- Retour (langue retenue) : `pwa-accueil-bureau-clair-retour.png`, `pwa-accueil-bureau-sombre-retour.png`, `pwa-accueil-mobile-clair-retour.png`, `pwa-accueil-mobile-sombre-retour.png`
- Micro refusé : `pwa-accueil-mobile-clair-micro-refuse.png`, `pwa-accueil-mobile-sombre-micro-refuse.png`, `pwa-accueil-bureau-clair-micro-refuse.png` (`pwa-accueil-mobile-clair-micro-demande.png` est identique : le navigateur de test refuse l'invite, voir section 4)
- Hors ligne : `pwa-accueil-mobile-clair-hors-ligne.png`, `pwa-accueil-mobile-sombre-hors-ligne.png`, `pwa-accueil-bureau-clair-hors-ligne.png`
- Liste vide : `pwa-accueil-mobile-clair-liste-vide.png`
- Trois langues : `pwa-accueil-mobile-clair-3langues.png`

Les captures de la PWA montrent aussi la carte « Installer » (D77), qui s'affiche dans le navigateur de test. Le sombre n'est pas capturé pour la liste vide et les 3 langues (identique au cas hors ligne et au premier passage).
