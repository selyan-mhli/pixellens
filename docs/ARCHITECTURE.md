# Architecture — PixelLens

> Statut : en production (Chrome Web Store) · Créé le : 2026-11-29 · Stack : Chrome MV3, React 19, TypeScript, Vite 8, Tailwind 4, Zustand 5

## Vue d'ensemble

Extension Chrome Manifest V3, entièrement locale. Un paquet Node séparé (`mcp/`) sert de
pont optionnel vers un assistant IA.

```
Content script (DOM) <-> Service worker (routage, stockage) <-> Side panel / popup (React)
                                    |
                         WebSocket 127.0.0.1 (optionnel)
                                    |
                         pixellens-mcp (stdio MCP)
```

## Composants et responsabilités

| Composant | Responsabilité |
|---|---|
| `src/content/` | Inspecteur (surlignage, sélection, distances, grille), scanner, UI en Shadow DOM |
| `src/background/` | Service worker : routage des messages, commandes, badge, câblage du pont (`mcp-wiring.ts`) |
| `src/sidepanel/` | App React : vues Inspector, Scan, DesignSystem, Export, History, Markdown, Crawl, ContrastChecker, Settings |
| `src/popup/` | Actions rapides |
| `src/lib/` | Logique pure : couleurs, contraste, Markdown, crawl, ZIP, export, bundle LLM, stockage, protocole du pont |
| `mcp/` | Serveur MCP `pixellens-mcp` 0.1.0 : outils `pixellens_read_page`, `_read_url`, `_design_system`, `_bundle` |

`src/lib/mcp-protocol.ts` et `mcp/src/protocol.ts` sont deux copies identiques du protocole.

## Données et persistance

- `chrome.storage` (permission `storage`) pour réglages et historique. Rien hors du navigateur.
- Jeton du pont : `~/.pixellens-mcp/token` côté machine.

## Services externes

Aucun. Les seules requêtes réseau sont celles vers le site converti ou crawlé.

## Sécurité et vie privée

- Permissions : `activeTab`, `scripting`, `tabs`, `sidePanel`, `storage`, `clipboardWrite` ;
  content script sur `<all_urls>`.
- `http://127.0.0.1/*` en permission optionnelle, demandée seulement à l'activation du pont.
- Pont : écoute locale, origine `chrome-extension://` exigée, jeton comparé en temps constant
  (`mcp/README.md`).
- Politique de confidentialité : `docs/PRIVACY_POLICY.md`, publiée sur
  `https://akselai.fr/outils/pixellens/confidentialite`.

## Exécution et opérations

- Build : `npm run build` → `dist/`, zippé puis téléversé à la main sur le Chrome Web Store
  (procédure : `store-assets/README.md`).
- CI : `.github/workflows/ci.yml` sur push et PR vers `main`, Node 20 : typecheck, lint,
  tests, build, artefact `dist/`.
- Pas de publication automatique.

## Stratégie de vérification

- Vitest + jsdom, tests dans `src/lib/__tests__/` (19 fichiers).
- Tests du pont : `mcp/test/bridge.test.js`.
- Vérification manuelle en chargeant `dist/` dans `chrome://extensions`.

## Décisions liées

- Aucun ADR écrit. Décision durable visible dans l'historique : passage gratuit et open
  source en 1.3.0 (commit `ffe019a`, 2026-11-25).
