# Mozilla Hosting

A small, static hosting site served with GitHub Pages.

## Deployment setup

In repository **Settings → Pages**, select **GitHub Actions** as the build and
deployment source once. After that, the workflow deploys the site on pushes to
`main` using the built-in `GITHUB_TOKEN`; it requires `contents: read`,
`pages: write`, and `id-token: write` permissions. No additional secret is
needed.

## Local preview

From the repository root, run:

```sh
python3 -m http.server 4173
```

Then open `http://localhost:4173`.