# Slipstream downloads

Windows builds of Slipstream, an iRacing overlay (relative with iRating and
license, braking marker trainer, voice spotter, race recap).

Download `Slipstream-Setup-<version>.exe` from the
[latest release](../../releases/latest) and run it. Installed copies update
themselves from this page.

This repo holds only the finished builds. Each release has a
`SHA256SUMS.txt` that the app checks before installing an update.

## For maintainers

The builds are made here, by `.github/workflows/build.yml`, because standard
GitHub runners are free for public repos. The workflow fetches the private
code with a read-only deploy key (secret `SLIPSTREAM_DEPLOY_KEY`), runs the
tests, builds the installer and publishes the release. Start it by pushing a
tag `vX.Y.Z` here or with Actions > build > Run workflow. The header of the
workflow file explains the details; the change history is kept in the code
repo's `CHANGELOG.md`.
