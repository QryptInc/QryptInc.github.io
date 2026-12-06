# Qrypt Docs site

This repo hosts the content for [docs.qrypt.com](https://docs.qrypt.com/).

The site is built with the static site generator [Hugo](https://gohugo.io/) and served by GitHub Pages from the `docs/` folder on the `main` branch. The built site is committed to the repo, so every change needs a rebuild before it is merged.

## Updating the docs

1. Install Hugo extended **v0.154.5** (the version the site is built with), or open the repo in the devcontainer.
2. Clone with the theme submodule: `git clone --recurse-submodules`, or run `git submodule update --init` in an existing clone.
3. Make changes in the [content](./content) directory.
4. Preview locally with `hugo server`.
5. Build the site with `hugo --cleanDestinationDir`. This writes the output to `docs/`.
6. Commit the content changes and the rebuilt `docs/` folder together, then open a pull request.
