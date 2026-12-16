# TR3600 v1 — OpenWrt 25.12 GitHub Actions build

This branch (`tr3600-openwrt`) contains only the Cudy TR3600 v1 build inputs
and a GitHub Actions workflow.  `main` and the Releases remain untouched (AX5).

## What the workflow builds

`.github/workflows/build-tr3600.yml` exposes `workflow_dispatch` and runs on
`ubuntu-24.04` with a 360-minute job timeout.  GitHub only makes a workflow
dispatchable when the file exists on the default branch (`main`, which must
stay untouched for AX5), so the workflow also has a `push` trigger limited to
this branch and `tr3600/**` paths.  The first run is therefore started by
pushing the branch; after that, use Run workflow.  It:

1. Frees disk space on the runner and installs the OpenWrt build dependencies.
2. Clones `openwrt/openwrt` branch `openwrt-25.12`, fetches PR #24596 head,
   and checks out that PR head.
3. Verifies and applies, in order:
   `tr3600/patches/cudy-tr3600-v1-fixes.patch`,
   `tr3600/patches/tr3600-local-fixes.patch`.
   It asserts the PR tree and the after-patch tree hashes, so an updated PR or
   changed patch cannot silently change the image.
4. Updates the feeds from `tr3600/feeds.conf` and pins them to the commits used
   by the reference server build, installs all feeds, applies
   `tr3600/config.seed`, runs `make defconfig`, verifies the required symbols,
   `make download`, and `make -j$(nproc)`.
5. Verifies the sysupgrade/initramfs image and manifest, writes SHA256 sums,
   and uploads `openwrt/bin/targets/mediatek/filogic/*` as an artifact for
   10 days (including `BUILD-INFO.txt`, `tr3600-*` metadata and config).

The workflow is single-shot: it does not retry `make` with different flags.
The image contains **no** UA3F apk, ShellCrash or subscription/account
configuration; those are installed at runtime.

## Pinned inputs

| item | value |
|---|---|
| OpenWrt base | `openwrt-25.12` `9495b6e74aea9f56b1da345e26382fa37aef04f9` |
| PR #24596 head | `046aec0dccd90f5a156cb8e9725c121c81955dd3` (tree `86c83d9a…`) |
| after cudy fixes patch | tree `1b98568f59e94d20f57aaf1b4ed09d2f3c76f04a` |
| after local fixes patch | tree `c7a2495f37425c255febd0e83cd642a9dc9cd195` |
| `cudy-tr3600-v1-fixes.patch` | sha256 `18d2461f…e102` (hyqhyq3 @ `a9aa917`) |
| `tr3600-local-fixes.patch` | sha256 `0132f5b4…1c26` |
| feeds (luci/packages/routing/telephony) | `a08b85e2…`, `66ab3f77…`, `b2097c85…`, `2618106d…` |

The reference build on the Linux build host used the same base/PR/patch/feeds
inputs.  The host builds from Gitee mirrors with a `dl/` predownload cache;
this CI build uses GitHub feeds directly and lets `make download` fetch
everything.  Package selection is identical (`tr3600/config.seed`), apart from
filesystem paths and host toolchain version.

## Triggering

Actions → "Build TR3600 v1 OpenWrt 25.12" → Run workflow on branch
`tr3600-openwrt`.  Do not push to `main`; do not create Releases in this
workflow.  The artifact and the `BUILD-INFO.txt` contain the exact commits,
hashes and package list for the run.
