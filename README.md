# Mozilla Hosting

A small, static hosting site served with GitHub Pages.

## Deployment setup

The workflow automatically enables Pages and deploys the site on pushes to
`main` using the built-in `GITHUB_TOKEN`. The workflow requires `contents: read`,
`pages: write`, and `id-token: write` permissions; no additional secret is
needed.

## Local preview

From the repository root, run:

```sh
python3 -m http.server 4173
```

Then open `http://localhost:4173`.