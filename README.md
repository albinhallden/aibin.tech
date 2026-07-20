# aibin.tech

Static landing page for aibin.tech.

## Structure

- `docs/index.html` — the entire site: a centered, animated "ai/bin.tech" heading. Pure HTML/CSS, no build tools, no dependencies. Includes full SEO/meta tags (description, canonical, Open Graph, Twitter card, JSON-LD).
- `docs/robots.txt` — crawler rules, points to the sitemap.
- `docs/sitemap.xml` — sitemap listing the single page.
- `docs/site.webmanifest` — PWA-style manifest (name, icons, theme color).
- `docs/favicon.ico` — legacy favicon.
- `docs/assets/` — favicon PNGs (16/32/180/512) and `og-image.png` (1200x630 social preview), all generated from the same robot-emoji design.

## Development

Just open `docs/index.html` in a browser, or run a local server:

```
npx serve docs -l 3000
```

then visit `http://localhost:3000`. This is also wired up as the `dev` launch config in `.claude/launch.json`.

## Deployment

Upload the **contents** of `docs/` (not the folder itself) to the root of your static host, so `index.html`, `robots.txt`, `sitemap.xml`, etc. all live at `https://aibin.tech/`.

If deploying via GitHub Pages, you can instead point Pages at the `docs/` folder directly (Settings → Pages → source: `main` branch, `/docs`) without moving anything.

## SEO notes

- Canonical URL and Open Graph/Twitter tags assume the site is served at `https://aibin.tech/`. Update these if the domain changes.
- `sitemap.xml` has a hardcoded `lastmod` date — bump it when the page content changes meaningfully.
- Regenerate `assets/og-image.png` or the favicons by rendering an HTML snippet with headless Chrome (`--headless --screenshot`) if the design ever changes; there's no build pipeline for this, they're just committed static files.
