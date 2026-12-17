# Écouter : passer, revenir, liste des voix à juger

Fiche courte pour la tâche E1 (demande : « faire pareil pour les validations » que pour les missions, D89). Modèle : `10-navigation-missions.md` (M1). Écran : `pwa/src/app/ecouter/page.tsx` (onglet « Écouter », comptes seulement, D71). Rendu : règles de `00-regles-communes.md`. Comme pour M1, la recommandation de chaque question est appliquée par défaut ; l'utilisateur la juge sur le rendu.

## En bref

- Deux affichages sur le même écran : la voix seule (comme aujourd'hui), avec « voix précédente », « voix suivante » et « liste » ; et la liste des voix à juger, en tuiles.
- Après « Oui » ou « Non » : retour à la liste si la personne s'en est servie pendant la visite, sinon voix suivante comme aujourd'hui.
- Aucun changement d'api : `GET /validation-tasks` accepte déjà `limit` (1 à 50).

## 1. Les deux affichages

| Affichage | Adresse | Contenu |
|---|---|---|
| Voix seule | `/ecouter` | rangée ronde (précédente, points de position, suivante, liste), image ou texte de la mission de la voix (D81), bouton de lecture, « Oui » et « Non » |
| Liste | `/ecouter?vue=liste` | en-tête « Retour » et titre « Voix », tuiles en 2 colonnes (téléphone) ou 4 (ordinateur) |

- La rangée remplace la barre de progression « voix 3 sur 10 » : avec les flèches, la position n'est plus une progression. Les points restent un repère visuel sans texte à lire.
- Tuile : l'image de la mission de la voix, avec un petit disque oreille ; sans image, un disque haut-parleur (écouter puis répéter, question) ou micro (image, parole libre), texte de la mission en appoint (2 lignes) ; sans mission connue, un disque oreille seul.
- Voix jugée pendant la visite : tuile cochée sur fond `primary-soft`, non touchable, jusqu'à la sortie de l'écran.
- On ouvre l'écran sur la voix seule (la liste est un détour choisi).

## 2. Navigation (même modèle que M1)

- Flèches en cercle sur les voix pas encore jugées ; inactives s'il n'en reste qu'une.
- Retour du téléphone : depuis une voix ouverte par une tuile, il ramène à la liste ; depuis la liste ouverte par le bouton, il ramène à la voix.
- Pendant une lecture, les boutons restent actifs : changer de voix ou d'affichage arrête la lecture (décision de la tâche). Ils sont inactifs seulement le temps d'écrire un avis (un instant).
- D60 : aucun son automatique pour un compte, donc pour personne sur cet écran ; la lecture part d'un toucher sur le bouton de lecture. La liste est silencieuse.

## 3. Nouveau lot

- Après un tour complet avec « voix suivante » : un nouveau lot est demandé et ajouté à la fin (comme M1).
- Toutes les voix jugées : un nouveau lot est demandé ; s'il apporte des voix, on continue (première nouvelle voix, ou la liste si elle a servi) ; sinon l'écran « Merci » d'aujourd'hui, avec « Encore ».
- Demande : 10 voix plus le nombre de voix encore à juger sur l'écran, au plus 50 (même calcul que le risque 1 de M1, `batchRequestLimit`). L'api propose d'abord les voix les moins écoutées : sans cette marge, les voix passées reviendraient seules et aucune nouvelle n'arriverait.

## 4. D82 : une voix jugée ne revient jamais

- L'avis est écrit sur le téléphone avant l'envoi (`giveVerdict`) ; un nouveau lot écarte les voix déjà jugées sur le téléphone (`loadVoicesToJudge`) et l'api écarte celles qu'elle connaît.
- Une voix passée n'est pas jugée : rien n'est envoyé, elle reste dans la liste et revient au tour suivant.

## 5. Hors ligne, liste vide

- La liste reste en mémoire : flèches et tuiles marchent sans connexion.
- Voix choisie par sa tuile mais impossible à télécharger : on reste sur cette voix, jamais une autre. La rangée et la carte de la mission restent ; « Pas de connexion » et « Réessayer » remplacent la lecture, « Oui » et « Non ». « Réessayer » relance seulement cette voix, même si aucune autre n'est sur le téléphone.
- Voix atteinte par les flèches ou après un avis : si elle ne peut pas être téléchargée, elle est passée, jusqu'à une voix déjà sur le téléphone. S'il n'y en a aucune, écran « Pas de connexion » et « Réessayer » (nouvelle liste). Une voix passée ainsi revient quand on touche sa tuile.
- Un avis donné hors ligne reste sur le téléphone et part au retour du réseau (inchangé).
- Liste vide : même écran qu'aujourd'hui (« Il n'y a pas de voix à écouter pour le moment », bouton « Enregistrer ») ; la liste n'affiche jamais un cadre vide.

## 6. Code (pwa)

- Commun aux deux écrans, extrait sans changer le comportement des missions : la rangée ronde (`features/navigation/item-nav.tsx`), la grille de tuiles (`features/navigation/tile-list.tsx`), la vue dans l'adresse et le retour automatique (`features/navigation/list-view.ts`, qui remplace `mission-view.ts`), la recherche en cercle (`find-around.ts`) et la taille des demandes (`request-limit.ts`, même dossier). `mission-nav.tsx`, `mission-list.tsx` et `missions.ts` s'appuient dessus.
- Validation : `features/validation/use-voices-to-judge.ts` (file, flèches, lots) ; `loadVoicesToJudge` reçoit la limite.

## 7. Choix appliqués par défaut

| Question | Choix |
|---|---|
| Retour automatique | à la liste seulement si elle a servi pendant la visite |
| Ouverture | voix seule |
| Boutons pendant une lecture | actifs, la lecture s'arrête |
| Barre de progression | remplacée par la rangée et ses points |
| Voix jugée | tuile cochée non touchable jusqu'à la sortie |
| Voix choisie par sa tuile, impossible à télécharger | on reste dessus : « Pas de connexion » et « Réessayer » pour cette voix seule, sans « Oui » ni « Non » |
| Voix atteinte par les flèches, impossible à télécharger | passée, jusqu'à une voix déjà sur le téléphone ; revient par sa tuile ou au prochain chargement |
| Titre de la liste | « Voix », court pour laisser la place à la pastille de points sur téléphone |
| Fin de file | nouveau lot, sinon « Merci » |
