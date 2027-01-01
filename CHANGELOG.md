# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- README.md describing the website, stack, repository structure, local preview, deployment, brand and third-party services.
- AGENTS.md with contribution, review, production deployment, security and content rules.
- CHANGELOG.md to record notable changes.
- Brand manual section in README.md: full palette with hex, CSS token, role and usage; typography (families, weights, fallbacks); logo inventory and usage rules (min size, clear space, no recolouring); confirmed slogan; contrast rules (dark text on orange); favicon and theme-colour rules.
- `--cm-*` canonical CSS custom properties in `css/style.css (:root)`: `--cm-primary`, `--cm-secondary`, `--cm-tertiary`, `--cm-dark`, `--cm-light`, `--cm-background`, `--cm-text`, `--cm-font-heading`, `--cm-font-body`, plus RGB triplets for alpha compositing.
- Google Fonts preconnect and `<link rel="stylesheet">` for Raleway (500–800) and Crimson Text (400, 600, 700) in all 11 HTML pages, using `display=swap`.
- `<meta name="theme-color" content="#D67E4F">` on all 11 pages.
- Modern `assets/favicon/` links on the 8 pages that previously lacked them (about, blog.html, cart, checkout, contact, services, shop, thankyou). `index.html`, `oferta/index.html` and `blog/index.html` already had modern favicon links.
- `assets/favicon/logo-128.webp`: 128 × 128 px WebP optimised from the 192 × 192 PNG (4.3 KB, for 64 px display at 2× Retina quality), used as the primary logo source with the PNG as fallback.
- Diamond wooden-frame logo (`<picture>` with WebP source + PNG fallback, displayed at 64 px height) in the header navbar and, where a footer logo section exists, in the footer of all pages.

### Changed

- Added `AGENTS.md` and `CHANGELOG.md` to the FTP deploy exclude list in `.github/workflows/main.yml` to prevent them from being published to the public web root.
- `css/style.css`: all `font-family` literals replaced by `var(--cm-font-heading)` and `var(--cm-font-body)` tokens. Legacy variable aliases (`--primary-color`, etc.) now point to `--cm-*` tokens.
- `css/style.css`: off-palette colours mapped to brand tokens — `--body-color` now resolves to `--cm-dark`; `--lighter-color` (#EFF2F1) removed; body background changed to `--cm-background`; link hover `rgba(47,47,47,.5)` → `rgba(var(--cm-dark-rgb), .5)`; slider nav `rgba(59,93,80,.1)` → `rgba(var(--cm-primary-rgb), .1)`; form shadows `rgba(0,0,0,.2)` → `rgba(var(--cm-dark-rgb), .2)`; table text `rgba(0,0,0,.8)` → `var(--cm-dark)`.
- `scss/style.scss`: replaced stale Inter/green template source with a brand-token reference stub (SCSS variables matching the canonical CSS tokens). No deployment step compiles this file.
- `assets/favicon/site.webmanifest`: `theme_color` changed from `#ffffff` to `#D67E4F`; `background_color` changed from `#ffffff` to `#F6F6F6`.
- `images/dots-yellow.svg`: recoloured from template yellow `#F9BF29` to brand primary `#D67E4F`.
- `images/dots-green.svg`: recoloured from template green `#35736E` to brand secondary `#9B5940`.
- Favicon links on `oferta/index.html` and `blog/index.html` standardised to absolute paths (`/assets/favicon/…`).

### Fixed

- Rewrote the `exclude` value in `.github/workflows/main.yml` to the bracketed comma-separated format required by `SamKirkland/FTP-Deploy-Action@4.0.0`; the previous multi-line YAML block format was not parsed by the action and excludes were never applied.
- Removed the broken `@import url("https://fonts.googleapis.com/…")` from `css/style.css`; it appeared after other CSS rules and was ignored by all browsers, so brand fonts never loaded.
- **WCAG 2.2 AA contrast** — the following pairs that previously failed are now fixed:
  - Navbar links and brand: `white` on `#D67E4F` (was 3.02:1 for text) → `#090808` on `#D67E4F` (6.63:1 ✓).
  - Hero heading and paragraph: `#F6F6F6` on `#D67E4F` (was 2.79:1) → `#090808` on `#D67E4F` (6.63:1 ✓).
  - Navbar focus ring: `#F6F6F6` ring on `#D67E4F` (was 2.79:1 non-text) → `#090808` ring (6.63:1 ✓).
  - Navbar hamburger icon: white on `#D67E4F` (marginal at 3.02:1) → `#090808` on `#D67E4F` (6.63:1 ✓).
  - Outline button (hero): `rgba(255,255,255,.3)` border on `#D67E4F` (was 1.43:1) → `#090808` border/text (6.63:1 ✓).
  - `.btn-primary:hover`: `#F6F6F6` text on `#D67E4F` (was 2.79:1) → `#090808` text (6.63:1 ✓).
  - `.btn-secondary`: `#090808` text on `#9B5940` (was 3.71:1) → `#F6F6F6` text (4.99:1 ✓).
  - Newsletter heading: `#D67E4F` text on `#F6F6F6` (was 2.79:1) → `#9B5940` (4.99:1 ✓).
  - Footer wordmark and social icons: `#D67E4F` on `#F6F6F6` (was 2.79:1) → `#9B5940` (4.99:1 ✓).
  - Social icon hover text: `#F6F6F6` on `#D67E4F` (was 2.79:1) → `#090808` (6.63:1 ✓).
  - Testimonial slider hover: `#F6F6F6` on `#D67E4F` (was 2.79:1) → `#090808` (6.63:1 ✓).
  - Footer/product link hover: `rgba(47,47,47,.5)` → `var(--cm-tertiary)` `#693A32` on `#F6F6F6` (8.63:1 ✓ for text).
  - List markers and bullets: `#D67E4F` on `#F6F6F6` (was 2.79:1) → `#9B5940` (4.99:1 ✓).
  - Form focus border: `#D67E4F` on white (was 2.79:1 non-text) → `#9B5940` (5.39:1 ✓ on white).
  - Service icon foreground: `#F6F6F6` on `#D67E4F` (was 2.79:1) → `#090808` (6.63:1 ✓).
  - Copyright link hover: `#D67E4F` on `#F6F6F6` (was 2.79:1) → `#9B5940` (4.99:1 ✓).
  - `.text-primary` utility: `#D67E4F` on light (was 2.79:1) → `#9B5940` (4.99:1 ✓).
  - `--cm-primary-rgb` now defined; the previously invalid `rgba(var(--primary-color-rgb), 0.2)` on the thank-you icon background now resolves correctly.
