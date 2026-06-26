# MSM/TMG Landing Page

A single-page marketing site for Super Good Stuff **MSM/TMG**, with one-click
"Add to cart" that drops the product into the live Shopify cart and sends the
shopper to checkout.

## What's here

- **`index.html`** — the fully self-contained, production site. All images,
  fonts, and scripts are inlined, so it works as a static file with no build
  step and no dependencies. **This is the file Vercel serves.**
- `MSM-TMG Landing.dc.html` + `support.js` + `assets/` — the editable source.
  Only needed if you want to change the design later (see below).

## Deploy to Vercel (via GitHub)

1. Create a new GitHub repo and push this folder:
   ```bash
   git init
   git add .
   git commit -m "MSM/TMG landing page"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. Go to **vercel.com → Add New → Project** and import the repo.
3. Framework preset: **Other**. Leave Build Command empty and set the
   **Output Directory** to `.` (the repo root). No environment variables needed.
4. Click **Deploy**. Vercel serves `index.html` at your domain automatically.

That's it — it's a static site, so every `git push` to `main` redeploys.

## Add to cart / Shopify

The buy buttons use Shopify cart permalinks:

- Powder (454g): `https://supergoodstuff.com/cart/49538769060157:1`
- Capsules (200qty): `https://supergoodstuff.com/cart/49538769027389:1`

Clicking adds the selected variant and forwards to the Super Good Stuff
checkout. If a variant ID ever changes in Shopify, update it in
`MSM-TMG Landing.dc.html` and re-export `index.html`.

## Editing the design

The source is a Design Component (`MSM-TMG Landing.dc.html`). Edit it in the
design tool, then re-export the bundled `index.html`. Don't hand-edit
`index.html` — it's generated.
