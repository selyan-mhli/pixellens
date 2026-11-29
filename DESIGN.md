# Direction design — PixelLens

> Statut : établie dans le code · Créé le : 2026-11-29 · Stack : React 19, Tailwind CSS 4

## Intention

- Impression recherchée : outil de développeur sombre et sobre, proche d'un inspecteur.
- Principe : la donnée de la page inspectée (couleurs, typos) est le contenu ; l'interface
  reste neutre, l'indigo est réservé aux actions.

## Références et anti-références

- Logo : `public/logo.svg`, `store-assets/logo-pixellens.svg` (loupe pixel, tuile sombre).
- La vidéo de lancement a sa propre direction : `store-assets/reddit-launch/video/DESIGN.md`.
- La landing sur akselai.fr a une direction claire distincte (dépôt aksel-ai).
- À éviter : tirets cadratins dans les textes publics (commit `caa4f86`).

## Identité

- Palette sombre : fond quasi noir, surfaces gris foncé, accent indigo `#6366F1`.
- Typographies locales (`public/fonts/*.woff2`, aucun CDN) : Inter 400/500/600,
  JetBrains Mono 400.
- Icônes : `@phosphor-icons/react`.

## Tokens

Source : bloc `@theme` Tailwind 4 dans `src/styles/globals.css`, recopié dans
`src/sidepanel/styles/panel.css` (deux copies à garder synchrones).

| Token | Valeur | Rôle |
|---|---|---|
| `--color-panel-bg` | `#0C0C0E` | fond |
| `--color-panel-surface` | `#161618` | surfaces |
| `--color-panel-border` | `#222225` | bordures |
| `--color-panel-text` | `#EDEDEF` | texte |
| `--color-panel-text-dim` | `#83838C` | texte secondaire |
| `--color-panel-accent` / `-hover` | `#6366F1` / `#818CF8` | accent |
| `--color-success` | `#22C55E` | succès |
| `--color-inspect-content/padding/margin` | bleu, vert, orange à 15 % | box model (`globals.css` seulement) |
| `--font-sans` / `--font-mono` | Inter / JetBrains Mono | familles |

## Composants et états

- Composants du panneau : `src/sidepanel/components/`. Vues : `src/sidepanel/views/`.
- UI injectée dans les pages : `src/content/ui/` (Shadow DOM, pour ne pas subir le CSS du site).
- États obligatoires : défaut, survol, focus visible, actif, désactivé, chargement, vide, erreur.

## Responsive et accessibilité

- Surfaces : popup compacte, side panel étroit, captures CWS 1280×800 et 400×710.
- `prefers-reduced-motion` : CSS neutralisé dans `globals.css`, GSAP gardé dans
  `src/sidepanel/reducedMotion.ts`.
- Clavier : raccourcis `Ctrl/Cmd+Shift+P` (popup) et `Ctrl/Cmd+Shift+L` (inspection).
- Contraste et focus : à vérifier sur le rendu (non vérifié le 2026-11-29).

## Motion

- GSAP pour les animations du panneau, transitions CSS ailleurs.
- La motion ne conditionne jamais l'accès au contenu.

## Critères de revue visuelle

- Aucune couleur hors tokens `--color-panel-*`.
- Petit texte jamais en accent seul sur fond sombre sans contrôle de contraste.
