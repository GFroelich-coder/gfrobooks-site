# G-Fro Press books

Static catalog of G-Fro Press books on Amazon. The site is plain HTML and one CSS file, with no build step.

Live site: [https://gfrobooks.com/](https://gfrobooks.com/)

This repository is the books site in the G-Fro Press family:

- Home: [https://gfropress.com/](https://gfropress.com/)
- Books: [https://gfrobooks.com/](https://gfrobooks.com/)
- Games: [https://gfrogames.com/](https://gfrogames.com/)

## Preview locally

From the repository root:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000/](http://localhost:8000/).

GitHub Pages can serve this site from `main` / `(root)` after merge. Do not add a `CNAME` file until a custom domain is approved.

## Add a new book

The full book list lives in one commented block in [`index.html`](index.html), between `BOOK LIST` and `END BOOK LIST`.

1. Open `index.html`.
2. Find the imprint section the book belongs to (`Back Deck Books`, `Firelight Press`, or `Firefly Creek Books`). To add a new imprint, copy an existing `<section class="imprint">` and give it a new heading, one-line description, and `id`.
3. Copy an existing `<article class="book-card">` and paste it inside that imprint's `.book-grid`.
4. Add the cover file to `assets/covers/`, then update the cover path, exact title, price, and Amazon link. Use a plain `https://www.amazon.com/dp/ASIN` URL with no affiliate tags.
5. Keep the cover linked to the same Amazon URL, with alt text `Cover of <book title>` and `loading="lazy"`.
6. Keep the button text as `View on Amazon`, with `target="_blank"` and `rel="noopener"`.
7. If that imprint now has more than one book, remove the `single` class from its `.book-grid`. If it has only one book, keep `single`.
8. Add the new book to the commented book data list at the top of the `BOOK LIST` block, including its `cover` field.

Keep the card to the cover, title, price, and Amazon button. Do not add ratings, review claims, or sales language.

## Pages

- `index.html` — catalog grouped by imprint
- `404.html` — not-found page in the same style
- `assets/site.css` — shared G-Fro Press styles
- `assets/gfro-logo-192.png` — G-Fro Press logo, favicon, and apple-touch icon
- `assets/back-deck-medallion-240.png`, `assets/firelight-press-bonfire-240.png`, `assets/firefly-creek-medallion-240.png` — imprint logos
- `assets/covers/` — front cover images for each book
