# Kitsune Phase 1 — public review site

This repository publishes only the generated Kitsune Phase 1 review package. The authoritative source, engineering history, and working repository remain private in `steve-gibbons/road-rocket`.

The site is deployed from the latest approved GitHub Actions artifact from the private source repository. It contains provisional design-development geometry, not production CAD.

## One-time setup

Add a repository Actions secret named `SOURCE_REPO_TOKEN`. It must be a fine-grained GitHub personal access token scoped to the private `road-rocket` repository with **Actions: read-only** permission. The publisher also refreshes automatically once daily from the latest successful source build. You can run the **Publish Kitsune review site** workflow manually from the Actions tab for an immediate refresh.

The workflow downloads the approved generated artifact and deploys its contents to GitHub Pages. It does not copy source code or engineering history.


On iPhone/iPad, use the embedded model viewers in Safari or the matching USDZ Quick Look links. GLB is an interchange format for compatible 3D software; iOS Files may display a blank preview for GLB and no dedicated GLB app is included.
