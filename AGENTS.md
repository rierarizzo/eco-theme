# Agent Guidelines

## Layout

- `themes/base/token-colors.json` — TextMate scopes shared by every variant. Add language support here.
- `themes/base/semantic-token-colors.json` — semantic tokens (`rust-analyzer`, etc.), only apply when the user enables semantic highlighting.
- `themes/partials/<variant>.json` — UI colors per variant (`colors`, `name`, `type`); `scripts/build-themes.js` merges them with both base files.
- `themes/generated/` — build output, gitignored. Never edit or commit it.

The theme has a single variant, `eco-dark` ("Eco Dark Theme"). Add new language scopes in `token-colors.json` and keep the palette limited to the recovered Eco colors; a UI color change goes in the partial.

## Commands

No dependencies: from a fresh clone, `npm run build` regenerates `themes/generated/` and `npm run package` builds that plus a `.vsix`. There are no tests or linters.

## Releasing

Follow *Releasing* in the README. Never run `npm run publish`, and never create or push a `v*` tag unless the user asks: the tag publishes publicly and cannot be undone.
