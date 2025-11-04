
# Form → Results Demo (Static Site)

A tiny static website you can publish on GitHub Pages. It has:
- `index.html`: a form with a dropdown, radio buttons, checkboxes, and a date range.
- `results.html`: a results page that reads the query string and shows links to download files.
- `assets/sample.pdf`: placeholder PDF (generated).
- `assets/data.csv`: placeholder CSV data.

## How to publish on GitHub Pages

1. Create a new GitHub repository (public or private).
2. Upload the files from this folder to the repo root (or push via Git).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Choose branch `main` (or `master`) and folder `/ (root)`. Click **Save**.
6. Your site will be available at the URL shown in that section in ~1 minute.

> If you put the site in a subfolder, keep all links relative (as they are now).

## Customization

- Edit `index.html` to change the form fields.
- `results.html` reads the query params using `URLSearchParams` and lists them.
- Replace the files in `/assets` with your own outputs and keep the same names, or update the links in `results.html`.
- Styling lives in `style.css`.

Enjoy!
