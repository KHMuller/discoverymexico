# Discovery México

Archived selection of Discovery Mexico articles, prepared for GitHub Pages.

The site is set up as a Jekyll project site under the GitHub account `KHMuller`:

`https://khmuller.github.io/discoverymexico/`

`khmuller.github.io` is already used by the personal site, so this archive is published as a project repository.

## Pages

- `/discoverymexico/` Inicio
- `/discoverymexico/historia/`
- `/discoverymexico/arqueologia/`
- `/discoverymexico/cultura/`
- `/discoverymexico/ecologia/`
- `/discoverymexico/presidentes-de-mexico/`

The previous site is kept in `old/` for reference, favicons, and logos. Jekyll excludes that folder from the published site.

## GitHub Pages later

1. Create a repository named `discoverymexico` in the `KHMuller` account.
2. From this folder:

```bash
git add .
git commit -m "Prepare Discovery México archive for GitHub Pages"
git branch -M main
git remote add origin git@github.com:KHMuller/discoverymexico.git
git push -u origin main
```

3. In the repository, open **Settings → Pages** and set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.

GitHub Pages will build the Jekyll site automatically.

## Local preview

```bash
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000/discoverymexico/`.
