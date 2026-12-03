# AGENTS.md - snowgate/sol (`sol.snowgate.dev`)

Universal core (`C:\Users\jpm05\Documents\AGENTS.md`) and `C:\Users\jpm05\Documents\snowgate\AGENTS.md` govern without restatement.

## Scope

1. **This repo is the source tree** for `sol.snowgate.dev` (`erastudil/sol-snowgate-dev`): a single-file static dashboard (`index.html`, no build step). Author content here; there is no separate upstream tree.
2. **Deploy:** a push to `main` runs `.github/workflows/deploy.yml` (GitHub Pages); the `CNAME` file binds `sol.snowgate.dev`. DNS for `snowgate.dev` is managed in Vercel. `vercel.json` is an alternate-host config kept in the tree; the Pages workflow is the configured deploy path. `deploy_sol_snowgate.ps1` / `.sh` are one-time bootstrap scripts (they create the GitHub repo) - they are not the deploy path and fail against the existing repo.
3. **Testing & 5S hygiene (`Documents\AGENTS.md`):** no test suite lives here; verify changes by serving the folder locally and checking the rendered dashboard end to end, and against the live route after deploy. Keep `git status` clean and pushed.
