# Publishing the demos (GitHub Pages)

This folder is the GitHub Pages site for the free app demos. `python3 -m ppc_build site` rewrites it from
`01_Pipeline/products/*/site/`; do not edit it by hand.

First time (Daniyal, about 5 minutes; ADR_app_build_type.md A4):
1. On github.com create a PUBLIC repository `plainsight-apps` (no README).
2. In PowerShell:
   cd "C:\Users\Daniyal\Desktop\08 Project Gumroad\Etsy\02_Demo_Site"
   git init -b main
   git add -A
   git commit -m "Plainsight demos"
   git remote add origin https://github.com/<username>/plainsight-apps.git
   git push -u origin main
3. Repository Settings > Pages > Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. Put `base_url: "https://<username>.github.io/plainsight-apps"` under `hosting:` in 01_Pipeline/config.yaml (or tell Claude the username).

Every later update: `python3 -m ppc_build site`, then here: `git add -A`, `git commit -m "Update demos"`, `git push`.
Then `python3 -m ppc_build site --check` confirms each demo is live and records it in product.yaml (app.demo_url, app.demo_checked).
