# Refonte visuelle : connexion, profil du compte, consentement et conditions

Écrans concernés : `pwa/src/app/challenger/page.tsx` (route `/challenger`, étapes « entrée » et « code »), `pwa/src/features/challenger/profile-step.tsx` (les 4 étapes du profil, D75), `digit-keypad.tsx`, `pwa/src/app/consentement/page.tsx` et `pwa/src/app/cgu/page.tsx`. Maquettes : `docs/design2.0/Connexion.dc.html` et `ConnexionMobile.dc.html`, `CompteNom.dc.html` et `CompteNomMobile.dc.html`. Règles communes et valeurs : `docs/refonte-visuelle/00-regles-communes.md` (les sections citées sont les siennes) ; modèle : `01-langue.md`. Décisions D86, D87 (déjà validées : fond blanc, état choisi pâle, arrondis au jeton), D70, D75, D69. Aucune ligne de code n'est écrite avant validation de cette fiche.

Objectif : garder la connexion telle qu'elle fonctionne (écran silencieux, un seul parcours par code, clavier à chiffres, 4 étapes de profil) et lui donner le traitement de la maquette : choix du canal et choix de profil en teinte pâle plus bordure, champs arrondis, barre d'étapes lisible, une boîte de moins sur téléphone.

Base : la branche `refonte/integration` de pwa (jetons et composants partagés R2, langue, accueil déjà appliqués). Les constats « vu » viennent de captures de cette base. Captures (hors dépôt, scratchpad) : voir la section 7. L'api est simulée (le code est reçu et accepté par la simulation) ; aucune capture « après » n'existe.

## 1. Ce qui diffère aujourd'hui

| | PWA actuelle (vu sur capture) | Maquette |
|---|---|---|
| Choix « Téléphone / Email » | piste crème (`bg-surface`) avec deux segments ; le segment choisi est un aplat vert foncé plein, texte blanc ; icône au-dessus du mot sur téléphone, à côté sur le web (`page.tsx` lignes 334 à 364) | piste gris-vert, segment choisi blanc avec une ombre fine, sans vert (`Connexion.dc.html` lignes 50 à 59, 95 à 96) |
| Cadre autour du formulaire | carte blanche à bordure fine et marge intérieure, sur téléphone comme sur le web (`cardClasses`, ligne 203) | carte sur le web (bordure, rayon 24px, ombre), aucune carte sur téléphone (`Connexion.dc.html` ligne 42, `ConnexionMobile.dc.html` ligne 37) |
| Numéro | champ de 3rem, chiffres groupés « 620 00 00 00 » en gras et centrés ; sur téléphone c'est une zone de lecture (`output`) remplie par le clavier à chiffres, sur le web un vrai champ (lignes 366 à 394) | champ de saisie, case « +224 » à gauche, aide « 6XX XX XX XX » (`Connexion.dc.html` lignes 67 à 73) |
| Email | champ, étiquette « Votre email », sans aide (lignes 396 à 413) | champ avec aide « vous@exemple.com » (ligne 64) |
| Clavier à chiffres | 12 touches crème (`bg-surface`), chiffres gras (`digit-keypad.tsx` ligne 4) | absent (la maquette n'a pas d'écran de saisie au clavier) |
| Écran du code | carte « Votre code », 6 cases, clavier, « Valider », « Renvoyer le code », « Changer de numéro » (lignes 233 à 331) | absent de la maquette |
| Note « points en attente » | bloc crème sous le choix du canal (`PendingNote`, ligne 57) | absent |
| Bouton « Recevoir mon code » | pilule vert foncé plein avec icône, ombre `md` (déjà fait par R2) | pilule vert, sans icône, désactivé à 40 % d'opacité (ligne 75) |
| Bouton de retour | rond blanc à bordure fine (déjà fait par R2) ; dans la carte sur le web, au-dessus sur téléphone | rond gris-vert sans bordure sur le web, rond blanc à bordure sur mobile |
| Étapes du profil, barre | 4 traits : étapes faites en jaune `accent`, à venir en crème (`profile-step.tsx` ligne 167), presque invisibles sur blanc (1,1:1) | 4 traits, faits en vert, à venir en gris `#E3E5DE` |
| Étapes du profil, texte du haut | une seule ligne « Complétez votre compte : étape 2 sur 4 » qui passe sur deux lignes sur 360px (vu) | deux textes : « Complétez votre compte » en gras à gauche, « Étape 1 sur 4 » atténué à droite (`CompteNom.dc.html` lignes 52 à 55) |
| Étape du nom | titre « Votre nom » puis étiquette « Votre nom » juste dessous : le mot est écrit deux fois (lignes 171 à 178) | le titre est l'étiquette du champ, une seule fois (`CompteNom.dc.html` ligne 63) |
| Étapes âge, genre, région | boutons larges en pilule, bordure 2px, icône, mot, et pour le choix : fond crème plus bordure verte plus coche (lignes 207 à 228) ; les noms longs (« Basse-Guinée ») passent sur deux lignes dans la pilule (vu, 1440px) | absentes (seule l'étape 1 est dessinée) |
| Bouton « Suivant » | pilule vert foncé, icône coche (ligne 195) | pilule vert, flèche vers la droite après le mot |
| Consentement | « Oui » vert, « Non » rouge, haut-parleur dans un cadre à bordure (déjà aux jetons) | absent de la maquette |
| Conditions (`/cgu`) | texte long en sections, inchangé | absentes |
| Fond, focus, titre | blanc, anneau encre 4px, titre en gras 700 | `#FAFAF7`, focus jaune, titre en 600 (règles communes section 1, D90) |

## 2. On garde de la PWA / on prend de la maquette

**On garde de la PWA**
- L'écran silencieux et le parcours unique par code (D70) : aucun choix « j'ai déjà un compte », aucune voix.
- Le clavier à chiffres sur téléphone et tablette tactile, le vrai champ sur ordinateur (`useTypedInput`).
- Les chiffres du numéro groupés « 620 00 00 00 », gras et grands.
- L'écran du code, ses 6 cases, « Valider », « Nouveau code », « Renvoyer le code », « Changer de numéro ».
- Les 4 étapes du profil dans l'ordre nom, âge, genre, région (D75), un choix par écran, les icônes par choix (`iconOf`).
- Les barres de progression des étapes en jaune (charte D54 : le jaune sert à la progression), avec le numéro d'étape écrit.
- L'icône dans les boutons (la personne lit peu) : « Recevoir mon code », « Valider », « Suivant » gardent leur icône.
- Les messages d'erreur rouges en gras et leur texte (`voicePhrases`).
- Le titre en gras 700 (D90) et l'anneau de focus encre (00 section 6).

**On prend de la maquette**
- Le choix « Téléphone / Email » : deux boutons côte à côte, le choisi en teinte pâle et bordure (règle 00 section 5), sans piste ni aplat vert.
- Pas de carte autour du formulaire sur téléphone ; sur le web la carte reste (bordure fine, sans ombre). Classes : `web:rounded-card web:border web:border-border web:p-md` à la place de `rounded-card border border-border p-md`. Écrans concernés : connexion (entrée), code, et les étapes du profil (le `cardClasses` de `profile-step.tsx` ligne 131, aussi utilisé par « Modifier » dans « Mon profil »). Fond des cartes en sombre : on garde `bg-background` comme le code actuel (écart avec la fiche 00 section 3, qui prévoit `surface`, à trancher avec elle).
- La barre d'étapes à traits arrondis, avec des traits à venir en `border-strong` (4,37:1 sur blanc), et le texte du haut en deux parties (« Complétez votre compte » en gras, « Étape n sur 4 » atténué).
- Le titre qui sert d'étiquette au champ du nom, écrit une seule fois.
- Le champ de saisie arrondi (jeton `--kk-radius-control`).

### Traitement proposé, élément par élément

| Élément | Clair | Sombre |
|---|---|---|
| Choix « Téléphone / Email », au repos | deux boutons côte à côte, `min-h-touch`, fond blanc, bordure `border-2` `border-strong` `#6B7D73` (4,37:1), texte encre, rayon `control`, icône à gauche du mot sur le web et au-dessus sur téléphone (inchangé) | fond `#0F1713`, bordure `#6F8A7B` (4,86:1), texte `#F2F6F3` |
| Choix « Téléphone / Email », choisi | fond `primary-soft` `#EAF4EA`, bordure `border-2` `primary` (6,72:1), texte encre (13,29:1), `aria-pressed` gardé ; la bordure garde la même épaisseur aux deux états (seule sa couleur change), l'état est dit par le fond et la couleur de bordure, `aria-pressed` pour les lecteurs d'écran | fond `#153A1B`, bordure 2px `#3FBF4A` (7,60:1), texte `#F2F6F3` (11,65:1) |
| Cadre du formulaire | téléphone : aucun cadre ni marge de carte ; web : `web:rounded-card web:border web:border-border web:p-md`, fond blanc, sans ombre (connexion, code, étapes du profil) | téléphone : aucun ; web : `bg-background` `#0F1713` (comme le code actuel, écart avec 00 section 3), bordure `#2B3B33` |
| Note « points en attente » | fond `accent-soft` `#FFF4CC`, texte encre (13,60:1), sans bordure, rayon `control`, aucune icône ajoutée | fond `#3A3108`, texte `#F2F6F3` (11,86:1) |
| Champs (numéro tapé, email, nom, code) | fond blanc, bordure 2px `border-strong`, rayon `control` (inchangé en classes) | idem avec les valeurs sombres |
| Touches du clavier à chiffres | inchangées : fond `surface`, sans bordure, rayon `control` (14px au jeton), chiffre encre | inchangées |
| Cases du code | inchangées : bordure 2px `border-strong`, la case en cours `primary` | idem |
| « Renvoyer le code » | lien-bouton discret : texte `primary` (6,72:1), cible 48px, sans fond ni bordure | texte `#3FBF4A` (7,60:1) |
| « Changer de numéro / d'email » | inchangé : discret, texte atténué | inchangé |
| Barre d'étapes, trait fait | aplat `accent` jaune, pilule, hauteur `xs` | idem |
| Barre d'étapes, trait à venir | aplat `bg-border-strong` `#6B7D73` (4,37:1 sur blanc) | aplat `#6F8A7B` (4,86:1 sur le fond) |
| Texte du haut des étapes | « Complétez votre compte » (ou « Modifier mes informations ») gras encre à gauche, « Étape n sur 4 » atténué `#4A5D54` (au moins 6,4:1) à droite, qui peut passer sous le premier sur 320px | encre claire et atténué sombre |
| Choix d'une étape (âge, genre, région), au repos | fond blanc, `border-2` `border-strong` (4,37:1), rayon carte (20px), icône, mot, hauteur `main` | fond `#0F1713`, bordure `#6F8A7B` |
| Choix d'une étape, choisi | fond `primary-soft`, `border-2` `primary` (même épaisseur qu'au repos), coche gardée (le choix ne repose pas sur la couleur seule) | fond `#153A1B`, bordure 2px `#3FBF4A`, coche `#3FBF4A` (5,30:1) |
| « Suivant », « Valider », « Recevoir mon code » | inchangés (déjà par R2) | inchangés |

Contrastes calculés (WCAG, script jetable) : encre sur `primary-soft` 13,29 ; `primary` sur `primary-soft` 5,96 ; encre sur `accent-soft` 13,60 ; erreur `#CE1126` sur blanc 5,63 ; `#3FBF4A` sur `#153A1B` 5,30. Toutes les paires de la section précédente sont celles de la fiche 00, section 9.

## 3. Comportements à ne pas toucher

Cette refonte ne change que des classes de couleur, de bordure, de rayon et d'ombre, plus deux changements de balisage (titre-étiquette du nom, cadre non rendu sur téléphone). Aucune des lignes suivantes ne bouge.

| Comportement | Où | Décision |
|---|---|---|
| Écran de connexion silencieux : aucun guide, aucune voix | `page.tsx` ligne 111 | D70 |
| Un seul parcours par code, pas de question « j'ai déjà un compte » : demander le code, le valider, puis le profil s'il manque ou les points | `page.tsx` lignes 86 à 176 | D70 |
| Numéro de 9 chiffres, groupé à l'affichage ; un numéro collé avec 224 garde ses 9 chiffres ; effacer une espace efface le chiffre d'avant | lignes 31 à 50, 376 à 383 | audience non-développeur |
| Clavier à chiffres sous 768px ou sans pointeur précis, vrai champ au-delà | `use-typed-input.ts` ligne 4, `page.tsx` lignes 248 à 279, 369 à 393, 416 à 421 | D70 |
| Code de 6 chiffres, `autoComplete="one-time-code"`, Entrée valide, le code se vide après un refus | lignes 159 à 176, 249 à 265 | CHA-01 à CHA-07 |
| Erreur : texte en rouge, `role="alert"`, nombre d'essais restants, remplacement de « Valider » par « Nouveau code » si le code a expiré ou s'il y a eu trop d'essais, aucun bouton si l'état est « arrêt » | lignes 191 à 200, 233 à 307 | audience non-développeur (erreurs actionnables) |
| Ligne « Code de démonstration » seulement si l'api renvoie un code | lignes 245 à 247 | outil de test |
| Retour par l'historique du navigateur, sinon vers `/mission` | lignes 115 à 119 | D42 |
| Départ selon l'état du téléphone : déjà Challenger vers les points, profil incomplet vers les étapes, pas de langue vers `/langue` | lignes 86 à 113 | D70, D75 |
| Note « points en attente » seulement s'il y en a | `PendingNote`, lignes 53 à 62 | D83 |
| 4 étapes dans l'ordre nom, âge, genre, région ; âge et genre avancent seuls au toucher, la région attend « Valider » ; une réponse déjà connue n'est pas redemandée ; le mode « Modifier » démarre à l'étape 1 avec « Annuler » | `profile-step.tsx` lignes 61 à 64, 110 à 129, 249 à 271 | D75 |
| Le focus passe au titre à chaque changement d'étape | lignes 86 à 94 | accessibilité |
| Choix lus de l'api (`/profile-options`), jamais écrits en dur ; une icône par choix | lignes 51 à 58, 156 à 157 | D43, D75 |
| Nom : 1 à 80 caractères, bouton « Suivant » inactif tant qu'il est vide | lignes 36, 107, 179 à 202 | D75 |
| Messages d'erreur de l'enregistrement du profil (hors ligne, refus, échec) et carte « Réessayer » si les choix ne chargent pas | lignes 66 à 72, 135 à 154 | audience non-développeur |
| Consentement : texte dit si le guide existe, appui long sur « Oui » pour réécouter (600 ms), « Non » renvoie vers `/langue`, aucune voix de synthèse | `consentement/page.tsx` lignes 15 à 130 | D35, D42, D78, D85 |
| Conditions : texte, ancres, lien de contact | `cgu/page.tsx` | texte à valider juridiquement (commentaire de tête) |

## 4. États à couvrir

Chaque état est capturé en clair et en sombre avant et après le code. Constats de l'état actuel (vu sur capture, sauf mention) :

| État | Comment il se voit aujourd'hui | Ce que la refonte change |
|---|---|---|
| Entrée téléphone, vide | titre « Se connecter », choix du canal, « Votre numéro de téléphone », champ vide, bouton « Recevoir mon code » à 60 % d'opacité | choix du canal pâle et bordé ; plus de carte sur téléphone |
| Entrée téléphone, rempli | « 620 00 00 00 » en gras, bouton plein | idem |
| Entrée email | champ « Votre email », pas de clavier à chiffres | idem |
| Points en attente (10 points) | bloc crème « Vous avez déjà 10 points en attente. Créez votre compte pour les garder. » | bloc jaune pâle |
| Code, vide, 3 chiffres | 6 cases, la case en cours bordée de vert, clavier | inchangé hors jetons |
| Code refusé | « Ce code n'est pas le bon, essayez encore. Il vous reste 2 essais. » en rouge, cases vidées | inchangé hors jetons |
| Code expiré | « Ce code n'est plus valable. Demandez un nouveau code. » en rouge, bouton « Nouveau code » | inchangé |
| Envoi impossible | message rouge sous le champ (capture `envoi-echec`) | inchangé |
| Hors ligne | « Pas de connexion. Essayez encore quand le réseau revient. » en rouge sous le numéro | inchangé |
| Étapes 1 à 4 | barre jaune, titre, aide « Touchez ... », choix en pilule ; étape région avec « Valider » | traits à venir en `border-strong`, choix en carte pâle |
| Étape 4 hors ligne | « Pas de connexion. Vérifiez votre réseau, puis touchez Valider pour réessayer. » | inchangé |
| Arrivée sur les points | « Mes points », « Bonjour Fatoumata », « Bravo, votre compte est créé. » (fiche 06) | voir fiche 06 |
| Consentement | texte, « Oui », « Non » ; en l'absence du guide il n'y a ni haut-parleur ni invite « Maintenez le bouton vert » | seulement les jetons |
| Conditions | texte sur une colonne | seulement les jetons |
| Seulement lu, non capturé | échec de chargement des choix du profil (carte « Réessayer », lignes 135 à 154) ; consentement avec guide (haut-parleur, barres de son) ; clavier sur une tablette tactile de 768px ; 320px de large | à capturer après le code |

Mode sombre : capturé pour tous les états ci-dessus. Constats hors périmètre : la carte « Installer » du navigateur de test (D77) recouvre le bouton « Valider » et le bas du clavier sur 360px (vue sur `code-3chiffres` mobile) ; en sombre le logo reste dans une tuile blanche (D87).

## 5. Éléments de la maquette volontairement écartés

| Élément | Où dans la maquette | Écarté par |
|---|---|---|
| Fond `#FAFAF7`, vert `#0F6E25`, focus jaune 3px, halo vert autour du champ actif, lien Google Fonts, `<title>` avec tiret cadratin, pied de page sans soulignement | `Connexion.dc.html` lignes 5, 13, 16 à 18, 22, 82 | règles communes section 1, D87 |
| Case « +224 » devant le numéro | `Connexion.dc.html` ligne 70 | ajoute un élément et une largeur (260px utiles sur 320px) sans que la personne en ait besoin : elle tape 9 chiffres, le collage avec 224 est déjà géré. Question 3 |
| Aides dans les champs (« 6XX XX XX XX », « vous@exemple.com », « Prénom et nom ») | lignes 64, 71 ; `CompteNom.dc.html` ligne 65 | texte nouveau non fourni par une décision ; une aide disparaît à la frappe et n'aide pas une personne peu lettrée. L'étiquette reste. Question 3 |
| Segment choisi blanc avec ombre fine sur piste grise | `Connexion.dc.html` lignes 50, 95 | règle 00 section 2 (état choisi = teinte pâle et bordure, pas d'ombre) |
| Bordure de champ 1,5px `#D5D9CF` | ligne 63 | 1,5:1 sur blanc, sous le seuil de 3:1 d'un champ à repérer ; on garde 2px `border-strong` |
| Barre d'étapes verte | `CompteNom.dc.html` ligne 57 | D54 : le jaune sert à la progression ; la barre fait déjà son travail en jaune |
| Bouton « Suivant » avec flèche | `CompteNom.dc.html` ligne 70 | aucune icône flèche dans `components/ui/icons.tsx` ; la coche existante reste. Pas d'icône ajoutée pour un détail |
| Désactivé à 40 % d'opacité | ligne 103 | on garde 60 % (00 section 4) |
| Titres en 600 et 26 à 28px | lignes 47, 63 | D90 (poids 700 gardé) |
| Carte avec ombre `0 1px 2px` | ligne 42 | 00 section 3 : l'ombre `sm` est réservée aux éléments flottants |
| Navigation du haut (Parler, Pular, Gagner des points) et bouton Retour de bureau en fond gris-vert | `Connexion.dc.html` lignes 23 à 46 | navigation traitée par la fiche 10 ; retour rond blanc déjà fait par R2 |
| Étape 1 « Prénom et nom » avec contrôle de 2 caractères au minimum | `CompteNom.dc.html` ligne 86 | D75 : le nom est valide dès 1 caractère (la PWA et l'api acceptent 1 à 80) ; aucune règle nouvelle |
| Seule l'étape 1 est dessinée | `CompteNom*.dc.html` | les étapes 2 à 4 appliquent les mêmes règles que l'étape 1 et que la tuile de langue (fiche 01) |

## 6. Questions pour l'utilisateur, avec ma recommandation

1. Choix « Téléphone / Email » : deux boutons côte à côte, le choisi en teinte pâle et bordure verte (comme la tuile de langue), sans piste ? **Recommandé : oui.** C'est la règle 00 section 5 ; la piste crème avec un segment vert plein est le dernier grand aplat vert de l'écran.
2. Cadre autour du formulaire sur téléphone : le retirer (maquette mobile), le garder sur le web ? **Recommandé : oui.** Une boîte de moins, 34px de largeur gagnés pour le clavier sur 320px ; sur le web la carte sert à centrer.
3. Aides et « +224 » de la maquette : non pris. **Recommandé : ne pas les prendre**, voir la section 5.
4. Note « points en attente » en jaune pâle (comme la pastille de points) au lieu d'un bloc crème dans la carte ? **Recommandé : oui.** C'est un message de points, dans le rôle « pastille de points » de la règle 00 section 5, et le crème dans une carte est une boîte dans une boîte.
5. Barre d'étapes : garder le jaune pour les étapes faites, traits à venir en `bg-border-strong` (4,37:1 sur blanc) ? **Recommandé : oui.** La maquette les peint en vert ; la charte réserve le vert foncé à l'action principale.
6. Texte du haut en deux parties (« Complétez votre compte » gras, « Étape 1 sur 4 » atténué) ? **Recommandé : oui.** La ligne unique passe sur deux lignes sur 360px ; les deux parties passent à la ligne proprement. Le texte ne change que par la majuscule et la disparition des deux-points.
7. Étape du nom : écrire « Votre nom » une seule fois, le titre servant d'étiquette (`aria-labelledby` avec un identifiant `useId` posé sur le `h1`) ? **Recommandé : oui.** Le mot n'est plus écrit deux fois ; le lecteur d'écran lit toujours « Votre nom ».
8. Choix d'une étape (âge, genre, région) : rayon carte (20px) à la place de la pilule, fond `primary-soft` pour le choisi ? **Recommandé : oui.** Les noms de régions passent sur deux lignes et la pilule les rogne à l'œil (vu) ; la règle 00 section 4 donne déjà le rayon carte aux choix `choice`.
9. Étapes sur le web : garder deux colonnes de choix (les noms longs passent à la ligne) ? **Recommandé : garder**, c'est une mise en page, hors du périmètre de style ; à revoir seulement si la capture après est jugée serrée.
10. « Renvoyer le code » en lien-bouton `primary` ? **Recommandé : oui.** C'est l'action utile pendant l'attente ; « Changer de numéro » reste atténué.
11. Touches du clavier à chiffres : on ne change que le rayon (jeton) ? **Recommandé : oui.** Douze cibles identiques dont la forme est évidente ; une bordure de plus alourdirait.
12. Consentement et conditions : seulement les jetons ? **Recommandé : oui.** La maquette n'en dessine aucun.
13. Hors du périmètre mais constaté : `cgu/page.tsx` ligne 67 dit de supprimer le compte « dans « Mes points » », alors que la suppression est dans « Mon profil » depuis D79. **Recommandé : corriger la phrase dans une tâche à part** (texte à valider juridiquement, TODO de tête de fichier), pas dans le lot visuel.
14. Questions 1 à 5 de la fiche 00 : déjà tranchées par D87.

## 7. Captures (scratchpad, aucune image dans le dépôt)

Dossier : `scratchpad/r6/`. Elles montrent la branche `refonte/integration` de pwa (copie hors dépôt compilée, api simulée), bureau 1440x900 et téléphone 360x780. La carte « Installer » du navigateur de test apparaît sur chaque capture.

- Maquettes : `maquette-connexion-bureau-email.png`, `maquette-connexion-bureau-telephone.png`, `maquette-connexion-mobile-email.png`, `maquette-connexion-mobile-telephone.png`, `maquette-compte-nom-bureau.png`, `maquette-compte-nom-mobile.png`.
- Connexion, pour `<ecran>` dans bureau et mobile, clair et sombre : `pwa-connexion-<bureau|mobile>-<clair|sombre>-<telephone-vide|telephone-rempli|email-vide|code-vide|code-3chiffres|code-faux|code-expire>.png`.
- Téléphone seulement : `pwa-connexion-mobile-<clair|sombre>-<points-en-attente|envoi-echec|hors-ligne>.png`.
- Étapes du profil : `pwa-etapes-<bureau|mobile>-<clair|sombre>-<1-nom-vide|1-nom-rempli|2-age|3-genre|4-region-choisie|4-hors-ligne|5-arrivee-points>.png`.
- Consentement et conditions : `pwa-consentement-<bureau|mobile>-<clair|sombre>.png`, `pwa-cgu-<bureau|mobile>-<clair|sombre>.png`.
