# lube for latex

A browser-based workspace for turning notes, text files, and images into editable LaTeX. The output stays in a normal text editor so you can adjust it, preview the complete PDF, or copy it into Overleaf.

## Use it online

After GitHub Pages is enabled for this repository and the deployment workflow completes, open <https://bala-42.github.io/lube-for-latex/>. The repository link shows the source; share the Pages URL when you want others to use the app. PDF preview opens in a separate browser tab.

## Use it

- Add notes or supported text files, then preview the LaTeX before inserting it.
- Add or paste an image. Use figure mode for a captioned image or equation mode for a formula draft.
- Type an equation name to see live suggestions from Wikipedia and OpenStax. Choose a Wikipedia article to preview extracted equation candidates before insertion; its source is cited in the LaTeX comment. OpenStax suggestions link to open textbooks and show available book-level education/license metadata, but do not extract formulas from textbook content.
- Click in the LaTeX editor to choose an insertion point. The source remains directly editable.
- Choose **Preview PDF** to compile the current editor contents in a separate tab, including attached images.
- Review recognized formulas against the full source image before inserting them. Recognition can miss or change symbols and punctuation.
- Copy or download the `.tex` file. If it references images, download those images too and add them to the same Overleaf project.

## Privacy and formula recognition

The app keeps notes, files, images, and LaTeX in the open browser page; it does not upload them. PDF preview compiles the editor contents and attached images in a browser worker. It downloads the PDFTeX runtime and primary TeX files from jsDelivr, with missing TeX packages and fonts fetched from raw GitHub; the source and images are not sent with those requests. Formula lookup sends search terms to Wikipedia and OpenStax. It retrieves selected Wikipedia article equation source for extraction; OpenStax is currently used for textbook references and available book metadata, not equation extraction. Wikipedia does not provide authoritative education-level labels, so its suggestions are marked as general reference with level unspecified; OpenStax labels reflect metadata such as AP or K–12 tags when present. Doctoral-level sources are not currently included. Formula recognition runs in the browser, but the first use downloads the FormulaNet model and its runtime from their configured online sources (about 80 MB). PDF preview and first-time formula recognition need an internet connection. Browser and compiler caches may reduce later downloads. Treat recognized and looked-up LaTeX as drafts and verify them before use.

The PDFTeX runtime and primary TeX assets are served from the pinned [Versume source commit](https://github.com/theabbie/Versume/tree/42526b400ae22eb5ada2b6ff5391f654b44f9ea8/public). Missing TeX files fall back to a pinned [TeX Live 2016 package mirror](https://github.com/manuels/texlive.js/tree/8bc93d95d38f74763611eb58db31b909a1ab24d8/texlive), with a compatible `amsmath` file from a pinned [latex2e source commit](https://github.com/latex3/latex2e/tree/4c32230ef6ea1c5216bf02a9202852beb5013bf3/required/amsmath). Missing font files are served from a pinned [TeX Live tree mirror](https://github.com/ehudbehar/texmf-dist/tree/8c0a83714cea48dbbd1d7958f9dbfd84c82367e7); the graphics bundle comes from a pinned [texbrain asset commit](https://github.com/swimmingbrain/texbrain/tree/34edceddc82a8ff0a592ab62bebf060810b8302d/static/texlive/cache). See the source repositories and asset-specific notices for licensing.

## Run locally

From this directory, run:

```sh
python3 -m http.server 4173
```

Then open <http://localhost:4173>.

## Hosting

The site is connected to Vercel at <https://lube-for-latex-site.vercel.app>. Vercel Authentication currently gates its generated production and review URLs. Custom-domain registration is pending; this project excludes custom domains from that login protection, so the connected custom domain will be public.

This is a static site. Publish the repository root with `index.html` as the entry point; there is no build step or package installation. `logo.svg` is the app mark and browser tab icon.
