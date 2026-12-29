<p align="center">
  <img src="images/eco.png" alt="Eco Dark Theme logo" width="160" />
</p>

<h1 align="center">Eco Theme</h1>

<p align="center">
  A deep dark theme for VS Code with the Eco syntax palette.
</p>

## Theme

- **Eco Dark Theme**: a deep dark UI paired with the Eco syntax palette: muted sage strings, coral functions, slate-blue keywords and operators, and teal types on a `#121314` editor background.

## Installation

1. Open VS Code extensions (`Ctrl+Shift+X`).
2. Search for **Eco Theme**.
3. Install and select **Eco Dark Theme**.

## Supported Languages

Optimized highlighting for:

- JavaScript, TypeScript, React, Angular, HTML, CSS, Astro
- Java, Groovy, Python, Go, Rust, Dart, Flutter
- Bash/Zsh, PowerShell, Ruby, Perl, PHP, Lua, Batch, R, Julia
- JSON, YAML, TOML, XML, CSV, Terraform (HCL), Jenkinsfile
- Markdown

The theme also ships Rust semantic token colors, so rust-analyzer highlights Rust consistently with no extra settings.

## Colors

| Scope | Color | Hex |
| ------- | ------- | ----- |
| Text | Light Gray | `#ABB2BF` |
| Comments | Muted Sage | `#c4c5a27a` |
| Numbers / Constants / TOML Dates | Mauve | `#b092a5` |
| Keywords / Operators / Storage / Property Names | Slate Blue | `#7ca1b9` |
| Strings / Annotations | Sage | `#c4c5a2` |
| Functions / Tags / TOML Tables | Coral | `#cc6666` |
| Types / Attributes / YAML Tags | Teal | `#8abeb7` |
| Variables / Java Imports / YAML Anchors & Aliases | Bright Gray | `#eaeaead0` |
| Rust Module Types / Go Escape Sequences | Sand | `#D4BE98` |
| Labels / YAML Document Markers | Rose | `#bd7f7f` |
| CSV Columns 4 / 10 Accents | Eco Bright Yellow / Green | `#e5ba7d` / `#73c991` |
| Terminal | Eco ANSI palette | black `#2a2b2c`, red `#cc6666`, green `#c4c5a2`, yellow `#d4be98`, blue `#7ca1b9`, magenta `#b092a5`, cyan `#8abeb7`, white `#abb2bf` |

Data formats follow one mapping: keys use Slate Blue, strings and attribute values Sage, numbers, constants and TOML dates Mauve, tags, entities and TOML table headers Coral, attributes and YAML tags Teal, comments and TOML `#:` directives Muted Sage, YAML anchors and aliases Bright Gray, and YAML document markers Rose. CSV columns cycle through the Eco palette across `rainbow1`–`rainbow10`, with Eco bright yellow and bright green keeping the first ten columns distinct.

Scripting languages use the same roles: keywords, operators and Perl hash keys Slate Blue; variables, parameters and shell special variables Bright Gray; calls, builtins and decorators Coral; types, attributes and PHP type hints Teal; constants, predefined constants and symbols Mauve; and Lua/PHP labels Rose.

## Windows Terminal

A matching Windows Terminal scheme is available in [`extras/windows-terminal/eco-dark.json`](extras/windows-terminal/eco-dark.json). Add it to the `schemes` array in your Windows Terminal `settings.json`, then select **Eco Dark** as the profile color scheme.

## Development

No dependencies are needed (Node 22+ for packaging):

```bash
npm run build    # regenerate themes/generated/ from themes/base and themes/partials
npm run package  # build and produce eco-theme-<version>.vsix
```

### Releasing

```bash
# 1. Add the new version's entry to CHANGELOG.md, then commit it
git commit -am "docs: changelog for 1.0.0"

# 2. Bump package.json and create the tag (patch, minor or major)
npm version patch -m "chore: release v%s"

# 3. Push the commit and the tag: CI publishes to both marketplaces
git push
git push --tags
```

The tag must equal the `package.json` version (for example `v1.0.0`), or CI refuses to publish. A version already on the Marketplace cannot be replaced, so never reuse one. Do not run `npm run publish` locally: pushing the tag already publishes.

The release workflow publishes to Open VSX and the Visual Studio Marketplace. Add the `VSCE_PAT` and `OVSX_PAT` repository secrets before pushing the first tag; without `OVSX_PAT` the Open VSX step is skipped.

## License

[CC0-1.0](LICENSE.md)
