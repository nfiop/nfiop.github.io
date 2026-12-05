# nfiop website

The website of [nfiop](https://github.com/nfiop), the NAND Flash I/O Platform: one static
page (`index.html`, `style.css`, `favicon.svg`), with no build step and no JavaScript.

## Publishing with GitHub Pages

- **Where it's served:** GitHub serves an organization's main site,
  `https://nfiop.github.io/`, only from a repository named `nfiop.github.io`. From a
  repository with any other name (`website`), it is served at
  `https://nfiop.github.io/<name>/`. All links in the page are relative, so it works
  either way. Project sites such as `https://nfiop.github.io/nanddb/` keep working
  beside it.
- **Turning it on:** in the repository's **Settings → Pages**, set **Source** to
  **Deploy from a branch**, branch `main`, folder `/ (root)`. The empty `.nojekyll` file
  tells Pages to serve the files as they are.

## Looking at it locally

```
python3 -m http.server
```

then open http://localhost:8000/.

## Editing

- **Repositories:** the project cards in `index.html` ("The projects, layer by layer")
  are written by hand. Each has the repository's name, its GitHub description, and its
  language. Add a card when a repository is added.
- **The plan** follows `Development.md` in the
  [docs](https://github.com/nfiop/docs) repository; **What it's for** follows
  `Purpose.md` there.
- **The chip drawing** is a TSOP48 (type I) package to scale: an 18.4 x 12 mm body with
  24 leads at 0.5 mm pitch on each short end, pin 1 at the top left. Its labelled pins
  follow the standard x8 NAND pinout.
- **Colours** match the nanddb site: green accent, light and dark themes from the
  system setting.
