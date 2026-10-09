Bundled browser libraries used by the local-first app:

- `mammoth.browser.min.js` is Mammoth 1.13.0, BSD-2-Clause. License: `MAMMOTH-LICENSE`.
- `pdfjs/` contains Mozilla PDF.js 6.4.299, Apache-2.0. License: `PDFJS-LICENSE`.
- `siglum/worker.js` is the worker from Siglum Engine 0.1.4, MIT. License: `siglum/LICENSE`.
- PDF.js CMap data and standard fonts retain the license notices provided in their respective folders.

Document imports and LaTeX compilation run in the browser. The compiler module is loaded on demand from jsDelivr; its worker is bundled locally. The public WebAssembly and TeX package assets are fetched through the same-origin `/siglum/` rewrite configured for Vercel. User documents are not sent to the compiler asset host.
