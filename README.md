# ScanPDF — Handwritten Note Scanner

ScanPDF is a browser-based tool that scans handwritten notes with your camera, extracts the text using OCR, lets you edit it in a rich-text editor, and exports the result as a PDF.

**Scan → Extract → Edit → Export**

## Features

- Capture handwritten notes directly from the device camera
- Preview and retake photos before processing
- OCR text extraction powered by the Google Cloud Vision API
- Rich-text editing of the extracted text with Quill.js
- One-click PDF export using jsPDF
- Runs fully in the browser — no backend server required

## Tech Stack

- HTML5, CSS3, JavaScript
- Google Cloud Vision API (OCR)
- Quill.js (rich-text editor)
- jsPDF (PDF generation)
- MediaDevices / `getUserMedia` (camera capture)

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/rmarulbabu/scanpdf.git
   cd scanpdf
   ```

2. Serve the folder with any static server (camera access needs `localhost` or HTTPS), for example:

   ```bash
   npx serve .
   ```

3. Open the page, allow camera access, and capture a note.
4. When prompted, enter your own Google Cloud Vision API key. The key is stored only in your browser's local storage.
5. Edit the extracted text and export it as a PDF.

## Author

**Arul Babu** — Computer Science Engineering student and aspiring full-stack developer, Coimbatore, Tamil Nadu, India.

- GitHub: [github.com/rmarulbabu](https://github.com/rmarulbabu)
- Portfolio: [codebyarul.onrender.com](https://codebyarul.onrender.com/)
