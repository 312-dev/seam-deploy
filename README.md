# seam-deploy

The Render Blueprint for a [Seam Gateway](https://seam.312.dev): the server that runs your bridges, set up from the Seam app. This repository holds only `render.yaml`. It creates one web service, `seam-gateway`, on Render's Starter plan with a 1 GB disk, running the public image `ghcr.io/312-dev/seam-server` pinned by digest, with auto-deploy off (the Seam app tells you when a new image is ready). It asks you nothing on the review screen.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/312-dev/seam-deploy)

Normally you reach this button from the Seam app, which walks you through it. A Gateway on Render costs $19.99 once, paid to Seam after everything works, plus about $7 a month billed by Render directly. On your own hardware it is free. Refunds: 14 days, any reason.

## Licence

This repository is a configuration file, licensed under the Apache License 2.0 (`LICENSE`). The server image it deploys is Seam's own software under its own licence (FSL-1.1-ALv2), and is not covered by this licence.
