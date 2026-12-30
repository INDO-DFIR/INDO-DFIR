# INDO-DFIR website

`index.html` is the landing page. It is one self contained file: all CSS and JavaScript are inline,
the only other files are the Google Sans font and the dashboard screenshots in `assets/`. It makes
no network requests, so it works offline and from a plain file system.

## Preview

Open `website/index.html` in a browser, or serve it:

```
python -m http.server 8080 --directory website
```

## Keep the tool catalogue in sync

The tool table is generated from the live registry so the page cannot drift from the code:

```
python scripts/build_website.py           # rewrite the catalogue in index.html
python scripts/build_website.py --check   # exit 1 if the page is out of date
```

Numbers elsewhere on the page (artifact kinds, services, roles, tests) are written by hand. Update
them when they change.

## Screenshots

`assets/screenshots/*.webp` are lossless copies of the dashboard screenshots from
`docs/screenshots/`, which come from `scripts/capture_screenshots.py` on synthetic demo data.

## Deploy to GitHub Pages

`.github/workflows/pages.yml` publishes this folder on every push to `main` that touches it.
Enable it once under Settings, Pages, Source: GitHub Actions. `.nojekyll` is present so files are
served as is.

## Font licence

Google Sans is licensed under the SIL Open Font License 1.1, see `assets/FONT-LICENSE-OFL.txt`.
Only the Latin subset is included.
