# Missions : passer, revenir, liste des missions

Fiche de conception pour la décision D89 (docs/decisions.md ligne 100). Écran concerné : `pwa/src/app/mission/page.tsx` (route `/mission`, onglet « Parler »). Rendu : D86 et D87, valeurs de `docs/refonte-visuelle/00-regles-communes.md` (les sections citées « règles » sont les siennes).

Mise à jour (2026-12-17) : l'utilisateur veut voir le rendu codé sans valider la fiche avant. Cette fiche est donc la spécification du codeur : la recommandation de chaque question de la section 7 est appliquée par défaut (tableau « Choix appliqués par défaut », section 7), et l'utilisateur les jugera sur le rendu. Contraintes de la phase code : ne changer ni les jetons ni les composants partagés de `components/ui` (R2 les refait en parallèle) ; utiliser ceux qui existent ; aucun changement d'api.

Ce que j'ai fait pour la rédiger : lecture du code de la PWA et de l'api. Je n'ai pas lancé la PWA : tout ce qui est dit de l'écran vient de la lecture du code, pas d'une capture. Il n'y a donc aucune capture dans cette fiche.

## En bref

- Votre piste tient : deux affichages, la mission seule (avec « mission précédente » et « mission suivante ») et une liste des missions.
- Sans changer l'api. Tout se fait avec les missions déjà gardées sur le téléphone.
- Une mission passée n'est jamais perdue : elle reste dans la liste et revient quand on tourne en rond dans les missions.
- Un point à trancher avant tout (question 1) : le retour automatique à la liste ne devrait se faire que si la personne est partie de la liste. Si elle est arrivée par la mission seule, elle continue de passer à la mission suivante comme aujourd'hui. Cela évite d'ajouter une étape au parcours simple.
- Un vrai risque trouvé dans le code (section 5, risque 1) : une personne qui passe beaucoup de missions peut ne plus jamais en recevoir de nouvelles. Il faut le corriger dans la même livraison.

## 1. État actuel

### 1.1 Ce que fait l'écran de mission

- Une seule mission à la fois : image, texte, consigne, bouton « Réécouter » (`pwa/src/features/missions/mission-card.tsx` lignes 11 à 58), un gros bouton rond « Parler » qui devient « Arrêter » (`page.tsx` lignes 337 à 351).
- Après l'enregistrement, la personne écoute sa voix puis choisit « Garder » ou « Refaire » (`page.tsx` lignes 295 à 299). Une prise en attente ne compte que pour la mission qu'elle répond (`page.tsx` lignes 24, 43 à 45).
- « Garder » écrit la voix sur le téléphone, lance l'envoi, puis passe à la mission suivante (`page.tsx` lignes 230 à 262, `next()` ligne 258).
- Il n'existe aucun moyen de passer une mission sans la faire, ni de revenir à la précédente : la seule sortie vers la mission suivante est « Garder ». C'est le constat de D89.
- La barre du bas (« Parler », « Écouter » pour les comptes, « Profil », la langue) est décrite dans `pwa/src/features/navigation/tab-bar.tsx` lignes 10 à 13 et 42 à 45. L'onglet « Parler » ouvre `/mission`. Les écrans qui ont la barre sont reconnus par leur chemin exact (`hasTabs`, lignes 22 à 24).

### 1.2 D'où viennent les missions (`pwa/src/features/missions/missions.ts`)

- Les missions sont téléchargées par lots et gardées sur le téléphone (base Dexie, table `prompt`), pour travailler sans connexion (lignes 1 à 5, 123 à 150). Taille du lot : 10 (`pwa/src/config/app.ts` ligne 17).
- Ordre : la liste suit l'ordre de la base du téléphone ; les nouvelles missions sont seulement ajoutées à la fin ; celle que la personne regardait en dernier pour cette langue revient en premier (lignes 228 à 270, `lastShown` lignes 239 à 248).
- Quand on ouvre l'écran, un nouveau lot est demandé seulement s'il reste moins de 5 missions (lignes 276 à 288, `missionBatchSize / 2`).
- Le premier téléchargement est « urgent » : image et audio ensemble, pour afficher vite ; les autres suivent 3 à la fois (lignes 53 à 54, 96 à 121, 135 à 146). Une mission n'est gardée sur le téléphone que complète (ligne 93).
- Les missions déjà faites sur ce téléphone sont écartées (`doneMissionIds`, lignes 62 à 66 ; `loadLocalMissions`, lignes 207 à 211 ; `known`, ligne 133).
- `sentBefore` (lignes 68 à 90, 126 et 132) : liste des voix déjà envoyées au moment où l'on interroge l'api. Si l'api reproose une mission dont la voix a été rejetée ou retirée (D82), la mission est « libérée » sur le téléphone (`missionFreed`) et redevient à faire. Les voix pas encore envoyées à ce moment-là continuent de la bloquer.
- `next()` (lignes 299 à 311) : avance à la mission suivante non faite, ou relance le chargement (`reload`) quand il n'y en a plus. Il refuse d'avancer si la mission affichée n'est pas déjà enregistrée (ligne 305) : aujourd'hui il ne sert qu'après « Garder ».
- Une fois la voix envoyée, la mission est supprimée du téléphone, image et audio compris (`pwa/src/features/sync/send-queue.ts` lignes 34 à 42, et ligne 102 pour le cas « déjà faite »). Conséquence importante pour la liste : une mission faite et envoyée n'a plus d'image à montrer.

### 1.3 Ce que renvoie l'api

- `GET /tasks` (`api/app/api/v1/app/collection.py` lignes 29 à 40) : les prochaines missions de la langue, 20 par défaut, 50 au plus (`config.py` ligne 83).
- Elle ne renvoie jamais une mission déjà enregistrée par la même personne, comptes et téléphones confondus (`api/app/database/repositories/collection/prompt_repository.py` lignes 54 à 65). Les missions dont la voix a été rejetée ou retirée reviennent (D82).
- Ordre : les moins fournies d'abord, puis au hasard (lignes 73 à 78).
- Chaque mission contient : identifiant, langue, type, thème, adresse de l'audio, adresse de l'image, mot et phrase en français (`api/app/schemas/collection/prompt.py` lignes 26 à 36). Il n'y a aucune notion de « passée » côté api, et il n'en faut pas.
- À l'envoi d'une voix pour une mission déjà faite (par exemple sur un autre téléphone du même compte), l'api répond 422 `mission_deja_faite` (D82) : la voix est marquée « pas acceptée », la mission disparaît du téléphone (`send-queue.ts` lignes 94 à 104).

### 1.4 Sans compte, avec compte Challenger

- Même écran, même api, même liste. La différence est la voix : sans compte, l'écran dit la consigne tout seul, puis « Appuyez sur le micro et parlez » (`page.tsx` lignes 80 à 100) ; avec un compte Challenger, aucune voix automatique (D60, `pwa/src/features/voice/use-screen-voice.ts` lignes 42 à 49), seuls les sons déclenchés par un toucher restent (le bouton « Réécouter », la réécoute de sa voix).
- Seul « Écouter » est réservé aux comptes (D71, `tab-bar.tsx` ligne 42).

## 2. Proposition : deux affichages sur le même écran

Les deux affichages vivent dans la même page `/mission` et partagent la même liste de missions (voir section 5 pour la raison). L'onglet « Parler » reste actif dans les deux.

### 2.1 Affichage A : la mission seule (comme aujourd'hui)

Rien ne change pour la personne qui veut juste parler : la mission, le micro, « Garder » et « Refaire » restent où ils sont. On ajoute une rangée de trois boutons ronds, à icône, sans texte obligatoire :

- Flèche vers la gauche : mission précédente.
- Flèche vers la droite : mission suivante (passer celle-ci).
- Icône « liste » : ouvrir la liste des missions.

Détail :
- La rangée se place au-dessus de la carte de la mission (ou dans l'en-tête sur ordinateur), pour que le micro et la zone du pouce restent libres en bas.
- Entre les deux flèches, une rangée de petits points montre où l'on en est parmi les missions à faire (le point plein = la mission affichée). Pas de texte « 3 sur 10 », qu'une personne qui ne lit pas ne comprend pas ; c'est un repère visuel seulement.
- Quand une mission est passée, la nouvelle mission s'affiche et sa consigne est dite comme aujourd'hui pour une personne sans compte (la voix de la mission précédente est coupée, D60 : une seule voix à la fois).

### 2.2 Affichage B : la liste des missions

- Un titre court (« Missions ») et des tuiles, une par mission à faire. Aucune consigne écrite à lire.
- Toucher une tuile ouvre l'affichage A sur cette mission, exactement comme aujourd'hui (voix de la consigne, micro).
- Quand la personne garde sa voix, on revient à la liste, voir la section 2.4.
- Un bouton « Retour » (flèche) ouvre l'affichage A à tout moment : il ramène à la mission où l'on était, ou à la première à faire.

### 2.3 Où l'on bascule

| De | Vers | Geste |
|---|---|---|
| Mission seule | Liste | Bouton « liste » de la rangée |
| Liste | Mission seule | Toucher une tuile, ou bouton « Retour » |
| Mission seule | Liste | Retour automatique après « Garder », seulement si on est parti de la liste (question 1) |
| Mission seule | Mission voisine | Flèches gauche et droite |

Le bouton Retour du téléphone (ou du navigateur) fait la même chose que le bouton « Retour » à l'écran : depuis une mission ouverte par la liste, il ramène à la liste (section 5, aspect technique).

### 2.4 Retour automatique à la liste

Il n'ajoute aucune étape : il remplace le passage automatique à la mission suivante, pour les personnes parties de la liste.

Règle proposée (à valider, question 1) : on retient d'où la personne est partie.
- Partie de la liste : après « Garder », retour à la liste. La tuile de la mission faite montre une coche pour cette visite (section 3), ce qui confirme que « c'est enregistré ».
- Partie de la mission seule (sans toucher la liste) : après « Garder », mission suivante, comme aujourd'hui. Une personne qui ne sait pas lire et enchaîne les missions n'a ni la liste à comprendre, ni un écran de plus.
- Dès que la personne utilise la liste, le retour automatique s'applique tant qu'elle n'a pas quitté l'écran.

Sans cette règle, tout le monde reviendrait à la liste après chaque mission : c'est exactement l'étape en plus que votre demande veut éviter pour le parcours simple.

### 2.5 Ce que montre chaque tuile de la liste

Pensé pour une personne qui ne lit pas : on reconnaît la mission à son image ou à son icône.

| Type de mission | Contenu de la tuile |
|---|---|
| Image à décrire | l'image, en grand ; en petit, un disque avec un micro |
| Écouter puis répéter | un disque avec un haut-parleur ; le texte à répéter est écrit dessous en appoint (2 lignes au plus) |
| Répondre à une question | un disque avec un haut-parleur ; texte en appoint si la mission en a un |
| Parole libre | un disque avec un micro ; texte en appoint si la mission en a un |

- Une mission à faire n'a aucune mention : c'est l'état normal. Seule une mission faite pendant la visite montre une coche dans un disque vert pâle (règle D87 : état choisi = fond pâle et bordure, jamais la couleur seule, voir règles section 5). Elle n'est plus touchable.
- Pas de badge « à faire » ni « passée » : les deux seraient un texte de plus, et une mission passée est simplement une mission encore à faire.
- Les images et les sons sont déjà sur le téléphone (la table `prompt`), donc les tuiles s'affichent sans connexion.

### 2.6 Ce qui arrive à une mission passée

- Elle reste dans la liste, à sa place, sans marque. Elle n'est jamais supprimée ni masquée.
- Avec les flèches : après la dernière mission à faire, la flèche droite revient à la première (on tourne en rond). La flèche gauche fait de même dans l'autre sens. Il n'y a ni fin ni mur.
- Sinon elle revient quand on rouvre l'écran : la liste du téléphone est relue (`missions.ts` lignes 252 à 295) et contient toutes les missions pas encore enregistrées.
- Elle ne revient jamais « plus tard » de la part de l'api : l'api ne sait pas qu'elle a été passée. C'est le téléphone qui la garde. Si le téléphone est vidé, l'api la reproposera comme n'importe quelle mission pas faite.
- S'il ne reste qu'une seule mission à faire, les deux flèches sont inactives (il n'y a pas d'autre mission).

### 2.7 Ce qui arrive à une mission faite (D82)

- Une mission faite et enregistrée ne revient jamais : elle est écartée du téléphone (`missions.ts` lignes 62 à 66), et l'api ne la renvoie plus (`prompt_repository.py` lignes 60 à 65), pour tous les téléphones du même compte.
- Une mission dont la voix est ensuite rejetée par les votes ou retirée par un modérateur est « libérée » : elle redevient à faire, à la prochaine demande à l'api (`missions.ts` lignes 79 à 90). Elle réapparaît donc dans la liste, sans qu'on ajoute rien.
- Cas d'un compte sur plusieurs téléphones : une mission peut se trouver encore dans la liste d'un deuxième téléphone alors qu'elle est faite sur le premier. À l'envoi, l'api répond « déjà faite » et le téléphone affiche déjà « Cet enregistrement n'a pas été accepté » (`page.tsx` lignes 300 à 312). Ce cas existe déjà aujourd'hui ; la liste ne l'aggrave pas, mais elle le rend un peu plus visible (une tuile qu'on a déjà faite ailleurs). Pas de correction proposée ici.
- La liste ne montre que les missions à faire, plus (pour la visite en cours seulement) celles qu'on vient de faire, avec leur coche. On ne peut pas montrer l'historique de toutes les missions faites : l'image est supprimée du téléphone dès l'envoi (`send-queue.ts` ligne 41). Une liste des « missions faites » demanderait de garder les images ou d'appeler l'api : hors de cette fiche (variante D, section 6).

### 2.8 Hors ligne

- Le téléphone a déjà les missions : liste, flèches, mission seule fonctionnent sans connexion.
- Les images des tuiles sont celles déjà gardées. Les missions pas encore complètement téléchargées (un fichier manque) ne sont pas dans la liste (`missions.ts` ligne 93) : on ne montre jamais une tuile sans image alors qu'il y en a une.
- Comme aujourd'hui, « Garder » hors ligne dit « Pas de connexion, on enverra plus tard » (`page.tsx` ligne 256) et la voix part au retour du réseau (file d'envoi).

### 2.9 Liste vide

- Même cas que l'écran actuel (`page.tsx` lignes 168 à 194) : pas de mission dans cette langue, ou pas de connexion et rien sur le téléphone. On garde ce message et ses deux boutons (« Réessayer », « Changer de langue ») dans les deux affichages. La liste n'affiche donc jamais un cadre vide : elle est remplacée par cet écran.
- Voix : le guide `aucune_mission` existe déjà et est dit (sans compte) quand l'écran passe à vide (`page.tsx` lignes 102 à 107). On le réutilise tel quel : aucun nouveau guide (D78).
- Cas nouveau : la personne a tout fait pendant la visite. La liste ne montre que des tuiles avec coche, puis le message vide (« plus de mission pour le moment ») : même écran, même guide.

### 2.10 Pendant un enregistrement, et avec une prise en attente

Principe : jamais perdre une voix sans le vouloir.

| État | Flèches et bouton « liste » | Pourquoi |
|---|---|---|
| Prêt (avant « Parler ») | actifs | rien à perdre |
| Enregistrement en cours | inactifs (60 % d'opacité, comme les boutons désactivés actuels, `big-button.tsx` ligne 37, règles section 4) | le seul geste possible est « Arrêter » |
| Prise en attente de « Garder » ou « Refaire » | inactifs | quitter ferait perdre la prise sans que la personne l'ait choisi |
| Message d'erreur (micro refusé) | actifs | rien à perdre, et c'est une sortie utile |
| Voix refusée par l'api (« Refaire ») | actifs | idem |

On préfère « inactif » à « caché » : la rangée ne bouge pas et la mise en page ne saute pas quand on enregistre. Pour une personne qui ne lit pas, les boutons inactifs, plus pâles, se comprennent comme « pas maintenant ».

Si l'on préfère laisser sortir à tout moment (question 4), la prise en attente serait abandonnée en silence : à éviter.

## 3. Audience : sans savoir lire

- Aucun texte nécessaire : flèches, icône « liste », points de position, tuiles à image ou icône, coche pour « fait ». Chaque bouton a une étiquette cachée pour les lecteurs d'écran (« Mission précédente », « Mission suivante », « Liste des missions »).
- Pas d'étape de plus pour le parcours simple : la personne qui arrive sur `/mission` voit la même mission qu'aujourd'hui, avec le même micro. Les nouveaux boutons sont facultatifs et en haut, loin du pouce et du micro. Le parcours « Garder puis mission suivante » est inchangé (section 2.4).
- Voix, selon vos décisions :
  - D60 : la voix automatique ne tourne que sur l'écran affiché ; en passant de mission en mission, la voix précédente est coupée et la nouvelle part (même mécanisme qu'aujourd'hui, `page.tsx` lignes 82 à 100). Aucune voix automatique pour un compte Challenger.
  - D78 : aucun nouveau guide. On réutilise `consigne_mission` et `aucune_mission`. Le titre de la liste, les flèches et le bouton « liste » n'ont aucune voix (comme le bouton points, D69).
  - D85 : aucune voix synthétique ; ce qui n'a pas d'audio enregistré reste muet. Conséquence à connaître : les phrases « Merci, c'est enregistré » et « Pas de connexion, on enverra plus tard » (`pwa/src/config/voice.ts` lignes 19 et 24) n'ont pas de guide parmi les 4 de D78 : elles sont déjà muettes. Le retour à la liste avec la coche prend donc le rôle de « c'est enregistré » pour qui ne lit pas.
- La liste elle-même est silencieuse à l'ouverture (la cible de D60 est que seul l'écran des langues parle tout seul). La voix de la consigne part quand on ouvre une mission.
- Un seul toucher par action. Pas de geste de balayage, pas de glisser-déposer : les personnes peu à l'aise avec le téléphone ne les découvrent pas.
- Cibles tactiles : 48 px au moins pour les trois boutons ronds et les tuiles (règle déjà tenue par `size-touch` dans `mission-card.tsx` ligne 42).

## 4. Rendu visuel (D86, D87, règles communes)

Principes appliqués :
- Boutons de la rangée : ronds, fond blanc, bordure 2px `border-strong`, icône encre (secondaire, règles section 4). Pas d'aplat vert, ils ne sont pas l'action principale : l'action principale reste « Parler » / « Garder ».
- Tuile à faire : carte à fond blanc, bordure fine 1px, rayon carte 20 px, sans ombre (règles section 2 : un élément est délimité par une bordure OU un fond OU une ombre).
- Tuile faite pendant la visite : fond `primary-soft`, coche dans un disque `primary`, sans bordure épaisse, plus pâle. Elle perd son état touchable (pas de focus ni de contour).
- Points de position : disques de 8 px, plein `primary` pour la mission affichée, creux (bordure `border-strong`) pour les autres ; limités à 10, comme le lot.
- Bouton « liste » : même style que les flèches ; sur la liste, il devient « Retour » (flèche gauche).
- Anneau de focus : celui du projet (encre 4px, règles section 6).
- Pas de nouvelle couleur ni de nouvel arrondi : jetons existants seulement. Texte encre. Contrastes : mêmes paires que les règles section 9 (encre sur `primary-soft` 13,29 ; `primary` sur blanc 6,72).

### 4.1 Esquisse : mission seule, téléphone

```
+--------------------------------+
| (logo)                (points) |   <- en-tete commun
|                                |
|  ( < )   o o O o o o   ( > )   |   <- fleches rondes + points
|                          [≣]   |   <- bouton liste (rond)
|  +--------------------------+  |
|  |                          |  |
|  |         IMAGE            |  |
|  |                          |  |
|  |  Regardez l'image...  (o)|  |   <- consigne + reecouter
|  +--------------------------+  |
|                                |
|            ( Parler )          |   <- micro, comme aujourd'hui
|                                |
+--------------------------------+
|  Parler | Ecouter | Profil | FR|
+--------------------------------+
```

Les flèches sont à gauche et à droite de la rangée de points, le bouton « liste » est à droite, sur la même ligne si la largeur le permet (téléphone étroit : deux lignes, comme ci-dessus).

### 4.2 Esquisse : liste, téléphone

```
+--------------------------------+
| (logo)                (points) |
|                                |
|  ( < )  Missions               |   <- retour = mission seule
|                                |
|  +-----------+ +-----------+   |
|  |  IMAGE    | | (haut-par)|   |
|  |      (mic)| | texte...  |   |
|  +-----------+ +-----------+   |
|  +-----------+ +-----------+   |
|  | (haut-par)| |  IMAGE    |   |
|  | texte...  | |      (mic)|   |
|  +-----------+ +-----------+   |
|  +-----------+                 |
|  | [coche]   |                 |   <- faite : fond pale + coche
|  +-----------+                 |
+--------------------------------+
|  Parler | Ecouter | Profil | FR|
+--------------------------------+
```

Deux colonnes sur téléphone ; les tuiles sont carrées pour que l'image domine.

### 4.3 Esquisse : mission seule, ordinateur

Même mise en page à deux colonnes qu'aujourd'hui (`page.tsx` ligne 281) : carte à gauche, micro à droite. La rangée (flèches, points, bouton « liste ») se place au-dessus des deux colonnes, centrée.

```
+--------------------------------------------------------------+
| (logo)    [ Parler | Ecouter | ... ]               (points)   |
|                                                              |
|          ( < )     o o O o o o o     ( > )      [≣ Liste]    |
|                                                              |
|   +----------------------+        +----------------------+   |
|   |        IMAGE         |        |      ( Parler )      |   |
|   |  Consigne...   (o)   |        |  Ou appuyez sur      |   |
|   +----------------------+        |  Espace ou Entree    |   |
|                                   +----------------------+   |
+--------------------------------------------------------------+
```

### 4.4 Esquisse : liste, ordinateur

```
+--------------------------------------------------------------+
| (logo)    [ Parler | Ecouter | ... ]               (points)   |
|                                                              |
|   ( < ) Missions                                             |
|                                                              |
|   +--------+ +--------+ +--------+ +--------+                |
|   | IMAGE  | | (haut) | | IMAGE  | | (mic)  |                |
|   +--------+ +--------+ +--------+ +--------+                |
|   +--------+ +--------+                                      |
|   | (haut) | | [coche]|                                      |
|   +--------+ +--------+                                      |
+--------------------------------------------------------------+
```

Quatre colonnes sur ordinateur, même rayon et mêmes bordures que sur téléphone.

## 5. Impact technique

À valider avant tout code. Fichiers de la PWA (`pwa/src`) touchés :

- `app/mission/page.tsx` : ajouter la rangée de navigation et le basculement entre les deux affichages ; `keep()` (ligne 230) choisit entre « mission suivante » et « retour à la liste » selon l'origine ; les boutons passent inactifs pendant `recording` et `review`.
- `features/missions/missions.ts` : le hook `useMissions` expose en plus de `next` :
  - « mission précédente » ;
  - « passer » (comme `next`, sans exiger que la mission soit enregistrée, avec retour en cercle) ;
  - « aller à la mission X » ;
  - la liste des missions à faire, avec pour chacune sa nature (image, haut-parleur ou micro) ;
  - les missions faites pendant la visite, pour les coches.
  Aujourd'hui `Mission` ne porte pas le type (`kind`) : il faut l'ajouter (lignes 16 à 27, 188 à 226) pour choisir l'icône de la tuile.
- `features/missions/` : un nouveau fichier de tuile et de liste (`mission-list.tsx`) ; la carte `mission-card.tsx` ne change pas.
- Icônes : ne pas toucher `components/ui/icons.tsx` (partagé, refait par R2). La flèche gauche est `BackIcon` (ligne 29) ; la flèche droite est `BackIcon` retournée (`rotate-180` ou `scale-x-[-1]`) ; l'icône « grille de quatre carrés » (liste) est dessinée dans `features/missions/mission-nav-icons.tsx` avec le même modèle que les icônes existantes (même enveloppe `Icon`, ou un `svg` de même taille et de même trait). Coche : `CheckIcon`. Haut-parleur : `SpeakerIcon`. Micro : `MicIcon`.
- Boutons ronds de la rangée : un composant local dans `features/missions/` (le `IconButton` partagé, `components/ui/icon-button.tsx`, peut être réutilisé tel quel s'il convient ; sinon un `button` local avec les jetons existants). Aucune modification des composants partagés.
- `features/navigation/tab-bar.tsx` : seulement si l'on choisit une route séparée pour la liste (`hasTabs`, lignes 22 à 24, compare le chemin exact). Avec un paramètre de l'adresse sur `/mission`, rien à changer.
- Pas d'api touchée : `GET /tasks`, la file d'envoi (`send-queue.ts`) et la base (`database.ts`) restent tels quels.

Pourquoi une seule page et un seul hook : le hook télécharge, lit la base et garde les adresses des images en mémoire (lignes 252 à 295). Deux routes l'exécuteraient chacune de leur côté et rechargeraient tout en changeant d'affichage. Pour que le bouton Retour du téléphone ramène à la liste, on garde l'affichage dans l'adresse (par exemple `/mission?vue=liste`).

### Risques

1. **Plus de nouvelles missions si on en passe beaucoup (important).** Le lot demandé à l'api est de 10 (`missions.ts` ligne 128) et les missions déjà sur le téléphone sont retirées après coup (ligne 134). Aujourd'hui les missions du téléphone sont forcément en cours de traitement. Avec « passer », une personne peut garder 10 missions passées : l'api, qui les propose en premier (les moins fournies d'abord, `prompt_repository.py` lignes 73 à 78), peut renvoyer à nouveau ces mêmes 10, tout est filtré, et aucune mission neuve n'arrive. Correction sans api : demander `10 + nombre de missions déjà sur le téléphone` (limite de l'api : 50, `config.py` ligne 83). À faire dans la même livraison, avec un test.
2. **D82.** Une mission passée n'est pas « faite » : l'api ne la sait pas passée, rien n'est envoyé. Une mission libérée par l'api réapparaît sans action (section 2.7). Aucun conflit, à condition de ne jamais marquer « faite » côté téléphone une mission passée.
3. **Téléchargements en cours.** La liste ne montre que les missions complètes (ligne 93). Pendant qu'un lot se télécharge, de nouvelles tuiles s'ajoutent à la fin, jamais au milieu (ligne 269) : la liste ne saute pas sous le doigt. La mission affichée ne change jamais d'elle-même.
4. **Préchargement de la première mission.** Elle reste téléchargée en premier et en urgence (lignes 105 à 107). Si la personne passe tout de suite, la suivante est peut-être encore en route : elle n'est pas dans la liste, la flèche droite n'a pas d'effet sur elle. Elle apparaît quand elle est prête.
5. **File d'envoi.** Elle n'est pas modifiée. Le seul risque est de quitter l'écran avec une voix gardée mais pas encore envoyée : la voix est déjà écrite sur le téléphone (`page.tsx` ligne 240), l'envoi continue en arrière-plan (`sendPending`, ligne 254). Pas de perte.
6. **Mémoire.** La liste utilise les mêmes adresses d'image que la mission seule (une par mission, déjà créées, lignes 214 à 226). Pas de coût en plus pour 10 à 20 missions. Au-delà de 50 il faudrait paginer ; ce n'est pas prévu.
7. **Retour automatique à la liste et voix.** Revenir à la liste ferme l'affichage de la mission : la voix en cours est coupée (D60), c'est déjà le comportement quand on quitte l'écran.
8. **Compte sur plusieurs téléphones.** Voir section 2.7 : cas connu, pas aggravé.

## 6. Variantes

Si votre piste pose problème, voici les alternatives.

| Variante | Principe | Avantages | Inconvénients |
|---|---|---|---|
| A. Votre piste, avec la règle d'origine (recommandée) | Deux affichages ; retour à la liste seulement si on part de la liste | Aucune étape de plus pour le parcours simple ; garde ce que vous avez décrit | Deux comportements après « Garder » ; la règle est invisible, elle se comprend à l'usage |
| B. Votre piste à la lettre | Après chaque « Garder », retour à la liste, toujours | Un seul comportement, simple à expliquer | Une étape de plus pour tout le monde, y compris la personne qui enchaîne les missions et ne lit pas |
| C. Seulement « passer » et « précédente », sans liste | Rangée de deux flèches, rien d'autre | Le plus petit changement ; aucun nouvel écran | On ne peut pas choisir une mission dans les dix ; pour la retrouver il faut tourner une à une |
| D. Votre piste, avec historique des missions faites | La liste montre aussi les missions faites des jours précédents (avec coche) | La personne voit tout son travail | Il faut garder les images sur le téléphone après envoi (aujourd'hui supprimées) ou appeler l'api (qui n'a pas de route pour cela) : travail en plus côté api ; hors de cette fiche |
| E. « Passer » qui retire la mission de la file pour la journée | La mission passée ne revient pas avant demain | La personne ne tourne jamais en rond sur une mission refusée | Elle peut passer toutes les missions et ne plus rien avoir à faire ; il faut un compteur de jour ; plus de règles à expliquer |

Recommandation : variante A, avec la correction du risque 1 (section 5). Elle respecte votre demande sans ajouter d'étape au parcours simple. La variante C est le repli si vous voulez une première livraison plus courte : elle peut précéder la liste sans rien jeter, les flèches étant les mêmes.

## 7. Questions ouvertes et choix appliqués par défaut

Le codeur applique la recommandation de chaque question (tableau ci-dessous) ; l'utilisateur la jugera sur le rendu. Détail des questions juste après.

| Question | Choix appliqué par défaut |
|---|---|
| 1 | Retour automatique à la liste seulement si la personne est partie de la liste ; sinon mission suivante comme aujourd'hui |
| 2 | `/mission` s'ouvre sur la mission seule (affichage A) |
| 3 | Tuile faite : reste avec coche (non touchable) jusqu'à la sortie de l'écran, puis disparaît |
| 4 | Flèches et bouton liste inactifs pendant l'enregistrement et la prise en attente |
| 5 | Flèches en cercle (après la dernière, retour à la première) ; inactives s'il reste une seule mission |
| 6 | Même liste pour un compte Challenger ; seule la voix diffère (D60) |
| 7 | Icône de liste : grille de quatre carrés, dessinée localement |
| 8 | Liste : toutes les missions du téléphone |
| 9 | Adresse : `/mission` pour la mission seule, `/mission?vue=liste` pour la liste (pas de nouvelle route) |
| 10 | Correction du risque 1 (section 5) dans la même livraison : demander `batch + nombre de missions du téléphone`, plafonné à 50 |

9. **Adresse de la liste.** Recommandé : le paramètre `?vue=liste` sur `/mission` (tabs, hook et état partagés, bouton Retour du téléphone fonctionnel). Autre choix : route `/mission/liste` (demande de modifier `hasTabs` et recharge le hook).
10. **Correction du risque 1 maintenant ou plus tard.** Recommandé : maintenant, sinon « passer » peut bloquer l'arrivée de nouvelles missions.

1. **Retour automatique : toujours, ou seulement si on part de la liste ?** Recommandé : seulement si on part de la liste (variante A). Sans cette règle, tout le monde a une étape de plus après chaque mission (variante B).
2. **Où ouvre-t-on l'écran « Parler » : la mission seule ou la liste ?** Recommandé : la mission seule, comme aujourd'hui. La liste est un détour choisi, pas l'arrivée : la personne qui ne lit pas arrive sur ce qu'elle connaît.
3. **Que montre la liste après une mission faite ?** Recommandé : la tuile reste jusqu'à ce qu'on quitte l'écran, avec une coche, non touchable, puis disparaît (l'image n'existe plus après l'envoi). Autre choix : la tuile disparaît tout de suite (plus simple, mais aucune confirmation visuelle).
4. **Peut-on sortir pendant un enregistrement ou avant « Garder » ?** Recommandé : non, les trois boutons sont inactifs jusqu'à « Garder » ou « Refaire » (section 2.10). Autre choix : laisser sortir et abandonner la prise sans le dire : à éviter.
5. **Les flèches tournent-elles en rond ?** Recommandé : oui (après la dernière, retour à la première), pour qu'il n'y ait jamais de bouton qui ne fait rien tant qu'il reste au moins deux missions. Autre choix : s'arrêter aux extrémités.
6. **Un compte Challenger (sans voix automatique) a-t-il la même liste ?** Recommandé : oui, identique ; seule la voix diffère (D60).
7. **Icône de la liste.** Je n'ai pas de dessin imposé : une grille de quatre carrés ou trois traits. Recommandé : la grille de quatre carrés, qui ressemble à ce que la personne verra (des tuiles).
8. **Limite de la liste.** Recommandé : toutes les missions du téléphone (10 à 20). Autre choix : afficher les 12 premières seulement. Plus simple de tout afficher tant que le lot reste à 10.

## 8. Vu, seulement lu

Seulement lu : tout. J'ai lu `pwa/src/app/mission/page.tsx`, `features/missions/missions.ts` et `mission-card.tsx`, `features/navigation/tab-bar.tsx`, `features/voice/use-screen-voice.ts`, `config/voice.ts`, `config/app.ts`, `features/sync/send-queue.ts`, `lib/db/database.ts` (extraits), `components/ui/icons.tsx` (liste), et côté api `collection.py`, `prompt_repository.py`, `prompt_service.py` (extraits), `schemas/collection/prompt.py`, `core/config.py` (ligne 83), avec `docs/decisions.md` (D60 à D89) et les fiches 00 et 01 de la refonte.

Rien de vu à l'écran : je n'ai pas lancé la PWA, donc aucune capture, et les esquisses ci-dessus sont des propositions, pas un relevé. Rien n'est testé : les limites de l'api (50 par appel) et le comportement du risque 1 sont déduits de la lecture du code, pas observés.
