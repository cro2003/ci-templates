# ci-templates

Reusable GitHub Actions workflows shared by my apps. No secrets live here.

| Workflow | What it does | Inputs |
|---|---|---|
| `pr-checks.yml` | the Dockerfile's `test` stage (lint, tests), image build, scan | none |
| `release.yml` | build, scan, push to GHCR, sign, open a deploy PR | `app` |
| `preview.yml` | runs the PR at `<app>-pr-<number>.preview.chiragrai.de` while it has the label `preview` | `app`, optional secret `PREVIEW_ENV` |

**`PREVIEW_ENV`** is for previews that need a real key, e.g. for an outside API. Previews are public, so use separate
keys with a low limit, never production ones. Pass it on with `secrets: { PREVIEW_ENV: "${{ secrets.PREVIEW_ENV }}" }` and add
`{ path: .env.preview.secret, format: raw }` to `env_file` in `compose.preview.yml`. The file is empty when the secret isn't set.

Pin to `@v1`. `v1` moves with compatible changes; `v1.x.y` tags never move.
GitHub's own actions are the only ones used, pinned by commit; tools are pinned by checksum.
