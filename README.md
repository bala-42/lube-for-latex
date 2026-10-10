# lube for latex

A browser-based workspace for turning notes, text files, and images into editable LaTeX. The output stays in a normal text editor so you can adjust it before copying it into Overleaf.

## Use it

- Add notes or supported text files, then preview the LaTeX before inserting it.
- Search the Insert composer for 300 named equations, choose a form, check its rendered preview and source, then insert the LaTeX at the editor cursor. The equation data and preview renderer are bundled locally.
- Add or paste an image. Use figure mode for a captioned image or equation mode for a formula draft.
- Click in the LaTeX editor to choose an insertion point. The source remains directly editable.
- Review recognized formulas against the full source image before inserting them. Recognition can miss or change symbols and punctuation.
- Copy or download the `.tex` file. If it references images, download those images too and add them to the same Overleaf project.

## Privacy and formula recognition

The app keeps notes, files, and images in the open browser page; it does not upload them. The current session is cleared when the page is refreshed or closed. Formula recognition runs in the browser, but the first use downloads the FormulaNet model and its runtime from their configured online sources (about 80 MB). It needs an internet connection for that download. Treat the recognized LaTeX as a draft and check it against the image.

## Run locally

From this directory, run:

```sh
python3 -m http.server 4173
```

Then open <http://localhost:4173>.

## Hosting

The site is connected to Vercel at <https://lube-for-latex-site.vercel.app>. Vercel Authentication currently gates its generated production and review URLs. Custom-domain registration is pending; this project excludes custom domains from that login protection, so the connected custom domain will be public.

This is a static site. Publish the repository root with `index.html` as the entry point; there is no build step or package installation. `logo.svg` is the app mark and browser tab icon.
