# pasta-static

Static `musl`-linked Linux binaries of [`pasta`](https://passt.top/) (from [`https://passt.top/passt`](https://passt.top/passt)) for rootless container networking (`linux-amd64`, `linux-386`, and `linux-arm64`).

This repository does **not** mirror the upstream git history. Each release fetches the pinned upstream tag, builds `pasta` statically inside Alpine Linux (`musl`), and publishes:

- `pasta-linux-{amd64,386,arm64}` — standalone statically linked `pasta` executables
- `pasta-<version>-linux-{amd64,386,arm64}.tar.gz` — archive containing `pasta` and upstream `LICENSES/`
- `passt-<version>-src.tar.gz` — exact corresponding upstream source tarball (including `LICENSES/`)
- `SHA256SUMS` — SHA-256 checksums for all release assets

## Upstream & License

- **Upstream project:** <https://passt.top/> (`https://passt.top/passt`)
- **License:** `GPL-2.0-or-later AND BSD-3-Clause` (see `LICENSES/` inside the release archives and source tarball)

Each release includes the exact corresponding upstream source archive (`passt-<version>-src.tar.gz`) to satisfy GPL-2.0 source distribution requirements.

## Creating a Release

Push a tag matching the upstream `passt` tag (or update `VERSION` and trigger `workflow_dispatch`):

```bash
git tag 2026_12_23.4f22a85
git push origin 2026_12_23.4f22a85
```

You can also run the **Release** workflow manually via GitHub Actions (`workflow_dispatch`) with an optional `passt_ref` input to test-build any upstream tag or commit without creating a release.
