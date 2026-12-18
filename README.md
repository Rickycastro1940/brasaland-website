# Brasaland — Public Restaurant Site

Live: **[brasalandrestaurant.com](https://www.brasalandrestaurant.com)**

The public website for Brasaland, a grill restaurant chain with locations in Colombia and Florida. Brasaland is the company case study in my 4Geeks Academy AI Engineering program. This is a multi-page static site with:

- Guest menu with dish photos
- Locations
- Brasa Points loyalty sign-up
- Allergen guide
- Supplier application form
- Table-request chat
- English / Spanish toggle in the header

Built with plain HTML, CSS and JavaScript. No framework and no build step.

## Run locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Deploy

`vercel.json` maps the clean URLs (`/menu`, `/locations`, `/join`, `/brasa-points`) to their pages and serves `404.html` for anything else. Import the repo in Vercel with no build command.

## History

Extracted from the Brasaland AI platform repo ([brasaland-ai-platform](https://github.com/Rickycastro1940/brasaland-ai-platform), `uis/website-classic`) with its commit history kept. The Brasaland AI agents, backend and internal tools live in that repo.

Built by [Ricardo Chong](https://github.com/Rickycastro1940).
