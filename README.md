# Mozilla Hosting

A small, static hosting site served with GitHub Pages.

## Deployment setup

The workflow automatically enables Pages and deploys the site on pushes to
`main`. Before the first run, add a repository Actions secret named
`PAGES_DEPLOY_TOKEN`. Its personal access token must be authorized as a
repository administrator and have access to this repository; the workflow
uses it to create the Pages site. The workflow's `GITHUB_TOKEN` is still used
for the deployment itself.

## Local preview

From the repository root, run:

```sh
python3 -m http.server 4173
```

Then open `http://localhost:4173`.