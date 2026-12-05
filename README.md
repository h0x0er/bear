# Bear

A minimal personal site built with [Hugo](https://gohugo.io/) and the [Bear Cub theme](https://github.com/clente/hugo-bearcub), a Bear Blog-inspired Hugo theme.

## Run locally

```sh
hugo server
```

Then open the local URL printed by Hugo (usually http://localhost:1313/).

## Build

```sh
hugo --minify
```

The theme is tracked as a Git submodule in `themes/hugo-bearcub`.

The local `layouts/partials/nav.html` keeps the single-language navigation compatible with current Hugo versions; it omits Bear Cub's language-switch links because this site currently has one language.

## Deploy to GitHub Pages

The workflow in `.github/workflows/deploy.yml` builds and deploys on pushes to `main` (or via manual workflow dispatch). Create the GitHub repository as `h0x0er/bear`, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**, then push this repo to `main`. The configured site URL is `https://h0x0er.github.io/bear/`.
