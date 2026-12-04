# Fast Local OCR (Clipboard)

A lightweight, privacy-first Optical Character Recognition (OCR) web application built with pure HTML, CSS, and vanilla JavaScript. Paste any image directly from your clipboard (`Ctrl + V` / `Cmd + V`) to extract text instantly—**100% locally in your browser**, without ever uploading your images to a server.

## Features

* **100% Client-Side & Private:** Powered by [Tesseract.js](https://github.com/naptha/tesseract.js) (WebAssembly). All image processing happens locally on your device.
* **Instant Clipboard Paste:** Simply copy an image or take a screenshot and press `Ctrl + V` (or `Cmd + V`) anywhere on the page.
* **Language-Agnostic (Latin Script):** Uses Tesseract's `Latin` script model to recognize text across Western languages (English, Spanish, French, German, Portuguese, etc.), symbols, and code without needing to switch languages.
* **Full-Size Image Preview:** Click the pasted image to inspect it at its original resolution in a lightbox overlay. Click again or press `Esc` to close.
* **Real-Time Progress:** Includes a loading spinner and progress bar hooked directly into Tesseract's initialization and recognition pipeline.
* **One-Click Copy:** Quickly copy the extracted text back to your clipboard.
* **Zero Build Step:** Everything is contained in a single `index.html` file. No Node.js, bundlers, or backend required.

## Usage

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (or deploy it to GitHub Pages).
3. Wait a few seconds on the first load while the OCR engine and `Latin` character model (~30 MB) are downloaded and cached by your browser.
4. Copy any image or take a screenshot, then press **`Ctrl + V`** (`Cmd + V` on macOS) anywhere on the page.
5. View and copy the recognized text from the right panel.

## How It Works

* **Engine:** `tesseract.js` v5 loaded via jsDelivr CDN.
* **OCR Model:** `Latin.traineddata` fetched from the official [`tesseract-ocr/tessdata_fast`](https://github.com/tesseract-ocr/tessdata_fast) repository and cached locally by the browser.
* **Memory Management:** Object URLs created for image previews are automatically revoked (`URL.revokeObjectURL`) whenever a new image is pasted.

## Privacy

No images, text, or personal data are ever sent to any external server. Network requests are only made to download the Tesseract.js library and the `Latin.traineddata` model file on initial load.

## License

This project is open source and available under the [MIT License](LICENSE).
