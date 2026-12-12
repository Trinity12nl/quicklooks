# Changelog

## Unreleased

- **TECH** Synced with the maker's release 0.1.1 (upstream/main 40c299e). All
  our PRs are merged upstream: Markdown (#2), Python/SQL/PHP/JavaScript with
  minified JavaScript reflow (#5) and folders (#11), with his many review
  fixes on top (Markdown nesting, safer JavaScript reflow, copied paths escaped
  per scalar, bounded folder listings). New from upstream: a `VERSION` file
  (semver), GitHub Actions that build, package and release a `.dmg`/`.zip`,
  and `scripts/package.sh` and `scripts/notarize.sh`. The source is now
  identical to upstream; only `tasks/` and this changelog are fork-only.

- **TECH** Synced with the maker's version (upstream/main 5ace817, PR branches
  #5 60a523b and #11 9af68b8, with his updated #2 c065171). New from upstream:
  tests (`Tests/run.sh` with golden files), renderers hardened against damaged
  files, a configurable font size (default 14 pt), review fixes in the Markdown
  previewer (relative links, quoted headings, backtick runs), `.sql` also via
  `org.iso.sql`, and his fixes on the INI/TOML and XML `.config` changes.
  `install-dev-utis.sh` is gone, as upstream.

- **NEW** Folder previewer: a folder shows a Finder-style list (name, date,
  size, kind, icons) with each subfolder open one level deep, its total and
  item count on top, and its path at the bottom; click a folder in the path to
  copy its path for Terminal. A toggle shows hidden files; `.DS_Store` never.

- **NEW** PHP (`.php`, `.phtml`) and JavaScript (`.js`, `.mjs`, `.cjs`,
  `.jsx`) files are coloured by the dotfile previewer: comments, strings,
  numbers, keywords, and PHP `$variables`. Minified JavaScript gets line
  breaks first, so a multi-megabyte bundle opens in under a second.

- **NEW** Python (`.py`, `.pyw`, `.pyi`) and SQL (`.sql`) files are coloured
  by the dotfile previewer: comments, strings, numbers, keywords, and Python
  `"""` docstrings as a block. `.sql` is also claimed under Sequel Ace's type.

- **FIX** An XML `.config` (`web.config`, `app.config`) got INI colours; the
  INI previewer now hands a file that starts with `<` to the XML renderer.

- **FIX** `.ini`, `.toml`, `.cfg` and `.config` got no preview on Macs where
  nothing declares `com.microsoft.ini` and `public.toml` (such as macOS
  26.6.2). The host app now imports both types.

- **NEW** Markdown previewer (`.md`, `.markdown`): rendered headings, emphasis,
  lists, task lists, quotes, tables and links, with code in green monospace.
  YAML front matter is shown as a block at the top. Works in light and dark mode.
  Fenced code blocks are coloured per language tag; inline code has rounded
  corners. A Preview | Source switch shows the coloured, line-numbered source.
- **FIX** `build-quicklooks.sh` failed when the checkout path contained a space:
  source paths are now passed to `swiftc` as an array.
