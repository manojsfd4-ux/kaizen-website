# Kaizen Enterprises — kaizenenter.com

Static website for **Kaizen Enterprises**, Safidon (Haryana) — electrical control
panels, truck panel bodies, poultry raking machines, and metal finishing services.
No build step: plain HTML, CSS and JavaScript.

## Files

```
index.html              → the whole website
404.html                → shown if someone opens a wrong link
assets/
  control-panels.jpg    → control panel range
  panel-bodies.jpg      → truck panel body
  poultry-raking.jpg    → poultry raking machine
  og-image.jpg          → preview picture for WhatsApp / Facebook links
  favicon.svg           → browser tab icon
  apple-touch-icon.png  → icon when saved to a phone home screen
CNAME                   → custom domain (kaizenenter.com)
robots.txt              → lets search engines crawl the site
sitemap.xml             → page list for Google
.nojekyll               → tells GitHub Pages to serve files as-is
```

## How to update the site on GitHub

1. Open your repository on github.com.
2. Click **Add file → Upload files**.
3. Drag in everything from this folder (keep the `assets` folder as a folder).
4. Click **Commit changes**.
5. The live site updates in about a minute. Press **Ctrl+F5** in the browser to
   see changes immediately.

## Changing things later

| What to change | Where |
|---|---|
| Phone number | search `7056665110` in `index.html` |
| Email | search `kaizenenterindia@gmail.com` |
| Address | search `Purani Chungi` |
| Product photos | replace the file in `assets/`, keep the same filename |
| Social media links | footer — look for `class="social"` |

### Adding social media pages
The footer currently links to WhatsApp, phone, email and the map. To add
Facebook / Instagram / LinkedIn, replace one of those `<a href="...">` tags in
the `class="social"` block with your page URL.

## Notes

- The enquiry form does not need a server — it opens WhatsApp with the message
  already typed, addressed to +91 70566 65110.
- The site works even if JavaScript is blocked; content stays readable.
- Tested with no horizontal scrolling from 320px (small phones) up to 1920px.
