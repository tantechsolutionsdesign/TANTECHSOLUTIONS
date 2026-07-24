# TAN TECH Solutions — Website

A single-file, static website (`index.html`) for TAN TECH Solutions. No build step, no dependencies to install — it's ready to deploy as-is.

## Deploy to GitHub Pages

**Option A — new repository**
1. Create a new GitHub repository (e.g. `tantechsolutions-site`).
2. Upload the contents of this zip to the repository root — `index.html` and `.nojekyll` should sit at the top level, not inside a subfolder.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set **Branch** to `main` (or whichever branch you pushed to) and folder to `/ (root)`. Save.
6. GitHub will publish the site at `https://<your-username>.github.io/<repository-name>/` within a minute or two.

**Option B — command line**
```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repository-name>.git
git push -u origin main
```
Then enable Pages as in steps 3–5 above.

## Using a custom domain (e.g. www.tantechsolutions.co.in)

1. In **Settings → Pages → Custom domain**, enter your domain and save (this creates a `CNAME` file in the repo automatically).
2. At your domain registrar, add:
   - A `CNAME` record pointing `www` to `<your-username>.github.io`, or
   - `A` records for the apex domain pointing to GitHub's Pages IPs (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153).
3. Wait for DNS to propagate (can take up to 24 hours), then re-check the custom domain field in Settings → Pages — GitHub will confirm once it's verified and can auto-enable HTTPS.

## Notes

- `.nojekyll` tells GitHub Pages not to run Jekyll processing, which is unnecessary here and can occasionally interfere with plain static sites.
- The site is a single self-contained HTML file (fonts load from Google Fonts over the network; everything else, including the images used, is embedded inline) — no other assets to manage.
- Before going live, update the placeholder email and site URL in the "Contact" and footer sections of `index.html` to your real ones.
