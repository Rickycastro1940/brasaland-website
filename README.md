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

Extracted from the course monorepo ([ai-engineering-company-project-monorepo](https://github.com/Rickycastro1940/ai-engineering-company-project-monorepo), `uis/website-classic`) with its commit history kept. The Brasaland AI agents, backend and internal tools still live in the monorepo.

Built by [Ricardo Chong](https://github.com/Rickycastro1940).
