# ci-templates

Reusable GitHub Actions workflows shared by my apps. No secrets live here.

| Workflow | What it does | Inputs |
|---|---|---|
| `release.yml` | build, scan, push to GHCR, sign, open a deploy PR | `app` |

Pin to `@v1`. `v1` moves with compatible changes; `v1.x.y` tags never move.
GitHub's own actions are the only ones used, pinned by commit; tools are pinned by checksum.
