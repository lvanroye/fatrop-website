# Fatrop website

Sources of the [Fatrop documentation](https://meco-group.github.io/fatrop/), built with Sphinx.

Images and videos are stored with [Git LFS](https://git-lfs.com): install it before cloning.

## Build locally

```sh
pip install -r requirements.txt
sphinx-build -b html . _build/html
```

## Deploy

The site is built and deployed by the `gh-pages.yml` workflow of [meco-group/fatrop](https://github.com/meco-group/fatrop), which keeps it at `meco-group.github.io/fatrop/`. Pushing here does not deploy; after merging to `main`, run:

```sh
gh workflow run gh-pages.yml -R meco-group/fatrop
```
