# joshfinley.github.io

Personal blog, built with [Zola](https://www.getzola.org) and the [wiki-like](https://github.com/aterenin/wiki-like) theme (git submodule in `themes/wiki-like`).

## Layout

- `content/posts/`: current posts.
- `content/archive/`: posts carried over from the old Hugo site. Each has an alias for its old `/posts/<file-name>/` URL.
- `sass/main.scss`: theme styles plus local overrides (code blocks, menu, dark-mode colours).
- `templates/page.html`: adds the "archived post" note to pages under `archive/`.

## Local development

```sh
git submodule update --init
zola serve
```

## Deploy

Pushing to `main` runs `.github/workflows/workflow.yaml`, which builds the site and deploys it to GitHub Pages. In the repository settings, Pages must use "GitHub Actions" as its source.
