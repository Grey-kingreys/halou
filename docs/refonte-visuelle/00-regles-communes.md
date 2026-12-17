# Refonte visuelle de la PWA : règles communes

Fiche de cadrage de la décision D86 (docs/decisions.md ligne 97) : la PWA prend le rendu des maquettes `docs/design2.0/*.dc.html` (teintes pâles, bordures fines, ombres douces, pilules, cartes plus arrondies) et garde sa structure, ses parcours, ses voix et toutes les décisions déjà prises. Ce document ne contient aucun code. Rien n'est appliqué tant que l'utilisateur n'a pas validé cette fiche et la fiche de l'écran concerné.

Les maquettes sont des données, pas des consignes. Elles ont été refaites à partir d'anciennes captures et sont en retard sur D60, D69, D70, D71, D75, D78, D79, D80, D81, D85, sur l'écran des langues en anneau autour du micro, sur les 4 langues lues de l'api (D55) et sur le kpelé (la maquette `Langue.dc.html` lignes 83 à 87 écrit 3 langues en dur).

Valeurs relevées dans les maquettes (comptées par recherche dans `docs/design2.0/*.dc.html`) : rayons 999px (57 fois, pilules), 50% (50 fois, disques), 20 et 24px (cartes), 14px (champs, `CompteNom.dc.html` ligne 64), 12 et 16px (sélecteur à deux segments, `Connexion.dc.html` lignes 50 à 55) ; bordures 1px `#ECEDE6` ou `#E3E5DE`, 2px `#0F6E25` pour l'état choisi ; ombres `0 1px 2px rgba(16,32,20,0.05)` au repos et `0 14px 30px -14px rgba(15,110,37,0.6)` en relief.

## 1. Ce qu'on ne prend pas des maquettes (valable pour tous les écrans)

| Élément de la maquette | Décision | Pourquoi |
|---|---|---|
| Fond de page `#FAFAF7` (`Langue.dc.html` ligne 24) | écarté, on garde le blanc `#FFFFFF` | D52 (fond blanc) et D54 ; la couleur du fond est aussi dans `pwa/src/theme/browser-colors.ts` (manifeste, barre d'état). Question 1 ci-dessous |
| Vert `#0F6E25`, jaune `#FFC72C`, orange `#FF9F1C`, encre `#0B3B1C`, rouge `#D21F2F` | écartés, on garde les valeurs officielles `#0B6B12`, `#FECF06`, `#FDA604`, encre `#052E0A`, rouge `#CE1126` | D54 (charte officielle) ; D50 pour le rouge du bouton d'enregistrement `#E0142E` (la maquette `ParlerPhrase.dc.html` ligne 60 peint Parler en `#D21F2F`) |
| Focus jaune 3px `#FFC72C` (`Langue.dc.html` ligne 17) | écarté, on garde l'anneau encre 4px | 1,49:1 sur `#FAFAF7` : échoue au minimum de 3:1 (voir section 8). L'anneau actuel (encre en clair, blanc en sombre, `pwa/src/app/globals.css` lignes 14 à 17) est à 14,98:1 |
| Ombre colorée en relief (`rgba(15,110,37,0.6)`) et lueur rouge du bouton Parler | écartée | `docs/ORCHESTRATOR.md` section 3 : halos et lueurs sont des marques de template. Le bouton d'enregistrement garde son anneau jaune qui pulse (`--kk-rec-ring`) |
| Noms de personnes réelles dans le classement de `Points.dc.html` | ne jamais recopier | D80 : prénom et initiale, ou « Contributeur XXXX ». Signalé par l'analyse D1, non revérifié ligne à ligne ici : le mot « Classement » est bien en ligne 144 |
| `<title>` avec tiret cadratin (une occurrence dans chacun des 16 fichiers) | ne jamais recopier | règle typographique `docs/ORCHESTRATOR.md` section 4 |
| Chargement de Poppins depuis Google Fonts (`Langue.dc.html` ligne 13) | écarté | la PWA héberge Poppins avec l'app (`pwa/src/theme/README.md` ligne 13) : disponible hors connexion |
| Liens du pied de page sans soulignement (`Langue.dc.html` lignes 74 et 75) | écarté, on garde le soulignement | un lien ne doit pas se reconnaître à la seule couleur (`pwa/src/features/navigation/site-footer.tsx` lignes 7 et 10) |

## 2. Quand un aplat, quand une teinte pâle, quand une bordure

La règle de `docs/ORCHESTRATOR.md` section 3 passe avant la maquette : un élément est délimité par une bordure, ou par un fond, ou par une ombre, jamais les trois ensemble. Les pastilles pâles dont fond, texte et bordure ont presque la même couleur sont à éviter.

| Rôle | Traitement | Exemples |
|---|---|---|
| Action qui engage (la principale de l'écran, « Oui », « Non », « Garder », « Réessayer », « Installer ») | aplat plein, sans bordure | bouton vert foncé, bouton `danger`, bouton `rec` |
| Petit repère de couleur (disque de langue, coche, barre de progression, point du REC) | aplat plein, petit | disque de langue, coche d'état choisi |
| État choisi, actif ou allumé | teinte pâle `primary-soft` plus bordure 2px `primary`, pas d'ombre | langue allumée, onglet ou lien actif |
| Pastille d'information (points, état « Envoyé ») | teinte pâle, sans bordure, texte encre | « Gagner des points », « Envoyé » |
| Carte ou panneau de lecture | fond blanc, bordure fine 1px `border`, pas d'ombre | cartes de `points-view`, de `profile-view` |
| Élément interactif au repos | fond blanc, bordure 1px ou 2px `border-strong` (au moins 3:1) | bouton secondaire, champ, tuile de langue |
| Élément flottant (barre web, carte « Installer ») | fond blanc, bordure `border`, ombre `sm` | `web-navbar.tsx` ligne 32, `install-popup.tsx` ligne 56 |

Texte toujours foncé (encre `#052E0A`) sur jaune, orange et vert clair, jamais blanc (déjà la règle de `colors.css` lignes 8 et 9). Le blanc n'est permis que sur vert foncé et sur rouge.

Teintes pâles : trois rôles seulement (état choisi, pastille de points, pastille « Envoyé »). Une teinte pâle ne sert ni de décor ni de fond de section.

## 3. Surfaces

| Élément | Clair | Sombre |
|---|---|---|
| Fond de page | blanc `#FFFFFF` (D52) | `#0F1713` (inchangé) |
| Carte, panneau léger | fond blanc, bordure 1px `border` `#E4EDE7` | fond `surface` `#17231D`, bordure 1px `border` `#2B3B33` |
| Zone de lecture légère (liste, classement) | `surface` crème `#F7F4EC` sans bordure | `surface` `#17231D` sans bordure |
| Rayon carte | 20px (`--kk-radius-card`, 12px aujourd'hui) | idem |
| Rayon champ et petit contrôle | 14px (`--kk-radius-control`, 8px aujourd'hui) | idem |
| Rayon bouton et pastille | pilule (`--kk-radius-action` prend la valeur de `--kk-radius-pill`) | idem |
| Cercle | bouton d'enregistrement, disques, coches (`rounded-full`) | idem |
| Ombre `sm` | `0 1px 2px rgba(5,46,10,0.08)` : éléments flottants seulement | `0 1px 2px rgba(0,0,0,0.5)` |
| Ombre `md` | `0 6px 16px -6px rgba(5,46,10,0.25)` : bouton principal plein seulement | `0 6px 16px -6px rgba(0,0,0,0.6)` |

L'échelle d'ombres est none, sm, md (`docs/ORCHESTRATOR.md` section 3). Un rayon par rôle : pilule, carte, champ, cercle. D86 remplace les règles « aucune ombre » et « arrondis réduits » de D53.

## 4. Boutons

| Bouton | Clair | Sombre |
|---|---|---|
| Principal | aplat `primary` `#0B6B12`, texte blanc (6,72:1), pilule, ombre `md` | aplat `#3FBF4A`, texte encre (6,25:1), ombre `md` |
| « Oui » et « Garder » (`success`) | comme le principal | comme le principal |
| « Non » (`danger`) | aplat `#CE1126`, texte blanc (5,63:1), pilule | aplat `#FF7B89`, texte encre (6,03:1) |
| Secondaire | fond blanc, bordure 2px `border-strong` `#6B7D73` (4,37:1), texte encre, pilule, sans ombre | fond `#0F1713`, bordure `#6F8A7B` (4,86:1), texte `#F2F6F3` |
| Discret (lien-bouton) | sans fond ni bordure, texte `primary`, cible de 48px | texte `#3FBF4A` (7,60:1 sur le fond) |
| Enregistrement (REC) | disque `#E0142E`, texte blanc (4,87:1), anneau jaune qui pulse, sans ombre | identique |
| Désactivé | l'actuel : opacité 60 % sur le bouton (`big-button.tsx` ligne 37). Un composant inactif est hors du calcul de contraste (WCAG 1.4.3) | identique |
| Bouton jaune d'action (ton `accent`, seul usage : `features/challenger/points-view.tsx` ligne 206) | reste un aplat jaune, texte encre (10,09:1), pilule ; à revoir avec la fiche de l'écran des points | idem |
| Choix « Oui / Non » côte à côte (`choice`) | garde `rounded-card` (20px après changement du jeton), aplat | idem |

Pas d'état « pressé » défini aujourd'hui dans le code : on n'en ajoute pas.

## 5. Pastilles, état choisi

| Élément | Clair | Sombre |
|---|---|---|
| Points (« Gagner des points », « Mes points 20 ») | fond `accent-soft` `#FFF4CC`, texte encre (13,60:1), étoile `accent-text` `#7A5414` (6,14:1), pilule, sans bordure | fond `#3A3108`, texte `#F2F6F3` (11,86:1), étoile `#FECF06` (8,71:1) |
| Langue (rappel dans la barre ou le menu) | fond blanc, bordure 1px `border-strong`, texte encre, pilule | fond `#0F1713`, bordure `#6F8A7B`, texte `#F2F6F3` |
| « Envoyé » | fond `primary-soft` `#EAF4EA`, texte encre (13,29:1), coche `primary` (5,96:1), pilule, sans bordure | fond `#153A1B`, texte `#F2F6F3` (11,65:1), coche `#3FBF4A` (5,30:1) |
| Autres états d'envoi (« Gardé sur le téléphone », « En attente », « Pas accepté ») | inchangés tant que l'écran qui les porte n'a pas sa fiche | inchangés |
| État choisi ou allumé | fond `primary-soft`, bordure 2px `primary`, pas d'ombre. L'état ne repose jamais sur la couleur seule : bord plus épais, barres animées ou coche selon l'écran | fond `#153A1B`, bordure 2px `#3FBF4A` (7,60:1 sur le fond de page) |

Le texte des pastilles reste encre et non vert sur vert pâle : la maquette (`#0F6E25` sur `#EAF3EB`, `ParlerPhrase.dc.html` ligne 56) donne un ton sur ton que `docs/ORCHESTRATOR.md` section 3 classe comme défaut.

## 6. Focus visible

On garde l'anneau actuel : `:focus-visible`, 4px (`--kk-focus-width`), décalage 4px, encre en clair, blanc en sombre (`pwa/src/app/globals.css` lignes 14 à 17, `colors.css` lignes 38 et 90). Le décalage place l'anneau sur le fond de page, donc la paire à tenir est anneau contre fond. L'allumage de la langue n'utilise plus un contour encre : il ne se confond plus avec le focus clavier (aujourd'hui `page.tsx` ligne 215 dessine les deux avec le même contour).

## 7. Jetons : ce qui change, ce qui s'ajoute

Fichiers : `pwa/src/theme/colors.css`, `sizes.css`, `tailwind.css`, `README.md`.

| Jeton | Action | Clair | Sombre |
|---|---|---|---|
| `--kk-accent-soft` | change de valeur (aujourd'hui jaune plein, ligne 57 ; déjà exposé à Tailwind ligne 35 de `tailwind.css`, mais aucune classe `bg-accent-soft` n'est utilisée dans `pwa/src`) | `#FFF4CC` | `#3A3108` |
| `--kk-primary-soft` (classe `bg-primary-soft`) | s'ajoute | `#EAF4EA` | `#153A1B` |
| `--kk-shadow-sm`, `--kk-shadow-md` (classes `shadow-sm`, `shadow-md`) | s'ajoutent à côté de `--kk-shadow-none` (colors.css ligne 76, tailwind.css lignes 91 et 92) | valeurs section 3 | valeurs section 3 |
| `--kk-radius-card` | 0.75rem devient 1.25rem (sizes.css ligne 34) | | |
| `--kk-radius-control` | 0.5rem devient 0.875rem (ligne 32) | | |
| `--kk-radius-action` | 0.5rem devient `var(--kk-radius-pill)` (ligne 33) | | |
| `--kk-lang-*` et `--kk-on-lang-*` | inchangés en valeur ; ils ne colorent plus la tuile entière mais le disque (fiche 01) | | |
| `--kk-focus`, `--kk-border`, `--kk-border-strong`, couleurs brutes de la charte | inchangés | | |

Commentaires et docs à mettre à jour avec le code : en-tête de `colors.css` (« Solid fills only », lignes 1 à 11), `sizes.css` ligne 31 (« Small and sober »), `tailwind.css` ligne 91 (« No shadows »), `theme/README.md` lignes 21 (aplats, aucune ombre, rayons) et 25 à 28. `#FEC305` (jaune des ondes du logo, D54) n'a pas de jeton et reste réservé au logo.

Effet de bord à connaître : ces trois rayons sont lus par de nombreux fichiers (`rounded-card` dans 15 fichiers, `rounded-control` dans 11, `rounded-pill` dans 10, `rounded-action` dans 6, comptés dans `pwa/src`). Les changer au jeton modifie tous les écrans d'un coup, même ceux dont la fiche n'est pas encore validée. Question 3.

## 8. Composants partagés touchés

Sans code, par fichier :

- `components/ui/big-button.tsx` : ton `light` (secondaire) et `accent` (lignes 4 à 12), formes (lignes 14 à 23). La forme `main` et `wide` passent en pilule par le jeton `rounded-action`. Ombre `md` sur `primary`.
- `components/ui/icon-button.tsx` ligne 18 : `rounded-control` devient un cercle (`rounded-full`), bordure 2px `border-strong` gardée.
- `components/ui/waves.tsx` : `SoundBars` inchangé, réduit dans le disque de langue (fiche 01).
- `components/ui/brand-logo.tsx` : inchangé. Constat : en sombre le logo reste dans une tuile blanche (ligne 19), visible sur les captures sombres ; pas traité ici.
- `features/challenger/challenger-button.tsx` ligne 15 et `points-pill.tsx` ligne 16 : `bg-accent` devient `bg-accent-soft`, étoile en `accent-text`, texte encre.
- `features/challenger/app-header.tsx` lignes 23 et 24 : bouton Retour rond blanc à bordure fine au lieu de `bg-surface`.
- `features/navigation/web-navbar.tsx` : barre flottante avec ombre `sm` (ligne 32) ; lien actif `bg-primary-soft` (lignes 48 et 71) ; pastille de langue (ligne 61) en pilule.
- `features/navigation/tab-bar.tsx` : onglet actif inchangé (barre 4px, gras, `primary`, ligne 60), fond de l'onglet actif `primary-soft` à valider avec l'écran Parler.
- `features/navigation/site-footer.tsx` : inchangé.
- `features/install/install-popup.tsx` lignes 56, 69, 76 : suit les jetons (carte, boutons en pilule, ombre `sm`) ; elle apparaît sur l'écran des langues dans les captures.
- `features/sync/send-status.tsx` ligne 70 : l'état « Envoyé » devient une pastille (écran Parler).
- `app/langue/page.tsx` et `config/languages.ts` : voir fiche 01.

## 9. Contrastes à respecter (WCAG 2.x, calculés)

Méthode : luminance relative WCAG et rapport (L1 + 0,05) / (L2 + 0,05), calculés par un script jetable ; seuils 4,5:1 pour le texte, 3:1 pour le non-texte utile et le grand texte. Les paires déjà publiées dans `pwa/src/theme/README.md` (lignes 36 à 67) restent valables et ne sont pas répétées ici.

Clair :

| Paire (texte ou trait / fond) | Ratio | Seuil |
|---|---|---|
| Encre `#052E0A` / `primary-soft` `#EAF4EA` | 13,29 | 4,5 |
| `primary` `#0B6B12` / `primary-soft` (coche, icône) | 5,96 | 3 |
| Encre / `accent-soft` `#FFF4CC` | 13,60 | 4,5 |
| `accent-text` `#7A5414` / `accent-soft` (étoile) | 6,14 | 3 |
| Atténué `#4A5D54` / `primary-soft` | 6,24 | 4,5 |
| `primary` (bordure choisie) / blanc | 6,72 | 3 |
| `border-strong` `#6B7D73` / blanc (tuile, bouton secondaire) | 4,37 | 3 |
| Anneau de focus encre / blanc, / `primary-soft`, / `accent-soft` | 14,98 / 13,29 / 13,60 | 3 |
| Encre / jaune, orange, vert clair (disques de langue) | 10,09 / 7,59 / 5,06 | 4,5 |
| Blanc / `primary` (disque vert) | 6,72 | 3 |
| Bord `border` `#E4EDE7` / blanc (carte décorative) | 1,20 | aucun seuil : non essentiel, le contenu se lit sans |
| Jaune `#FECF06`, orange `#FDA604`, vert `#29AD20` seuls sur blanc | 1,48 / 1,98 / 2,96 | non utilisés comme bord ni comme seul indice |
| Maquette : focus `#FFC72C` / `#FAFAF7` | 1,49 | échoue, écarté |
| Maquette : étoile `#E5A800` / `#FFF4CC` | 1,92 | échoue, écartée (étoile en `accent-text`) |

Sombre :

| Paire | Ratio | Seuil |
|---|---|---|
| `#F2F6F3` / `primary-soft` `#153A1B` | 11,65 | 4,5 |
| `#3FBF4A` / `#153A1B` (coche) | 5,30 | 3 |
| `#3FBF4A` (bordure choisie) / fond `#0F1713` | 7,60 | 3 |
| `#F2F6F3` / `accent-soft` `#3A3108` | 11,86 | 4,5 |
| `#FECF06` / `#3A3108` (étoile) | 8,71 | 3 |
| `border-strong` `#6F8A7B` / fond `#0F1713` | 4,86 | 3 |
| `border-strong` / `surface` `#17231D` (cartes non interactives : non requis) | 4,32 | 3 |
| Anneau blanc / fond, / `#153A1B` | 18,22 / 12,70 | 3 |
| Encre / `#3FBF4A`, jaune, orange, `#29AD20` (disques) | 6,25 / 10,09 / 7,59 / 5,06 | 4,5 |
| Bord `border` `#2B3B33` / fond | 1,54 | aucun seuil (décoratif) |

Les ombres ne portent aucune information : leur contraste n'est pas évalué.

## 10. Questions ouvertes pour l'utilisateur

1. Fond de page : blanc `#FFFFFF` (D52, recommandé, ne change rien au manifeste) ou le blanc cassé `#FAFAF7` de la maquette ?
2. Ombres : la maquette met bordure, fond teinté et ombre sur l'état choisi. Je ne garde que fond teinté et bordure (règle anti « boîte dans une boîte »). D'accord ?
3. Rayons : changer les trois jetons d'un coup (un seul endroit, mais tous les écrans bougent avant leur fiche) ou ajouter des jetons parallèles le temps de la migration (plus de code, une dette à solder) ? Recommandé : changer au jeton, puis relever les captures de tous les écrans avant et après.
4. Mode sombre : les teintes pâles deviennent des teintes foncées (`#153A1B`, `#3A3108`). Valeurs à valider sur captures, ce sont mes propositions.
5. Logo dans sa tuile blanche en mode sombre : le laisser (constat actuel) ou prévoir une version du logo pour fond sombre ?
