# Bug Core package repository

Signed pacman repo for Bug Core. Packages only - no source code, no private keys.

    [bugcore]
    SigLevel = Required DatabaseRequired
    Server = https://cozmicbugz.github.io/bugcore-repo/$arch

## Publishing (how this repo is deployed)

This site is deployed by **GitHub Actions** (`.github/workflows/pages.yml`):
every push to `main` stages the repo content, injects large package files,
and deploys it as a Pages artifact. The public URL is unchanged:

    https://cozmicbugz.github.io/bugcore-repo/$arch

### The 100 MB rule

**Never commit a file over 100 MB to this git repo.** GitHub rejects such
pushes outright, and Git LFS is not a workaround: Pages serves LFS pointer
files as 134-byte stubs, which makes pacman fail checksum verification and
abort the whole update (this actually happened with bugcore-browser on
2026-12-14 and jammed every publish behind it).

Package files over 100 MB (currently only `bugcore-browser`) are stored as
assets on the **`pkg-assets-v1`** release of this repo. The deploy workflow
downloads them into `x86_64/` before uploading the Pages artifact, so pacman
fetches them from the normal repo URL. A stub guard in the workflow refuses
to deploy if any package file is suspiciously small.

To ship a new large package: upload its `.pkg.tar.zst` as an asset on the
`pkg-assets-v1` release (replace the old version's asset), keep only its
`.sig` and the repo DBs in git, and push as usual.
