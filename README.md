# Edyon Technologies website

Single-page static site (HTML, CSS, JavaScript). No build step.

- index.html: the whole site. Prices, contact details and payment info are in the CONFIG block near the top of the script.
- logo.png, linkedin.png, sales-nav.png, world-map.png, product-*.png: images used by the page.

## Publish on GitHub Pages
1. Create a public repository named edyon-website on github.com.
2. Upload all files in this folder (drag them into the repository page), then click Commit changes.
3. Go to Settings > Pages, set Source to "Deploy from a branch", branch main, folder / (root), then Save.
4. The site is live at https://<your-username>.github.io/edyon-website/ after about a minute.

The visit counter, client reviews and admin price editor work only inside Claude. On GitHub Pages they are hidden and prices come from the CONFIG block.
