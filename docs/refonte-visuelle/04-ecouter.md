# Refonte visuelle : écran Écouter

Écran concerné : `pwa/src/app/ecouter/page.tsx` (route `/ecouter`, onglet « Écouter », réservé aux comptes Challenger). Maquettes `docs/design2.0/Confirmer.dc.html` (bureau) et `ConfirmerMobile.dc.html`. Règles communes : `docs/refonte-visuelle/00-regles-communes.md` (sections citées : les siennes). Modèles : `01-langue.md`, `02-accueil.md`. Décisions D71, D81, D86, D87. Aucune ligne de code avant validation.

Objectif : garder l'écran tel qu'il fonctionne (voix d'une autre personne, la mission de cette voix, réécoute au toucher, Oui / Non, « Merci ! ») et lui donner le rendu de la maquette : un disque de lecture rond, moins de cadres, boutons en pilule ou à jetons de R2.

Ne pas contredire R2 (jetons, cartes à 20px, pilules, `IconButton` rond) ni M1.

Réécoute : **toucher, pas maintenir** (réponse de l'utilisateur à la fiche 00). La maquette dit « Maintenir pour réécouter » ; c'est écarté (section 5).

Captures (scratchpad `scratchpad/r5/`) : état actuel au HEAD 35abf5a de la branche M1, qui contient déjà R2 (copie compilée, api simulée avec compte Challenger et trois voix : une avec image, une avec phrase, une sans mission). Aucune capture « après ».

## 1. Ce qui diffère aujourd'hui

| | PWA actuelle (vu sur capture) | Maquette |
|---|---|---|
| Bouton de lecture | carré vert à coins arrondis (`rounded-card`), icône lecture, dans un panneau blanc à bordure avec les barres de son (`page.tsx` lignes 230 à 250) | disque vert de 132px, haut-parleur, grand halo pâle et ombre colorée, barres dessous, pas de panneau (`Confirmer.dc.html` lignes 49 à 59) |
| Geste de réécoute | toucher le bouton (`onClick`, ligne 240) | « Maintenir » le bouton vert (ligne 49), avec la phrase « Maintenez le bouton vert pour réécouter » (ligne 59) |
| Mission de la voix | carte image et/ou texte sans consigne ni micro (`MissionCard` sans `onReplay`, D81) | absente (maquette plus ancienne que D81) |
| Question | « Écoutez cette voix, est-elle correcte ? » en titre 700 (ligne 251) | aucune question écrite |
| Oui / Non | deux grands boutons pleins, icône pouce au-dessus du mot, rouge à gauche, vert à droite, coins 20px par jeton (`choice`) | deux boutons à fond pâle et bordure 2px, petit disque plein avec coche ou croix, mot en encre (lignes 61 à 73) |
| Avancement | barre jaune en haut (« Voix 1 sur 3 », `role="progressbar"`) | absente |
| Retour | aucun bouton, onglets en bas ou barre web | bouton rond « Retour » en haut (ligne 44) |
| « Merci ! » (fin de série) | carré vert avec coche, « Merci ! », phrase, « Encore » et « Enregistrer » (lignes 288 à 321) | pas dessiné |
| Pas de voix, hors ligne | message, « Enregistrer » ou « Réessayer » | pas dessinés |

## 2. On garde de la PWA / on prend de la maquette

**On garde de la PWA**
- Le déroulé : la voix se télécharge, la suivante est préparée pendant ce temps (`downloads`), Oui / Non écrivent l'avis et passent à la voix suivante. Aucun son ne part tout seul pour un compte : la voix ne se joue qu'au toucher du disque.
- La carte de la mission de la voix (D81), sans consigne ni micro.
- La question écrite en titre, en texte seulement : aucun de ses guides n'a d'audio (section 3).
- La barre d'avancement jaune (`bg-accent` sur `bg-track`), avec son nom pour lecteur d'écran.
- Pas de bouton Retour : la barre web et les onglets suffisent, comme sur l'écran des langues (D87).
- Oui et Non côte à côte, pleins (fiche 00 section 4 : l'action qui engage est un aplat).
- Les phrases de fin et d'erreur (en texte), leurs boutons.

**On prend de la maquette**
- Bouton de lecture rond : `rounded-card` devient `rounded-full`. Classes du bouton : `flex size-mic items-center justify-center rounded-full bg-primary text-on-primary disabled:opacity-60`, plus `max-web:size-key` quand la voix a une mission. Icône en `text-on-primary` (pas de blanc écrit en dur), **sans ombre**. Contraste 6,72:1.
- Plus de panneau à bordure autour du disque et des barres. Le conteneur (`section`) perd `rounded-card border border-border bg-background p-lg` et `max-web:p-md`. Il garde : `flex flex-col items-center gap-md` (disque au-dessus, barres dessous, écart `gap-md`) et, quand la voix a une mission, `max-web:flex-row max-web:justify-center` (téléphone : disque et barres sur une ligne, écart `gap-md`). Comme le panneau ne donne plus de marge, l'espace autour vient du `gap-md` de la colonne parente. Le disque devient l'élément visuellement prioritaire de la zone : seul aplat vert avant Oui / Non (question 1).
- Rayon de carte de la mission par le jeton (20px), bordure fine, sans ombre.
- « Merci ! » : `rounded-card` devient `rounded-full` sur le carré de la coche (`size-mic bg-success text-on-success`, animation `animate-pop` gardée), **sans ombre**.
- Boutons « Encore », « Enregistrer », « Réessayer » : déjà en pilules au HEAD (R2) ; « Oui » (ton `success`) sans ombre, comme « Garder » ; « Non » (ton `danger`) sans ombre.
- Rien d'autre (section 5).

## 3. Comportements à ne pas toucher

| Comportement | Où | Décision |
|---|---|---|
| Réservé aux comptes : une personne sans compte est renvoyée vers `/challenger` ; l'api répond 403 `compte_requis` (voix, audio, votes) | lignes 69 à 72, 88 à 91, 181 | D71 |
| Montrer la mission de la voix (image, texte) sans consigne de parole ni micro ; les barres de son ne bougent que pendant une lecture réelle (`playing`) | `mission-card.tsx` lignes 12 à 23, `page.tsx` lignes 51 à 62, 247 à 249 | D81 |
| Réécoute : un toucher relit la voix (`voice.manual.playAudioUrl`) ; le bouton est inactif (opacité 60 %) tant que l'audio n'est pas téléchargé, nom « Réécouter la voix » | lignes 236 à 246 | décision de l'utilisateur (fiche 00), D60 |
| Aucun son automatique : l'écran est réservé aux comptes (D71) et le canal automatique ne joue qu'en mode sans compte (`gate` dans `use-screen-voice.ts`). La voix se joue seulement au toucher du disque (`voice.manual.playAudioUrl`). Le code appelle `voice.auto` au chargement : il reste tel quel, il est sans effet pour un compte | lignes 123 à 150, `use-screen-voice.ts` | D60, D71 |
| Seuls 4 guides ont un audio : `choisir_langue`, `consentement`, `aucune_mission`, `consigne_mission` (`guideKeyOf` dans `config/voice.ts`). `judge-voice`, `judge-none`, `judge-thanks` et `judge-offline` n'en ont pas : rien n'est dit, leur texte reste affiché ; aucune voix de synthèse | lignes 123 à 161, `config/voice.ts` | D78, D85 |
| Les voix s'arrêtent en quittant l'écran, au toucher sur Oui ou Non, au changement de voix | lignes 143 à 151, 166 | D60 |
| Un avis par voix : l'écriture refuse un deuxième avis sur la même voix ; le verrou `busy` empêche un double toucher | lignes 163 à 173, `validation.ts` | D82 |
| Voix introuvable : on passe à la suivante ; aucune voix entendue sur toute la série compte comme une coupure (hors ligne) | `goNext` lignes 104 à 110, absence de voix lignes 125 à 135 | robustesse existante |
| Liste redemandée à chaque visite ; l'état est remis à « chargement » en quittant l'écran | lignes 74 à 76, 175 à 178 | existant |
| Aucune image, police ou fichier nouveau hors du précache | `public/sw.js` | L1 |
| Nouvelle série : « Encore » relit la liste de l'api | lignes 175 à 178, 311 | existant |

## 4. États à couvrir

Chaque état en clair et en sombre, téléphone (390 x 844) et bureau (1280 x 860), avant et après le code.

| État | Comment il se voit aujourd'hui | Ce que la refonte change |
|---|---|---|
| Voix avec image | barre d'avancement, image 16:9, panneau compact (carré vert et barres sur une ligne), question, Oui / Non (`mobile-clair-ecouter-image`, `mobile-sombre-ecouter-image`) | disque, plus de panneau |
| Voix avec phrase seule | carte de texte seule, panneau, question, boutons (`bureau-clair-ecouter-phrase`) | idem |
| Voix sans mission | panneau grand (carré de 6rem, barres), question, boutons (`mobile-clair-ecouter-sans-mission`) | idem |
| Chargement | oreille qui pulse, « Chargement des voix… » | **non capturé**, seulement lu (lignes 183 à 199) |
| Pas de voix à écouter | message, « Enregistrer » (`*-ecouter-aucune`) | pilule |
| Hors ligne | message rouge, « Réessayer » (`*-ecouter-hors-ligne`, vu en sombre bureau) | pilule |
| Série finie | coche, « Merci ! », « Merci, vous avez tout écouté. », « Encore », « Enregistrer » (`*-ecouter-merci`, vu en sombre mobile) | disque rond, pilules |
| Lecture en cours | barres de son qui bougent | non figeable en capture : seulement lu |
| Sombre | fond `#0F1713`, Non `#FF7B89` texte encre, Oui et lecture `#3FBF4A` | valeurs de la fiche 00 section 4, rien de plus |

Constats hors périmètre : en sombre le logo reste dans sa tuile blanche (D87) ; sur bureau, la carte de mission est centrée en hauteur alors que la colonne de droite est plus haute (voir capture `bureau-clair-ecouter-phrase`), laissé tel quel.

## 5. Éléments de la maquette volontairement écartés

| Élément | Où dans la maquette | Écarté par |
|---|---|---|
| « Maintenir pour réécouter » et la phrase « Maintenez le bouton vert pour réécouter » | `Confirmer.dc.html` lignes 49 et 59 | décision de l'utilisateur : un toucher. Aucune phrase nouvelle : le disque vert avec son icône et ses barres se comprend sans lire |
| Halo pâle et grande ombre colorée sous le disque | ligne 49 | fiche 00 section 1 (halos et lueurs) |
| Oui / Non à fond pâle, bordure 2px, disque à pictogramme | lignes 61 à 73 | fiche 00 section 2 (« Oui », « Non » sont des aplats) ; question 4 |
| Rouge `#D21F2F`, vert `#0F6E25`, fond `#FAFAF7`, encre `#0B3B1C` | tout le fichier | fiche 00 sections 1 et 9 |
| Bouton rond « Retour » | ligne 44 | la PWA n'en a pas ici (onglets, barre web) ; D87 l'a écarté pour la langue, même raison |
| Absence de la mission de la voix | tout le fichier | D81 (maquette plus ancienne) |
| Absence de barre d'avancement | tout le fichier | la barre existe pour savoir où l'on en est |
| Liens du pied de page sans soulignement, Google Fonts, `<title>` à tiret cadratin, focus jaune | en-tête, pied | fiche 00 section 1 |
| Pastille « Pular » et « Gagner des points » de l'en-tête | en-tête | l'en-tête commun est une pièce partagée |

## 6. Questions et recommandations fermes

1. **Panneau à bordure autour du disque et des barres** : le garder ? **Recommandé : le retirer.** Une carte dans la page à côté de la carte de mission, c'est deux cadres de suite ; la maquette n'en a pas ; le disque vert se voit seul (6,72:1 sur blanc) et reste l'élément prioritaire. Le bloc garde sa place et son alignement (classes gardées en section 2).
2. **Forme du bouton de lecture** : disque ? **Recommandé : oui,** cercle aplat `primary`, sans ombre, taille inchangée (`size-mic`, ou `size-key` sur téléphone avec mission). Même langage que le REC et les haut-parleurs de Parler.
3. **Texte d'aide pour la réécoute** : ajouter « Touchez pour réécouter » ? **Recommandé : non.** Texte nouveau, que les personnes peu lettrées ne lisent pas ; l'icône, les barres et le nom accessible suffisent (aucune voix nouvelle, D78).
4. **Oui / Non** : fond pâle et bordure de la maquette, ou aplat ? **Recommandé : aplat** (fiche 00 section 4), forme `choice` à 20px, pictogramme pouce gardé au-dessus du mot, rouge et vert inchangés. Le mot et le pictogramme différencient aussi sans la couleur.
5. **« Merci ! »** : la coche en disque rond ? **Recommandé : oui,** aplat `success`, même taille.
6. **Barre d'avancement** : la garder ? **Recommandé : oui,** inchangée (jaune sur piste, pas de texte).
7. **Bouton Retour** : **recommandé : non.**
8. **Question écrite** : **recommandé : la garder en 700, encre** (D90), sans changer la taille.
9. **Alignement de la carte de mission sur bureau** : **recommandé : ne pas y toucher** dans cette refonte (hors périmètre, effet de bord de la hauteur de la colonne de droite).
10. **Ombre** : **recommandé : aucune sur les disques (lecture, « Merci ! ») ni sur « Oui » et « Non »**. « Encore » et « Réessayer » gardent l'ombre `md` de leur ton `primary` (composant partagé), rien de local.

## 7. Captures (scratchpad, aucune image dans le dépôt)

Dossier : `scratchpad/r5/`. Préfixes `mobile-clair-`, `mobile-sombre-`, `bureau-clair-`, `bureau-sombre-` suivis de :

- `ecouter-image.png`, `ecouter-phrase.png`, `ecouter-sans-mission.png`, `ecouter-merci.png`, `ecouter-aucune.png`, `ecouter-hors-ligne.png`.

Les captures `r2/avant-ecouter-*` et `r2/apres-ecouter-*` existent aussi (voix sans mission seulement), utiles pour l'effet des jetons de R2.

## 8. Vu, seulement lu

Les captures ont été refaites sur le HEAD 35abf5a. Je n'ai relu à l'œil que la première série, prise sur l'ancien commit ce2bacd (avant R2) : `mobile-clair-ecouter-image`, `bureau-clair-ecouter-phrase`, `mobile-clair-ecouter-sans-mission`, `mobile-sombre-ecouter-image`, `mobile-sombre-ecouter-merci`, `bureau-sombre-ecouter-hors-ligne` ; la structure de la page Écouter n'a pas changé entre les deux commits. Les captures du HEAD ont été contrôlées par leur texte (script : voix, « Merci », messages d'absence et de coupure), pas relues image par image.

Seulement lu : chargement, lecture en cours (barres animées), la maquette (code, pas rendu), tous les contrastes (repris de la fiche 00). Le geste « maintenir » de la maquette n'a pas été essayé ; la décision de l'utilisateur le remplace par le toucher, déjà en place dans le code.
