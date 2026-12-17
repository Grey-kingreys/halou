# Refonte visuelle : Mes points, récompenses et Mon profil

Écrans concernés : `pwa/src/features/challenger/points-view.tsx` et `leaderboard.tsx` (route `/challenger` quand la personne est connectée, titre « Mes points »), `pwa/src/features/rewards/rewards-view.tsx` (route `/recompenses`), `pwa/src/features/challenger/profile-view.tsx`, `sign-out-panel.tsx` et `delete-account-panel.tsx` (route `/profil`, titre « Mon profil »). Maquettes : `docs/design2.0/Points.dc.html` et `PointsMobile.dc.html`. Il n'existe pas de maquette pour les récompenses (D84 est postérieure) ni pour « Mon profil » (le lien « Profil » de la maquette ne mène nulle part) : ces deux écrans appliquent les règles de la fiche 00 et le traitement des points. Règles communes et valeurs : `docs/refonte-visuelle/00-regles-communes.md` (les sections citées sont les siennes) ; modèle : `01-langue.md` ; segment de choix : `05-connexion-compte.md`. Décisions D86, D87 (déjà validées), D79, D80, D83, D84, D69. Aucune ligne de code n'est écrite avant validation de cette fiche.

Objectif : garder la structure (Mes points d'un côté, Mon profil de l'autre, classement, récompenses) et lui donner le traitement de la maquette : une teinte pâle pour les états, des bordures fines, un seul aplat fort par action possible à un moment donné, des pastilles lisibles, une liste de classement sans une boîte par ligne.

Base : la branche `refonte/integration` de pwa (jetons et composants partagés R2, langue, accueil déjà appliqués). Constats « vu » : captures de cette base, api simulée. Aucune capture « après » n'existe. Les noms de personnes de la maquette ne sont jamais recopiés : la PWA montre ce que l'api renvoie, prénom et initiale ou « Contributeur XXXX » (D80).

## 1. Ce qui diffère aujourd'hui

### Mes points

| | PWA actuelle (vu sur capture) | Maquette |
|---|---|---|
| Titre et salutation | titre « Mes points » à gauche (`AppHeader`), puis « Bonjour {prénom} » centré en gras, au milieu de la page, au-dessus des deux colonnes (`points-view.tsx` ligne 123) | petit « Mes points » atténué, puis « Bonjour » suivi du prénom de la maquette en grand, alignés à gauche (`Points.dc.html` lignes 51 à 52) |
| « Bravo, votre compte est créé. » | simple texte vert gras centré, seulement juste après la création (lignes 124 à 129) | pastille vert pâle avec un disque vert et une coche, à droite du titre (lignes 54 à 59) |
| Carte des points | carte centrée : disque jaune plein avec étoile contour, nombre en brun `accent-text` (`#7A5414`), « points confirmés », phrase de série (lignes 138 à 160) | carte en ligne : disque jaune, nombre en encre à 56px, « point confirmé », puis en bas de la même carte « en attente » et « jours de suite » (lignes 64 à 94) |
| En attente et série | deux tuiles séparées à bordure fine (lignes 162 à 183) | deux repères dans la carte des points, sous un trait |
| Bonus de série | phrase atténuée centrée sous les tuiles (lignes 184 à 189) | absent |
| Ma contribution | quatre tuiles à bordure, icône verte nue, chiffre, libellé, « n en attente » brun (lignes 41 à 74) | quatre tuiles à bordure, icône verte dans un disque vert pâle (lignes 96 à 128) |
| Action principale | bouton vert plein « Enregistrer une voix », sans ombre (c'est un bouton écrit à la main, ligne 199, qui n'a pas l'ombre `md` de `BigButton`), puis bouton « Récompenses » en aplat jaune plein (lignes 205 à 211) | bouton vert plein avec ombre colorée, plus un rond blanc « Écouter l'explication » à côté ; aucun bouton de récompenses (lignes 134 à 141) |
| Classement | titre, deux segments (choisi : aplat vert foncé plein sur piste crème), puis une boîte à bordure par ligne ; sa propre ligne en bordure verte 2px sur fond crème avec une pastille verte pleine « Vous » ; rang en brun (leaderboard.tsx lignes 63 à 133) | une seule carte avec titre, deux segments (choisi blanc sur piste grise), lignes séparées par un trait fin, rang dans un disque (jaune pour le premier, gris pour les autres) (lignes 143 à 161) |
| Ordre sur téléphone | points, en attente et série, bonus, contribution, puis seulement « Enregistrer une voix », « Récompenses », classement (vu : l'action principale est à plus de 800px du haut) | titre, action principale, points, contribution, classement (`PointsMobile.dc.html`) |
| Fond, focus, titre | blanc, anneau encre 4px, gras 700 | `#FAFAF7`, focus jaune, 600 (règles communes section 1, D90) |

### Récompenses (pas de maquette)

| | PWA actuelle (vu sur capture) |
|---|---|
| Solde | carte à bordure : disque jaune plein avec étoile, nombre en brun, « points confirmés » (`rewards-view.tsx` lignes 331 à 342) |
| Offres | une carte par offre : disque jaune plein à icône (crédit, internet, cadeau), valeur en gros, type et opérateur, « ★ 20 points », barre de progression jaune sur piste crème avec « Encore 40 points » en brun, bouton « Échanger » plein vert, inactif à 60 % tant que les points manquent (lignes 67 à 106) |
| « Mes demandes » | une carte par demande ; état : « En cours » en aplat jaune, « Reçue » en aplat vert foncé blanc, « Refusée, points rendus » en texte rouge sur fond crème avec bordure (lignes 108 à 150) ; la demande en cours passe avant les offres |
| Confirmation | grand disque de l'offre, valeur en 32px, « Il vous restera n points. », « Oui, échanger » vert plein et « Non, retour » à bordure (lignes 270 à 324) |
| « Demande envoyée » | disque vert plein avec coche qui « pop », message, « Mes points » et « Autres récompenses » (lignes 245 à 268) |

### Mon profil (pas de maquette)

| | PWA actuelle (vu sur capture) |
|---|---|
| Informations | liste à bordure et traits (nom, âge, genre, région), icône, petite étiquette atténuée, valeur en gras (`profile-view.tsx` lignes 125 à 150) ; « Modifier » en bouton vert plein sous la liste |
| Contact, langue, mode sombre | deuxième liste du même style : contact masqué, langue avec lien « Changer », interrupteur du mode sombre (lignes 152 à 176) |
| Déconnexion, suppression | deux boutons ronds à icône, la corbeille en rouge (lignes 178 à 181) ; au toucher, un panneau : question, « Oui, me déconnecter » en rouge plein, « Annuler » ; suppression en deux questions, « Oui, continuer » puis « Oui, tout supprimer » en rouge, « Non, garder mon compte » (`sign-out-panel.tsx` lignes 58 à 68, `delete-account-panel.tsx` lignes 62 à 92) |
| Hors ligne | message rouge « Pas de connexion. Vos informations n'ont pas pu s'afficher. ... », « Réessayer », puis la liste avec « Non renseigné » partout et sans « Modifier » (vu) |

## 2. On garde de la PWA / on prend de la maquette

**On garde de la PWA**
- Les deux espaces séparés, « Mes points » et « Mon profil » (D79), et le bouton unique de points dans la navigation (D69).
- Le titre « Mes points » dans l'en-tête (`AppHeader`), qui rejoint la pastille « Mes points » de la navigation.
- Les deux colonnes sur le web, la colonne unique sur téléphone ; l'ordre des blocs (voir question 9).
- Les points confirmés, en attente (D83) et la série avec son bonus « en plus du total », jamais additionnés.
- Le classement à deux périodes et ses états (D80) ; les noms tels que l'api les donne.
- Les quatre tuiles de contribution et leurs libellés.
- « Mes demandes » avant les offres quand une demande est en cours ; la confirmation en un écran ; l'écran « Demande envoyée » (D84).
- L'icône étoile contour (la même que dans la pastille de points), les icônes en vert nues dans la contribution.
- Les panneaux de confirmation de la déconnexion et de la suppression, leurs textes et leurs deux niveaux.
- Les liens soulignés, l'interrupteur du mode sombre.

**On prend de la maquette**
- Le nombre de points en encre (la maquette n'a aucun brun) et le disque jaune plein comme seul repère de couleur de la carte.
- La salutation alignée à gauche sous le titre.
- La pastille « Bravo, votre compte est créé. » vert pâle avec coche.
- Le classement sans une boîte par ligne : une liste dans une seule carte, lignes séparées par un trait fin, rang dans un disque, jaune pour le premier.
- Les deux segments du classement traités comme les deux choix de la connexion (fiche 05) : deux boutons, le choisi en teinte pâle et bordure.
- L'ombre `md` sur « Enregistrer une voix ».
- Le ton des bordures fines et du blanc.

### Traitement proposé, élément par élément

| Élément | Clair | Sombre |
|---|---|---|
| Salutation « Bonjour {prénom} » | alignée à gauche, encre, gras, taille `label` (inchangée), sous le titre ; hors page elle n'existe pas sans prénom (inchangé) | idem, `#F2F6F3` |
| « Bravo, votre compte est créé. » suivi, pour un compte déjà connu, de « Vos points sont réunis avec votre compte. » (`config/voice.ts` lignes 65 et 66) | pastille `primary-soft` `#EAF4EA`, coche `primary` (5,96:1) à gauche en `items-start`, texte encre (13,29:1) aligné à gauche, rayon carte (pas pilule : le texte passe sur deux phrases), `self-start`, sans bordure, alignée avec la salutation | fond `#153A1B`, coche `#3FBF4A` (5,30:1), texte `#F2F6F3` (11,65:1) |
| « En attente de mise à jour : ... » | inchangé : texte atténué, centré | inchangé |
| Carte des points | fond blanc, bordure 1px `border`, rayon carte, sans ombre ; disque jaune plein `accent` avec l'étoile contour en encre (10,09:1) ; nombre en encre, taille `display` ; « points confirmés » en encre gras ; phrase de série atténuée | fond `#0F1713`, bordure `#2B3B33` ; disque jaune, nombre `#F2F6F3` |
| Tuiles en attente et série | inchangées (deux tuiles séparées à bordure fine) ; icône horloge atténuée, flamme en `accent-text` | idem ; flamme `#FECF06` (12,27:1 sur le fond) |
| Tuiles de contribution | inchangées ; « n en attente » reste en `accent-text` (6,76:1 sur blanc) | « n en attente » en `#FECF06` |
| « Enregistrer une voix » | aplat `primary`, texte blanc (6,72:1), pilule, ombre `md` ajoutée, mêmes dimensions qu'aujourd'hui | aplat `#3FBF4A`, texte encre (6,25:1), ombre `md` |
| « Récompenses » | bouton secondaire : fond blanc, bordure 2px `border-strong` (4,37:1), texte encre, pilule, icône cadeau, sans ombre ; l'aplat jaune disparaît | fond `#0F1713`, bordure `#6F8A7B` (4,86:1), texte `#F2F6F3` |
| Segments du classement | comme la connexion (fiche 05) : deux boutons `min-h-touch`, `border-2` aux deux états (seule la couleur change : repos `border-strong` sur fond blanc, choisi `primary` sur `primary-soft`), texte encre, `aria-pressed` gardé | fond `#0F1713` et bordure `#6F8A7B` ; choisi `#153A1B` et `#3FBF4A` |
| Liste du classement | une seule carte `overflow-hidden divide-y divide-border` : fond `bg-background` (blanc), bordure 1px `border`, rayon carte ; chaque ligne : rang, nom, points | fond `bg-background` `#0F1713` (comme le code actuel ; la fiche 00 section 3 prévoit `surface` `#17231D` pour les cartes en sombre, écart à trancher avec elle), bordure et traits `#2B3B33` |
| Rang | disque `size-icon-lg` (2rem à 2,5rem selon l'écran, `sizes.css` lignes 71, 108, 138) : premier (y compris à égalité) en aplat `accent` jaune, texte encre (10,09:1) ; les autres en aplat `surface` crème, texte encre (13,63:1) ; le rang reste écrit (« 1er », « 3e ») | premier jaune et encre ; autres `#17231D`, texte `#F2F6F3` (14,87:1) |
| Ligne « Vous » | fond `primary-soft` à pleine largeur de la ligne, sans bordure propre (elle serait coupée par les traits), pastille aplat `primary` « Vous » en texte blanc (6,72:1) ; `aria-current` existe déjà (`leaderboard.tsx` ligne 107) : l'état est dit par le mot, pas seulement par la couleur | fond `#153A1B`, pastille `#3FBF4A` en encre (6,25:1) |
| « Vous : 14e, 2 points » (hors de la liste) | fond `primary-soft`, bordure 2px `primary`, rayon `control`, texte encre gras | fond `#153A1B`, bordure 2px `#3FBF4A` |
| Solde de la page « Récompenses » | carte comme la carte des points (disque jaune, nombre en encre) | idem |
| Offre : disque du type | aplat `accent` jaune, icône encre (petit repère de couleur, inchangé) | inchangé |
| Offre : barre de progression | trait jaune `accent` sur piste `bg-border-strong` `#6B7D73` (4,37:1 sur blanc ; sur le trait jaune la séparation reste lisible : jaune contre gris foncé) ; le texte « Encore 40 points » en `accent-text` dit la même chose (la barre est décorative, `aria-hidden`) | trait `#FECF06` sur piste `#6F8A7B` |
| « Échanger » | inchangé (primaire, inactif à 60 %) | inchangé |
| État d'une demande « En cours » | pastille `accent-soft` `#FFF4CC`, horloge `accent-text` (6,14:1), texte encre (13,60:1), pilule, sans bordure | fond `#3A3108`, horloge `#FECF06` (8,71:1), texte `#F2F6F3` (11,86:1) |
| État d'une demande « Reçue » | pastille `primary-soft` et coche `primary`, texte encre, pilule (comme « Envoyé ») | fond `#153A1B`, coche `#3FBF4A`, texte `#F2F6F3` |
| État d'une demande « Refusée, points rendus » | pastille `surface` crème, croix et texte `error-text` `#CE1126` (5,12:1 sur le crème), sans bordure, pilule | fond `#17231D`, croix et texte `#FF9AA6` (8,05:1) |
| Confirmation et « Demande envoyée » | inchangés hors jetons ; le disque de succès vert reste petit (3rem) | inchangés |
| Listes de « Mon profil » | inchangées (bordure 1px, traits, rayon carte au jeton) | inchangées |
| « Modifier » | aplat `primary`, ombre `md` ; passe en ton `light` (secondaire) tant qu'un panneau de déconnexion ou de suppression est ouvert : une seule action forte à la fois | idem |
| Déconnexion, confirmation | « Oui, me déconnecter » en `tone="success"` (vert sans ombre ; la déconnexion ne perd rien : « Vos points restent sur votre compte »), « Annuler » secondaire ; panneau à bordure fine | « Oui » en `#3FBF4A` et encre |
| Suppression, confirmation | inchangée : « Oui, continuer » et « Oui, tout supprimer » en `danger`, « Non, garder mon compte » secondaire, panneau à bordure `danger` | inchangée |

Contrastes calculés (WCAG, script jetable) en plus de ceux de la fiche 00 : erreur `#CE1126` sur crème `#F7F4EC` 5,12 ; `accent-text` sur blanc 6,76 ; encre sur crème 13,63 ; `#F2F6F3` sur `#17231D` 14,87 ; `#FF9AA6` sur `#17231D` 8,05 ; `#FECF06` sur le fond sombre 12,27. Le jaune `#FECF06` sur le crème (1,35:1) n'est jamais un indice seul : la barre de progression est doublée du texte « Encore n points ».

## 3. Comportements à ne pas toucher

Cette refonte ne change que des classes de couleur, de bordure, de rayon et d'ombre, plus la mise en liste du classement. Elle ne touche à aucune des lignes suivantes.

| Comportement | Où | Décision |
|---|---|---|
| Un seul bouton de points dans la navigation, aucune voix dessus | `points-pill.tsx`, `challenger-button.tsx` | D69 |
| « Mes points » et « Mon profil » séparés ; le contenu de chacun | `points-view.tsx`, `profile-view.tsx` | D79 |
| La salutation, le message de bienvenue et la phrase « pas de points » sont dits une fois par la voix (si l'audio existe), la voix s'arrête à la sortie | `points-view.tsx` lignes 84 à 106 | D60, D85 |
| Points confirmés, en attente, série et bonus affichés séparément, le bonus jamais ajouté au total | lignes 136 à 190 | D83 |
| Pluriel : « 0 point », « 1 point », « 2 points » | `pointsLabel` | français |
| Sans connexion ni points connus : message et « Réessayer » ; avec des points anciens : « En attente de mise à jour ... » | lignes 108 à 119, 130 à 134 | audience non-développeur |
| Classement : top 10, deux périodes (cette semaine, depuis le début), noms de l'api, aucun nom recopié de la maquette, sa propre place sous la liste si elle n'y est pas, `aria-current` sur sa ligne | `leaderboard.tsx` | D80 |
| États du classement : chargement, erreur avec « Réessayer », vide avec « Soyez le premier : faites une mission » | lignes 81 à 99 | D80, audience non-développeur |
| Récompenses : offres de l'api, coût en points, hors stock, progression, échange avec un identifiant de demande (jamais deux débits), un seul envoi à la fois | `rewards-view.tsx`, `rewards.ts` | D84 |
| Textes des problèmes d'échange (pas assez de points, plus disponible, compte requis, pas de connexion) | lignes 184 à 199 | audience non-développeur |
| « Mes demandes » en premier s'il y en a une en cours ; leur état dit par une icône et un mot, jamais la couleur seule | lignes 118 à 129, 326 à 345 | D84 |
| « Mon profil » : informations modifiables en étapes (`ProfileStep`), contact masqué, langue, mode sombre, déconnexion et suppression à deux niveaux | `profile-view.tsx` | D79, D75 |
| Déconnexion refusée tant que des voix ne sont pas parties, message d'attente | `sign-out.ts` | D53 |
| Écran de fin après suppression et bouton « Revenir à l'accueil » | `app/profil/page.tsx` lignes 37 à 54 | audience non-développeur |
| Redirection vers `/challenger` (connexion) si la personne n'est pas connectée ; vers `/langue` sans langue | `profil/page.tsx`, `recompenses/page.tsx` | D70 |

## 4. États à couvrir

Chaque état est capturé en clair et en sombre avant et après le code. Constats de l'état actuel (vu sur capture, sauf mention) :

| État | Comment il se voit aujourd'hui | Ce que la refonte change |
|---|---|---|
| Points, compte plein (20 points, 10 en attente, série de 3) | carte centrée, tuiles, contribution, boutons, classement | voir section 2 |
| Points, compte neuf (0 partout) | « Pas encore de points : enregistrez ou écoutez une voix. » dans la carte ; classement sans « Vous » | idem |
| Compte tout juste créé | « Bravo, votre compte est créé. » en texte vert (capture `etapes-...-5-arrivee-points` de la fiche 05) | pastille pâle avec coche |
| Derniers points connus (api absente) | phrase atténuée en haut, les chiffres gardés (capture `derniers-connus`) | inchangé |
| Hors ligne sans aucun point connu | « Pas de connexion. Essayez encore quand le réseau revient. » rouge et « Réessayer » ; page vide autour | « Réessayer » reste un aplat `primary` (seul aplat de l'écran) |
| Classement : plein, « Depuis le début », hors de la liste, vide, erreur | une boîte par ligne ; ligne « Vous » à bordure verte ; ligne « Vous : 14e, 2 points » à bordure verte | une carte à traits, ligne « Vous » en teinte pâle, ligne hors liste en teinte pâle et bordure |
| Classement : chargement | « Chargement du classement... » (`leaderboard.tsx` ligne 82), non capturé (instantané avec l'api simulée) | inchangé |
| Récompenses : liste avec demandes, confirmation, « Demande envoyée », aucune offre, erreur, solde à zéro | jaune partout (disques, barres, état « En cours ») ; états en aplat | pastilles lisibles ; la barre garde le jaune |
| Récompenses : problèmes d'échange (pas assez de points, plus disponible, compte requis, retry) | seulement lu (`rewards-view.tsx` lignes 184 à 199, 290 à 312) ; non capturé | seulement les jetons |
| Profil : complet, « Modifier » (étapes de la fiche 05), déconnexion, suppression (2 niveaux), « Non renseigné », hors ligne | listes à bordure, deux boutons ronds, panneaux | « Oui, me déconnecter » en vert ; le reste inchangé |
| Profil : après suppression, échec de déconnexion ou de suppression | seulement lu (`profil/page.tsx` lignes 37 à 54, `sign-out-panel.tsx` lignes 54 à 56) | seulement les jetons |
| Téléphone de 320px | seule la page des points est capturée (`points-petit-clair-complet`) ; segments du classement qui passent sur deux lignes dès 360px (vu) | la ligne de segments garde 48px de haut, texte sur deux lignes toléré |

Mode sombre : capturé pour tous les états. Constats hors périmètre : la carte « Installer » du navigateur de test (D77) recouvre le bas de l'écran ; en sombre le logo reste dans sa tuile blanche (D87).

## 5. Éléments de la maquette volontairement écartés

| Élément | Où dans la maquette | Écarté par |
|---|---|---|
| Noms de personnes du classement et prénom de la salutation | `Points.dc.html` lignes 52, 152, 157 | D80 : prénom et initiale ou « Contributeur XXXX », donnés par l'api ; jamais recopiés |
| Bouton rond « Écouter l'explication » à côté de l'action principale | lignes 138 à 140 | D78 : les guides vocaux sont 4 et ne servent qu'aux personnes non connectées ; aucun guide pour cet écran (D85 : pas de voix de synthèse) |
| Carte des points avec « en attente » et « jours de suite » dans la même carte | lignes 74 à 93 | on garde deux tuiles séparées (structure de la PWA, D86). Question 3 |
| Disques de teinte pâle autour des icônes (vert pâle, gris, orange pâle) | lignes 66, 76, 85, 100 | règle 00 section 2 : trois rôles de teinte pâle seulement (état choisi, points, « Envoyé »), pas de teinte de décor |
| Disque jaune de la carte en `#FFC72C`, étoile pleine, ombre colorée sous le bouton | lignes 40, 66, 134 | 00 section 1 : couleurs officielles et pas d'ombre colorée |
| Ombre fine `0 1px 2px` sous chaque carte | lignes 64, 143 | 00 section 3 : l'ombre `sm` est pour les éléments flottants |
| Segment choisi blanc avec ombre sur piste grise | lignes 145 à 147 | règle 00 section 5 (teinte pâle et bordure) |
| Carte qui enveloppe titre, segments et liste du classement | ligne 143 | une boîte de plus autour de contrôles ; seule la liste est une carte (question 5) |
| Barre de navigation en haut avec « Profil » et « Mes points » en aplat jaune quand la page est active | lignes 22 à 45 | navigation traitée par la fiche 10 ; la pastille de points est déjà en jaune pâle (R2) |
| Fond `#FAFAF7`, focus jaune, `<title>` avec tiret cadratin, lien Google Fonts, pied de page sans soulignement | lignes 5, 13, 17, 20, 167 | règles communes section 1 |
| Titre de page en 34px, 600 | ligne 52 | D90 (poids 700 gardé, titre dans l'en-tête) |
| Action principale en haut de la page sur téléphone | `PointsMobile.dc.html` lignes 39 à 46 | changement d'ordre, pas de style. Question 9 |

## 6. Questions pour l'utilisateur, avec ma recommandation

1. Salutation « Bonjour {prénom} » alignée à gauche sous le titre, et « Bravo, votre compte est créé. » en pastille vert pâle avec coche ? **Recommandé : oui aux deux.** La pastille reprend le rôle « Envoyé » de la fiche 00 : pas de nouveau rôle de teinte pâle.
2. Nombre de points en encre (au lieu du brun) ? **Recommandé : oui.** Le brun `accent-text` sert à l'étoile et aux petits textes d'or ; sur le grand chiffre, l'encre est plus lisible et reprend la maquette. Le disque jaune reste.
3. En attente et série : garder deux tuiles séparées ? **Recommandé : oui, garder.** C'est la structure actuelle ; les mettre dans la carte est un choix de mise en page, pas de style.
4. Bouton « Récompenses » : passer en bouton secondaire (blanc, bordure) au lieu de l'aplat jaune ? **Recommandé : oui.** Un seul aplat fort par action possible à un moment donné (ici « Enregistrer une voix » ; les « Échanger » de `/recompenses` gardent leur aplat, une action par offre, et les états vides du classement gardent leur bouton) ; la charte garde le jaune pour les badges et la progression, pas pour un lien de navigation. Conséquence au code : le ton `accent` de `BigButton` n'a plus d'usage et se retire (plus de dette). L'ombre `md` s'ajoute à « Enregistrer une voix » (bouton écrit à la main, ligne 199), dimensions inchangées ; le commentaire des lignes 194 et 195 parle d'une icône d'écoute qui n'existe plus, à corriger au passage.
5. Classement : une seule carte à lignes séparées par des traits, rang dans un disque (jaune pour le premier), ligne « Vous » en teinte pâle avec la pastille « Vous » ? **Recommandé : oui.** Aujourd'hui chaque ligne est une boîte ; seule la liste devient une carte, titre et segments restent au-dessus. Le disque ne montre jamais plus que « 10e » (top 10, `leaderboard.tsx` ligne 103) ; un rang à 3 chiffres n'existe que dans le texte « Vous : n e », hors disque.
6. Segments du classement : le même traitement que la connexion (fiche 05, question 1) ? **Recommandé : oui.** Deux copies d'un même bouton ne justifient pas encore un composant partagé (règle de trois) ; si un troisième segment apparaît, on l'extrait.
7. États des demandes : « En cours » en pastille jaune pâle, « Reçue » en pastille vert pâle avec coche, « Refusée, points rendus » en crème avec croix rouge, sans bordure ? **Recommandé : oui.** Les trois gardent une icône et un mot ; la bordure du refus est retirée (fond ou bordure, pas les deux).
8. Barre de progression des offres : trait jaune gardé, piste `bg-border-strong` (4,37:1 sur blanc) au lieu du crème presque invisible (1,1:1) ? **Recommandé : oui.** Même traitement que la barre d'étapes de la fiche 05.
9. Sur téléphone, remonter « Enregistrer une voix » juste sous la carte des points, comme la maquette ? **Recommandé : non dans ce lot.** C'est un changement d'ordre (D86 garde la structure) ; à ouvrir comme tâche séparée si l'utilisateur le veut : l'action est aujourd'hui à plus de 800px du haut.
10. Confirmation de déconnexion : « Oui, me déconnecter » en vert au lieu de rouge ? **Recommandé : oui.** Le rouge est réservé aux erreurs et aux états destructifs (charte) ; se déconnecter ne perd rien (le texte le dit). La suppression du compte garde ses deux niveaux en rouge.
11. Bouton « Écouter l'explication » de la maquette : non pris. **Recommandé : ne pas le prendre**, voir la section 5.
12. Icônes de contribution en disques de teinte pâle : non pris. **Recommandé : ne pas les prendre**, voir la section 5.
13. Questions 1 à 5 de la fiche 00 : déjà tranchées par D87.

## 7. Captures (scratchpad, aucune image dans le dépôt)

Dossier : `scratchpad/r6/`. Elles montrent la branche `refonte/integration` de pwa (copie hors dépôt compilée, api simulée, mode Challenger forcé dans la base du navigateur), bureau 1440 de large sur 1500 de haut et téléphone 360 de large sur 1500 de haut pour voir toute la page (profil : bureau 900 de haut, la page tient). La carte « Installer » du navigateur de test apparaît sur certaines captures.

- Maquettes : `maquette-points-bureau.png`, `maquette-points-mobile.png`.
- Points : `pwa-points-<bureau|mobile>-<clair|sombre>-<complet|zero|classement-depuis-le-debut|classement-hors-liste|classement-vide|classement-erreur>.png` ; `pwa-points-mobile-<clair|sombre>-<derniers-connus|hors-ligne-sans-points>.png` ; `pwa-points-petit-clair-complet.png` (320px).
- Récompenses : `pwa-recompenses-<bureau|mobile>-<clair|sombre>-<liste|confirmer|envoyee|vide|erreur|solde-zero>.png`.
- Profil : `pwa-profil-<bureau|mobile>-<clair|sombre>-<complet|modifier|deconnexion|suppression|suppression-2|non-renseigne|hors-ligne>.png`.
