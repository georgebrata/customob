# CustoMob

[customob.ro](https://customob.ro) is the Romanian-language website of CustoMob (CUSTOMOB S.R.L.), a bespoke premium furniture workshop in Oradea, Romania. The homepage presents the workshop and its furniture, and [/oferta/](https://customob.ro/oferta/) lets visitors request a quote through an embedded Google Form.

## Stack

Static HTML, CSS and vanilla JavaScript, using Bootstrap, Tiny Slider and Font Awesome. Bootstrap and Tiny Slider are stored in the repository; Font Awesome and the brand fonts are loaded from external CDNs. There is no package manager, build step, CMS or database.

## Repository structure

| Path | Contents |
| --- | --- |
| `index.html` | Homepage |
| `oferta/index.html` | Quote request page with the embedded Google Form |
| `about.html`, `blog.html`, `blog/index.html`, `cart.html`, `checkout.html`, `contact.html`, `services.html`, `shop.html`, `thankyou.html` | Additional pages retained from the original template and a separate blog page. Only the homepage and `/oferta/` are listed in `sitemap.xml`. |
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

The website is hosted on Hostico. The GitHub Actions workflow `.github/workflows/main.yml` runs on every push to `main` and can also be started manually. It uploads the repository over FTP to `ftp.customob.ro` using `SamKirkland/FTP-Deploy-Action@4.0.0` and the GitHub secret `FTP_PASSWORD_MAIN`.

**Merging to `main` deploys directly to production.** With `clean-dir: true`, the deployment removes server files from the target directory that are not in the uploaded content.

The upload excludes `.git/**`, `.github/**`, `.githooks/**`, `scripts/**`, `node_modules/**`, `.DS_Store`, `.gitignore`, `.gitattributes`, `README.md` and `readme.md`. Other files, including `AGENTS.md` and `CHANGELOG.md`, are uploaded and can be publicly accessed.

## Brand

| Colour | Hex |
| --- | --- |
| Primary | `#d67e4f` |
| Secondary | `#9B5940` |
| Tertiary | `#693A32` |
| Dark | `#090808` |
| Light | `#F6F6F6` |

Fonts: **Raleway** and **Crimson Text**, loaded from Google Fonts in `css/style.css`.

## Third-party services

- **Microsoft Clarity**: analytics on the homepage and quote page.
- **Counter.dev**: visit statistics on the homepage and quote page.
- **Ahrefs Analytics**: additional analytics script on the homepage and quote page.
- **Sheety**: receives newsletter subscriptions from `js/newsletter.js`.
- **Google Forms**: embedded quote request form on `/oferta/`.
- **Google Fonts**: Raleway and Crimson Text.
- **cdnjs**: Font Awesome.

## Contributing

Read [AGENTS.md](AGENTS.md) before making changes.
