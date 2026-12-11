# fooddeliveryapp.branditudeglobal.com

Publishing-only repo. It contains no app code.

The restaurant ordering software lives in [branditude-growth-plan](https://github.com/kunalahuja392/branditude-growth-plan) (`web/` + Supabase), the same code as scale.branditudeglobal.com. The workflow in `.github/workflows/publish.yml` copies `web/` from there every 15 minutes (only when there's a new commit), adds `CNAME fooddeliveryapp.branditudeglobal.com`, and deploys to GitHub Pages. To publish right away: Actions → Publish food delivery site → Run workflow.

On a `fooddeliveryapp.*` address the home page opens the restaurant ordering page (/restaurant-app) and `/r/<name>` opens each restaurant's ordering app. Division settings: Admin → Food delivery.
