# The demo site (GitHub Pages)

This public repository holds the free demos of the Plainsight apps, the pin images and the privacy page. The demo pages, index.html,
404.html, privacy.html and this file are written by `python3 -m ppc_build site` in the private repo etsy-pipeline; do not edit them by hand.

To update the demos (Claude, in a chat where Daniyal says yes; it needs no PC):
1. Clone etsy-pipeline, and clone this repository (`plainsight-apps`) into it as `02_Demo_Site`.
2. In `01_Pipeline`: `python3 -m etsypipe.cloud load <slug>` for every app product, then `python3 -m ppc_build site`.
3. Here: look at `git diff --stat`, then `git add -A`, `git commit -m "Update demos"`, `git push`.
4. When Pages has rebuilt: `python3 -m ppc_build site --check` confirms each demo is live and records it in product.yaml
   (app.demo_url, app.demo_checked).
