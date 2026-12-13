# Germaine café website

Static one-page site for Germaine, a neighbourhood café. Plain HTML and CSS: no build step, no dependencies.

## Pages

- `/` (`index.html`): the calm, earth-tone page focused on weekday mornings
- `/retro` (`retro/index.html`): the wooden retro version

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this GitHub repo.
2. Framework preset: **Other**. Leave the build command and output directory empty.
3. Click **Deploy**. Each push to `main` redeploys automatically.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## To do

Replace every `[placeholder]` in square brackets: prices, opening hours, address, contact details and Instagram handle.
