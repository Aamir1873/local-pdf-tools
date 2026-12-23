# Local PDF Tools

**Merge and split PDFs, organise pages, turn images into PDFs and copy text from scans.**

All five tools run offline in your browser. Your files stay on your device.

[**Download Local PDF Tools (ZIP)**](https://github.com/Aamir1873/local-pdf-tools/releases/latest/download/Local-PDF-Tools-v1.2.zip)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/tool-dark.png">
  <img src="docs/screenshots/tool.png" alt="Local PDF Tools showing all five tools">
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
| **PDF viewer** | Read PDFs and copy text, including text from English scans using OCR. |

OCR can make mistakes. Check names and numbers against the original scan.

## Build from source

Requires Node.js 22+ and Google Chrome. Set `CHROME` to your browser executable if Chrome is outside the default macOS location.

```bash
npm ci
npm run build
npm test
```

Open `release/files/Local PDF Tools.html` to use the local build. Run `npm run release` to package the app and guide as a ZIP.

[View the test report](src/test/TEST-REPORT.md) · [Report an issue](https://github.com/Aamir1873/local-pdf-tools/issues)

## Licence

Free to use and to share unchanged, but not for resale. See [LICENSE](LICENSE). pdf-lib uses the MIT licence. PDF.js, Tesseract.js Core and the English OCR data use the Apache 2.0 licence.
