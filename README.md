# fooddeliveryapp.branditudeglobal.com

Publishing-only repo. It contains no app code.

The restaurant ordering software lives in [branditude-growth-plan](https://github.com/kunalahuja392/branditude-growth-plan) (`web/` + Supabase), the same code as scale.branditudeglobal.com. The workflow in `.github/workflows/publish.yml` copies `web/` from there every 15 minutes (only when there's a new commit), adds `CNAME fooddeliveryapp.branditudeglobal.com`, and deploys to GitHub Pages. To publish right away: Actions → Publish food delivery site → Run workflow.

On a `food deliveryclubs.*` address the store opens in food delivery mode (Game Club plans, food delivery headline). Edit the headline in Admin → Settings → Gaming store.
