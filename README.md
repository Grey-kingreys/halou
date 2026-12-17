# Koumakaan

Collecte vocale en pular, soussou, malinké et kpelé : API FastAPI, plateforme web Next.js, application des contributeurs (PWA) et application mobile Flutter (en pause). Fonctionnalités : `docs/fonctionnalites.md`.

## Prérequis

- Git
- Docker Desktop (ou Docker Engine avec le plugin Compose)

## Récupérer le projet

`api/`, `web/`, `pwa/` et `mobile/` sont des dépôts séparés référencés par celui-ci.

```sh
git clone --recursive <url-du-depot>
cd <dossier-du-depot>
git config core.hooksPath .githooks
```

## Lancer tous les services

```sh
cp .env.example .env
docker compose up -d --build
```

Le fichier `.env` n'est pas versionné. Les valeurs de `.env.example` sont des valeurs de développement local : ne les réutilisez pas ailleurs. Les migrations de la base sont appliquées automatiquement au démarrage de l'API.

| Service | URL |
| --- | --- |
| API (santé) | http://localhost:4100/api/v1/health/live |
| API (documentation Swagger) | http://localhost:4100/docs |
| Plateforme web | http://localhost:4101/login |
| PWA des contributeurs | http://localhost:4102 |
| Mailpit (interface) | http://localhost:4125 |
| Mailpit (SMTP) | localhost:4126 |
| PostgreSQL | localhost:4132 |
| Redis | localhost:4179 |

Si un port est déjà pris sur votre machine, changez-le dans `.env` (variables `*_HOST_PORT`). Si vous changez le port de l'API, mettez aussi à jour `PUBLIC_API_BASE_URL`, puis relancez avec `--build` (la PWA l'intègre à sa construction).

## Mise en production

Déploiement sur Dokploy (api, web, pwa derrière Traefik) : [docs/deploiement-dokploy.md](docs/deploiement-dokploy.md).

État du projet, travaux en attente, décisions ouvertes et reprise sur un autre ordinateur : [docs/etat-du-projet.md](docs/etat-du-projet.md).

## Initialisation et données de démonstration

À lancer une fois les services démarrés (jamais automatique, relançable sans doublon) :

```sh
docker compose exec api python scripts/init_db.py     # rôles, 4 langues, super-administrateur
docker compose exec api python scripts/seed_demo.py   # consignes de démo et compte de démo
```

Le super-administrateur utilise `ADMIN_EMAIL` et `ADMIN_PASSWORD` du `.env`, le compte de démo `DEMO_ADMIN_EMAIL` et `DEMO_ADMIN_PASSWORD`.

## Arrêter

```sh
docker compose down
```

Les données (base, fichiers, voix) sont conservées dans des volumes. Pour les effacer aussi : `docker compose down -v`.

## Développer l'API sans conteneur pour l'API

`api/compose.dev.yml` ne lance que PostgreSQL et Redis pour une API démarrée sur la machine (voir `api/README.md`). Pour tout lancer, utilisez le fichier à la racine.
