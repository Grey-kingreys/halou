# Déploiement sur Dokploy

Guide pour la personne qui met Koumakaan en ligne pour la première fois. Il décrit trois applications (api, web, pwa) et deux services (PostgreSQL, Redis), derrière Traefik, sans Nginx ni compose. Aucune valeur secrète n'est écrite ici : vous les générez vous-même et vous les saisissez dans Dokploy.

## 1. Prérequis

- Un serveur avec Dokploy installé, et un accès à son interface.
- Un nom de domaine dont vous gérez les DNS, avec trois sous-domaines qui pointent vers l'adresse du serveur : `api.<domaine>`, `admin.<domaine>`, `app.<domaine>`.
- Les trois dépôts `api`, `web` et `pwa` accessibles depuis Dokploy (clé de déploiement ou compte GitHub relié).
- Un fournisseur d'emails (SMTP en port 587 avec STARTTLS) pour les codes de confirmation.
- De quoi générer des secrets : `python -c "import secrets; print(secrets.token_urlsafe(64))"`.

Tout se fait dans un même projet Dokploy, pour que les services se voient par leur nom interne.

## 2. Services PostgreSQL et Redis

1. Créez un service **PostgreSQL** (base `kumakaan`, utilisateur au choix, mot de passe généré). Notez le nom d'hôte interne que Dokploy affiche (par exemple `kumakaan-postgres`) et le port (5432).
2. Créez un service **Redis**. Notez son nom d'hôte interne et le port (6379). Redis partage les quotas entre les processus de l'API.
3. Ne publiez aucun de ces deux ports sur Internet.

## 3. Application api

Créez une application de type **Dockerfile** :

| Réglage | Valeur |
| --- | --- |
| Dépôt | dépôt `api`, branche `main` |
| Dockerfile | `docker/Dockerfile.api` |
| Contexte de build | `.` |
| Port | 8000 |
| Domaine | `api.<domaine>`, HTTPS (certificat automatique) |
| Réplicas | **un seul** |

Pourquoi un seul réplica : les migrations s'appliquent au démarrage, et les voix et médias sont stockés sur un disque local (volumes ci-dessous).

### Volumes nommés

Ajoutez deux volumes, à conserver à chaque redéploiement :

| Volume | Chemin dans le conteneur | Contenu |
| --- | --- | --- |
| `kumakaan-media` | `/app/media` | guides vocaux, noms des langues, images des consignes (public) |
| `kumakaan-recordings` | `/app/storage/recordings` | voix des contributeurs (privées) |

Le conteneur tourne avec l'utilisateur numéro 10001. Si Dokploy crée le volume au nom de root, l'API ne pourra pas écrire : donnez le volume à l'utilisateur 10001 (par exemple, depuis le terminal du serveur, `chown -R 10001:10001` sur le dossier du volume). Ces deux volumes sont à **sauvegarder** (voir section 11).

### Variables obligatoires

Saisissez-les dans l'onglet Environnement de l'application :

| Variable | Valeur attendue |
| --- | --- |
| `ENVIRONMENT` | `production` |
| `DEBUG` | `false` |
| `SECRET_KEY` | un secret aléatoire d'au moins 32 caractères (64 conseillés), jamais celui du dépôt |
| `DATABASE_URL_OVERRIDE` | l'URL interne du service PostgreSQL copiée depuis Dokploy, telle quelle (`postgresql://...`) |
| `REDIS_URL` | `redis://<hôte-interne-redis>:6379/0` |
| `CORS_ORIGINS` | liste JSON des origines du web et de la PWA, voir section 7 |

L'API ajoute elle-même le driver asynchrone (`postgresql+asyncpg://`) : coller l'URL de Dokploy sans la modifier. Si le mot de passe contient `@`, `:`, `/` ou `#`, il doit être encodé dans l'URL ; le plus simple est d'en choisir un sans ces caractères.

Autre possibilité, sans URL : renseigner `POSTGRES_HOST` (nom d'hôte interne), `POSTGRES_PORT` (`5432`), `POSTGRES_USER`, `POSTGRES_PASSWORD` et `POSTGRES_DB` (`kumakaan`). Quand `DATABASE_URL_OVERRIDE` est remplie, ces cinq variables sont ignorées.

Saisir chaque variable sous la forme `NOM=valeur`, sans commentaire en fin de ligne.

En production, l'API refuse de démarrer si `SECRET_KEY` est faible ou par défaut, si le mot de passe de la base (celui de l'URL, ou `POSTGRES_PASSWORD`) est celui du dépôt ou si `DEBUG` est actif. Le message du journal dit laquelle de ces valeurs corriger.

### Variables recommandées

| Variable | Rôle |
| --- | --- |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_STARTTLS`, `SMTP_FROM` | envoi des codes par email (section 8) |
| `METRICS_TOKEN` | jeton qui ouvre `/metrics` à votre supervision (sinon `/metrics` répond 404) |
| `WEB_CONCURRENCY` | nombre de workers (3 par défaut) |
| `LOG_LEVEL` | `INFO` par défaut |
| `CONSENT_VERSION` | à changer quand l'explication vocale du consentement change |

Le journal est déjà en JSON dans l'image (`LOG_JSON=true`).

### À ne PAS définir

Ne définissez **aucune** variable `DEMO_*` (`DEMO_ADMIN_EMAIL`, `DEMO_ADMIN_PASSWORD`) : elles servent à créer un compte de démonstration. Ne lancez **jamais** `scripts/seed_demo.py` en production.

### Sonde de santé

Réglez la sonde sur `GET /api/v1/health/live` (vivacité). `/api/v1/health/ready` vérifie aussi la base : utile pour un contrôle manuel.

### Compte administrateur et langues (automatique)

À chaque démarrage, le conteneur lance `scripts/init_db.py` avant le serveur : il applique les migrations, crée les rôles et les quatre langues manquants, puis le super-administrateur **seulement s'il n'en existe aucun**. Un administrateur existant n'est jamais modifié.

Avant le premier déploiement, ajoutez donc les variables `ADMIN_EMAIL`, `ADMIN_PASSWORD` (12 caractères minimum, sans guillemets) et `ADMIN_NAME`. Sans `ADMIN_PASSWORD` sur une base qui n'a encore aucun administrateur, le conteneur s'arrête avec le message « ADMIN_PASSWORD obligatoire hors développement ». Une fois connecté à la plateforme web, retirez `ADMIN_PASSWORD` des variables : les démarrages suivants n'en ont plus besoin.

La langue Kpelé est créée **inactive** : une langue ne peut être activée que si l'audio de son nom est enregistré. Ajoutez cet audio depuis la plateforme web, puis activez la langue.

Pour relancer le script à la main depuis le terminal du conteneur, se placer d'abord dans `/app` : `cd /app && python scripts/init_db.py`.

## 4. Application web

| Réglage | Valeur |
| --- | --- |
| Dépôt | dépôt `web`, branche `main` |
| Dockerfile | `Dockerfile`, contexte `.` |
| Port | 4101 |
| Domaine | `admin.<domaine>`, HTTPS |

`API_BASE_URL` (par exemple `https://api.<domaine>`) doit être donnée **deux fois, avec la même valeur** : comme **argument de build** (onglet Build-time Arguments) et comme **variable d'environnement**. Le build sert à figer la redirection de `/media`, l'exécution sert aux actions du serveur. Sans l'argument de build, la construction s'arrête avec le message « API_BASE_URL build arg is required ». Si l'adresse de l'API change, il faut reconstruire l'image.

## 5. Application pwa

| Réglage | Valeur |
| --- | --- |
| Dépôt | dépôt `pwa`, branche `main` |
| Dockerfile | `Dockerfile`, contexte `.` |
| Port | 4102 |
| Domaine | `app.<domaine>`, HTTPS **obligatoire** |

`NEXT_PUBLIC_API_BASE_URL` (par exemple `https://api.<domaine>`) est un **argument de build** : la valeur est intégrée au code envoyé au navigateur. La changer demande de reconstruire l'image. Sans elle, la construction s'arrête avec un message clair.

Le navigateur n'accorde l'accès au micro qu'en HTTPS : sans certificat valide sur `app.<domaine>`, les contributeurs ne pourront pas enregistrer leur voix.

## 6. Domaines et TLS

Dans chaque application, onglet Domaines : ajoutez le sous-domaine, activez HTTPS avec le certificat Let's Encrypt, et indiquez le port de l'application (8000, 4101, 4102). Vérifiez que les trois enregistrements DNS pointent bien vers le serveur avant de demander le certificat.

## 7. CORS_ORIGINS

`CORS_ORIGINS` est une **liste JSON** des origines autorisées à appeler l'API, sans barre finale :

```
["https://admin.<domaine>","https://app.<domaine>"]
```

Les guillemets droits et les crochets sont obligatoires. Cette liste sert aussi aux guides vocaux de la PWA : sans l'origine de la PWA, l'écoute hors ligne ne fonctionne pas.

## 8. Emails (SMTP)

Utilisez le port **587 avec STARTTLS** : `SMTP_PORT=587` et `SMTP_STARTTLS=true`. Le port 465 (TLS direct) n'est **pas géré** par l'envoi d'emails actuel. Sans `SMTP_HOST`, l'envoi est désactivé et les contributeurs qui choisissent l'email ne reçoivent pas de code.

## 9. Limites connues

- **SMS non branché** : en production, aucun SMS n'est envoyé. Les contributeurs doivent utiliser l'email pour le mode Challenger tant qu'un fournisseur de SMS n'est pas relié.
- **Adresse IP des visiteurs** : l'API calcule ses quotas à partir de `X-Forwarded-For`. Gunicorn est lancé avec `--forwarded-allow-ips='*'` pour lire cet en-tête derrière Traefik. À vérifier après le déploiement : dans les journaux d'accès, l'adresse affichée doit être celle des visiteurs, pas celle de Traefik. Si l'API n'est joignable que par Traefik, ce réglage est sûr ; sinon, limitez-le à l'adresse de Traefik. L'API retient la première adresse de la liste : vérifiez aussi qu'un visiteur ne peut pas se faire passer pour une autre adresse en envoyant lui-même un en-tête `X-Forwarded-For` (Traefik doit le remplacer, pas le prolonger). Si ce n'est pas le cas, signalez-le à l'équipe de développement avant l'ouverture au public.
- **Un seul réplica** de l'API (volumes locaux).
- La documentation interactive (`/docs`, `/redoc`) et le schéma OpenAPI sont coupés en production.

## 10. Tests de fumée après déploiement

1. `https://api.<domaine>/api/v1/health/live` répond `200`, et `/api/v1/health/ready` aussi.
2. `https://api.<domaine>/metrics` répond `404` sans jeton.
3. `https://admin.<domaine>/login` s'affiche ; connectez-vous avec le compte administrateur créé.
4. Dans la plateforme, créez ou ouvrez une langue, ajoutez l'audio de son nom : il doit s'écouter.
5. `https://app.<domaine>` s'affiche sur un téléphone ; le cadenas HTTPS est présent, le micro est demandé, la langue active apparaît.
6. Faites un enregistrement de test : il arrive dans la liste des voix de la plateforme.
7. Demandez un code par email (mode Challenger) : l'email arrive.
8. Redéployez l'api, puis vérifiez que les audios et les voix de l'étape 4 et 6 sont toujours là (les volumes sont conservés).

## 11. Redéploiement et sauvegardes

- **Redéploiement** : un nouveau déploiement de l'api applique automatiquement les migrations au démarrage. Redéployez web et pwa en gardant les mêmes arguments de build. Ne changez jamais le nom des volumes.
- **Sauvegardes** : voir la section 13 (chaque nuit, 14 jours, Cloudflare R2).
- **Changement de secret** : changer `SECRET_KEY` déconnecte tous les comptes, ce qui est sans danger.

## 12. Déploiement automatique (CI/CD)

Chaque dépôt (`api`, `web`, `pwa`) a un workflow GitHub Actions (`.github/workflows/ci.yml`). À chaque push sur `main`, il vérifie le code (api : ruff, tests SQLite puis PostgreSQL ; web et pwa : types et lint), construit l'image Docker, puis, **seulement si tout passe**, demande à Dokploy de redéployer l'application. Un commit qui casse les contrôles n'est donc jamais déployé.

Mise en place, une fois :

1. **Couper le déploiement automatique propre à Dokploy** dans chaque application (onglet General, option Autodeploy désactivée). Sinon Dokploy déploie dès le push, avant les contrôles, et une deuxième fois après.
2. **Créer une clé d'API Dokploy** : Settings, Profile, API/CLI, Generate. Elle donne accès à tout Dokploy : ne la mettre que dans les secrets GitHub.
3. **Trouver l'identifiant de chaque application** : il apparaît dans l'adresse de la page de l'application dans Dokploy (`.../application/<applicationId>`).
4. **Ajouter les secrets GitHub** (Settings, Secrets and variables, Actions) :
   - au niveau de l'organisation, ou dans chacun des trois dépôts : `DOKPLOY_URL` (adresse du panneau Dokploy, par exemple `https://dokploy.<domaine>`) et `DOKPLOY_API_KEY` ;
   - dans chaque dépôt : `DOKPLOY_APPLICATION_ID`, l'identifiant de **son** application.

Le suivi se fait dans l'onglet Actions de chaque dépôt (job « deploy »), puis dans l'onglet Deployments de l'application sur Dokploy. Si un secret manque, le job s'arrête avec un message qui le nomme.

## 13. Sauvegardes nocturnes vers Cloudflare R2

Trois sauvegardes, chaque nuit, 14 jours gardés : la base PostgreSQL, le volume `kumakaan-recordings` (voix des contributeurs, irremplaçables) et le volume `kumakaan-media` (guides vocaux, images, noms des langues).

1. **Cloudflare R2** : créer un bucket privé (par exemple `kumakaan-backups`), puis un jeton d'API R2 limité à ce bucket avec la permission « Object Read & Write ». Noter l'Access Key ID, la Secret Access Key et l'endpoint `https://<account-id>.r2.cloudflarestorage.com`.
2. **Filet de sécurité côté R2** : dans le bucket, onglet Settings, ajouter une règle de cycle de vie qui supprime les objets de plus de 15 jours. La rétention de Dokploy reste la règle principale ; celle-ci garantit que rien ne s'accumule si la suppression de Dokploy échoue.
3. **Destination Dokploy** : Settings, Destinations, ajouter une destination « S3 Compatible » avec la clé, le secret, le bucket, la région `auto` et l'endpoint R2. Utiliser « Test connection » avant d'enregistrer.
4. **Base PostgreSQL** : service PostgreSQL, onglet Backups, ajouter une sauvegarde : destination R2, base `kumakaan`, préfixe `postgres/`, planification `0 2 * * *` (2 h du matin, heure du serveur), « Keep the latest » à 14.
5. **Volumes** : application api, onglet Volume Backups, une sauvegarde par volume : `kumakaan-recordings` (préfixe `recordings/`, planification `30 2 * * *`) et `kumakaan-media` (préfixe `media/`, planification `45 2 * * *`), destination R2, « Keep latest » à 14. Les volume backups ne fonctionnent qu'avec des volumes nommés, pas avec des dossiers du serveur (bind mounts).
6. **Vérifier** : lancer chaque sauvegarde à la main une première fois (« Run now »), puis contrôler les fichiers dans le bucket R2. Après 15 nuits, vérifier qu'il n'en reste que 14 par préfixe.
7. **Tester la restauration au moins une fois**, sur une base et un volume de test, jamais directement sur la production. Une sauvegarde jamais restaurée n'est pas une sauvegarde.

