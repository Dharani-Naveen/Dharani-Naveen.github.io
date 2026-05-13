# Dharani — Portfolio

Personal portfolio site + updated résumé.

## Files

- `index.html` / `styles.css` / `script.js` — the portfolio site (single page, no build step).
- `resume.md` — updated résumé content. Convert to PDF using any markdown-to-PDF tool, or paste into your existing PDF template.
- `README.md` — this file.

## Run locally

Just open `index.html` in a browser, or serve it:

```bash
cd /Users/dharani/Documents/portfolio
python3 -m http.server 4000
# then open http://localhost:4000
```

## Deploy options (free)

### GitHub Pages (recommended)

1. Create a new public repo on GitHub: `dharani-perumal.github.io` (replace with your username).
2. From this folder:

   ```bash
   cd /Users/dharani/Documents/portfolio
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```

3. Visit `https://<your-username>.github.io` — live in ~1 minute.

### Netlify (drag-and-drop)

1. Go to <https://app.netlify.com/drop>.
2. Drag the entire `portfolio` folder onto the page.
3. You get a `*.netlify.app` URL instantly. You can add a custom domain later.

### Vercel

1. Push to GitHub (see above).
2. Import the repo on <https://vercel.com/new>.
3. No build settings needed — it's a static site.

## Updating

Edit `index.html` and `styles.css` directly. The site is intentionally dependency-free — no React, no build, no `node_modules`. Open the HTML in a browser and refresh.

## Updating the résumé PDF

1. Edit `resume.md`.
2. Convert to PDF — easiest options:
   - VS Code with the "Markdown PDF" extension → right-click → "Markdown PDF: Export (pdf)"
   - Or paste rendered content into your existing résumé template
