# AirReply website

Static site for AirReply, published with GitHub Pages from `main` (`/`). No build step.

| File | What it is |
|---|---|
| `index.html` | Home: what the app does, privacy, demo video, how to use it, plans, questions |
| `privacy.html` | The privacy policy (the Play Store listing links here) |
| `404.html` | Not-found page. GitHub Pages serves it from any path, so its links start with `/airreply-site/` |
| `assets/styles.css` | The one stylesheet, by section; tokens at the top are the app's dark palette |
| `assets/site.js` | The phone-width menu. Without JavaScript the menu stays a row of links |
| `assets/screens/`, `assets/video/` | App screens (from `air-reply/store-assets-dark/`) and the demo video |
| `robots.txt`, `sitemap.xml` | For search engines |

## Conventions

- **Header and footer are the same on every page.** Change one, change all three pages. Menu links point at
  `./#section` so they work from any page; the current page's link carries `aria-current="page"`.
- **Icons** are an SVG sprite at the top of each page, used as `<svg class="i"><use href="#i-name"/></svg>`;
  they take their size from `font-size` and their colour from `color`.
- **No inline styles.** Classes only.
- **Cache-busting:** files GitHub Pages serves keep for 10 minutes in browsers, so a changed stylesheet, script or
  image gets a new `?v=` in the pages that load it.
- The font is Geist (SIL Open Font License, `assets/fonts/OFL-Geist.txt`).
