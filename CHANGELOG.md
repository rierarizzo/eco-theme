# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [1.3.0] - 2026-12-29

### Added
- Exhaustive data-format highlighting for XML, HTML, CSV, JSON/JSONC/JSONL, YAML and TOML with consistent roles across keys, strings, numbers, constants, tags, tables, attributes, entities and comments.
- CSV rainbow-column support for `rainbow1`–`rainbow10` using readable Eco colors, including Bright Yellow `#e5ba7d` and Bright Green `#73c991`.
- Scripting language highlighting for Bash/Zsh, PowerShell, Python, Ruby, Perl, PHP, Lua, Batch, R and Julia.

### Changed
- Unified data-format colors: tags, entities and TOML table headers in Coral; attributes, types and YAML tags in Teal; YAML anchors and aliases in Bright Gray; YAML document markers and Lua/PHP labels in Rose; numbers, constants, TOML dates and Julia symbols in Mauve.
- Aligned scripting colors with the Eco roles: Python `self`/`cls` and Perl hash keys in Slate Blue, Python calls/constants and inherited classes in Coral/Mauve/Teal, PHP types and attributes in Teal, Ruby locals in Bright Gray, and shell special variables in Bright Gray.

### Fixed
- TOML `#:` directives now use the comment color, TOML array tables match table headers, and Batch `rem` matches the comment color.

## [1.2.3] - 2026-12-29

### Changed
- Java imports and package declarations now use the variable Bright Gray `#eaeaead0` for the whole path and class name, while `import` and `static` stay Slate Blue.

## [1.2.2] - 2026-12-29

### Changed
- Unified the duplicated blue syntax colors into Slate Blue `#7ca1b9` across text highlighting, semantic tokens and terminal themes, leaving a 10-color syntax palette.
- Java imports paint the whole path and class name in Sand `#D4BE98` while `import` and `static` stay Slate Blue; semantic token colors cover Java namespaces, import declarations and Javadoc.
- Aligned reserved words and constants across languages: function and class declaration keywords, control-flow keywords, `this`/`self`/`super` and boolean/null constants now share the same Eco colors.

## [1.2.1] - 2026-12-29

### Fixed
- Java highlighting keeps the Eco palette for modifiers, operators, `this`/`super`, ternary operators and lambda arrows instead of falling back to plain gray, and restores coral on method calls and constructors.
- Java imports paint the whole path and class name in the same steel blue while keeping `import` and `static` as blue keywords; Java semantic token colors cover namespaces, import declarations and Javadoc so Red Hat semantic highlighting stays consistent.

## [1.2.0] - 2026-12-29

### Changed
- Java highlighting is calmer for verbose code and works with both the Red Hat and Oracle Java extensions: keywords use one blue, modifiers, operators, method calls, ternary operators and lambda arrows stay neutral, `this`/`super` use variable gray, inherited types are teal, annotations are sage, and Javadoc tags and names match the muted comment color.

## [1.1.0] - 2026-12-26

### Added
- Go highlighting for format verbs (`%s`, `%w`, ...), escape sequences (`\n`, `\t`, ...), rune literals, and numeric prefixes, exponents and imaginary suffixes.

## [1.0.1] - 2026-12-24

### Fixed
- Terminal ANSI colors now use the Eco palette instead of the One Dark defaults, including all bright variants.

## [1.0.0] - 2026-12-22

### Added
- **Eco Dark Theme**: the Deep Dark UI colors from the JetBrains Theme with the syntax palette recovered from the compiled `eco-color_theme.json` (Eco Theme 0.0.14).
- TextMate scope coverage expanded to the full language set of the JetBrains Theme: JavaScript, TypeScript, React, Angular, HTML, CSS, Astro, Java, Groovy, Python, Go, Rust, Bash, Dart, Flutter, JSON, YAML, TOML, XML, Terraform (HCL), Jenkinsfile and Markdown.
- 39 Rust semantic token colors so rust-analyzer highlights Rust consistently without extra settings.
- Extension icon, README, CHANGELOG and repository layout (`themes/base/`, `themes/partials/`, `scripts/build-themes.js`).
- GitHub Actions CI workflow that builds and packages the extension on every push and pull request.
- GitHub Actions release workflow that publishes the extension to Open VSX and the Visual Studio Marketplace from a `v*` tag.

### Changed
- All syntax colors come from the original Eco palette: comments `#c4c5a27a`, text `#ABB2BF`, numbers and constants `#b092a5`, keywords `#7ca1b9`, strings `#c4c5a2`, functions and tags `#cc6666`, operators, storage and property names `#7fa1bd`, types `#8abeb7`, variables `#eaeaead0`, Rust module types `#D4BE98`, and Rust/Go control flow `#bd7f7f`.
- Added Echo-colored rules where the original theme had none: constants, Rust attributes and metavariables, Angular/Astro/TSX tags, CSS selectors, regexp strings and Markdown.
