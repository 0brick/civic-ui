# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.2.0] - 2026-12-04

### Changed

- Code and monospace text now use self-hosted IBM Plex Mono (SIL OFL, weights 400 and 600, Latin and Latin Extended subsets) instead of falling back to whatever monospace font the operating system happens to provide, which rendered unevenly across platforms. `--cui-font-mono` points at it, and `base.css` applies that token to `code`, `pre`, `kbd` and `samp`, so code samples and the playground's code blocks match the library's typeface with nothing to configure. The four files ship in `dist/fonts/` beside the other webfonts, so a `dist/civic-ui.css` copied by hand needs them next to it as well.

### Fixed

- `civic-ui audit` no longer prints the value of a hard-coded secret. The `hardcoded-secret` finding replaces the value in its snippet with `[redacted]` and keeps only the surrounding code, and the finding message no longer quotes the first characters of the key, so a leaked secret is not repeated into the terminal, the JSON output or a CI log.
- `useCookieConsent().accept()` only accepts every category when called without an argument (or with `null`). An invalid argument such as a category name or an array now throws a `TypeError` instead of being stored as full consent, so a typo cannot switch on every tracker. `<CookieConsent @accept="accept">` keeps working as documented: the component emits the event without a payload.
- `[data-cui-theme="dark"]` and `.cui-section--dark` now carry the full on-dark token set, including surfaces, muted and status text, borders and primary fills. A default `Card`, form field or menu inside a dark hero or footer no longer renders white text on a white surface, and `generatePalette()` derives the same set from the band color.

## [1.1.1] - 2026-11-04

### Changed

- Source Serif 4 ships as one variable font file per script for weights 600 and 700 instead of two identical copies.

### Fixed

- `civic-ui/style.css` no longer inlines all fonts as base64 (1.3 MB render-blocking stylesheet, about 150 kB now). The fonts ship as separate files in `dist/fonts/`, and the browser fetches only the subsets a page renders. A Content Security Policy no longer needs `font-src data:`. If you copy `dist/civic-ui.css` by hand instead of importing it through a bundler, copy `dist/fonts/` next to it.
- `HeroSection` loads its image with `fetchpriority="high"`, since it is usually the largest contentful paint.

## [1.1.0] - 2026-11-04

### Changed

- Default typeface is now IBM Plex Sans (self-hosted variable font, weights 100-700, upright and italic, widths 85%-100%) instead of Fira Sans. `--cui-heading-display-weight` defaults to `700`, the heaviest Plex weight. Set `--cui-font-sans` and add your own `@font-face` rules to keep Fira Sans.

## [1.0.0] - 2026-10-21

First public release of Civic UI.

[Unreleased]: https://github.com/0brick/civic-ui/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/0brick/civic-ui/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/0brick/civic-ui/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/0brick/civic-ui/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/0brick/civic-ui/releases/tag/v1.0.0
