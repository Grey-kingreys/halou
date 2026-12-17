# KOUMAKAAN, la voix de nos langues : fonctionnalités

Hackathon Orange Digital Center, Ratoma Cyber, décembre 2026. KOUMAKAAN est le nom du prototype.

Ce document pose les bases de l'architecture et du plan. Il reprend toutes les fonctionnalités déjà définies et ajoute une expérience pensée d'abord pour les personnes non alphabétisées.

Chaque fonctionnalité porte un identifiant et un niveau.

- **Socle** : indispensable à la démo.
- **Bonus** : à faire seulement si le socle tourne mercredi à midi.
- **Maquette** : montrée au pitch sans être développée.

**Choix technique.** Pour le moment, l'app est une PWA Next.js et non une app mobile native. Elle s'ouvre dans le navigateur du téléphone, s'installe sur l'écran d'accueil et fonctionne hors connexion grâce à un service worker et au stockage IndexedDB. L'API est en NestJS avec PostgreSQL, et la plateforme web des administrateurs et collaborateurs est aussi en Next.js.

---

## 1. Principes de conception

L'app n'est pas une application classique traduite en pular, soussou, malinké et kpelé. Elle doit fonctionner même si la personne ne sait ni lire ni écrire, ne connaît pas les smartphones, n'utilise pas de clavier, ne parle pas français et vit dans une zone où Internet est faible ou absent.

1. **Tout peut être entendu.** Les instructions, les explications et les confirmations sont vocales, dans la langue choisie.
2. **De très gros boutons.** Une seule action principale par écran, avec des icônes et des couleurs faciles à reconnaître.
3. **La voix avant le texte.** Aucun formulaire écrit n'est obligatoire pour participer. Le texte reste présent en petit, pour une personne qui aiderait.
4. **Hors connexion.** Les enregistrements sont gardés sur le téléphone et envoyés dès que le réseau revient.
5. **Toutes les générations.** Jeunes, adultes, personnes âgées, hommes et femmes, toutes les régions et toutes les façons de parler.
6. **Aucune compétence technique.** La personne participe dès sa première utilisation, sans explication extérieure.

---

## 2. Deux parcours

| | Parcours simple | Mode Challenger |
|---|---|---|
| Pour qui | Toute personne, y compris non alphabétisée | Une personne qui veut aller plus loin |
| Compte | Aucun | Compte créé avec son numéro de téléphone ou son adresse email |
| Accès | Langue, consentement, missions, validation | Tout le parcours simple, plus les récompenses, la série, les niveaux, le classement et le catalogue |
| Entrée | Écran d'accueil | Bouton « Challenger » en haut de l'écran |

Les contributions faites sans compte sont gardées. Quand la personne passe en mode Challenger, elles sont rattachées à son compte et ses points en attente lui sont crédités. C'est ce qui la pousse à créer un compte.

---

## 3. Parcours simple (sans compte)

- **SIM-01 Accueil vocal (Socle).** Quatre très gros boutons de couleur (pular, soussou, malinké, kpelé) s'allument à tour de rôle. Chacun prononce son nom dans sa langue au moment où il s'allume (« Pular », « Sosso », « Maninka »), en boucle. Un appui choisit la langue.
- **SIM-02 Consentement vocal (Socle).** Après le choix de la langue, l'app explique le consentement à voix haute dans cette langue. Un gros bouton vert accepte, un gros bouton rouge refuse. Le bouton vert peut aussi répéter l'explication par un appui long. L'app garde la version du consentement entendue et sa date.
- **SIM-03 Consentement dit à voix haute (Bonus).** La personne dit « oui » dans sa langue, et cet enregistrement sert de preuve du consentement.
- **SIM-04 Identifiant anonyme (Socle).** L'app crée un identifiant sur le téléphone, sans nom, sans numéro et sans réseau.
- **SIM-05 Missions sans lecture (Socle).** Chaque mission est une image et une consigne audio dans la langue choisie, par exemple « Dites ce que vous voyez » ou « Répétez cette phrase ». Il n'y a rien à lire.
- **SIM-06 Bouton micro unique (Socle).** Un seul gros bouton micro. Un appui commence l'enregistrement, un second appui l'arrête. L'app fait réécouter l'enregistrement automatiquement.
- **SIM-07 Garder ou recommencer (Socle).** Deux gros boutons avec icônes, une coche pour garder et une flèche pour recommencer, chacun annoncé à la voix.
- **SIM-08 Confirmations sonores (Socle).** Chaque action est confirmée par un son et une phrase dans la langue, par exemple « Merci, c'est enregistré ».
- **SIM-09 Écouter et juger (Socle).** La personne écoute la voix de quelqu'un d'autre dans sa langue et répond avec deux gros pouces, vers le haut ou vers le bas. La validation devient accessible sans lire. L'écran montre la mission de la voix (image, texte). Réservé aux comptes Challenger ; chaque voix n'est jugée qu'une fois par personne (D71, D81, D82).
- **SIM-10 Profil par pictogrammes (Bonus).** Deux questions facultatives posées à la voix, la tranche d'âge et le genre, auxquelles on répond en touchant des pictogrammes. La personne peut passer.

---

## 4. Mode Challenger (avec compte)

- **CHA-01 Bouton Challenger (Socle).** Un bouton visible en haut de chaque écran invite à « relever le défi ». Un appui explique à la voix ce que le compte apporte.
- **CHA-02 Création de compte par téléphone ou par email (Socle).** Par défaut, la personne tape son numéro sur un gros clavier de chiffres guidé à la voix. Elle peut aussi choisir de s'inscrire avec son adresse email. Dans les deux cas, un code de confirmation lui est envoyé, par SMS ou par email. En démo, le code par SMS est simulé.
- **CHA-03 Rattachement des contributions (Socle).** Les enregistrements et votes faits sans compte sont rattachés au nouveau compte, et les points en attente sont crédités.
- **CHA-04 Profil complet (Socle).** Un nouveau compte donne son nom, sa tranche d'âge, son genre et sa région, en quatre étapes courtes avec de grands boutons à pictogrammes. Le profil suit la personne sur ses autres téléphones et se modifie dans « Mon profil » (D75, D79).
- **CHA-05 Points (Socle).** Un enregistrement validé rapporte 10 points et une validation faite en rapporte 2. Les points ne sont crédités qu'à la validation, pour que personne ne gagne en envoyant du bruit.
- **CHA-06 Série de jours (Socle).** Plusieurs jours consécutifs donnent des points en plus, annoncés à la voix.
- **CHA-07 Points en attente (Socle).** Les points possibles s'affichent « en attente » jusqu'à la décision : 10 par voix envoyée pas encore tranchée, 2 par vote « oui » pas encore tranché (D83).
- **CHA-08 Classement (Bonus).** Dans « Mes points », un classement toutes langues, « Cette semaine » et « Depuis le début », avec le prénom et l'initiale de chacun ; tous les comptes y figurent, même à 0 point, et seuls les points gagnés comptent (D80). Les niveaux ne sont pas faits.
- **CHA-09 Récompenses (Bonus).** Un compte échange ses points contre des offres (crédit, internet...) et suit ses demandes : en cours, reçue, refusée avec points rendus (D84).
- **CHA-09 Catalogue d'échange (Bonus).** Les points s'échangent contre du crédit ou un forfait, présentés en images. En démo, l'échange est simulé.

---

## 5. Fonctions de la PWA communes aux deux parcours

- **MOB-01 Lot de missions hors connexion (Socle).** Le téléphone télécharge un lot de missions, avec leurs images et leurs consignes audio. Le service worker garde les fichiers en cache et IndexedDB garde les données, pour que tout fonctionne sans réseau.
- **MOB-02 Contrôle sur place (Socle).** L'app écarte un enregistrement trop court, trop long ou trop faible, et le dit à voix haute.
- **MOB-03 File d'envoi (Socle).** Les enregistrements sont faits avec l'API MediaRecorder du navigateur, en Opus (WebM) sur Chrome Android et en AAC sur Safari iPhone. Ils sont rangés dans une file d'attente dans IndexedDB, envoyée dès que la connexion revient.
- **MOB-04 Suivi des envois (Socle).** Une icône simple montre si chaque enregistrement est sur le téléphone, en attente ou envoyé.
- **MOB-05 Envoi sans doublon (Socle).** Chaque enregistrement porte un UUID créé sur le téléphone, pour qu'un envoi coupé puis relancé ne crée pas de doublon.
- **MOB-06 Audios d'interface en cache (Socle).** Toutes les phrases de l'interface sont des fichiers audio dans les quatre langues, mis en cache par le service worker dès la première visite pour fonctionner hors connexion.
- **MOB-07 Installation sur l'écran d'accueil (Socle).** La PWA s'installe depuis le navigateur avec son icône et s'ouvre en plein écran, comme une app. Une carte « Installer / Plus tard » l'invite quand le navigateur permet l'installation directe, sans instructions ni voix (D77).
- **MOB-08 Autorisation du micro guidée (Socle).** Juste avant que le navigateur demande l'accès au micro, l'app explique à la voix qu'il faut appuyer sur le bouton « Autoriser », puisque cette fenêtre du navigateur est écrite.

---

## 6. Plateforme web Next.js (administrateurs et collaborateurs)

- **WEB-01 Connexion à deux rôles (Socle).** Un rôle administrateur et un rôle collaborateur. Un compte est créé sans mot de passe : la personne reçoit un lien d'invitation par email et choisit le sien (D72).
- **WEB-02 Statistiques (Socle).** Les heures collectées et validées par langue, région, genre, âge et parcours (simple ou Challenger).
- **WEB-03 Gestion des missions (Socle).** Créer une mission avec une image et sa consigne audio dans chaque langue, et fixer un quota de voix.
- **WEB-04 Données et export Hugging Face (Socle).** La page « Données » montre les voix dans un tableau filtrable et exporte les filtres en cours en CSV ou en ZIP avec les audios et un fichier metadata.csv (D73).
- **WEB-05 Modération et fraude (Bonus).** Voir les enregistrements signalés, les comptes suspects et les validateurs qui se valident entre eux.
- **WEB-06 Gestion du catalogue de récompenses (Bonus).** Créer et modifier les offres d'échange.
- **WEB-07 Espace collaborateur (Maquette).** Un labo, une ONG ou un opérateur écoute des échantillons et lance une campagne payée, par exemple « 50 heures de soussou sur la santé ». Le budget de la campagne finance les récompenses.

---

## 7. API NestJS (règles métier)

### Distribution des missions

- **API-01 Quota par mission (Socle).** Chaque mission vise un nombre de voix par langue (5 en démo), puis sort du circuit.
- **API-02 Pas de répétition (Socle).** Un même contributeur, anonyme ou Challenger, ne reçoit jamais deux fois la même mission.
- **API-03 Lots réservés (Socle).** Un lot de 10 missions est réservé au contributeur pendant 48 heures. S'il n'est pas rendu à temps, les missions repartent dans le circuit.
- **API-04 Priorité aux trous (Socle).** Le serveur distribue d'abord les missions, langues, régions ou genres les moins couverts.
- **API-05 Missions renouvelables (Socle).** Les missions viennent d'images à décrire et de phrases par thème (santé, marché, transport, agriculture).

### Réception et validation

- **API-06 Réception des enregistrements (Socle).** Upload idempotent grâce à l'UUID du téléphone, puis stockage du fichier audio.
- **API-07 Synchronisation (Socle).** Réception des profils, enregistrements et votes faits hors connexion.
- **API-08 Règle de validation (Socle).** Un enregistrement est validé quand 3 personnes différentes l'ont jugé correct ; il entre alors dans le jeu de données.

### Comptes et récompenses

- **API-09 Comptes Challenger (Socle).** Création du compte par numéro de téléphone ou par adresse email, avec envoi d'un code de confirmation (SMS simulé en démo).
- **API-10 Fusion anonyme vers Challenger (Socle).** Rattachement des contributions de l'identifiant anonyme au compte, et crédit des points en attente.
- **API-11 Crédit des points (Socle).** Les points ne sont crédités qu'une fois l'enregistrement validé.
- **API-12 Échanges (Bonus).** Enregistrement des demandes d'échange de points, simulées en démo.

### Plateforme

- **API-13 Authentification de la plateforme (Socle).** Accès administrateur et collaborateur.
- **API-14 Statistiques et export (Socle).** Calcul des statistiques et génération de l'export Hugging Face.
- **API-15 Campagnes (Maquette).** Création et suivi des campagnes des collaborateurs.

---

## 8. Données

Les tables sont les mêmes dans le navigateur du téléphone (IndexedDB, par exemple avec Dexie) et sur le serveur (PostgreSQL), sauf les deux dernières qui restent sur le serveur.

| Table | Rôle |
|---|---|
| contributor | Identifiant anonyme, mode (simple ou Challenger), numéro de téléphone ou adresse email pour le mode Challenger seulement, langue, profil, version et date du consentement, preuve audio éventuelle |
| prompt | Mission : image, consigne audio par langue, thème, quota, compteur, statut |
| assignment | Mission réservée à un contributeur, avec fin de réservation |
| recording | Enregistrement : UUID, mission, langue, fichier, durée, niveau sonore, statut d'envoi, essais |
| validation | Vote sur un enregistrement, avec motif de rejet |
| reward_event | Points gagnés, en attente ou confirmés |
| redemption | Échanges de points |
| admin_user | Comptes de la plateforme web (serveur seulement) |
| campaign | Campagnes des collaborateurs (serveur seulement) |

---

## 9. Écrans de l'app

1. **Accueil vocal.** Les trois boutons de langue qui s'allument et parlent, avec le bouton Challenger en haut.
2. **Consentement.** L'explication vocale et les boutons vert et rouge.
3. **Mission.** L'image, la consigne audio et le gros bouton micro.
4. **Réécoute.** Les boutons garder et recommencer.
5. **Écouter et juger.** La voix d'une autre personne et les deux pouces.
6. **Challenger.** Le clavier de chiffres ou le champ email, puis les points, la série et, en bonus, le classement et le catalogue.

---

## 10. Audios à enregistrer avant de coder

Le parcours simple ne marche que si les audios existent. Il faut un locuteur de chaque langue pour enregistrer environ vingt phrases d'interface, par exemple le nom de la langue, le message de bienvenue, l'explication du consentement, « Appuyez pour parler », « Écoutez votre voix », « Gardez ou recommencez », « Merci, c'est enregistré », « Pas de réseau, on enverra plus tard », « Écoutez cette voix, est-elle correcte ? » et l'invitation Challenger.

Il faut aussi enregistrer les consignes des 30 missions de démo dans les quatre langues. C'est la première tâche de l'équipe chargée des voix.
