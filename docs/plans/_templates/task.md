# T<NN> - <titre>

Type: <code | analyse>
Binôme: <code : codeur <implementeur-dur | implementeur-specifie | mecanique> (<tier>) + verificateur (<tier>) | analyse : 2 x verificateur (<tier>)>
Branche: <nom selon la convention du projet, ou n/a pour une analyse>
Dossier de travail: <chemin absolu : arbre principal en mode 1, <racine du projet>/.claude/worktrees/<ID> en mode 5>
Audience: <dev | non-dev | n/a>
Visuel: <n/a | préventif | curatif>
Background-safe: <oui | non, car <outil>>

## Spec

<spec complète, tout en un tour, rien au compte-gouttes>

## Contraintes

Faire uniquement ce qui est demandé : pas de refactors, helpers ou abstractions non demandés. Discipline de code dans l'ordre : réutiliser l'existant > ranger au bon endroit > n'abstraire qu'à la règle de trois. Règles d'audience, visuelles, typographiques et de langue : docs/ORCHESTRATOR.md. Ne pas modifier docs/plans/. Travailler uniquement dans le dossier de travail indiqué, avec des chemins absolus, sans changer de branche. Ne pas committer : l'orchestrateur s'en charge après validation et mon go. Écrire les fichiers uniquement avec Write et Edit, jamais par redirection shell : le hook de garde ne voit pas les écritures faites par Bash.

## Done when

<condition exacte et vérifiable que le vérificateur puis l'orchestrateur testeront>

## Return

Codeur : fichiers modifiés + preuve (commande lancée, résultat en une ligne) + points incertains. Vérificateur ou analyste : verdict ou constats au format de l'agent `verificateur`. Ou un bloc BLOCKED. Pas de prose.

## Historique

<!-- une ligne par cycle : AAAA-MM-JJ | codeur tier | verdict du vérificateur | verdict de l'orchestrateur | raison si incomplet -->

## Validation

<!-- commande relancée par l'orchestrateur | résultat en une ligne | hash du commit, lien de PR, ou "en attente du go" -->
