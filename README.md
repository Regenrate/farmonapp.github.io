# grow.regenrate.com

Camelina growing guide by Regenrate, built with MkDocs Material and published on GitHub Pages at <https://grow.regenrate.com>.

## Run locally

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

Open <http://127.0.0.1:8000>.

## Publish

A push to `main` builds the site and deploys it to the `gh-pages` branch. Check every change with `mkdocs serve` first: `main` is live.

## Rules that protect search rankings

- Never rename or move a file under `docs/`. The file path is the URL, and GitHub Pages cannot do 301 redirects. Fix typos in the page title (front matter `title:`), not in the file name.
- Pages use the suffix structure: `Page.en.md`, `Page.fr.md`, `Page.es.md`, `Page.pt.md`, `Page.nl.md`, `Page.de.md`. Change the English page first, then make the same edit in each translation.
- After a change, compare the URLs in `site/sitemap.xml` with the live sitemap. They must stay identical.

## Brand

Colours and fonts follow the Regenrate Brand Guidelines 2025 (`docs/stylesheets/extra.css`). Barlow is self-hosted under the SIL Open Font License. Links to regenrate.com and the per-language strings live in `overrides/partials/rr.html`.
