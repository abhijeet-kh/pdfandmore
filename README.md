# pdfandmore

Free PDF and everyday tools that run entirely in your browser. Nothing is uploaded: your files never leave your device.

## Tools

**PDF**
- PDF Editor: edit existing text, add text, images, signatures, links, shapes, highlights, fill forms, rotate, insert and delete pages
- Remove PDF Password (for files you have the password to)
- Merge, Extract Pages, Delete Pages, Rotate, Reverse, Reorder, Crop
- Page Numbers, Header and Footer, Add Date, Watermark
- Compress PDF, Remove Metadata, PDF Info
- Images to PDF, PDF to Images, PDF to Text, Text to PDF

**Images:** compress, resize and convert (PNG, JPG, WebP)

**Utilities:** QR code maker, loan, age, percentage, tip split and BMI calculators, length converter

**Business:** profit margin calculator

**Text, Security, Data and Developer:** word counter, case converter, password generator, hash generator, JSON formatter, Base64, JWT decoder, UUID and timestamp tools

Press Ctrl+K (Cmd+K on Mac) to search all tools.

## Privacy

All processing happens in your browser. Some tools load open-source libraries (pdf-lib, pdf.js, JSZip, qrcode-generator) from cdnjs.cloudflare.com the first time they are used. There are no accounts, analytics or ads. See the Privacy page on the site.

## Run it

It is a single static file, `index.html`. Open it in a browser or host it anywhere (GitHub Pages, Netlify, Cloudflare Pages). No build step.

## Notes

- Whiteout, Box and edited text in the PDF Editor are drawn on top of the page. The original text is covered, not deleted.
- Remove PDF Password cannot recover a forgotten password.
