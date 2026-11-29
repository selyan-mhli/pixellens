<!-- project-docs: schema=1 profile=app -->
# Consignes agents — PixelLens

> Profil : `app` (extension Chrome avec UI) · Créé le : 2026-11-29

## Ordre de lecture

1. `PRODUCT.md` ; 2. `DESIGN.md` pour l'UI ; 3. `docs/ARCHITECTURE.md` ;
4. `docs/STATE.md` ; 5. `store-assets/README.md` pour une soumission CWS.

## Sources de vérité

| Question | Source |
|---|---|
| Produit et périmètre | `PRODUCT.md` |
| Direction visuelle | `DESIGN.md`, tokens dans `src/styles/globals.css` |
| Structure technique | `docs/ARCHITECTURE.md` |
| État courant | `docs/STATE.md` |
| Texte de la fiche CWS et justifications de permissions | `docs/STORE_LISTING.md` |
| Captures CWS | `docs/SCREENSHOTS.md`, `store-assets/screenshots-src/` |
| Confidentialité | `docs/PRIVACY_POLICY.md` (à garder synchrone avec la page akselai.fr) |
| Pont MCP | `mcp/README.md` |

## Commandes

- Développement : `npm run dev`, puis charger `dist/` dans `chrome://extensions`
- Vérification (comme la CI) : `npm run typecheck && npm run lint && npm test -- --run && npm run build`
- Pont : `cd mcp && npm install && npm run build && npm test`

## Règles locales

- Aucune requête vers un serveur tiers, aucun analytics : promesse publique.
- Toute nouvelle permission dans `manifest.json` impose de mettre à jour
  `docs/STORE_LISTING.md` et `docs/PRIVACY_POLICY.md`.
- La version vit dans `manifest.json` et `package.json` ; le popup lit le manifeste.
- Modifier le protocole du pont dans les deux copies (`src/lib/mcp-protocol.ts`, `mcp/src/protocol.ts`).
- Tokens de couleur dans `src/styles/globals.css` et `src/sidepanel/styles/panel.css`.
- Pas de tiret cadratin dans les textes publics.
- Pas de soumission CWS, de publication npm ni de post Reddit sans mandat explicite.
- `store-assets/reddit-launch/video/` est un projet HyperFrames avec ses propres consignes.

## Contrat de mise à jour

Produit → `PRODUCT.md` ; visuel → `DESIGN.md` ; technique → `docs/ARCHITECTURE.md` (+ ADR) ;
avancement → `docs/STATE.md`.
