# Produit — PixelLens

> Statut : publiée sur le Chrome Web Store (v1.3.0 dans le code) · Créé le : 2026-11-29 · Dernière revue métier : à préciser

Ce document porte la vérité produit durable. Les plans ponctuels vivent dans `docs/specs/`.

## Problème

- Problème observé : coller une page web dans un assistant IA donne du texte sale
  (menus, bannières, tableaux cassés). Reproduire le style d'un site prend du temps.
- Preuve ou source : constat de l'auteur (`store-assets/reddit-launch/post-reddit-en.md`).
- Conséquence : contexte IA de mauvaise qualité, extraction manuelle des styles.

## Utilisateurs et contexte

- Développeurs qui codent avec une IA, développeurs frontend et designers.
- Usage : dans Chrome (114+ pour la Side Panel API), sur la page consultée.
- Contraintes : tout en local, aucun serveur, aucune clé API, aucun compte.

## Proposition de valeur

- Résultat promis : « Turn any web page into clean Markdown for AI and extract its
  design system. Free, open source, local, no API key. » (`manifest.json`).
- Différence revendiquée : le pont MCP local fait lire l'assistant depuis le navigateur
  de l'utilisateur, avec sa session (`docs/GROWTH-REDDIT-X.md`).
- Alternatives : LLMFeeder, Copy as Markdown, MiroMiro (`docs/GROWTH-REDDIT-X.md`).

## Périmètre du produit

### Inclus

- Page vers Markdown GFM avec frontmatter, stats, copie ou téléchargement.
- Crawl d'un site same-site (sitemap puis liens, 100 pages max, profondeur 3), modes
  rapide ou rendu en onglet, export `.md` concaténé ou ZIP.
- « Copy for LLM » : Markdown, design system et métadonnées en un bundle.
- Mode inspection (box model, CSS), scan de page (couleurs, typos, espacements,
  ombres, rayons), générateur de design system, exports CSS, Tailwind, JSON, PNG.
- Outils : contraste WCAG, mesure de distances, grille, palette de commandes.
- Pont local optionnel (`mcp/`, paquet `pixellens-mcp` 0.1.0), désactivé par défaut.

### Hors périmètre

- Tout palier payant : supprimé en 1.3.0 (ExtensionPay retiré du code).
- Analytics, télémétrie, serveur tiers.

## Parcours critiques

1. Ouvrir une page, cliquer « Copy for LLM » : le presse-papiers contient le bundle.
2. Lancer un scan : le panneau affiche la palette et les tokens exportables.
3. Activer le pont dans les réglages avec le jeton de `npx pixellens-mcp` : l'assistant
   lit l'onglet courant.

## Mesures de succès

| Mesure | Valeur de départ | Cible | Source | Date de revue |
|---|---:|---:|---|---|
| Utilisateurs Chrome Web Store | 2 (relevé du 2026-09-07) | À préciser | Page CWS publique | À préciser |

## Promesses et preuves

| Promesse publique | Preuve disponible | Statut |
|---|---|---|
| Aucune requête vers un serveur tiers | Plus de chaîne `extensionpay` dans `src/` et `manifest.json` | Vérifiée dans le code |
| Gratuite et open source (MIT) | `LICENSE`, README | Vérifiée dans le dépôt |
| Pont limité à `127.0.0.1` | `src/lib/mcp-bridge.ts`, `mcp/src/bridge.ts` | Vérifiée dans le code |

## Questions ouvertes

- La 1.3.0 a-t-elle été approuvée et publiée sur le Chrome Web Store ?
- `pixellens-mcp` est-il publié sur npm ? Seule une archive locale `mcp/pixellens-mcp-0.1.0.tgz` existe.
- Auteur et crédit : le README et la fiche 1.3.0 nomment Adam Hnaien ; le dépôt est
  sous `selyan-mhli`. Rôle de chacun à préciser.

## Spécifications liées

- Voir `docs/specs/README.md`.
