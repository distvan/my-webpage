# dobrenteiistvan.hu_homepage

Source code for [www.dobrenteiistvan.hu](https://www.dobrenteiistvan.hu), a Jekyll-based static site.

## Local development

With Docker Compose:

```
docker compose up
```

The site is then available at http://localhost:4000

## Deploy process

This repo is **private** and does not directly serve GitHub Pages. The actual hosting happens in the public [`distvan/my-webpage`](https://github.com/distvan/my-webpage) repo (`master` branch, legacy GitHub Pages build, custom domain `www.dobrenteiistvan.hu`).

Every push to `main` automatically deploys via the `.github/workflows/deploy.yml` workflow:

1. Checkout + Ruby setup
2. `bundle exec jekyll build` — builds the site into the `_site` directory
3. The contents of `_site` are pushed to the `master` branch of the `distvan/my-webpage` repo (using the [`peaceiris/actions-gh-pages`](https://github.com/peaceiris/actions-gh-pages) action), fully replacing what's there

The push is authenticated with a dedicated **SSH deploy key**:

- The public key is registered on the `my-webpage` repo with write access, scoped to that repo only
- The private key is stored in this repo as the `DEPLOY_KEY` Actions secret (Settings → Secrets and variables → Actions)

To trigger a manual redeploy: GitHub Actions → *Deploy to GitHub Pages* → *Run workflow*.
