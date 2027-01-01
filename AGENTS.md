# AGENTS.md

Rules for agents and contributors working on the CustoMob website. See [README.md](README.md) for the stack, local preview and deployment.

## Production

- `main` is production. Every push to `main` immediately triggers `.github/workflows/main.yml`, which uploads the repository over FTP to customob.ro. The workflow can also be run manually; do not start it manually without George's explicit OK. A push whose commit message contains `[skip ci]` or another GitHub-recognised skip token will bypass the workflow.
- The deployment tracks previously uploaded files in a server-side state file (`.ftp-deploy-sync-state.json`) and removes files that were previously tracked but are no longer in the uploaded set. The `clean-dir: true` setting in the workflow is not a recognised input for the pinned action version and has no effect. The action does not delete files on the server that were never tracked. Before this PR, the exclude list used a multi-line YAML block format that the action does not parse; no files were excluded. This commit fixes the format to the required bracketed form; the first deployment after merging will remove previously tracked copies of now-excluded files from the server. Do not remove files or change deployment settings without checking the effect on production.
- This repository is public, and most files committed here are also uploaded to the public web root. Only the paths excluded in the workflow are left out of the upload; see `.github/workflows/main.yml` for the full list. Do not commit confidential information.

## Git and pull requests

- Create short-lived branches from `main` and make all changes through pull requests. Never push directly to `main`, force-push, or rewrite pushed history.
- Keep pull requests small and document what changed and why.
- Use [Conventional Commits](https://www.conventionalcommits.org/) (for example, `docs: add README, AGENTS.md and CHANGELOG`).
- Record changes in [CHANGELOG.md](CHANGELOG.md), following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
- For visual changes, include before and after screenshots at **375, 768 and 1280 px**.
- The optional hook in `.githooks/pre-commit` updates every `<lastmod>` in `sitemap.xml` and stages that file. Enable it only when that behaviour is wanted: `git config core.hooksPath .githooks`.

## Review and approval

- Every pull request needs an independent review from SOLON **Quality Bot** using `/code-review`, tied to the exact head commit SHA. If the branch changes after review, request a new review for the new head SHA.
- Authors never approve their own work.
- Get George's explicit OK before **each** merge until a staging or preview environment exists. Approval for one pull request does not cover another.

## Secrets

- Store secrets only in GitHub secrets or another approved secret store (environment variables or Vault). Never put secrets in code, logs, issues, pull requests or chat.
- This public repository must never contain credentials.

## Quality

- Meet **WCAG 2.2 AA** and design mobile-first, keeping the brand colours and fonts listed in [README.md](README.md).
- Meet Core Web Vitals: **LCP < 2.5 s**, **INP < 200 ms**, **CLS < 0.1**.
- Preview changes locally and check the affected pages and links.
- When changing styles, note that `css/style.css` is what the website serves. `scss/style.scss` contains a brand-token reference stub and is not compiled; do not compile it over `css/style.css`. No deployment step compiles SCSS.

## Content

- Write website and client-facing copy in **Romanian**. Write internal documentation in **English**.
- Never invent client facts such as prices, delivery terms, guarantees, addresses or testimonials. Use only information provided by the client or already published on the live website, and ask George for anything missing.
- Get George's approval before changing legal, privacy or contractual text.

## Rollback

- Open a pull request that reverts the problematic pull request, have it reviewed, and get George's OK to merge it. Merging the revert into `main` redeploys through the same workflow.
- Check the workflow run and the live website afterwards. Files removed from the repository are also removed from the server on the next deployment; a Git revert that restores them to the repository will cause them to be re-uploaded. Server-only files that were never tracked by the action are not affected by a revert deployment.
