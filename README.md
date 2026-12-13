# 714 Creations — GitHub Pages site

A lightweight, static storefront for custom and corporate gifts. This repo is separate from the private `714-creations` project so its build notes and source assets stay private.

## Publish

The site deploys from the `main` branch with GitHub Actions. In the repository, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source. The workflow in `.github/workflows/pages.yml` then publishes the files at the repository root.

Expected URL: <https://714hub.github.io/714-creations-site/>

Every push to `main` starts a new deployment. The workflow can also be started from the Actions tab.

## Update the site

Edit `index.html` and commit to `main`. The site uses plain HTML, CSS and browser-native links; it has no paid builder, build step, package installs or server runtime.

Shop, checkout and current product inventory remain on the linked Shopify storefront. GitHub Pages serves the public information site and cannot run the existing Next.js server actions for quote handling or Stripe. Never commit private business information or payment keys to this public repo.
