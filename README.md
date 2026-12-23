# Local PDF Tools

**Select and copy text from PDFs, including scanned letters. Merge, split and organise files offline.**

Local PDF Tools runs in your browser. Your files stay on your computer, even when the viewer recognises text in a scan. You can use all five tools with Wi-Fi turned off.

### [⬇ Download Local PDF Tools (free)](https://github.com/Aamir1873/local-pdf-tools/releases/latest/download/Local-PDF-Tools-v1.2.zip)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/tool-dark.png">
  <img src="docs/screenshots/tool.png" alt="Local PDF Tools: the five tools as tiles under the title">
</picture>

## How to use it

1. **Download** the file above and open it. On a Mac, double-click it to unzip. On Windows, right-click it and choose **Extract All**.
2. **Double-click** `Local PDF Tools.html`. It opens in your web browser (Chrome, Edge, Firefox or Safari).
3. **Pick a tool** and choose your files or drag them into the window. The viewer opens your PDF for reading and copying. The other tools save their results to your browser’s download folder.

You don’t need to install anything or create an account.

## How to copy text from a scanned letter

If you can select text on your Mac but a colleague can’t select it on Windows, the page may be an image. Send your colleague the download link above so they can open the same PDF in the viewer.

1. Open `Local PDF Tools.html` in Chrome or Edge, select **PDF viewer**, then **Choose a PDF**.
2. Use **Previous** and **Next** to find the page. If it has no embedded text, the viewer automatically uses optical character recognition (OCR) to read the image.
3. Drag across the words you want and press **Ctrl+C** on Windows or **Command+C** on a Mac. To copy the entire page, select **Copy page text**.

**Can only select part of the page?** If you can select a heading but the letter underneath is a scan, choose **Run English OCR** to read the whole page.

OCR supports English only. Check names, dates and numbers against the scan. The viewer makes text selectable one page at a time. It leaves the original PDF unchanged and doesn’t export a searchable copy.

## Other tools

- **Merge** joins several PDFs in the order you choose.
- **Split** extracts selected pages or divides a PDF into equal or custom parts.
- **Pages** lets you preview, reorder, rotate and remove pages. Each preview shows the original page number.
- **Images to PDF** turns photos or scans into a PDF, one image per page.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/merge-dark.png">
  <img src="docs/screenshots/merge.png" alt="Three PDFs merged into one, with the result shown under the list">
</picture>

![Moving and turning pages](docs/screenshots/pages.png)

The download also has a short guide (PDF) on doing the same with the tools already on your Mac, Windows PC, iPhone, iPad, Android phone, Chromebook or Linux computer.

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
