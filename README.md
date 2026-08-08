# Kaizen Enterprises — Company Website

Static website for **Kaizen Enterprises** (Safidon, Haryana) — electrical control
panels, panel bodies, poultry raking machines, and metal finishing services.
Built as a single-page site with no build step. Just static HTML/CSS/JS.

## Files

```
index.html          → the whole website
assets/             → product photos
  control-panels.jpg
  panel-bodies.jpg
  poultry-raking.jpg
CNAME               → custom domain (kaizenenter.com)
.nojekyll           → tells GitHub Pages to serve files as-is
```

---

## Option A — Publish from the GitHub website (no commands)

1. Create a GitHub account at https://github.com (if you don't have one).
2. Click **New repository** (top-right **+** → *New repository*).
   - Repository name: `kaizen-website` (any name works)
   - Visibility: **Public**
   - Click **Create repository**.
3. On the new repo page click **uploading an existing file**.
4. Drag **all** these into the box: `index.html`, the `assets` folder,
   `CNAME`, `.nojekyll`. Click **Commit changes**.
5. Go to **Settings → Pages** (left sidebar).
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` and folder `/ (root)` → **Save**.
6. Wait ~1 minute. Your site goes live at:
   `https://<your-username>.github.io/kaizen-website/`

## Option B — Publish with Git (command line)

```bash
git init
git add .
git commit -m "Kaizen Enterprises website"
git branch -M main
git remote add origin https://github.com/<your-username>/kaizen-website.git
git push -u origin main
```

Then do step 5 above (Settings → Pages) to turn Pages on.

---

## Connect your own domain (kaizenenter.com)

The `CNAME` file already sets the domain to **kaizenenter.com**.
After Pages is live:

1. In **Settings → Pages → Custom domain**, confirm `kaizenenter.com` is filled
   in, then tick **Enforce HTTPS** (available after DNS verifies).
2. At your **domain registrar** (where you bought kaizenenter.com), add these DNS
   records:

   **Apex domain (kaizenenter.com)** — four A records:
   ```
   A   @   185.199.108.153
   A   @   185.199.109.153
   A   @   185.199.110.153
   A   @   185.199.111.153
   ```
   **www subdomain:**
   ```
   CNAME   www   <your-username>.github.io
   ```
3. DNS can take a few minutes to a few hours. Once it resolves, the site loads at
   https://kaizenenter.com.

> If you are **not** using a custom domain yet, delete the `CNAME` file — the site
> will simply stay on the `github.io` URL.

---

## Editing content later

- Phone / email / address: search for them in `index.html` and replace.
- Social links: find the `class="social"` block in the footer and the top nav —
  replace the `href="#"` values with your Facebook / Instagram / LinkedIn URLs.
- Product photos: replace the files in `assets/` (keep the same filenames).
