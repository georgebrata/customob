# CustoMob

[customob.ro](https://customob.ro) is the Romanian-language website of CustoMob (CUSTOMOB S.R.L.), a bespoke premium furniture workshop in Oradea, Romania. The homepage presents the workshop and its furniture, and [/oferta/](https://customob.ro/oferta/) lets visitors request a quote through an embedded Google Form.

## Stack

Static HTML, CSS and vanilla JavaScript, using Bootstrap, Tiny Slider and Font Awesome. Bootstrap and Tiny Slider are stored in the repository; Font Awesome is loaded from cdnjs. The brand fonts Raleway and Crimson Text are referenced in `css/style.css` via a Google Fonts `@import`, but that import appears after other CSS rules and browsers ignore it; the fonts do not currently load (see the known issue in the Brand section). There is no package manager, build step, CMS or database.

## Repository structure

| Path | Contents |
| --- | --- |
| `index.html` | Homepage |
| `oferta/index.html` | Quote request page with the embedded Google Form |
| `about.html`, `blog.html`, `blog/index.html`, `cart.html`, `checkout.html`, `contact.html`, `services.html`, `shop.html`, `thankyou.html` | Additional pages, including two blog pages (`blog.html` and `blog/index.html`); most are retained from the original template. Only the homepage and `/oferta/` are listed in `sitemap.xml`. |
| `css/style.css` | Website styles served to visitors, including the brand colour variables |
| `css/bootstrap.min.css`, `css/tiny-slider.css` | Third-party stylesheets |
| `scss/style.scss` | SCSS version of the website styles. It differs from `css/style.css`; there is no automated build that compiles it. |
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

## Brand

| Colour | Hex |
| --- | --- |
| Primary | `#d67e4f` |
| Secondary | `#9B5940` |
| Tertiary | `#693A32` |
| Dark | `#090808` |
| Light | `#F6F6F6` |

Fonts: **Raleway** and **Crimson Text**, referenced in `css/style.css`. Note: the `@import` for Google Fonts is placed after other CSS rules in that file; browsers ignore it in that position. This is a known issue and is not fixed in this PR.

## Third-party services

- **Microsoft Clarity**: analytics on the homepage and quote page.
- **Counter.dev**: visit statistics on the homepage and quote page.
- **Ahrefs Analytics**: additional analytics script on the homepage and quote page.
- **Sheety**: receives newsletter subscriptions from `js/newsletter.js`.
- **Google Forms**: embedded quote request form on `/oferta/`.
- **Google Fonts**: Raleway and Crimson Text (referenced in `css/style.css`, but the `@import` is placed after other CSS rules; browsers ignore it in that position — known issue, not fixed in this PR).
- **cdnjs**: Font Awesome.

## Contributing

Read [AGENTS.md](AGENTS.md) before making changes.
