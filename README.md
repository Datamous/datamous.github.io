# datamous.github.io

The Datamous website (GitHub Pages).

- `/` home page: the books, as a shelf in reading order (no cheat sheets: those are bonuses each book links to directly). To add a book, copy one `<article class="shelf-book">` in `index.html` with its tracked Website link in `href` and YouTube link in `data-yt` (from `attribution-links.md`), and add its cover as `book-<name>.webp` (600x960). Share image: `og-books.jpg` (`og.jpg` belongs to /cheatsheet/).
- `/cheatsheet/` the link printed in the book: sign-up page. The form posts to Kit (form ID 10077352); to switch email tools, change the form `action` in `cheatsheet/index.html`.
- `/cheatsheet/thanks/` download page: the sign-up form sends people here right after they enter their email (`?start=1` starts the PDF download; no confirmation email, Kit auto-confirms) (`cheatsheet/pandas-data-cleaning-cheat-sheet.pdf`, built in the book project's `marketing/cheatsheet/`). Not indexed by search engines.
- `cheatsheet/email-hero.jpg` image in the Kit confirmation email (made by the book project's `marketing/cheatsheet/make_email_image.py`). That email is switched off for now (instant download), so the image is only kept for later.
- `/chart-chooser/` second sign-up page (link printed in the data visualization book): same Kit form, sends people to `/chart-chooser/thanks/?start=1` (`chart-chooser-cheat-sheet.pdf`, built in that book project's `marketing/cheatsheet/`; images by its `make_images.py`).
- `/eda-cheat-sheet/` third sign-up page (link printed in the exploratory data analysis book): reuses the Chart Chooser Kit form (10157949, no separate form on purpose), sends people to `/eda-cheat-sheet/thanks/?start=1` (`eda-stats-cheat-sheet.pdf`, built in that book project's `marketing/cheatsheet/`; images by its `make_images.py`). The thanks page gets its "Rate it on Amazon" card at launch, once the book has an ASIN.
- `/privacy/` privacy policy. `privacy/index.html` itself is the source of truth (names Kit and GitHub Pages); edit it there.
