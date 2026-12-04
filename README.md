PDF Studio — Local, Privacy-First PDF Text Editor

A lightweight, 100% client-side PDF editor built with HTML, Tailwind CSS, PDF.js, and pdf-lib. Edit existing PDF text inline with automatic background color matching, add new text boxes, whiteout/redact sensitive details, draw freehand signatures, insert images, and export directly in your browser—with zero server uploads.

✨ Features

100% Local & Private: All PDF rendering, text detection, and file generation run directly in your browser. Your documents never leave your device.

Inline Text Editing (E): Detects existing text blocks on any PDF page. Click any highlighted text block to edit it inline with automatic background and text color sampling.

Add New Text (T): Click anywhere on a page to insert custom text blocks with 16 font options (Helvetica, Times New Roman, Courier, Inter, Poppins, Montserrat, Playfair Display, Caveat, and more).

Whiteout & Redaction (W): Drag over sensitive numbers, addresses, or graphics to cover them with white, black, or custom color masks.

Freehand Draw & Signatures (D): Sign documents or add pen markups with customizable stroke width and ink colors.

Image Stamps & Signatures: Insert PNG or JPG images and resize/reposition them anywhere on the page.

Page Management: Navigate multi-page documents, zoom/fit to screen, rotate pages 90°, or delete unwanted pages.

Built-in Sample PDF: Test all editing features immediately with a one-click sample invoice generator.

🚀 Getting Started Locally

Because PDF.js uses a Web Worker, serve the folder over a local HTTP server rather than opening index.html via file://:

# Using Node's serve package
npx serve .

# Or using Python
python -m http.server 8000


Then open the local URL shown in your terminal (e.g., http://localhost:3000 or http://localhost:8000).

🌐 Deploy to Vercel

Push this repository to GitHub.

Go to vercel.com and click Add New → Project.

Import your GitHub repository.

Keep the default settings (no build command required) and click Deploy.

🛠️ Tech Stack

UI & Styling: HTML5, Tailwind CSS (CDN)

PDF Rendering & Text Extraction: PDF.js (v3.11.174)

PDF Modification & Export: pdf-lib (v1.17.1) + @pdf-lib/fontkit