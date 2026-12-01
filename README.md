# gokul.github.io

Personal portfolio of **Gokul Krishnan CM** — product engineer and systems developer based in
Kochi, India.

The site is plain static HTML and CSS: one page, one stylesheet, no build step and no JavaScript.

## Structure

```
index.html                  # the entire site
styles.css                  # layout, typography, light + automatic dark mode
favicon.svg                 # "GK" monogram
assets/resume.pdf           # downloadable resume
assets/ISSN_1005_3026.pdf   # Auctus publication
.nojekyll                   # serve files as-is, skip Jekyll processing
```

## Local preview

From the repository root:

```sh
python -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly from disk also works.

## Deploying

1. Create a repository named `gimploo.github.io` (or rename this one to that name).
2. In **Settings → Pages**, set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Push to `main`. The site publishes at <https://gimploo.github.io/>.

All asset paths are relative, so the site also renders correctly from a project subpath such as
`https://gimploo.github.io/resume/`.
