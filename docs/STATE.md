# État courant — PixelLens

> Dernière mise à jour : 2026-11-29T21:45+01:00

<!-- stack-state:facts:start -->
## Faits vérifiés automatiquement

- Racine : `/Users/selyan/dev/wt/docs-pixellens`
- Branche : `docs/menage-2026-11-29`
- HEAD : `f049336022d23144b1cd7def0ace1baf792fc27d`
<!-- stack-state:facts:end -->

## Phase

Version 1.3.0 gratuite et open source préparée et fusionnée sur `main` le 2026-11-25.
Lancement Reddit en attente.

## Faits vérifiés (code et Git, 2026-11-29)

- `manifest.json` et `package.json` en 1.3.0 ; plus aucune trace d'ExtensionPay dans `src/`.
- Fiche CWS, captures et kit Reddit alignés sur la 1.3.0 (#3, #4, 2026-11-25).
- Brouillon du post Reddit : `store-assets/reddit-launch/post-reddit-en.md`, non publié.
- Pont MCP présent dans l'extension (réglages → `BridgeSection`) et dans `mcp/` (0.1.0).

## Non vérifié le 2026-11-29

- Soumission et approbation de la 1.3.0 sur le Chrome Web Store.
- Publication de `pixellens-mcp` sur npm.
- Nombre d'utilisateurs actuel (2 au 2026-09-07).
- Passage de la CI sur le dernier commit (aucun appel réseau fait).

## Blocages et questions ouvertes

- Le post Reddit attend l'approbation Google de la 1.3.0.
- Annoncer le pont MCP seulement si sa disponibilité publique est confirmée.

## Prochaine action

- Vérifier l'état de la 1.3.0 dans le dashboard CWS (checklist dans `store-assets/README.md`),
  puis décider de la publication du post Reddit.
