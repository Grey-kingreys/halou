# Refonte visuelle : écran Parler (mission)

Écran concerné : `pwa/src/app/mission/page.tsx` (route `/mission`, onglet « Parler »), pris dans l'état de la branche `feat/mission-navigation` au commit **35abf5a** (worktree `pwa-m1`), qui contient déjà M1 (rangée précédente / suivante / liste, liste des missions, compteur du jour) **et les jetons et composants de R2** (pilules, cartes à 20px, `primary-soft`, `accent-soft`, ombres, « Envoyé » en pastille, `IconButton` rond). Les références au code sont repérées par leur contenu, pas par un numéro de ligne, sauf `mission-card.tsx` ligne 42.

Maquettes : `docs/design2.0/ParlerImage.dc.html`, `ParlerImageMobile.dc.html`, `ParlerPhrase.dc.html`, `ParlerPhraseMobile.dc.html`. Règles communes : `docs/refonte-visuelle/00-regles-communes.md` (sections citées : les siennes). Modèles : `01-langue.md`, `02-accueil.md`. Navigation des missions : `10-navigation-missions.md` (non redite). Décisions D86, D87, D90. Aucune ligne de code avant validation.

Objectif : garder l'écran tel qu'il fonctionne et ne changer que ce que R2 n'a pas déjà changé. **Au HEAD 35abf5a il ne reste que deux modifications** (section 2).

Captures (hors dépôt, scratchpad `scratchpad/r5/`) : prises sur une copie compilée du HEAD 35abf5a, api simulée à 4 langues, micro factice. Aucune capture « après ».

## 1. Ce qui diffère aujourd'hui (HEAD 35abf5a)

| | PWA au HEAD (vu sur capture et lu dans le code) | Maquette |
|---|---|---|
| Carte image | `rounded-card` (20px par jeton), bordure fine 1px, sans ombre, image 4:3, consigne en gras ; haut-parleur : carré vert `size-touch` à coins `rounded-control` (14px) (`mission-card.tsx` ligne 42) | carte à coins 24px avec ombre, consigne 600, haut-parleur en disque vert de 52px (`ParlerImage.dc.html` lignes 41 à 47) |
| Carte phrase | `rounded-card`, texte 700, consigne, « Écouter » = `BigButton` ton `primary` forme `wide` : pilule aplat vert avec ombre `md` (ton `primary`, R2) | titre 600, bouton « Écouter » en pilule blanche à bordure verte 2px (`ParlerPhrase.dc.html` lignes 46 à 52, `ParlerPhraseMobile.dc.html` lignes 41 à 50) |
| Bouton REC | disque rouge `#E0142E`, anneau jaune `--kk-rec-ring` qui pulse seulement pendant l'enregistrement, sans ombre | disque `#D21F2F` de 136 à 148px, anneau jaune plein, lueur rouge (`ParlerImage.dc.html` ligne 52, `ParlerPhrase.dc.html` ligne 60) |
| Compteur du jour | rangée pleine largeur : `rounded-control bg-surface px-md py-xs text-hint text-accent-text`, icône micro, « N voix gardée(s) aujourd'hui » (bloc `keptToday` de `page.tsx`) | pastille jaune pâle, « 3 voix » en gras, centrée (`ParlerPhrase.dc.html` lignes 40 à 43, `ParlerPhraseMobile.dc.html` lignes 36 à 39) |
| « Envoyé » | **déjà en pastille** `primary-soft` (R2, `send-status.tsx`) ; autres états : ligne d'icône et texte atténué | pastille verte pâle (`ParlerPhrase.dc.html` lignes 56 à 59) |
| Garder / Refaire | « Garder » : `BigButton` ton `success` forme `main`, pilule, sans ombre ; « Refaire » : ton `light`, pilule | non dessinés |
| « Réessayer » (erreur micro) | ton `primary` forme `main`, pilule, ombre `md` | non dessiné |
| Aide clavier | texte atténué « Ou appuyez sur Espace ou Entrée » si un clavier a servi | même phrase avec petites touches `kbd` (`ParlerImage.dc.html` ligne 56, `ParlerPhrase.dc.html` ligne 64) |
| Pastille de points de l'en-tête | **déjà** `rounded-pill bg-accent-soft`, texte encre, étoile `accent-text` (`points-pill.tsx`, `challenger-button.tsx`, R2) | identique |
| Rangée de M1 | boutons ronds à bordure 2px `border-strong`, points de position, grille (`mission-nav.tsx`) | absente (maquette plus ancienne) |
| Tuiles de la liste (M1) | `rounded-card`, bordure `border-strong` ; tuile faite en `primary-soft` | absente |
| Disposition | web : carte à gauche, micro à droite ; téléphone : carte en haut, micro en bas sous le pouce | web identique ; mobile : micro centré dans l'espace restant |

## 2. On garde / on prend : les seules modifications restantes

**On garde (rien à faire)** : la carte (rayon, bordure), la consigne et le texte venus de la mission, le REC en entier, « Écouter » de la phrase (pilule aplat avec l'ombre `md` de son ton), « Envoyé », Garder / Refaire / Réessayer, la rangée et la liste de M1, l'aide clavier en texte simple, les onglets du téléphone sans fond, le fond blanc, l'anneau de focus encre.

**On prend de la maquette : deux modifications seulement**

1. **Haut-parleur de la carte image en disque.** `mission-card.tsx` ligne 42 : `rounded-control` devient `rounded-full`. Taille `size-touch` (48px), aplat `bg-primary`, icône `text-on-primary` (pas de blanc écrit en dur), **sans ombre**. Rien d'autre ne change dans ce bouton.
2. **Compteur du jour en pastille**, sur le motif de `points-pill.tsx` : `rounded-pill bg-accent-soft px-md text-text`, hauteur minimale `min-h-touch`, taille de texte `text-hint`, icône micro dans un `span` `text-accent-text`, nombre en gras (`font-bold` sur « N », le reste en poids normal). Centrée : `self-center` sur téléphone (la colonne est un `flex-col`) et `web:justify-self-center` sur ordinateur (la grille à deux colonnes garde `web:col-span-2`). Plus de `bg-surface`, `rounded-control` ni `text-accent-text` sur le texte.

Couleurs : encre sur `accent-soft` 13,60:1 en clair ; `#F2F6F3` sur `#3A3108` 11,86:1 en sombre ; icône `accent-text` 6,14:1 (clair) et `#FECF06` 8,71:1 (sombre), valeurs de la fiche 00 section 9, non recalculées.

Hors modifications : aucune nouvelle ombre. Disques sans ombre ; « Garder » (ton `success`) sans ombre, comme au HEAD.

## 3. Comportements à ne pas toucher

Cette refonte ne change que des classes de forme et de couleur. Aucune des lignes suivantes ne bouge.

| Comportement | Où | Décision |
|---|---|---|
| Sans compte : la mission (son enregistré) puis, si ce guide a un audio, la consigne « appuyez sur le micro et parlez » sont dites à l'arrivée de la mission | effet « Say the instruction when a mission appears » de `page.tsx` | D78 |
| Avec un compte Challenger : aucune voix automatique ; seuls les sons déclenchés par un toucher restent (haut-parleur, « Écouter », réécoute de sa voix) | `use-screen-voice.ts`, fonction `gate` | D60 |
| La voix s'arrête en quittant l'écran, au tap sur le micro, à « Garder » ; une seule voix à la fois | `page.tsx` | D60 |
| Seuls 4 guides ont un audio dans l'api : `choisir_langue`, `consentement`, `aucune_mission`, `consigne_mission` (`guideKeyOf` dans `config/voice.ts`). Sur cet écran comptent `consigne_mission` et `aucune_mission`. Les phrases sans audio (« Écoutez votre voix », « Garder ou refaire », « Merci, c'est enregistré », « Pas de connexion, on enverra plus tard », « autorisez le micro ») restent muettes : leur texte est affiché ou elles ne s'affichent pas, rien n'est synthétisé | `config/voice.ts`, `page.tsx` | D78, D85 |
| Après l'enregistrement, on réentend sa propre voix (son déclenché, hors guide), puis « Garder » ou « Refaire » ; la prise ne compte que pour sa mission | effet « Play the recording back » | D61 |
| Une mission n'est faite qu'une fois : vérification et écriture dans une seule transaction ; voix refusée par l'api : « Pas accepté » et « Refaire » ; mission libérée : redevient à faire | `keep`, `redoRefused` | D82 |
| Demande du micro : texte « autorisez le micro » pendant que le navigateur demande ; demande annulée en quittant l'écran | `startMicrophone`, nettoyage de la page | D35 |
| Clavier : Espace ou Entrée lance et arrête l'enregistrement, sauf si un bouton a le focus | `toggleWithKey` | accessibilité |
| Rangée de M1 : inactive (opacité 60 %) pendant l'enregistrement, la demande du micro et la prise en attente ; retour automatique à la liste seulement si la personne est partie de la liste ; bouton Retour du téléphone ; adresse `?vue=liste` | `page.tsx`, `mission-nav.tsx`, `mission-view.ts` | D89, fiche 10 |
| Liste : tuile faite avec coche non touchable, silencieuse à l'ouverture | `mission-list.tsx` | D89, D60 |
| Images et sons des missions pris sur le téléphone ; aucune image, police ou fichier nouveau hors du précache | `missions.ts`, `public/sw.js` | L1 |
| Pas de mission : message, « Réessayer », « Changer de langue », guide `aucune_mission` | bloc `!mission` de `page.tsx` | D78 |
| Chargement : micro qui pulse et « Chargement des missions… » | bloc `status === "loading"` | inchangé |

## 4. États à couvrir

Chaque état en clair et en sombre, téléphone (390 x 844) et bureau (1280 x 860), avant et après le code. Captures sur le HEAD 35abf5a.

| État | Comment il se voit aujourd'hui | Ce que la refonte change |
|---|---|---|
| Mission image, prête | rangée de M1, carte, REC (`mobile-clair-1-mission-seule`) | haut-parleur rond |
| Mission phrase, prête | carte texte, « Écouter » pilule verte (`*-parler-phrase`) | rien |
| Enregistrement en cours | pastille rouge, barres, « Arrêter », rangée inactive (`*-4-pendant-enregistrement`) | rien |
| Prise en attente | « Garder » et « Refaire » en pilules (`*-5-prise-en-attente`, `*-parler-phrase-garder`) | rien |
| Voix gardée, mission suivante | compteur en rangée crème, « Envoyé » en pastille (`*-parler-compteur-envoye`) | compteur en pastille jaune pâle |
| Liste des missions | `*-3-liste`, `*-6-faite-retour-auto` | rien |
| Micro refusé | message rouge, « Réessayer » pilule verte (`*-parler-erreur-micro`) | rien |
| Hors ligne, voix gardée | `*-9-hors-ligne-garde` | rien |
| Aucune mission | `*-10-vide` | rien |
| Voix pas acceptée | message rouge et « Refaire » | **non capturé** (l'api simulée ne refuse pas), seulement lu |
| Demande du micro en cours | texte atténué sous le REC | **non vu** (le navigateur de test refuse l'invite aussitôt), seulement lu |
| Chargement | micro qui pulse | **non capturé**, seulement lu |
| Sombre | fond `#0F1713`, REC identique, compteur à ajuster comme ci-dessus | `bureau-sombre-parler-compteur-envoye` |

Constats hors périmètre : en sombre le logo reste dans sa tuile blanche (D87) ; sur 390px « Gagner des points » passe sur deux lignes.

## 5. Éléments de la maquette volontairement écartés

| Élément | Où dans la maquette | Écarté par |
|---|---|---|
| Rouge `#D21F2F`, vert `#0F6E25`, jaune `#FFC72C`, étoile `#E5A800`, texte `#5A4300`, fond `#FAFAF7`, encre `#0B3B1C` | tout | fiche 00 sections 1 et 9, D50, D54, D87 |
| Lueur rouge sous le REC et anneau jaune permanent | `ParlerImage.dc.html` ligne 52, `ParlerPhrase.dc.html` ligne 60 | fiche 00 section 1 (halos) ; l'anneau ne pulse que pendant l'enregistrement |
| Ombre sous les cartes | `ParlerImage.dc.html` ligne 41, `ParlerPhrase.dc.html` ligne 46 | fiche 00 section 2 |
| REC de 136 à 148px | mêmes lignes | `size-mic` partagé (question 4) |
| Textes en dur (« Regardez l'image et parlez. », « Bonjour, comment allez-vous ? », « 3 voix ») | `ParlerImage.dc.html` ligne 44, `ParlerPhrase.dc.html` lignes 42 et 47 | tout vient de la mission et du téléphone |
| Titre de phrase 600 à 30px (24px sur mobile) | `ParlerPhrase.dc.html` ligne 47, `ParlerPhraseMobile.dc.html` ligne 42 | D90 (700 gardé), échelle de textes commune |
| « Écouter » en pilule blanche à bordure verte | `ParlerPhrase.dc.html` ligne 49, `ParlerPhraseMobile.dc.html` ligne 44 | question 2 |
| Touches `kbd` pour Espace et Entrée | `ParlerImage.dc.html` ligne 56, `ParlerPhrase.dc.html` ligne 64 | question 3 |
| Navigation sans onglets ; Parler actif vert sur vert pâle | en-tête | la PWA a des onglets ; ton sur ton écarté (fiche 00 section 5) |
| Liens du pied sans soulignement, Google Fonts, `<title>` à tiret cadratin, focus jaune 3px | en-tête, pied | fiche 00 section 1 |
| Pastille de langue « Pular » et libellé « Points » de l'en-tête mobile | `ParlerImageMobile.dc.html` lignes 17 à 28 | l'en-tête commun est une pièce partagée |

## 6. Questions et recommandations fermes

1. **Compteur du jour** en pastille `accent-soft` ? **Oui** (section 2, modification 2). Même rôle que la pastille de points : pas de quatrième rôle de teinte pâle.
2. **« Écouter » de la phrase** secondaire à bordure verte comme la maquette ? **Non**, il reste l'aplat `primary` en pilule (ton `primary`, ombre `md` héritée de R2). Il remplace la consigne pour qui ne lit pas.
3. **Touches `kbd`** ? **Non**, texte simple.
4. **Taille du REC** ? **Inchangée** (`size-mic`).
5. **Fond de l'onglet actif du téléphone** ? **Non** : barre de 4px, gras et couleur suffisent.
6. **Autres états d'envoi** (« Gardé sur le téléphone », « En attente d'envoi ») en pastille ? **Non**, lignes atténuées inchangées ; la pastille verte reste le signe de la réussite. « Pas accepté, à refaire » reste rouge avec « Refaire ».
7. **Poids de la consigne** ? **700 gardé** (D90).
8. **Haut-parleur de l'image** en disque ? **Oui**, sans ombre (section 2, modification 1).
9. **Ombre sur le REC et sur « Garder »** ? **Aucune** (le REC a son anneau ; « Garder », ton `success`, n'a pas d'ombre au HEAD).
10. **Rangée et liste de M1** : suivent les jetons de R2, aucun style à choisir ici.

## 7. Captures (scratchpad, aucune image dans le dossier du projet)

Dossier : `scratchpad/r5/`. Préfixes `mobile-clair-`, `mobile-sombre-`, `bureau-clair-`, `bureau-sombre-` suivis de :

- `1-mission-seule.png`, `2-mission-passee.png`, `3-liste.png`, `4-pendant-enregistrement.png`, `5-prise-en-attente.png`, `6-faite-retour-auto.png`, `7-retour-manuel.png`, `8-hors-ligne-liste.png`, `9-hors-ligne-garde.png`, `10-vide.png`, `11-vide-adresse-liste.png`
- `parler-phrase.png`, `parler-phrase-garder.png`, `parler-compteur-envoye.png`, `parler-erreur-micro.png`

## 8. Vu, seulement lu

Vu à l'œil (HEAD 35abf5a) : `mobile-clair-1-mission-seule`, `mobile-clair-parler-compteur-envoye`. Les autres ont été produites par le même script et contrôlées par leur texte (erreur micro, compteur, « Envoyé », état de la rangée) mais pas toutes relues image par image. Les captures prises avant sur l'ancien commit ce2bacd ont été supprimées.

Seulement lu : voix refusée, demande du micro, chargement, les maquettes (code, pas rendu), les contrastes (fiche 00, non recalculés), l'effet exact de `self-center` et `justify-self-center` (à vérifier sur capture après).
