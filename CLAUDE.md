# Koumakaan

App de collecte vocale (pular, soussou, malinké, kpelé) : PWA Next.js pour les contributeurs, pensée d'abord pour les personnes non alphabétisées (parcours simple sans compte, mode Challenger avec compte), plateforme web Next.js pour les administrateurs et collaborateurs, API FastAPI. Fonctionnalités : docs/kumakaan-fonctionnalites.md. Reprise du projet (autre session ou autre ordinateur) : lire d'abord docs/etat-du-projet.md, puis docs/decisions.md (journal versionné des décisions, à compléter à chaque décision).

`kumakaan/` est le dépôt parent ; `api/`, `web/`, `pwa/` et `mobile/` sont des dépôts séparés qu'il référence (submodules). `mobile/` (Flutter) est en pause : la PWA le remplace pour le moment.

<!-- orchestrator:start v3 -->
## Règles du projet et orchestrateur

Audience: mixte par surface (PWA : non-dev, contributeurs grand public, y compris non alphabétisés ; plateforme web : non-dev, administrateurs et collaborateurs ; API : dev)
Maturité: création (anti-slop préventif)
Langues: plateforme web en français ; PWA d'abord vocale dans la langue choisie (pular, soussou, malinké, kpelé), texte d'appoint en français ; code, identifiants et commentaires en anglais ; docs, plans et échanges en français
Parallélisme: 1 ; jamais de push direct sur `main` : une branche et une PR par sujet vers `main` du dépôt de la brique concernée (api, web, pwa, mobile ou kumakaan), fusionnée seulement sur mon go (D98) ; messages de commit type: description (feat, fix, refactor, chore, docs, test), en anglais
Gate: pre-commit : mobile `flutter analyze`, api `ruff check` + `ruff format --check`, web et pwa `tsc` + `eslint` ; pre-push : api `pytest`, mobile `flutter test` ; tout est branché dans les hooks, plus de dette (section 13)

Règles contraignantes, détail dans docs/ORCHESTRATOR.md :
- **Audience** (prioritaire) : avant toute UI, tout texte visible ou message d'erreur, appliquer le régime de l'audience ci-dessus (section 1). Non-dev : vocabulaire utilisateur, erreurs humaines et actionnables, empty states qui guident, preuves exigées.
- **Code** : réutiliser l'existant > ranger au bon endroit > n'abstraire qu'à la règle de trois. Jamais de refactor non demandé.
- **Visuel** : tokens, échelles restreintes, pas de « boîte dans une boîte », WCAG AA, tous les thèmes. Charte officielle Koumakaan en accent (D54, D52) : fond blanc, mode clair par défaut, sombre sur choix explicite ; vert foncé #0B6B12 pour l’action principale, vert clair #229C17, jaune or #FECF06, jaune #FEC305 et orange #FDA604 pour badges, progression et accents (texte foncé dessus), rouge réservé aux erreurs et états destructifs, aucun grand aplat vert foncé.
- **Typographie** : jamais de tiret cadratin ni demi-cadratin (hook actif).
- **Langues** : code, identifiants et commentaires en anglais.
- **Multi-tâches** : lire docs/plans/ACTIVE.md d'abord s'il existe (état local, non versionné), puis seulement le fichier de la prochaine tâche. Tâche unique ou petite : travailler directement.
- **Binôme** : chaque tâche orchestrée reçoit deux agents, les moins chers capables. Code : un codeur puis un vérificateur. Analyse : deux analystes indépendants. L'orchestrateur vérifie lui-même avant de conclure.
- **Livraison** : tâche complète → rapport, puis branche poussée et PR vers `main` ; attente de mon go avant toute fusion, car une fusion sur `main` met en production. Hors run, jamais de commit sans demande.
<!-- orchestrator:end -->
