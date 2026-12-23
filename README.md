# Local PDF Tools

**Merge and split PDFs, organise pages, turn images into PDFs and copy text from scans.**

All five tools run offline in your browser. Your files stay on your device.

### [⬇ Download Local PDF Tools (free)](https://github.com/Aamir1873/local-pdf-tools/releases/latest/download/Local-PDF-Tools-v1.2.zip)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/tool-dark.png">
  <img src="docs/screenshots/tool.png" alt="Local PDF Tools: the five tools as tiles under the title">
</picture>

## How to use it

1. **Download** the file above and open it. On a Mac, double-click it to unzip. On Windows, right-click it and choose **Extract All**.
2. **Double-click** `Local PDF Tools.html`. It opens in your web browser (Chrome, Edge, Firefox or Safari).
3. **Pick a tool** and choose your files or drag them into the window. Follow the steps to save your work or copy text.

You don’t need to install anything or create an account.

## What you can do

| Tool | What it does |
| --- | --- |
| **Merge** | Combine several PDFs into one file in the order you choose. |
| **Split** | Extract selected pages, save each page separately or divide a PDF into sections. |
| **Pages** | Preview, reorder, rotate or remove pages before saving a new PDF. |
| **Images to PDF** | Turn photos and scans into a single PDF with one image per page. |
| **PDF viewer** | Read a PDF, select a few words or copy a full page. English OCR lets you select text in scans without changing the PDF. Check recognised text for errors. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/merge-dark.png">
  <img src="docs/screenshots/merge.png" alt="Three PDFs merged into one, with the result shown under the list">
</picture>

![Moving and turning pages](docs/screenshots/pages.png)

The download includes a short guide to working with PDFs using the tools built into your computer, phone or tablet.

## Keep it one click away

- Move `Local PDF Tools.html` from Downloads to your Documents folder first.
- **Mac**: drag it to the Dock, next to the Trash.
- **Windows**: right-click it, then **Show more options › Send to › Desktop (create shortcut)**.
- **Any computer**: open it and press **Ctrl + D** (**Command + D** on a Mac) to bookmark it.

## Questions or problems

[Open an issue](https://github.com/Aamir1873/local-pdf-tools/issues) and describe what happened.

---

## For developers

The whole tool is one HTML file with [pdf-lib](https://github.com/Hopding/pdf-lib), [PDF.js](https://github.com/mozilla/pdf.js) and Tesseract with English language data built in. A Content Security Policy (`connect-src 'none'`) blocks every network request.

### Build from source

Requires Node.js 22+ and Google Chrome.

```bash
npm install
npm run build     # builds release/files/Local PDF Tools.html
npm test          # 43 tests, including offline OCR in headless Chrome
npm run release   # build, print the guide to PDF, take screenshots, zip
```

Set `CHROME` if Chrome isn't at the default macOS path.

### How it works

`src/build.mjs` inlines [pdf-lib](https://github.com/Hopding/pdf-lib), [PDF.js](https://github.com/mozilla/pdf.js), [Tesseract.js Core](https://github.com/naptha/tesseract.js-core) and the English OCR model into one HTML file with the app (`src/app`) and the guide (`src/content`). The tests (`src/test/run.mjs`) open the built file from disk in headless Chrome through the DevTools protocol (`lib/cdp.mjs`), use every tool, and check each download with pdf-lib and `unzip -t`. See [the test report](src/test/TEST-REPORT.md).

```
src/app/        the page: template, styles, UI (app.js) and PDF logic (core.js)
src/content/    the built-in guide
src/guide/      the printable guide
src/test/       end-to-end tests, fixtures and the latest report
lib/            headless Chrome helpers for tests and screenshots
```

## Licence

Free to use and to share unchanged, but not for resale. See [LICENSE](LICENSE). pdf-lib uses the MIT licence. PDF.js, Tesseract.js Core and the English OCR data use the Apache 2.0 licence.
