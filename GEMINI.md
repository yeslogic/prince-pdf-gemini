# Prince Cloud

Prince Cloud converts HTML, Markdown, and XML documents to PDF using the Prince formatting engine.

Use the `prince_convert` tool to generate PDFs. Provide exactly one of `url` or `content`.

## Parameters

- `url` (string): URL of a document to fetch and convert
- `content` (string): Inline HTML/Markdown/XML content to convert
- `input_format` (string): `html`, `markdown`, `xml`, or `auto` (default: `auto`)
- `style` (string): Additional CSS to apply
- `page_size` (string): Page size, e.g. `A4`, `letter`
- `page_margin` (string): Page margins, e.g. `20mm`
- `javascript` (bool): Enable JavaScript execution (default: false)
- `pdf_profile` (string): PDF profile, e.g. `PDF/A-3b`, `PDF/UA-1`
- `output_filename` (string): Output filename (default: `output.pdf`)

The tool returns a download link to the generated PDF (expires after 30 minutes), plus the page count and any warnings or errors.
