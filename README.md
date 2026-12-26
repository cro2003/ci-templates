# ci-templates

Reusable GitHub Actions workflows shared by my apps. No secrets live here.

| Workflow | What it does | Inputs |
|---|---|---|
| `pr-checks.yml` | the Dockerfile's `test` stage (lint, tests), image build, scan | none |
| `release.yml` | build, scan, push to GHCR, sign, open a deploy PR | `app` |
| `preview.yml` | runs the PR at `<app>-pr-<number>.preview.chiragrai.de` while it has the label `preview` | `app` |

Pin to `@v1`. `v1` moves with compatible changes; `v1.x.y` tags never move.
GitHub's own actions are the only ones used, pinned by commit; tools are pinned by checksum.
