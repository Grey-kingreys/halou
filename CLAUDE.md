# Kumakaan

App de collecte vocale (pular, soussou, malinké) : app mobile Flutter pour les contributeurs, plateforme web Next.js pour les administrateurs et collaborateurs, API NestJS. Fonctionnalités : docs/fonctionnalites.md.

`kumakaan/` est le dépôt parent ; `api/`, `web/` et `mobile/` sont des dépôts séparés qu'il référence.

<!-- orchestrator:start v3 -->
## Règles du projet et orchestrateur

Audience: mixte par surface (app mobile : non-dev, contributeurs grand public ; plateforme web : non-dev, administrateurs et collaborateurs ; API : dev)
Maturité: création (anti-slop préventif)
Langues: interface en français (app mobile et plateforme web ; les contributeurs parlent pular, soussou ou malinké dans les enregistrements) ; code, identifiants et commentaires en anglais ; docs, plans et échanges en français
Parallélisme: 1 ; branches : type/scope (feat, fix, refactor, chore, docs, test), en anglais et en minuscules, dans le dépôt de la brique concernée (api, web, mobile ou kumakaan), depuis dev à jour, PR vers `dev`
Gate: mobile `flutter analyze` ; api et web en dette, voir section 13 (pre-commit) ; api `pnpm test` (jest unitaire) ; mobile `flutter test` ; web aucun test défini (pre-push)

Règles contraignantes, détail dans docs/ORCHESTRATOR.md :
- **Audience** (prioritaire) : avant toute UI, tout texte visible ou message d'erreur, appliquer le régime de l'audience ci-dessus (section 1). Non-dev : vocabulaire utilisateur, erreurs humaines et actionnables, empty states qui guident, preuves exigées.
- **Code** : réutiliser l'existant > ranger au bon endroit > n'abstraire qu'à la règle de trois. Jamais de refactor non demandé.
- **Visuel** : tokens, échelles restreintes, pas de « boîte dans une boîte », WCAG AA, tous les thèmes.
- **Typographie** : jamais de tiret cadratin ni demi-cadratin (hook actif).
- **Langues** : code, identifiants et commentaires en anglais.
- **Multi-tâches** : lire docs/plans/ACTIVE.md d'abord s'il existe (état local, non versionné), puis seulement le fichier de la prochaine tâche. Tâche unique ou petite : travailler directement.
- **Binôme** : chaque tâche orchestrée reçoit deux agents, les moins chers capables. Code : un codeur puis un vérificateur. Analyse : deux analystes indépendants. L'orchestrateur vérifie lui-même avant de conclure.
- **Livraison** : tâche complète → rapport, puis attente de mon go pour commit, push, PR ou merge, sauf autorisation notée dans ACTIVE.md. Hors run, jamais de commit sans demande.
<!-- orchestrator:end -->
