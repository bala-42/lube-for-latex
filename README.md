# lube for latex

Turn notes, text files, and images into an editable LaTeX document in your browser. Review and edit the source, preview a PDF, or copy it into Overleaf. No account or app installation is needed.

## Demo

![Illustrated three-step walkthrough: search Wikipedia, preview an equation, and insert editable LaTeX](assets/demo.svg)

Try the [live app](https://bala-42.github.io/lube-for-latex/): search for **Navier–Stokes**, choose a Wikipedia article, select **Find equations**, then preview and insert a candidate. You can also [run the app locally](#run-locally).

## Quick start

1. **Add material.** Type notes in the text box, or choose **Add files** for text, Markdown, LaTeX, CSV, TSV, reStructuredText, or log files.
2. **Add images if needed.** Choose **Add images** or paste a PNG or JPEG. Select **Keep as a figure** to add a caption, or **Extract its formula** to draft LaTeX from a formula image.
3. **Choose where it goes.** Click in the LaTeX editor to set the insertion point. Review the preview for your new material, then choose **Insert at cursor**.
4. **Review the document.** Edit the LaTeX directly. Choose **Preview PDF** to compile the current source and open the result in a new tab.
5. **Take it with you.** Choose **Copy code** or download the `.tex` file. If you used images, download them too and keep them beside the `.tex` file when you move the project.

## Look up an equation

1. Open **Look up an equation by name**, enter a topic (for example, “Navier–Stokes”), and search.
2. Choose a Wikipedia article and select **Find equations** to see candidate formulas.
3. Preview a candidate, check the LaTeX and source citation, then insert it where you want.

Wikipedia articles can provide extractable equation candidates. OpenStax results link to textbooks and may show book-level education or license metadata, but the app does not extract equations from OpenStax. Search results are drafts: check the source and verify the formula before using it.

## Previewing a PDF

**Preview PDF** compiles the current document and its attached images in your browser, then opens the PDF in another tab. The first preview may take a few minutes because the browser needs to download the TeX engine and files it needs. Later previews are often faster because browser and compiler caches can reuse downloads; clearing the cache or needing additional files can make a preview slower again. An internet connection is required to fetch these files.

If the preview tab does not open, allow pop-ups for the app and try again.

## Extract a formula from an image

Choose **Extract its formula** to use FormulaNet to draft LaTeX from an image. The first use downloads the model and runtime (about 80 MB); later uses may reuse the browser cache. Formula recognition needs an internet connection the first time and a browser that supports `OffscreenCanvas` and `createImageBitmap`.

Recognition can miss or change symbols, especially in crowded images. Compare the complete result with the original image, then correct it in the editor before using it. A clear image or crop with one large formula can help.

## What stays on your device

Your notes, files, images, and LaTeX stay in the open browser page; the app does not upload them. PDF compilation also runs in your browser. The PDF engine and TeX files are downloaded for local use, but your source and images are not sent with those downloads.

Some features contact external services:

- Equation searches send the search terms to Wikipedia and OpenStax. When you choose a Wikipedia article, the app retrieves its source text to find equations.
- PDF preview downloads the TeX engine and required packages or fonts. Primary assets come from jsDelivr; missing files can be fetched from pinned GitHub sources.
- First-time formula recognition downloads FormulaNet and its runtime from their configured sources.

Use search terms with this data flow in mind. Treat looked-up and recognized formulas as unverified drafts.

## Troubleshooting

- **PDF preview is slow the first time:** It is downloading the TeX engine and required files. Keep the tab open and connected to the internet; later previews can use cached files.
- **PDF preview does not open:** Allow pop-ups for the app. If compilation reports an error, check the LaTeX in the editor and try again.
- **Equation search finds nothing:** Try a broader or alternate name. Search depends on Wikipedia and OpenStax being reachable.
- **Formula recognition is unavailable or inaccurate:** Confirm the browser supports `OffscreenCanvas` and `createImageBitmap`, wait for the first-use download to finish, and compare the output against the original image.
- **An image is missing in Overleaf:** Download the image from the app and upload it to the same Overleaf project as the `.tex` file.

## Run locally

This is a static site; there is no build step or package installation.

From the repository directory, run:

```sh
python3 -m http.server 4173
```

Then open <http://localhost:4173>.

## Hosting and asset sources

GitHub Pages serves the live app from the repository root. The workflow deploys on pushes to `main` and can also be run manually. The app entry point is `index.html`; `logo.svg` is used as the app mark and browser icon.

PDF preview uses pinned upstream assets:

- The PDFTeX runtime and primary TeX files come from the [Versume source commit](https://github.com/theabbie/Versume/tree/42526b400ae22eb5ada2b6ff5391f654b44f9ea8/public).
- Missing TeX files fall back to a [TeX Live 2016 package mirror](https://github.com/manuels/texlive.js/tree/8bc93d95d38f74763611eb58db31b909a1ab24d8/texlive); the compatible `amsmath` file comes from a pinned [LaTeX source commit](https://github.com/latex3/latex2e/tree/4c32230ef6ea1c5216bf02a9202852beb5013bf3/required/amsmath).
- Missing fonts come from a pinned [TeX Live tree mirror](https://github.com/ehudbehar/texmf-dist/tree/8c0a83714cea48dbbd1d7958f9dbfd84c82367e7), and graphics assets come from a pinned [texbrain asset commit](https://github.com/swimmingbrain/texbrain/tree/34edceddc82a8ff0a592ab62bebf060810b8302d/static/texlive/cache).

See each source repository and its asset-specific notices for licensing.
