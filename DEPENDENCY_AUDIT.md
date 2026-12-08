# CapCut Pro dependency audit

This audit covers the standalone `archivv-nptel/capcut-pro` checkout.

| Finding | Count | Scope |
| --- | ---: | --- |
| External Git dependencies | 0 | No `.gitmodules`, Git submodule entries, Git URLs in package dependencies, Cargo `git` declarations, or Git sources in `Cargo.lock`. Bun and Cargo resolve packages through their registries. |
| Application telemetry or analytics SDKs | 0 | No telemetry or analytics SDKs declared or used by the web, API, or desktop apps. TanStack Devtools provides local development diagnostics. |

The installed development tools pull in the `@opentelemetry/api` interfaces transitively. Wrangler also has its own CLI usage telemetry, which can be disabled with `WRANGLER_SEND_METRICS=false`.

## External build archives

- [`crates/media/setup/ffmpeg.json`](crates/media/setup/ffmpeg.json) pins FFmpeg **8.1.3**. It lists the source archive from `ffmpeg.org` and prebuilt LGPL shared libraries for Linux and Windows from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases). The setup script verifies each downloaded archive against its pinned SHA-256 checksum.
- The [Media dependencies workflow](.github/workflows/media-deps.yml) downloads the pinned [mstorsjo/llvm-mingw](https://github.com/mstorsjo/llvm-mingw/releases) binary archive and checks its SHA-256 before cross-compiling FFmpeg for Windows. It builds FFmpeg from the pinned source archive and publishes the resulting archives and checksums to GitHub Releases in `archivv-nptel/capcut-pro`.

Bun dependencies, Cargo crates, and downloaded FFmpeg and LLVM-MinGW archives stay outside version control.

## Cloudflare configuration

- Wrangler deploys the `capcut-pro-api` and `capcut-pro-web` Workers. The web Worker defaults to the account's `workers.dev` hostname. Set a custom route in the web Wrangler configuration if you manage a domain in Cloudflare.
- `moon run root:upload-logos` reads `R2_BUCKET` from a root `.env.local`. The example uses `capcut-pro-assets`. Create the target R2 bucket before uploading the SVGs.
- Remote deployments and R2 uploads require Cloudflare authentication. In CI, provide `CLOUDFLARE_API_TOKEN` with the permissions for the operation and set `CLOUDFLARE_ACCOUNT_ID` for the target account. Store the token in the CI secret store. Local development and dry-run builds work without these credentials.

## Licenses

The project is distributed under the [MIT License](LICENSE), which retains the original `Copyright 2026 OpenCut` notice. The pinned FFmpeg builds use LGPL-2.1-or-later. The media setup and release workflow include FFmpeg's license files with the artifacts.
