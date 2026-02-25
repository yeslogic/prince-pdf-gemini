# Prince Cloud

Prince Cloud converts Markdown and HTML documents to PDF using the Prince formatting engine.

Three tools are available:

- `markdown_to_pdf` — convert Markdown content to PDF
- `html_to_pdf` — convert HTML content to PDF
- `url_to_pdf` — fetch a URL and convert it to PDF

## Common parameters

- `style` (string): Additional CSS to apply
- `page_size` (string): Page size, e.g. `A4`, `letter`
- `page_margin` (string): Page margins, e.g. `20mm`
- `javascript` (bool): Enable JavaScript execution (default: false)
- `pdf_profile` (string): PDF profile, e.g. `PDF/A-3b`, `PDF/UA-1`
- `output_filename` (string): Output filename (default: `output.pdf`)

Each tool returns a download link to the generated PDF (expires after 30 minutes), plus the page count and any warnings or errors.
