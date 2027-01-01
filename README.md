# CustoMob

[customob.ro](https://customob.ro) is the Romanian-language website of CustoMob (CUSTOMOB S.R.L.), a bespoke premium furniture workshop in Oradea, Romania. The homepage presents the workshop and its furniture, and [/oferta/](https://customob.ro/oferta/) lets visitors request a quote through an embedded Google Form.

## Stack

Static HTML, CSS and vanilla JavaScript, using Bootstrap, Tiny Slider and Font Awesome. Bootstrap and Tiny Slider are stored in the repository; Font Awesome is loaded from cdnjs. The brand fonts Raleway and Crimson Text are loaded via Google Fonts `<link>` tags with preconnect hints in every HTML page. There is no package manager, build step, CMS or database.

## Repository structure

| Path | Contents |
| --- | --- |
| `index.html` | Homepage |
| `oferta/index.html` | Quote request page with the embedded Google Form |
| `about.html`, `blog.html`, `blog/index.html`, `cart.html`, `checkout.html`, `contact.html`, `services.html`, `shop.html`, `thankyou.html` | Additional pages, including two blog pages (`blog.html` and `blog/index.html`); most are retained from the original template. Only the homepage and `/oferta/` are listed in `sitemap.xml`. |
| `css/style.css` | Website styles served to visitors, including the brand colour variables |
| `css/bootstrap.min.css`, `css/tiny-slider.css` | Third-party stylesheets |
| `scss/style.scss` | Brand-token reference stub matching `css/style.css`. There is no automated build that compiles it; `css/style.css` is the canonical source served to visitors. |
| `js/` | `bootstrap.bundle.min.js`, `tiny-slider.js`, `custom.js` (testimonial slider and quantity controls), `newsletter.js` (newsletter signup) and `typing-animation.js` (homepage text animation) |
| `images/` | PNG, JPG and SVG images |
| `assets/favicon/`, `favicon.png` | Favicons and web app manifest |
| `assets/fonts/` | Additional font files (Cardo, League Spartan, Libre Baskerville) |
| `robots.txt`, `sitemap.xml` | Search engine crawling rules and the list of main pages |
| `.github/workflows/main.yml` | Production deployment workflow |
| `.githooks/pre-commit` | Optional Git hook that sets every `<lastmod>` in `sitemap.xml` to the current date |
| `.deepsource.toml` | DeepSource configuration for JavaScript, shell and secrets analysis |
| `AGENTS.md`, `CHANGELOG.md` | Contribution rules and change history |

## Local preview

Run from the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://127.0.0.1:8000/ and http://127.0.0.1:8000/oferta/. Local pages still load the third-party services below, and submitting the newsletter form sends the data to the real Sheety endpoint.

## Deployment

The website is hosted on Hostico. The GitHub Actions workflow `.github/workflows/main.yml` runs on every push to `main` and can also be started manually. It uploads the repository over FTP to `ftp.customob.ro` using `SamKirkland/FTP-Deploy-Action@4.0.0` and the GitHub secret `FTP_PASSWORD_MAIN`. A push whose commit message contains `[skip ci]` or another GitHub-recognised skip token will not trigger the workflow.

**Merging to `main` deploys directly to production.** The workflow sets `clean-dir: true`, but that input is not recognised by `SamKirkland/FTP-Deploy-Action@4.0.0` and has no effect. The action tracks previously uploaded files in a server-side state file (`.ftp-deploy-sync-state.json`) and removes files that were previously tracked but are no longer in the uploaded set (whether removed from the repository or newly excluded). It does not delete files on the server that were never tracked by the action.

The upload excludes `.git/**`, `.github/**`, `.githooks/**`, `scripts/**`, `node_modules/**`, `.DS_Store`, `.gitignore`, `.gitattributes`, `README.md`, `readme.md`, `AGENTS.md` and `CHANGELOG.md`. Note: before this PR the exclude value used a multi-line YAML block that `SamKirkland/FTP-Deploy-Action@4.0.0` does not parse; no files were excluded. The first deployment after merging this PR will remove previously tracked copies of these files from the server.

## Brand manual

### Palette

| CSS token | Hex | Role | Usage |
| --- | --- | --- | --- |
| `--cm-primary` | `#D67E4F` | Signature orange | Hero background, navbar background, `.btn-primary` hover, decorative SVG dots. **Always pair with `--cm-dark` text on these backgrounds.** Never use as small text on a light background (contrast 2.79:1, fails AA). |
| `--cm-secondary` | `#9B5940` | Accessible action | Buttons (`.btn-primary` default state), links, readable text on light backgrounds, footer wordmark, list markers. Contrast on `#F6F6F6`: 4.99:1 ✓. |
| `--cm-tertiary` | `#693A32` | Dark brown accent | Focus rings, hover states, muted text. Contrast on `#F6F6F6`: 8.63:1 ✓. |
| `--cm-dark` | `#090808` | Near-black | Body text, headings, all text on orange backgrounds. Contrast on `#D67E4F`: 6.63:1 ✓. Contrast on `#F6F6F6`: 18.51:1 ✓. |
| `--cm-light` | `#F6F6F6` | Off-white | Page background, text on dark or brown surfaces. |

Define and consume these tokens through the `--cm-*` custom properties in `css/style.css (:root)`. The file also keeps legacy aliases (`--primary-color`, `--secondary-color`, etc.) pointing to the canonical tokens.

### Contrast rules

- **Dark text on orange**: always use `#090808` (`--cm-dark`) on `#D67E4F` (`--cm-primary`) backgrounds — ratio 6.63:1, passes WCAG 2.2 AA for all text sizes.
- **Orange is a background colour, not a text colour**: `#D67E4F` on `#F6F6F6` is only 2.79:1 — use `#9B5940` (`--cm-secondary`) instead for text on light backgrounds.
- **Minimum**: 4.5:1 for normal text, 3:1 for large text (≥ 24 px regular or ≥ 18.66 px bold) and non-text UI elements.

### Typography

| Role | Family | CSS token | Weights in use |
| --- | --- | --- | --- |
| Headings | Raleway | `--cm-font-heading` | 500 (nav), 600 (buttons), 700 (headings), 800 (`.product-item strong`) |
| Body | Crimson Text | `--cm-font-body` | 400 (body), 600 (semibold), 700 (bold) |

Fonts are loaded via `<link rel="stylesheet">` and two `<link rel="preconnect">` tags in every HTML page, with `display=swap`. The Google Fonts `@import` that previously appeared after other CSS rules (causing browsers to ignore it) has been removed.

Fallbacks: `"Raleway", Arial, Helvetica, sans-serif` and `"Crimson Text", Georgia, "Times New Roman", serif`.

### Logo

The primary logo is the wooden diamond-frame with **CUSTOMOB** lettering, the M in the brand orange. The logo files are stored in `assets/favicon/`:

| File | Size | Use |
| --- | --- | --- |
| `logo-128.webp` | 128 × 128 px | Header and footer logo primary source (4 KB, served at 64 px display height, 2× Retina quality) |
| `web-app-manifest-192x192.png` | 192 × 192 px | Header/footer logo PNG fallback; also PWA manifest icon |
| `web-app-manifest-512x512.png` | 512 × 512 px | High-DPI contexts, social sharing |
| `apple-touch-icon.png` | 180 × 180 px | iOS home screen |
| `favicon-96x96.png` | 96 × 96 px | Browser favicon |
| `favicon.ico` | multi-size | Legacy browser favicon |
| `favicon.svg` | vector wrapper | Modern SVG favicon (wraps an embedded PNG) |

**Usage rules:**
- Always set `alt="CustoMob"` and explicit `width`/`height` attributes when embedding as `<img>`.
- Do not recolour, stretch or apply effects to the logo artwork.
- Minimum display size: 32 px height.
- Clear space: at least 25 % of the logo height on all sides.
- No approved monochrome or reversed variant exists; do not create one without George's approval.

### Slogan

`Tu visezi, noi proiectăm.`

Use the Romanian diacritics (ă, î, etc.). End with a full stop when used as a sentence, omit it when used as a label. Do not substitute a different phrase.

### Favicon and theme colour

- All pages link the modern `assets/favicon/` set only (the legacy green-tree `favicon.png` is no longer linked).
- Every page has `<meta name="theme-color" content="#D67E4F">` so mobile browsers tint the address bar in the brand orange.
- `assets/favicon/site.webmanifest` sets `"theme_color": "#D67E4F"` and `"background_color": "#F6F6F6"`.

## Third-party services

- **Microsoft Clarity**: analytics on the homepage and quote page.
- **Counter.dev**: visit statistics on the homepage and quote page.
- **Ahrefs Analytics**: additional analytics script on the homepage and quote page.
- **Sheety**: receives newsletter subscriptions from `js/newsletter.js`.
- **Google Forms**: embedded quote request form on `/oferta/`.
- **Google Fonts**: Raleway and Crimson Text, loaded via `<link rel="preconnect">` and `<link rel="stylesheet">` tags in every HTML page with `display=swap`.
- **cdnjs**: Font Awesome.

## Contributing

Read [AGENTS.md](AGENTS.md) before making changes.
