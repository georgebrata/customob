# AGENTS.md

Rules for agents and contributors working on the CustoMob website. See [README.md](README.md) for the stack, local preview and deployment.

## Production

- `main` is production. Every push to `main` immediately triggers `.github/workflows/main.yml`, which uploads the repository over FTP to customob.ro. The workflow can also be run manually; do not start it manually without George's explicit OK.
- The deployment uses `clean-dir: true`, which can delete files on the server that are not in the repository. Do not remove files or change deployment settings without checking the effect on production.
- This repository is public, and most files committed here are also uploaded to the public web root. Only the paths excluded in the workflow, including `README.md`, are left out of the upload. Do not commit confidential information.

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
- When changing styles, note that `css/style.css` is what the website serves and that `scss/style.scss` has drifted from it. No deployment step compiles SCSS.

## Content

- Write website and client-facing copy in **Romanian**. Write internal documentation in **English**.
- Never invent client facts such as prices, delivery terms, guarantees, addresses or testimonials. Use only information provided by the client or already published on the live website, and ask George for anything missing.
- Get George's approval before changing legal, privacy or contractual text.

## Rollback

- Open a pull request that reverts the problematic pull request, have it reviewed, and get George's OK to merge it. Merging the revert into `main` redeploys through the same workflow.
- Check the workflow run and the live website afterwards. Files that existed only on the server and were removed by `clean-dir` are not restored by a Git revert.
