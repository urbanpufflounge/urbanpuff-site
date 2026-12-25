# /menus — table QR menu

Served at **https://urbanpufflounge.com/menus/** (the table QR codes point here).

```
menus/
  index.html                  Mobile menu page (4 tabs: Bar, Beer & Wine, Kitchen, Hookah)
  images/                     Menu pages as pictures (.webp for phones, .jpg fallback)
    page-1-bar-collection.*
    page-2-beer-wine.*
    page-3-kitchen.*
    page-4-hookah.*
  pdf/
    urban-puff-full-menu.pdf  All 4 pages, US Letter, print-ready
  source/                     Editable HTML of each page + its fonts
    page-*.html
    fonts/
```

## Updating prices or items

1. Edit the page in `source/` (or the "Urban Puff full menu" design in Claude).
2. Re-export each page as an image (1632 × 2112 px) into `images/`, same file names.
3. Re-export the PDF into `pdf/urban-puff-full-menu.pdf`.
4. In `index.html`, change every `?v=` number after the image names to today's date (e.g. `?v=20261224`), so phones load the new pictures instead of old cached ones.
5. Commit and push.
