# Little India Heritage Walk — Landing Page

A two-hour heritage walk through Little India & Farrer Park, Singapore. Single-page landing site, fully self-contained (one HTML file, no build step, no dependencies beyond Google Fonts).

## What's in here

```
site/
├── index.html      ← the page itself (HTML + inline CSS + inline JS + inline SVG)
├── .nojekyll       ← tells GitHub Pages not to run Jekyll
└── README.md       ← this file
```

That's it. No bundler, no node_modules, no images required. Fonts load from Google Fonts CDN. Works on any static host.

## Before you deploy — two things to fill in

Open `index.html` and search-replace:

1. **`REPLACE_WITH_AIRBNB_LISTING_URL`** — the "Book on Airbnb" button currently points at this placeholder. Replace it with your actual listing URL.
2. **(Optional) Open Graph image** — `<meta property="og:title">` and `og:description` are set, but there's no `og:image` yet. For nicer link previews on WhatsApp, iMessage, Twitter, etc., add a 1200×630 image hosted somewhere reachable (e.g. uploaded into this same folder as `og.jpg`) and add this line inside `<head>`:
   ```html
   <meta property="og:image" content="https://YOUR-USERNAME.github.io/REPO-NAME/og.jpg">
   ```

## Deploy to GitHub Pages — three ways

### Option A — Web UI (easiest, no git needed)

1. Go to https://github.com/new and create a new public repository. Name it whatever you want (e.g. `heritage-walk`).
2. On the empty repo page, click **uploading an existing file**.
3. Drag in everything from this `site/` folder (the `index.html`, the `.nojekyll`, and this README).
4. Commit.
5. Go to **Settings → Pages**. Under "Build and deployment", set **Source** to **Deploy from a branch**, **Branch** to `main`, folder `/ (root)`. Save.
6. Wait ~1 minute. Your page will be live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

### Option B — git CLI

```bash
cd "/Users/amitg/Desktop/Heritage Walk/site"
git init
git add .
git commit -m "Initial: heritage walk landing page"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git push -u origin main
```

Then go to **Settings → Pages** as in Option A, step 5.

### Option C — gh CLI (one-shot)

```bash
cd "/Users/amitg/Desktop/Heritage Walk/site"
gh repo create heritage-walk --public --source=. --remote=origin --push
gh api -X POST repos/:owner/heritage-walk/pages -f source[branch]=main -f source[path]=/
```

The page will be live at `https://YOUR-USERNAME.github.io/heritage-walk/` within a minute.

## Custom domain (optional)

If you have a domain (e.g. `slowwalks.sg`):

1. In your DNS, add a `CNAME` record pointing your subdomain (or apex) at `YOUR-USERNAME.github.io`.
2. In **Settings → Pages → Custom domain**, enter your domain. Tick **Enforce HTTPS** once the cert provisions (~10 min).
3. GitHub will create a `CNAME` file in the repo automatically.

## Local preview

Just double-click `index.html` to open it in a browser. No server needed. Or, if you want a real local server:

```bash
cd "/Users/amitg/Desktop/Heritage Walk/site"
python3 -m http.server 8000
# then open http://localhost:8000
```

## Editing tips

- **All styling lives in the `<style>` block** at the top of `index.html`. CSS variables (`--paper`, `--vermilion`, `--marigold`, etc.) at the top of `:root` control the palette globally.
- **Typography**: Fraunces (variable, with SOFT and WONK axes pushed for character) for everything serif; JetBrains Mono for marginalia and meta. Both via Google Fonts.
- **Tooltips**: hover any stop on the map. Edit the `data-label` and `data-moment` attributes on each `<g class="stop-marker">` to change copy.
- **Marquee**: streets scrolling under the hero. Edit the contents of `<div class="marquee-track">`.
- **Sections**: each starts with a `§ N · Title` numbered eyebrow. Renumber if you add or remove sections.
- **Stops**: numbered with Roman numerals (I, II, III, IV) in the body text. If you add a fifth, add a Roman numeral and a matching marker on the SVG map.

## Browser support

Modern browsers (Chrome, Safari, Firefox, Edge — last two years). Uses CSS custom properties, IntersectionObserver, variable fonts, modern flexbox/grid. No IE.
