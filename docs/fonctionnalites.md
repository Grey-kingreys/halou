# App de collecte vocale : fonctionnalités

Hackathon Orange Digital Center, Ratoma Cyber, décembre 2026.

Ce document liste uniquement les fonctionnalités, pour poser les bases de l'architecture et du plan de travail. Chaque fonctionnalité porte un identifiant et un niveau.

- **Socle** : indispensable à la démo.
- **Bonus** : à faire seulement si le socle tourne mercredi à midi.
- **Maquette** : montrée au pitch sans être développée.

Trois briques partagent les mêmes données.

| Brique | Technologie | Utilisateurs |
|---|---|---|
| App mobile | Flutter, SQLite (drift) | Contributeurs |
| Plateforme web | Next.js | Administrateurs et collaborateurs |
| API | NestJS, PostgreSQL, stockage des fichiers audio | Les deux fronts |

---

## 1. App mobile Flutter (contributeurs)

### Profil et consentement

- **MOB-01 Choix du profil (Socle).** Le contributeur choisit sa langue (pular, soussou ou malinké), sa région, sa tranche d'âge et son genre.
- **MOB-02 Consentement (Socle).** Il accepte l'usage de sa voix. L'app enregistre la version du consentement et sa date.
- **MOB-03 Identifiant local (Socle).** L'app génère un identifiant de contributeur sur le téléphone, sans besoin de réseau.

### Missions et enregistrement

- **MOB-04 Liste des missions (Socle).** L'app affiche les missions du lot reçu : une phrase en français ou une image à décrire.
- **MOB-05 Enregistrement (Socle).** Le contributeur parle dans sa langue, réécoute et recommence si besoin.
- **MOB-06 Contrôle sur place (Socle).** L'app écarte un enregistrement trop court, trop long ou trop faible avant de le garder.

### Hors connexion

- **MOB-07 Lot de missions hors connexion (Socle).** Le téléphone télécharge un lot de missions et tout fonctionne sans réseau.
- **MOB-08 File d'envoi (Socle).** Les enregistrements, compressés en Opus, partent dans une file d'attente envoyée quand la connexion revient.
- **MOB-09 Suivi des envois (Socle).** L'écran « Mes enregistrements » montre le statut de chacun : local, en attente, envoyé ou en échec.
- **MOB-10 Envoi sans doublon (Socle).** Chaque enregistrement porte un UUID créé sur le téléphone, pour qu'un envoi coupé puis relancé ne crée pas de doublon.

### Validation croisée

- **MOB-11 Écoute et vote (Socle).** Un locuteur de la même langue écoute un enregistrement d'une autre personne et vote pour ou contre.
- **MOB-12 Motif de rejet (Socle).** Un vote contre précise un motif : bruit, mauvaise phrase ou enregistrement coupé.

### Récompenses

- **MOB-13 Points (Socle).** Un enregistrement validé rapporte 10 points et une validation faite en rapporte 2.
- **MOB-14 Bonus de série (Socle).** Une série de jours consécutifs donne des points en plus.
- **MOB-15 Points en attente (Socle).** Hors connexion, les points s'affichent « en attente » jusqu'à leur confirmation par le serveur.
- **MOB-16 Niveaux et classement par langue (Bonus).** Le contributeur monte de niveau et voit son rang dans sa langue.
- **MOB-17 Catalogue d'échange (Bonus).** Les points s'échangent contre du crédit ou un forfait. En démo, l'échange est simulé, et le numéro de téléphone n'est demandé qu'à ce moment.

### Écrans

L'app compte six écrans : accueil et consentement, missions, enregistrement, mes enregistrements, validation et récompenses.

---

## 2. Plateforme web Next.js (administrateurs et collaborateurs)

- **WEB-01 Connexion à deux rôles (Socle).** Un rôle administrateur et un rôle collaborateur, chacun avec ses pages.
- **WEB-02 Statistiques (Socle).** Les heures collectées et validées par langue, région, genre et âge.
- **WEB-03 Gestion des missions (Socle).** Créer une mission, importer des phrases et des images, fixer un quota de voix.
- **WEB-04 Export Hugging Face (Socle).** Télécharger les audios validés avec un fichier metadata.csv.
- **WEB-05 Modération et fraude (Bonus).** Voir les enregistrements signalés, les comptes suspects et les validateurs qui se valident entre eux.
- **WEB-06 Gestion du catalogue de récompenses (Bonus).** Créer et modifier les offres d'échange.
- **WEB-07 Espace collaborateur (Maquette).** Un labo, une ONG ou un opérateur écoute des échantillons et lance une campagne payée, par exemple « 50 heures de soussou sur la santé ». Le budget de la campagne finance les récompenses.

---

## 3. API NestJS (règles métier)

### Distribution des missions

- **API-01 Quota par mission (Socle).** Chaque mission vise un nombre de voix par langue (5 en démo), puis sort du circuit.
- **API-02 Pas de répétition (Socle).** Une même personne ne reçoit jamais deux fois la même mission.
- **API-03 Lots réservés (Socle).** Un lot de 10 missions est réservé au contributeur pendant 48 heures. S'il n'est pas rendu à temps, les missions repartent dans le circuit.
- **API-04 Priorité aux trous (Socle).** Le serveur distribue d'abord les missions, langues, régions ou genres les moins couverts.
- **API-05 Missions renouvelables (Socle).** Les missions viennent de phrases par thème (santé, marché, transport, agriculture) et d'images à décrire.

### Réception et validation

- **API-06 Réception des enregistrements (Socle).** Upload idempotent grâce à l'UUID du téléphone, puis stockage du fichier audio.
- **API-07 Synchronisation (Socle).** Réception des profils, enregistrements et votes faits hors connexion.
- **API-08 Règle de validation (Socle).** Un enregistrement est validé à deux votes positifs en démo.

### Récompenses

- **API-09 Crédit des points (Socle).** Les points ne sont crédités qu'une fois l'enregistrement validé, pour que personne ne gagne en envoyant du bruit.
- **API-10 Échanges (Bonus).** Enregistrement des demandes d'échange de points, simulées en démo.

### Plateforme

- **API-11 Authentification des rôles (Socle).** Accès administrateur et collaborateur.
- **API-12 Statistiques et export (Socle).** Calcul des statistiques et génération de l'export Hugging Face.
- **API-13 Campagnes (Maquette).** Création et suivi des campagnes des collaborateurs.

---

## 4. Données (pour l'architecture)

Les tables sont les mêmes sur le téléphone (SQLite avec drift) et sur le serveur (PostgreSQL), sauf les deux dernières qui restent sur le serveur.

| Table | Rôle |
|---|---|
| contributor | Profil du contributeur et consentement |
| prompt | Mission : texte ou image, thème, quota, compteur, statut |
| assignment | Mission réservée à un contributeur, avec fin de réservation |
| recording | Enregistrement : UUID, mission, langue, fichier, durée, niveau sonore, statut d'envoi, essais |
| validation | Vote sur un enregistrement, avec motif de rejet |
| reward_event | Points gagnés, en attente ou confirmés |
| redemption | Échanges de points |
| admin_user | Comptes de la plateforme web (serveur seulement) |
| campaign | Campagnes des collaborateurs (serveur seulement) |
