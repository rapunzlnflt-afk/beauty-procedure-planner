# Cosmetic Surgery Planner

Procedure planning PWA by CleartrackApps: cost breakdown, physician selection, consultation questions, travel budget, savings tracker, receipts, documents, medications and a photo log. Records stay on the device.

- **Live app:** https://cleartrackapps.com/beauty-procedure-planner/
- **Demo repo:** https://github.com/rapunzlnflt-afk/beauty-planner-demo

The app is `index.html`, with `sw.js` for offline use. Records are stored in the `beautyPlannerDB` database.

## Release

1. Bump `CACHE_NAME` in `sw.js`.
2. Push to `main`. GitHub Pages deploys it.

`index.html` has mixed line endings, and `.gitattributes` turns off conversion. Keep it that way so small edits stay small.

All CleartrackApps apps and demos share the cleartrackapps.com origin, so they share one browser storage area. Keep database and cache names unique to this app.
