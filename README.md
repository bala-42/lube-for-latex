# lube for latex

A browser-based workspace for turning notes, supported text files, Word DOCX documents, selectable-text PDFs, and images into editable LaTeX. The output stays in a normal text editor so you can adjust it before copying it into Overleaf.

## Use it

- Add notes or supported text files, then preview the LaTeX before inserting it.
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

## Local import, questions, and preview

- Add Files supports TXT, Markdown, LaTeX, CSV, TSV, RST, LOG, HTML, JSON, XML, Word DOCX, and PDFs with selectable text. Legacy `.doc` files and scanned-PDF OCR are not supported. Word headings, lists, and tables are preserved when Mammoth can identify them. PDF page references are kept, but columns, tables, figures, and visual layout may be flattened.
- DOCX and PDF extraction run in the browser with bundled Mammoth and PDF.js code; imported contents are not sent to a server. The parser files and their licenses are in `vendor/`.
- Switch the composer to **Ask** for keyword search over imported text and a small built-in local LaTeX help knowledge base. Answers quote matching passages with file/page references. This is local search, not generative AI or a connection to an online database; it does not infer general image content. Formula OCR remains an unverified draft.
- **PDF preview** compiles the current source on-device with Siglum Engine and renders the resulting PDF in a scrollable in-app dialog; opening it does not download a file. The first use fetches about 45 MB of compiler files through the same-origin `/siglum/` Vercel rewrite. The app sets the COOP/COEP headers Siglum needs for `SharedArrayBuffer`; the compiler module loads on demand from jsDelivr and its worker is bundled locally. LaTeX source and attached images are compiled in the browser and are not sent to a compile server. CTAN fetching is disabled; documents that need packages outside the bundled core must be compiled in Overleaf.
- New documents include `\tableofcontents` immediately after `\maketitle`. Add section headings and compile twice in Overleaf if the contents page numbers have not updated.
- Aqua and Windows XP Bliss use one shared page structure and feature logic; OS detection selects a theme with `data-os`-scoped CSS, so imports, Ask, and preview work in both themes. On macOS, append `?theme=windows` to the address to review the XP theme without changing the visitor’s automatic OS-based default.

## Bundled browser libraries

- Mammoth 1.13.0, BSD-2-Clause, for Word DOCX extraction.
- Mozilla PDF.js 6.4.299, Apache-2.0, for selectable text extraction from PDFs.
- Siglum Engine 0.1.4, MIT, loaded on demand for local PDF compilation; its worker is bundled and its WebAssembly engine and TeX core bundles are served through the same-origin Vercel rewrite from Siglum CDN.
