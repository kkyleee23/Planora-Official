# Planora — Official Website

This is the source for the Planora marketing site and bundled web app. Planora is a free task manager for Android (with a web version) that keeps tasks, notes, goals, and a built-in AI assistant called Nora in one place. No accounts, no ads, works offline, under 5MB.

Live site: the landing page at `index.html` and the web app at `app/index.html`.

## What's in this repo

```
planora_officialwebpage/
├── index.html         landing page
├── styles.css         landing page styles
├── script.js          landing page scripts (nav, theme toggle, tabs)
├── favicon.svg
├── app/               the actual Planora web app
│   ├── index.html
│   ├── app.js
│   └── app.css
└── screenshots/       app screenshots used on the site
```

The landing page is a single-page site with sections for features, Nora, the update timeline, screen previews, gallery, and download links. Everything is plain HTML, CSS, and vanilla JS. No build step, no framework, no dependencies.

## Running it locally

Just open `index.html` in a browser. That's it.

If you want to test things that need a real server (the web app uses storage, the gallery uses relative paths), run any static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Editing

- **Landing copy and layout** — `index.html`
- **Landing styles** — `styles.css` (uses CSS variables for theming, dark mode included)
- **Landing JS** — `script.js`
- **The web app itself** — everything in `app/`
- **Screenshots** — drop new ones into `screenshots/` and update the `<img>` tags in the gallery section

The site uses Plus Jakarta Sans from Google Fonts and an inline SVG logo. Brand color is `#FF8A3D`.

## Deployment

This repo is the deployment site only. Push to `main` and the host picks it up. The APK is attached to the latest GitHub release, and the page links to it.

## Links

- Download (APK): https://github.com/kkyleee23/Planora-Official/releases/download/v3.1.0/planora_v3.1.0.apk
- Web app: `app/index.html`

## License

© 2026 Juniz Kyle Sarmiento. All rights reserved.

Published for portfolio and review only — not for reuse, redistribution, modification, or deployment without written permission. See [LICENSE](LICENSE).
