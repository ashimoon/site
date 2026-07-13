# ashimoon site

A tiny static site that deploys to **GitHub Pages via GitHub Actions**. It
exists mostly to be *real*: a genuine `build` → `deploy` pipeline on the GitHub
Actions surface, so the [observifai](https://gitea.shimoon.dev/armen/observifai)
board at `observe.shimoon.dev` can watch it as a live **GitHub provider** lane
alongside the Gitea homelab lanes — and so observifai's GitHub provider gets its
first exercise against the real GitHub API (it has been mocks-only until now).

## Layout

- `public/` — the site (`index.html`, `style.css`). Edit freely.
- `.github/workflows/deploy.yml` — `build` (assembles `_site/`, stamps the
  commit sha + time into the page) then `deploy` (publishes to Pages, real
  `github-pages` environment). Two distinct jobs → two lanes on the board.

## One-time setup

1. Create the repo on GitHub (e.g. `ashimoon/site`) and push this directory to
   `main`.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions.** (The
   `deploy-pages` action needs this; without it the deploy job fails.)
3. Push to `main` (or run the workflow manually) — the site publishes to
   `https://ashimoon.github.io/site/` and produces real Actions runs.

## Wiring it into `observe` (done once the token exists)

`observe` reads a Gitea provider today. Adding this repo is additive — the
existing gitea lanes stay on the implicit **default** provider (no change),
and GitHub is added as a **named** provider:

```yaml
# observifai.yaml (observe) — keep the existing singular `provider:` (gitea);
# it becomes the "default" every current pipeline already binds to. ADD:
providers:
  github:
    kind: github
    url: https://github.com
    tokenEnv: GITHUB_TOKEN   # a PAT with `repo` + `actions:read`, in observe.env

pipelines:
  # ... existing gitea lanes unchanged ...
  - id: site
    name: Personal site
    provider: github
    repo: ashimoon/site
    workflow: deploy.yml
    branch: main
    tags: [products]
    stages:
      - key: build
        label: Build
        job: build
      - key: deploy
        label: Deploy
        job: deploy
        deploy: true
        env: github-pages
```

The token itself never lives in config — `tokenEnv` names the env var, and the
secret goes in `observe`'s environment (`/opt/observe/observe.env`), exactly
like `GITEA_TOKEN`.
