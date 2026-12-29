# Catching Sunshine

Jewel's personal vlog website. Live at https://catching-sunshine.pages.dev/

## Change the profile photo

Replace `images/profile.jpg` with your own photo, keeping the exact same
file name and folder. Commit and push. Once Cloudflare Pages is connected
to this repository (or the GitHub Action below is set up), the site
redeploys automatically and every profile-photo spot updates.

Tip: use a square photo, at least 800x800 px.

## Push to GitHub (first time)

Create an empty repository named `catching-sunshine` on GitHub
(no README, no .gitignore), then in this folder run:

```bash
git init
git add .
git commit -m "Catching Sunshine website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/catching-sunshine.git
git push -u origin main
```

## Auto-deploy to Cloudflare Pages

Option A (simplest): In Cloudflare dashboard -> Workers & Pages ->
Create -> Pages -> Connect to Git, pick this repository.
Build command: (leave empty). Build output directory: `/`.
Note: this creates a new Pages project; to keep the
catching-sunshine.pages.dev address, delete the old Direct Upload
project first, then name the Git-connected project `catching-sunshine`.

Option B: Keep the existing project and deploy from GitHub Actions
using Wrangler. Add repository secrets `CLOUDFLARE_API_TOKEN`
(Pages edit permission) and `CLOUDFLARE_ACCOUNT_ID`, then enable
`.github/workflows/deploy.yml` in this repo.
