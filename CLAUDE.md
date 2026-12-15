# Kumakaan

App de collecte vocale (pular, soussou, malinké) : PWA Next.js pour les contributeurs, pensée d'abord pour les personnes non alphabétisées (parcours simple sans compte, mode Challenger avec compte), plateforme web Next.js pour les administrateurs et collaborateurs, API NestJS. Fonctionnalités : docs/kumakaan-fonctionnalites.md.

`kumakaan/` est le dépôt parent ; `api/`, `web/`, `pwa/` et `mobile/` sont des dépôts séparés qu'il référence (submodules). `mobile/` (Flutter) est en pause : la PWA le remplace pour le moment.

<!-- orchestrator:start v3 -->
## Règles du projet et orchestrateur

Audience: mixte par surface (PWA : non-dev, contributeurs grand public, y compris non alphabétisés ; plateforme web : non-dev, administrateurs et collaborateurs ; API : dev)
Maturité: création (anti-slop préventif)
Langues: plateforme web en français ; PWA d'abord vocale dans la langue choisie (pular, soussou, malinké), texte d'appoint en français ; code, identifiants et commentaires en anglais ; docs, plans et échanges en français
Parallélisme: 1 ; commits directement sur `main` dans le dépôt de la brique concernée (api, web, pwa, mobile ou kumakaan), sans branche de tâche ni PR ; messages de commit type: description (feat, fix, refactor, chore, docs, test), en anglais
Gate: mobile `flutter analyze` (pre-commit) ; api `pnpm test` (jest unitaire) ; mobile `flutter test` (pre-push) ; api, web et pwa : `tsc` et `eslint` relancés par l'orchestrateur à chaque validation, pas encore branchés dans les hooks (section 13)

Règles contraignantes, détail dans docs/ORCHESTRATOR.md :
- **Audience** (prioritaire) : avant toute UI, tout texte visible ou message d'erreur, appliquer le régime de l'audience ci-dessus (section 1). Non-dev : vocabulaire utilisateur, erreurs humaines et actionnables, empty states qui guident, preuves exigées.
- **Code** : réutiliser l'existant > ranger au bon endroit > n'abstraire qu'à la règle de trois. Jamais de refactor non demandé.
- **Visuel** : tokens, échelles restreintes, pas de « boîte dans une boîte », WCAG AA, tous les thèmes.
- **Typographie** : jamais de tiret cadratin ni demi-cadratin (hook actif).
- **Langues** : code, identifiants et commentaires en anglais.
- **Multi-tâches** : lire docs/plans/ACTIVE.md d'abord s'il existe (état local, non versionné), puis seulement le fichier de la prochaine tâche. Tâche unique ou petite : travailler directement.
- **Binôme** : chaque tâche orchestrée reçoit deux agents, les moins chers capables. Code : un codeur puis un vérificateur. Analyse : deux analystes indépendants. L'orchestrateur vérifie lui-même avant de conclure.
- **Livraison** : tâche complète → rapport, puis attente de mon go pour commit et push sur `main`, sauf autorisation notée dans ACTIVE.md. Hors run, jamais de commit sans demande.
<!-- orchestrator:end -->
