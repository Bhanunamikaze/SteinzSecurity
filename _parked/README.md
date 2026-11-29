# Parked pages

Pages in this folder are not published. Jekyll skips folders whose names start with an underscore.

## SteinzPurple (parked 2026-11-30)

To bring the product page back:

1. Move `_parked/products/steinzpurple/index.html` over the redirect stub at `products/steinzpurple/index.html`.
2. Move `_parked/assets/purple-fonts.20261029.css` back to `assets/`.
3. Point `steinzpurple.html` at `products/steinzpurple/` again.
4. Restore the links and copy removed in the "Showcase Steiner only" commit (`git show` that commit to see each one), and add the URL back to `sitemap.xml` and `llms.txt`.
