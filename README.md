# joshfinley.github.io

Personal blog, built with [Zola](https://www.getzola.org) and the [wiki-like](https://github.com/aterenin/wiki-like) theme (git submodule in `themes/wiki-like`).

## Layout

- `content/posts/`: posts. Posts from the old Hugo site keep aliases for their old `/posts/<file-name>/` and `/archive/<slug>/` URLs.
- `sass/main.scss`: theme styles plus local overrides (code blocks, menu, dark-mode colours).

## Local development

```sh
git submodule update --init
zola serve
```

## Deploy

Pushing to `main` runs `.github/workflows/workflow.yaml`, which builds the site and deploys it to GitHub Pages. In the repository settings, Pages must use "GitHub Actions" as its source.
