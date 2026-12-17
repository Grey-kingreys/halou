# État du projet et reprise

À lire en premier par toute personne ou IA qui reprend Koumakaan (autre session, autre ordinateur). Mis à jour le 17 décembre 2026 (après la fusion des lots du 16 décembre).

## Lire dans cet ordre

1. `CLAUDE.md` : règles du projet (langues, charte, commits, binômes codeur et vérificateur).
2. Ce fichier : ce qui est en ligne, ce qui attend, ce qui reste à décider.
3. `docs/decisions.md` : toutes les décisions produit et techniques (D01 à D84), avec leur raison. Chercher par mot-clé avant de poser une question ou de changer un comportement ; y ajouter chaque nouvelle décision.
4. `docs/kumakaan-fonctionnalites.md` : la liste des fonctionnalités.
5. `docs/deploiement-dokploy.md` : déploiement, CI/CD, sauvegardes, variables.
6. `docs/ORCHESTRATOR.md` : méthode de travail orchestrée.
7. Dans le dépôt api : `docs/architecture.md`, `docs/donnees-collectees.md`, `docs/integration-application.md`.

`docs/plans/ACTIVE.md` et `docs/plans/runs/` sont volontairement ignorés par git : c'est l'état local de l'ordinateur qui travaille. Sur un autre ordinateur ils n'existent pas ; ce fichier-ci et `docs/decisions.md` en tiennent lieu.

## Ce qui est en ligne

| Service | Adresse | Rôle |
| --- | --- | --- |
| api | https://api.koumakaan.kingreys.fr | FastAPI, PostgreSQL et Redis (services Dokploy) |
| web | https://web.koumakaan.kingreys.fr | back-office des administrateurs et collaborateurs |
| pwa | https://pwa.koumakaan.kingreys.fr | application des contributeurs |

Hébergement : Dokploy (adresse du panneau connue de l'équipe, jamais dans ce dépôt public). Chaque service est une application construite depuis son Dockerfile. Déploiement automatique à chaque push sur `main` de son dépôt, après les contrôles (D66). Emails par Zendou (D68). Sauvegardes chaque nuit vers Cloudflare R2 (D67).

## Dépôts

`kumakaan` (ce dépôt) référence `api`, `web`, `pwa` et `mobile` comme sous-modules. `mobile` (Flutter) est en pause : son travail en cours est sur la branche `chore/architecture`, avec un `.env.example` préparé mais pas commité.

Contributeurs : Grey-kingreys (orchestration et lots), Alhassane62 et H@ssan_GS (modération, tableau de bord, récompenses, boutons compacts, écran de langue). Leurs pull requests arrivent sur `main` en parallèle : toujours fusionner `main` dans une branche avant d'ouvrir ou de mettre à jour une pull request, et vérifier la numérotation des migrations.

## Comment on travaille

- Un lot de fonctionnalités = une branche par dépôt (worktree séparé si plusieurs agents travaillent en même temps), puis une pull request par dépôt, fusionnées ensemble sur le go de l'utilisateur (D76). La pull request de l'api passe avant celles du web et de la pwa qui en dépendent.
- Contrôles avant commit (hooks du dépôt parent, `.githooks`) : api `ruff check` et `ruff format --check` ; web et pwa `tsc` et `eslint`. Avant push : api `pytest`.
- Pendant un lot, `ACTIVE.md` liste les branches autorisées ; sans lui, aucune restriction.
- Les types du web et de la pwa sont générés depuis `api/openapi.json` (`npm run api:types`) ; régénérer `openapi.json` avec `uv run python scripts/export_openapi.py` après tout changement de l'api.
- Migrations : chaîner sur la dernière (`migrations/versions`, dernière à ce jour : 0009, campagnes de collaborateurs).
- Messages de commit en anglais (`feat:`, `fix:`...), sans mention de l'IA ni ligne Co-Authored-By. Aucun tiret cadratin ni demi-cadratin.

## Variables Dokploy à ne pas oublier

Détail : `docs/deploiement-dokploy.md` et les `.env.example` de chaque dépôt.

- api : `ENVIRONMENT=production`, `SECRET_KEY`, `DATABASE_URL_OVERRIDE` (URL PostgreSQL Dokploy telle quelle), `REDIS_URL`, `CORS_ORIGINS` (domaines web et pwa), `ADMIN_EMAIL` / `ADMIN_PASSWORD` / `ADMIN_NAME` (premier démarrage seulement, puis retirer le mot de passe), `ADMIN_WEB_URL` (liens d'invitation), `DEMO_MISSIONS`, SMTP (`SMTP_HOST`, `SMTP_PORT=587`, `SMTP_STARTTLS=true`, `SMTP_FROM` sans guillemets), `METRICS_TOKEN`. Volumes : `/app/media` et `/app/storage/recordings`.
- web : `API_BASE_URL` en argument de construction et en variable.
- pwa : `NEXT_PUBLIC_API_BASE_URL` en argument de construction.
- Saisir chaque variable sous la forme `NOM=valeur`, sans commentaire en fin de ligne ni guillemets.

## En attente de fusion

Rien au 17 décembre : tous les lots du 16 décembre sont sur `main` et déployés (dont récompenses, une mission une seule fois, points en attente, classement complet). Les campagnes de collaborateurs (api #13, web #7, migration 0009) sont arrivées en parallèle.

## Décisions encore ouvertes

- **SMS** : l'inscription par téléphone est simulée, aucun SMS ne part. Brancher un fournisseur, ou cacher l'onglet Téléphone en production.
- **Kpelé** : nom natif « Kpɛlɛ » posé sans validation et couleur `#6A1B9A` hors charte ; il faut l'audio de son nom pour l'activer, et des missions.
- **Audios** : enregistrer dans le back-office les 4 guides de chaque langue (D78) ; les anciens audios ne sont plus joués.
- **Consentement vocal** : l'api sait recevoir un « oui » enregistré, la pwa ne le capture pas encore.
- **CGU** : validation juridique, adresse de contact provisoire.
- **Retrait de consentement d'un compte sur plusieurs téléphones** : le profil reste sur le compte tant qu'un téléphone y est rattaché.
- **Mobile** : commiter ou mettre de côté le travail Flutter de `chore/architecture`.

## Démarrer en local

- api : `uv sync`, PostgreSQL et Redis du `docker-compose.yml` racine, `.env` copié de `.env.example`, `uv run python scripts/init_db.py`, `uv run python scripts/seed_demo.py` (données de démonstration, jamais en production), `uv run uvicorn app.main:app --port 4100`.
- web : `npm ci`, `.env.local` avec `API_BASE_URL`, `npx next dev -p 4101`.
- pwa : `npm ci`, `.env.local` avec `NEXT_PUBLIC_API_BASE_URL`, `npx next dev -p 4102`.
- Mailpit pour les emails locaux : interface sur le port 4125.
- Tests api : `uv run pytest -q` avec `TEST_DATABASE_URL` vers une base SQLite jetable.

## Pièges connus

- Ne jamais choisir le port 4190 pour une api de test : il fait partie des ports bloqués par `fetch` (erreur « bad port »).
- Un serveur Next.js de test lancé depuis un worktree a besoin d'une vraie copie de `node_modules` (robocopy) : avec un lien (junction), Turbopack ne trouve pas Next.js, et webpack ne charge pas le style.
- Le dépôt api a une branche `dev` très en retard : on ne s'en sert pas, tout passe par `main`.
- Le terminal Dokploy d'un conteneur s'ouvre dans `/` : faire `cd /app` avant une commande.
