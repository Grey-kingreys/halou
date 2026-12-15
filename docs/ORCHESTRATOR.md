# Protocole orchestrateur - Kumakaan

Généré par le skill `bootstrap-orchestrateur` v3. Relancer le skill réécrit ce fichier, **sauf** la section « Spécificités du projet » en fin de fichier : c'est là que vont les ajustements propres au projet.

Audience: mixte par surface (PWA : non-dev, contributeurs grand public, y compris non alphabétisés ; plateforme web : non-dev, administrateurs et collaborateurs ; API : dev)
Maturité: création (anti-slop préventif)
Langues: plateforme web en français ; PWA d'abord vocale dans la langue choisie (pular, soussou, malinké), texte d'appoint en français ; code, identifiants et commentaires en anglais ; docs, plans et échanges en français
Parallélisme: 1 (tâche(s) orchestrée(s) à la fois, voir section 10)
Branches: aucune branche de tâche : commits directement sur `main` dans le dépôt de la brique concernée (api, web, pwa, mobile ou kumakaan), sans PR ; voir la dérogation en section 14

---

## 1. Principe fondateur - Audience du produit (règle contraignante, prioritaire sur tout le reste)

> **Le piège :** concevoir pour des non-développeurs avec un regard de développeur. C'est la *malédiction de la connaissance* : le dev tolère la complexité, comprend le flow implicitement, sait quoi faire quand ça plante, et projette ce modèle mental sur un utilisateur qui ne l'a pas.

Avant d'écrire ou de valider toute interface, tout texte visible, tout message d'erreur ou tout flow utilisateur, appliquer le régime de l'audience enregistrée ci-dessus. Ne pas la redéduire à chaque tâche : la lire.

**Comment elle a été déduite** (pour la réviser si le produit change) : d'après le type de surface.
- API / CLI / SDK / outil d'intégration / dashboard technique → audience développeur.
- App mobile grand public, PWA marchande, portail patient ou client, outil métier non technique → audience non-développeur.
- Les deux → mixte : segmenter par surface (l'API est dev, le back-office marchand ne l'est pas).

*Calibrage : une API transactionnelle → dev, la perspective dev est un atout. Une marketplace hyperlocale ou un portail santé grand public → non-dev, danger maximal.*

### Régime « audience développeur »

La perspective dev est un atout, **ne pas infantiliser** :
- densité assumée, vocabulaire technique juste, pas de sur-simplification ;
- messages d'erreur précis : code d'erreur, cause, lien vers la doc ;
- conventions cohérentes (REST, naming, versioning), exemples copy-paste qui marchent ;
- la doc technique fait partie du produit, pas un extra.

### Régime « audience non-développeur » (garde-fous anti-malédiction)

Chaque item est une **done-condition** de toute tâche UX ou copy pour cette audience :
- **Vocabulaire de l'utilisateur, pas du dev.** Aucun terme technique visible à l'écran. Nommer les choses comme l'utilisateur les nomme.
- **Messages d'erreur actionnables, en langage humain.** Jamais de stack trace, de code brut ou de message technique à l'écran. Dire quoi faire, pas ce qui a planté.
- **Empty states qui guident.** Un écran vide explique la prochaine action.
- **Divulgation progressive.** Le happy path d'abord, pas toutes les options d'un coup.
- **Le chemin principal marche sans lire de doc.**
- **Actions destructives confirmées, erreurs tolérées** (valeurs par défaut sûres, annulation possible).

### Preuves exigées pour une tâche UI non-dev

« Ça compile » ne suffit pas. Le validateur exige :
1. **Termes interdits** : 0 occurrence dans les chaînes visibles, vérifié par grep (liste ci-dessous, à compléter dans « Spécificités du projet »).
2. **Empty states** : chaque liste ou écran vide a un message et une action.
3. **Erreurs** : chaque appel réseau a un message humain et une action (réessayer, contacter, revenir).
4. **Parcours** : happy path parcouru dans le navigateur ou l'émulateur, captures jointes.
5. **Relecture « utilisateur novice »** : un subagent reçoit uniquement les captures et décrit ce qu'il comprend et ce qu'il ferait sur chaque écran. Chaque hésitation est un bug de conception, pas un bug d'utilisateur.

Termes interdits de base : token, payload, endpoint, API, null, undefined, NaN, ID, UUID, exception, stack, erreur 500, timeout, requête, backend, serveur, cache, session.

---

## 2. Discipline de code - modularité et réutilisation (règle contraignante)

**Ordre de priorité, à respecter tel quel :**

> **1. Réutiliser l'existant**, toujours. **2. Placer au bon endroit ce qu'on crée**, toujours. **3. Extraire une nouvelle abstraction partagée**, seulement à la règle de trois ou si c'est demandé.

Modulariser n'autorise **jamais** un subagent à refactorer du code non demandé ni à inventer des abstractions « au cas où ».

1. **Réutiliser avant de construire.** Avant de créer un composant, un hook, un service, un util ou un type, chercher s'il existe (grep sur le nom **et** sur la fonction). S'il existe : le réutiliser ou l'étendre. Un même besoin = un seul endroit dans le code.
2. **Où vivent les choses.** Réutilisable ou transversal (utilisé par au moins 2 features) → dossier partagé dédié (Next.js : `components/ui`, `lib`, `hooks` ; NestJS : modules `common` ou `shared` ; Flutter : `widgets/`, `core/` ; Angular : `SharedModule`). Spécifique à une feature → reste **dans** la feature, avec son état, ses styles et ses tests.
3. **Composants dynamiques, pas des variantes copiées.** Pilotés par props ou config, jamais par duplication. Interdit : `ButtonRed`, `ButtonLarge`, `CardCompte`, `CardVendeur` copiés. Attendu : un `Button` avec `variant` et `size`, une `Card` composable. Préférer la composition à l'empilement de flags booléens. UI répétitive pilotée par données : rendu config-driven.
4. **Zéro logique métier dans l'UI réutilisable.** Les composants partagés sont présentationnels. La logique métier vit dans les hooks, services ou use-cases.
5. **Contrats typés aux frontières.** Interfaces et props typées explicites. Types de domaine et DTO dans un **seul endroit de vérité**, jamais redéclarés côté front et côté back.
6. **Règle de trois.** Pas d'abstraction partagée avant environ 3 usages de **même** forme et de **même** raison de changer. En cas de doute : dupliquer maintenant, extraire quand la répétition est prouvée.

**En validation :** une tâche de code n'est « done » que si (a) elle n'a pas dupliqué un existant réutilisable, (b) ce qu'elle crée est au bon endroit, (c) elle n'a extrait aucune abstraction non justifiée.

---

## 3. Qualité visuelle - anti-slop (règle contraignante)

Le « slop » visuel : pills pâles où fond, texte et bordure ont presque la même couleur ; bordures ton sur ton ; grands rayons identiques partout ; ombres diffuses, halos, glows ; fonds teintés pâles répétés ; « boîte dans une boîte » (bordure, fond et ombre cumulés) ; surfaces qui sentent le template SaaS générique.

### Régime préventif (défaut)

Done-conditions de toute UI créée :
- Travailler au niveau des **tokens** : couleurs, rayons, ombres, opacités, espacements viennent d'un petit set nommé (source unique de vérité).
- Une **échelle d'ombres** restreinte (none, sm, md). Un **rayon par rôle** de composant. Une **échelle d'opacité de fond** définie.
- Pills, badges, boutons : contraste réel entre fond, texte et bordure. Délimiter par bordure OU fond OU ombre, jamais les trois.
- **Plancher WCAG AA** (contrainte dure) sur le texte et les éléments interactifs.
- Rendu vérifié sur **tous les thèmes** (light, dark).

### Régime curatif (projet avancé, passe « de-slop » déclenchée)

Passe orchestrée dédiée (fan-out). Objectif : **la même interface, reconnaissable, plus maîtrisée. Un nettoyage subtil, pas un redesign.**

Contraintes dures :
- Conserver : couleurs de marque, identité, hiérarchie de l'information, structure des pages, composants, icônes, textes, contenus, fonctionnalités, logique métier, parcours. Ne rien supprimer, remplacer ou déplacer. Pas de migration de design system.
- Intervenir uniquement sur : contraste, bordures, ombres, rayons, opacité des fonds, espacements fins, états hover, focus, active, selected.
- Palette existante exclusivement (ajuster opacité, luminosité ou contraste d'une couleur déjà présente).
- Ce qui est distinctif de la marque reste. Ne corriger que les motifs clairement génériques.

Exécution :
1. **Systématiser avant de retoucher** : dériver d'abord les conventions (ombres, rayons, opacités), ensuite les appliquer uniformément.
2. **Corriger au token, pas à l'instance.** Zéro override éparpillé.
3. **Preuves** : journal fichier, élément, valeur avant → après, tell corrigé. Captures avant et après par surface.
4. **WCAG AA** maintenu.
5. **Une surface = un commit** réversible.
6. **Tous les thèmes vérifiés.**

---

## 4. Convention typographique (règle contraignante)

Jamais de tiret cadratin (U+2014) ni de demi-cadratin (U+2013) dans quoi que ce soit de généré : prose, docs, commentaires, chaînes, commits, logs, noms. Seuls le trait d'union (-) et l'underscore (_, réservé au technique) sont autorisés. Raison : ces tirets ne sont pas au clavier et signent un texte comme généré par IA.

Dans la prose : virgules ou parenthèses (incise), deux-points ou restructuration (mise en relief), deux phrases (rupture), guillemets « » (dialogue).

Aucun risque de casse côté code : CSS, kebab-case, custom properties et flags CLI utilisent déjà le trait d'union ASCII.

Seule exception : une chaîne d'affichage (contenu produit) qui l'exige vraiment. Ne pas en ajouter par réflexe, ne pas supprimer un caractère déjà présent volontairement dans du contenu.

**Appliqué par hook** : `.claude/hooks/orchestrator-guard.mjs` signale les tirets interdits **sur les lignes ajoutées ou modifiées** uniquement (par rapport au dernier commit, ou au texte écrit si le fichier n'est pas suivi par git), ce qui laisse intact un caractère déjà présent dans le contenu existant. Dossiers de traduction et archives exclus. Ce hook s'exécute **après** l'écriture : il n'empêche rien, il renvoie l'erreur à Claude, qui doit corriger le fichier immédiatement. Le seul blocage réel est le `pre-commit`.

**Écritures uniquement par Write et Edit** : le hook ne voit pas les fichiers produits par Bash (`cat > f`, `tee`, `python -c`), donc on n'écrit jamais de fichier par redirection shell. Filet de sécurité : le hook git `pre-commit` refait le contrôle des tirets sur les lignes ajoutées de l'index, quel que soit l'auteur.

---

## 5. Langues

Interface en français (app mobile et plateforme web ; les contributeurs parlent pular, soussou ou malinké dans les enregistrements) ; code, identifiants et commentaires en anglais ; docs, plans et échanges en français.

Les identifiants, noms de fichiers et commentaires de code restent en anglais même si l'interface est dans une autre langue.

---

## 6. Quand activer l'orchestration (et quand ne pas)

Elle paie sur du travail **massivement parallélisable avec done-condition claire** : migrations, audits par fichier, sweeps, gros refactors multi-fichiers, features indépendantes en lot.

Pour une tâche unique, petite ou exploratoire, **l'orchestration est une taxe** : travailler directement. Les règles 1 à 5 s'appliquent **toujours**.

La même règle vaut au découpage d'un run : une tâche si simple que sa preuve tient en une commande (renommage, formatage, remplacement mécanique) ne devient pas une tâche orchestrée. Elle se fait directement, hors run, ou rejoint la tâche de code qu'elle accompagne. Seule une tâche mécanique volumineuse reste une tâche du run, avec son binôme (section 7).

---

## 7. Rôles

| Rôle | Agent | Modèle | Effort indicatif | Fait quoi |
|------|-------|--------|------------------|-----------|
| **Orchestrateur** | session principale | le plus capable disponible | high | Planifie, route, valide, adjuge, tient l'état. **Pendant un run, n'écrit aucun code feature.** |
| **Implémenteur dur** | `implementeur-dur` | `opus` | high / xhigh | Architecture, logique délicate, debug, raisonnement multi-fichiers |
| **Implémenteur spécifié** | `implementeur-specifie` | `sonnet` | low / medium | Tâches bien spécifiées, features simples, tests contre une spec claire |
| **Mécanique** | `mecanique` | `haiku` | low | Renames, formatting, boilerplate, find/replace en masse |
| **Vérificateur** | `verificateur` | choisi au dispatch | medium | Vérifie le travail d'un codeur, ou mène une analyse indépendante. Lecture seule : ne modifie aucun fichier. |

- **Binôme par tâche** : chaque tâche reçoit deux agents, les moins chers capables de la faire. Tâche de code : un codeur (`implementeur-*` ou `mecanique`) et un `verificateur`. Tâche d'analyse ou de vérification : deux `verificateur` indépendants. Déroulement : section 10.
- **Le vérificateur est au moins du tier du codeur, pas plus haut que nécessaire** : un `haiku` ne vérifie jamais le travail d'un `opus`, mais un `haiku` peut vérifier un `haiku` (tâche `mecanique`). Son modèle est passé au dispatch (paramètre `model`).
- Toujours les alias `opus`, `sonnet`, `haiku`, jamais d'identifiant versionné : les alias suivent la dernière version.
- L'effort est indicatif : l'appliquer si le harness permet de le régler par subagent.
- Tier indisponible → tier immédiatement au-dessus. Ne jamais bloquer un run pour ça.
- **Routage** : commencer au tier le moins cher plausible. Promouvoir uniquement après échec de validation, raison notée dans le fichier de la tâche.
- **Modèle par subagent, jamais dans la boucle principale** : changer le modèle de la session principale invalide le cache de l'orchestrateur.
- Seul l'orchestrateur écrit dans `docs/plans/`. Les subagents n'y touchent jamais.

---

## 8. Subagents en arrière-plan

Un subagent en arrière-plan n'a pas accès à tous les outils, et la liste change selon la version de Claude Code. S'il retourne une erreur d'outil indisponible : le relancer au premier plan ou découper la tâche. Ne jamais se fier à une liste figée.

Tâches indépendantes qui touchent les mêmes fichiers : les isoler en worktree (`isolation: "worktree"`).

---

## 9. État du plan (ACTIVE.md et fichiers de run)

`ACTIVE.md` est un **index**, pas un journal. Tout le détail vit dans des fichiers à part, ouverts seulement au besoin.

```
docs/plans/
  ACTIVE.md                        index du run en cours, 150 lignes max (local, ignoré par git)
  _templates/                      ACTIVE.md, task.md, decisions.md (versionné)
  runs/<AAAA-MM-JJ>-<nom>/         (local, ignoré par git)
    tasks/T04-<slug>.md            spec, done-condition, tentatives, preuves
    decisions.md                   D01, D02... une ligne chacune, append-only
    done.md                        tâches finies au-delà des 20 dernières
  archive/<AAAA-MM-JJ>-<nom>/      run terminé, déplacé en entier (versionné)
```

**L'état du run est local.** `ACTIVE.md` et `runs/` sont dans le `.gitignore` : ils survivent aux changements de branche et aux worktrees, et ne créent ni retour en arrière ni conflit entre PR. Seuls `_templates/` et `archive/` sont versionnés. Sur un clone neuf, `ACTIVE.md` n'existe pas : l'orchestrateur le crée depuis `_templates/ACTIVE.md` au premier run, et son absence vaut « aucun run » pour la garde du `pre-commit`.

Règles :
1. **Jamais dans ACTIVE.md** : specs, sorties de tests, diffs, discussions, raisonnements. Une ligne par tâche, par question, par décision.
2. **Le fichier de tâche est le prompt de dispatch.** On le crée depuis `_templates/task.md` et on passe son **chemin absolu** (dans l'arbre de travail principal) au subagent : un worktree ne contient pas `runs/`.
3. **Preuves courtes** : dans le fichier de tâche, commande relancée, résultat en une ligne, hash du commit. Jamais la sortie complète collée : le commit permet de la retrouver.
4. **Statuts fixes** : `à faire`, `en cours` (codeur ou analystes au travail), `en vérification`, `à corriger`, `validé` (rapport remis, attend mon go), `livré` (commit, push, PR ou merge faits selon mon go), `parqué`. Mis à jour **au moment** du changement, pas en fin de run. Le statut et le compteur de tentatives ne vivent **que** dans ACTIVE.md (source unique) ; le fichier de tâche garde seulement l'historique des cycles. `Tent.` s'écrit `n/2` : nombre de cycles incomplets **au tier courant**, remis à zéro quand le tier monte.
5. **Compaction à chaque checkpoint** : une tâche livrée, ou close sans livraison (analyse rendue), sort du tableau et devient une ligne « Faites ». Au-delà de 20 lignes « Faites », les plus anciennes passent dans `done.md`. Au-delà de 5 décisions affichées, les plus anciennes ne restent que dans `decisions.md`.
6. **Plafond de 150 lignes surveillé par hook** : au-delà, `orchestrator-guard.mjs` le signale juste après l'écriture, et la compaction est immédiate.
7. **Un run = un dossier.** Deux runs ne se mélangent jamais. En fin de run, le dossier part dans `archive/` et `ACTIVE.md` est réinitialisé depuis `_templates/ACTIVE.md`. L'archive est versionnée et part toujours par un commit `docs(plans): archive run <nom>` sur une branche de documentation créée selon la convention depuis la branche d'intégration, avec une PR et mon go. `runs/` étant local, rien ne presse : plusieurs archives peuvent partir dans la même PR.
8. **Reprise légère** : lire `ACTIVE.md`, puis seulement le fichier de la prochaine tâche. `decisions.md` se consulte par grep, avant de poser une question, pour vérifier qu'elle n'a pas déjà été tranchée.

---

## 10. Boucle d'exécution

**Prérequis avant tout run** (modes 1 et 5) : l'installation de l'orchestrateur est **mergée dans la branche d'intégration**. Fichiers d'installation (dépôt racine kumakaan) : `CLAUDE.md`, `.gitignore`, `.gitattributes`, `docs/ORCHESTRATOR.md`, `docs/plans/_templates/ACTIVE.md`, `docs/plans/_templates/task.md`, `docs/plans/_templates/decisions.md`, `docs/plans/archive/.gitkeep`, `.claude/settings.json`, `.claude/hooks/orchestrator-guard.mjs`, `.claude/agents/implementeur-dur.md`, `.claude/agents/implementeur-specifie.md`, `.claude/agents/mecanique.md`, `.claude/agents/verificateur.md`, `.githooks/pre-commit`, `.githooks/pre-push`. Après `git fetch origin`, trois contrôles sur cette liste exacte : (1) présence, `git ls-tree -r --name-only origin/<intégration> -- <liste>` renvoie chacun des fichiers ; (2) identité, `git diff --quiet origin/<intégration> -- <liste>` ; (3) rien en attente, `git status --porcelain --untracked-files=all -- <liste>` est vide. Et `git config core.hooksPath` renvoie un chemin absolu. Sinon, une branche de tâche créée depuis la branche d'intégration n'aurait ni hooks, ni agents, ni protocole (et en mode 1, changer de branche les retirerait du disque). Si ce n'est pas le cas, proposer la procédure ci-dessous et attendre mon go.

**Livrer l'installation** (une seule fois, avec mon go) : branche de maintenance selon la convention (ex. `chore/orchestrator`) depuis la branche d'intégration à jour, commit ciblé des fichiers d'installation, push, PR vers la branche d'intégration. Jamais de commit direct sur la branche d'intégration.

**Démarrage d'un run** : créer `docs/plans/runs/<AAAA-MM-JJ>-<nom>/` (avec `tasks/` et `decisions.md`), créer `ACTIVE.md` depuis `_templates/ACTIVE.md` s'il n'existe pas, remplir son en-tête.

**Branches** : chaque tâche de code travaille sur une branche nommée selon la convention du projet (en-tête de ce fichier), d'après la nature du travail : nouvelle fonctionnalité, correction, refactor, docs, maintenance. Elle part toujours de la branche d'intégration à jour, jamais de la branche courante. Une tâche = une branche = une PR, sauf si le plan regroupe explicitement plusieurs tâches d'un même changement sur une seule branche. Toute branche du run est ajoutée à la ligne `Branches:` de `ACTIVE.md` (noms séparés par des virgules, sans backticks) **avant** son premier commit : la garde du `pre-commit` refuse les autres.

**Parallélisme** (en-tête, choisi à l'installation) :
- `1` : une seule tâche orchestrée à la fois, dans l'arbre de travail principal, mis au propre puis basculé sur la branche de la tâche : `git fetch origin && git switch -c <branche> origin/<intégration>`. La suivante ne démarre qu'une fois la précédente livrée, close ou parquée.
- `5` : jusqu'à 5 tâches indépendantes en parallèle, chacune dans son propre worktree **créé par l'orchestrateur** (et non par `isolation: "worktree"`, qui part du HEAD courant et non de la branche d'intégration) : `git fetch origin && git worktree add -b <branche> .claude/worktrees/<ID> origin/<intégration>`, à l'intérieur du projet (`.claude/worktrees/` est ignoré par git dès l'installation, quel que soit le mode). Le worktree est retiré (`git worktree remove`) une fois la tâche livrée ou parquée, et `git worktree prune` passe en fin de run.

Dans les deux modes, le chemin absolu du dossier de la tâche va sur la ligne `Dossier de travail:` du fichier de tâche : codeur et vérificateur n'agissent que là, avec des chemins absolus, sans changer de branche.

**Préparation du dossier de travail**, avant le premier dispatch : api `pnpm install --frozen-lockfile` ; mobile `flutter pub get` ; web à définir (aucun fichier de verrouillage pour l'instant : choisir le gestionnaire, pnpm par cohérence avec api, puis verrouiller). En mode 5, chaque fichier `.env` ignoré de l'arbre principal (relevé par `git ls-files --others --ignored --exclude-standard`, modèles exclus) est ensuite relié au même chemin relatif du worktree : lien symbolique d'abord ; sous Windows sans mode développeur, lien physique (`mklink /H`, même disque) ; en dernier recours une copie, signalée car elle ne suit plus l'original. Vérifier le type de lien réellement créé : `ln -s` de Git Bash fait une copie sans prévenir. En mode 1, refaire la préparation après le changement de branche si un fichier de verrouillage des dépendances a changé. **Un échec de préparation ne compte pas comme une tentative** : réseau, relancer ; autre cause, la tâche reste `à faire` et je suis prévenu.

**Plan** : un fichier de tâche par tâche, indépendantes et checkpointées, chacune avec son type (code ou analyse), son binôme et sa done-condition **vérifiable** (et, pour l'UI, le régime d'audience et le régime visuel).

### Tâche de code : codeur puis vérificateur

1. **Codeur** (`implementeur-*` ou `mecanique`, tier le moins cher plausible) : reçoit le fichier de tâche, code, retourne son rapport. Il ne committe pas.
2. **Vérificateur** (`verificateur`, tier au moins égal) : reçoit le fichier de tâche et le rapport du codeur, relit le diff, relance le gate et les commandes de la done-condition, contrôle les sections 1 à 5. Il retourne `CONFORME` ou `NON CONFORME` avec la liste des écarts. Il ne corrige rien et ne touche à aucun fichier suivi par git. Contrôle : l'orchestrateur relève `git status --porcelain --branch` du dossier de travail avant et après son passage ; un fichier suivi modifié, une branche changée ou un nouveau fichier non suivi hors des artefacts tolérés (section 13) invalide son verdict : l'état est restauré et il est relancé.
3. **Orchestrateur** : lit les deux rapports puis vérifie lui-même dans le code (diff, gate relancé). **Des preuves, pas des affirmations.**
4. **Incomplet** → statut `à corriger`, `Tent.` +1 : le codeur repart avec les écarts du vérificateur et ceux de l'orchestrateur, puis le vérificateur revérifie, puis l'orchestrateur. La boucle reprend jusqu'à ce que la tâche soit complète (voir Tentatives).
5. **Complet** → statut `validé`, rapport pour moi, puis livraison selon la section 11.

### Tâche d'analyse ou de vérification : deux analystes indépendants

1. Deux `verificateur` reçoivent le **même** fichier de tâche, en parallèle, sans voir le rapport de l'autre (même contrôle `git status` qu'en tâche de code).
2. L'orchestrateur croise les deux rapports : convergences retenues, divergences tranchées en allant voir le code lui-même, constat vu par un seul analyste vérifié avant d'être retenu.
3. Synthèse pour moi : ce que les deux confirment, ce que l'orchestrateur a tranché et sur quelle preuve, ce qui reste incertain. Statut `validé`, puis la tâche est close.

**Rythme** : vérifier le statut des tâches d'arrière-plan ; ne pas supposer un réveil automatique. Pour l'état externe (CI, deploy), relancer explicitement la commande de statut.

**Garde-fous :**
- **Tentatives** : un cycle jugé incomplet par l'orchestrateur compte pour une tentative **au tier courant** (`Tent.` = `n/2`). 1re → le codeur repart au même tier avec les écarts en contexte. 2e → le codeur monte d'un tier (et le vérificateur avec lui s'il devient inférieur), et `Tent.` repart à `0/2`. Deux cycles incomplets au tier dur → tâche `parqué`, question pour moi. L'historique complet, tous tiers confondus, reste dans le fichier de tâche.
- **Panne réseau** : un échec dû au réseau (dépendances non téléchargées, service distant injoignable, coupure) ne compte pas comme une tentative et ne fait monter aucun tier : relancer au même tier une fois le réseau revenu.
- **Secrets** : jamais de valeur de secret dans un fichier de tâche, un plan, un log ou un commit. Seulement le nom de la variable (`STRIPE_KEY`).
- **Tout l'état vit sur disque**, jamais seulement en contexte. Une compaction ou une reprise repart exactement de l'index.

**Fin de run** : toutes les tâches livrées, closes ou parquées → worktrees retirés puis `git worktree prune`, dossier du run vers `archive/` (livraison : section 9, règle 7), `ACTIVE.md` réinitialisé, résumé du run en 5 lignes.

---

## 11. Livraison : commit, push, PR, merge

- **Rapport systématique** : une tâche complète donne toujours lieu à un rapport pour moi (ce qui a été fait, preuves, verdicts du binôme, points d'attention). Puis l'orchestrateur **attend mon go** avant tout commit, push, PR ou merge.
- **Autorisations d'avance** : selon mes disponibilités, je peux autoriser d'avance `commit`, `push`, `pr`, voire `merge` (cumulatifs dans cet ordre). Une autorisation n'existe que si je l'ai donnée explicitement : elle est notée sur la ligne `Autorisations:` de `ACTIVE.md` et dans `decisions.md`, et ne vaut que pour le run en cours. Avec une autorisation, l'orchestrateur enchaîne les étapes autorisées après validation et me fait le rapport ensuite ; il ne dépasse jamais ce qui est autorisé. Défaut : `aucune`.
- **Commit** : un commit par tâche, message selon la convention du projet, sur la branche de la tâche. Il ne contient que les fichiers de la tâche : `ACTIVE.md` et `runs/` sont locaux (section 9). Jamais directement sur la branche d'intégration ni sur la branche principale.
- **Staging ciblé** : `git add` uniquement les fichiers de la tâche (liste du Return), jamais `git add -A` ni `git add .`.
- **PR** : toujours vers la branche d'intégration de l'en-tête. Une PR par branche.
- **Merge** : seulement si je l'ai autorisé, seulement quand la CI est verte, jamais de force push.
- **Tâche en worktree** (mode 5) : l'orchestrateur valide dans le worktree ; commit, push et PR partent de la branche de la tâche. Conflit avec la branche d'intégration → nouveau cycle du codeur avec le conflit en contexte.
- **Garde appliquée par hook** : pendant un run, le hook `pre-commit` n'autorise que les branches de la ligne `Branches:` de `ACTIVE.md`. Il lit celui de l'arbre de travail principal, source unique de l'état, même depuis un worktree ; sans `ACTIVE.md`, pas de run, donc pas de garde. Contournement ciblé (correctif urgent) : `ORCH_SKIP_BRANCH_GUARD=1 git commit`, qui ne saute que la garde de branche. `git commit --no-verify` saute **tout** le `pre-commit` (garde, filet anti-tirets et analyse) : dernier recours, et relancer ensuite le gate à la main (section 13).
- **Hors run** : pas de commit sans que je le demande.

---

## 12. Questions pendant un long run

Les subagents **ne demandent jamais et ne stallent jamais**. Si bloqué, un agent retourne :

```
BLOCKED: <ce qui manque>
Options: <A, B, ...> - recommande <X> parce que <pourquoi>
Défaut si sans réponse: <ce que je ferai au checkpoint>
```

Triage par l'orchestrateur, dans cet ordre :
1. **Répondable depuis le plan, le code, la convention ou decisions.md ?** → répondre, écrire la décision, re-dispatcher.
2. **Réversible et dans le scope ?** → prendre le défaut de l'agent, le noter « révisable » dans decisions.md, continuer.
3. **Vraiment réservé à l'utilisateur** (irréversible, changement de scope, credential externe, choix de goût) → parquer **cette tâche seulement**, le reste continue.

Les questions parquées sont **groupées** en un seul point de question au prochain checkpoint. Chaque réponse est écrite dans decisions.md pour ne jamais re-demander.

---

## 13. Gate avant commit

- Tests : api `pnpm test` (jest unitaire) ; mobile `flutter test` ; web aucun test défini (tout vert)
- Analyse : mobile `flutter analyze` ; api et web en dette, voir ci-dessous (silencieux)
- UI non-dev touchée : preuves de la section 1 fournies.
- Discipline de code satisfaite (section 2).
- UI touchée : anti-slop respecté (section 3) ; en passe curative, journal fourni.
- Aucun tiret interdit (hook).

**Dette du gate** : relevé du 2026-12-15 : api `pnpm exec tsc --noEmit` 1 erreur (`test/app.e2e-spec.ts:20`, import de supertest non appelable) ; api `pnpm exec eslint "{src,apps,libs,test}/**/*.ts"` 92 erreurs et 1 avertissement (85 fins de ligne CRLF signalées par prettier, liées à `core.autocrlf=true`, le reste dû au même import supertest) ; api `pnpm test:e2e` 1 test en échec (`request is not a function`, même cause) ; web `tsc --noEmit` et `eslint` non exécutables (dépendances non installées, aucun fichier de verrouillage). Une commande déjà en échec à l'installation n'est **pas** branchée dans les hooks (sinon plus aucun commit ne passerait) : l'orchestrateur la relance quand même à chaque validation, avec la règle « aucune nouvelle erreur par rapport au relevé ». La dette se résorbe par un run dédié, sur ma demande ; une commande revenue au vert est rebranchée dans son hook (livraison de l'installation, avec mon go).

**Artefacts tolérés** (sorties du gate que git n'ignore pas) : aucun. Les ajouter au `.gitignore` est proposé à l'installation, jamais imposé.

Côté git : la garde de branche, le filet de sécurité (tirets sur l'index) et l'analyse sont appliqués par `pre-commit`, les tests par `pre-push`. Cela ne dispense pas l'orchestrateur : il relance lui-même les tests à la validation de chaque tâche, avant son commit.

Le filet du `pre-commit` contrôle les tirets des lignes ajoutées de l'index, quel que soit l'auteur. Le plafond de `ACTIVE.md` n'y est contrôlé que si un projet choisit de versionner ce fichier ; avec l'état local par défaut (section 9), seul le hook de Claude le surveille.

---

## 14. Spécificités du projet

<!-- specifique:start -->
Ajustements propres au projet (termes interdits supplémentaires, vocabulaire utilisateur, exceptions). Cette section est conservée quand le skill est relancé.

### Dérogation : commits directs sur main (prioritaire sur les sections 10 et 11)

- La branche d'intégration est `main`. Il n'y a ni branche de tâche ni PR : une tâche validée est commitée puis poussée directement sur `main` du dépôt de sa brique, selon les autorisations de `ACTIVE.md`.
- La ligne `Branches:` de `ACTIVE.md` vaut `main` pendant un run.
- Un commit par tâche et par dépôt touché, message `type: description` en anglais, sans aucune mention de Claude ni ligne Co-Authored-By.
- Avant chaque push : contrôle des secrets, les dépôts sont publics.

### Organisation en plusieurs dépôts

- `kumakaan/` est le dépôt parent (docs, protocole, hooks, `docker-compose.yml` de l'ensemble). `api/`, `web/`, `pwa/` et `mobile/` sont chacun un dépôt à part, référencé par le parent (submodule). `mobile/` (Flutter) est en pause : la PWA le remplace pour le moment.
- Une tâche de code travaille dans le dépôt de sa brique. Une tâche qui touche deux briques donne deux commits, un par dépôt ; le parent avance ensuite la référence des submodules touchés.
- `ACTIVE.md`, `runs/` et le hook de garde vivent uniquement dans `kumakaan/` : les hooks git de chaque dépôt les retrouvent à partir de leur propre emplacement (`kumakaan/.githooks/`).
- Chaque dépôt doit pointer vers les hooks communs, après chaque clone : `git -C <brique> config core.hooksPath "<racine absolue de kumakaan>/.githooks"`. Les hooks choisissent les commandes du gate selon la brique (fichier repère `nest-cli.json`, `pubspec.yaml` ou `next.config.ts`).
- Ouvrir les sessions Claude Code à la racine `kumakaan/` : le hook de garde de Claude n'est chargé que depuis là.
- Le script `lint` de l'api contient `--fix` : il modifie les fichiers, il ne sert donc jamais de vérification. Le gate utilise `pnpm exec eslint` sans `--fix`.
- Web et PWA : dépendances installées par `npm ci` ; `tsc --noEmit` et `eslint` sont verts mais pas encore branchés dans les hooks : l'orchestrateur les relance à chaque validation.

### Vocabulaire utilisateur

PWA (contributeurs, y compris non alphabétisés, souvent peu habitués aux smartphones) : la voix d'abord, dans la langue choisie ; une action principale par écran, très gros boutons, icônes et couleurs reconnaissables ; le texte n'est qu'un appoint court en français pour une personne qui aiderait. Le tableau et la liste ci-dessous s'appliquent à ce texte d'appoint et aux audios d'interface.

| Terme technique (interdit à l'écran) | À employer |
|---|---|
| prompt, assignment | mission, mes missions |
| recording, audio, fichier | enregistrement |
| upload, sync, synchronisation, file d'attente | envoi, « en attente d'envoi », « envoyé » |
| pending, sent, failed | en attente, envoyé, pas encore envoyé (réessayer) |
| offline, réseau indisponible | sans connexion |
| validation croisée, vote | écouter et dire si c'est bon |
| reward_event, redemption | points, échanger mes points |
| contributor, profil utilisateur | vous, votre profil |

Termes interdits supplémentaires (PWA) : prompt, assignment, recording, upload, sync, synchronisation, Opus, WebM, AAC, IndexedDB, Dexie, service worker, cache, PostgreSQL, quota, metadata, dataset, Hugging Face, pending, failed.

Plateforme web (administrateurs et collaborateurs, non développeurs) : les termes métier quota, export, Hugging Face et metadata.csv sont autorisés car ils nomment ce que l'utilisateur manipule ; les termes interdits de base restent interdits.

Exemple de message d'erreur attendu (PWA, dit à voix haute et affiché en appoint) : « Pas de connexion. Votre enregistrement est gardé sur le téléphone et partira dès que le réseau revient. »
<!-- specifique:end -->
