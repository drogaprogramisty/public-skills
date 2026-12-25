---
name: ocr
description: Extract text from images and PDF documents using the `ocr` CLI tool. Use this skill whenever the user wants to extract text from an image or PDF, make a PDF searchable, OCR a scan, or read content from a photo of a document. Trigger even if the user just says "read this image", "extract text from this PDF", "what does this scan say", or points to any image/PDF file and wants its text content.
---

# OCR (`ocr`)

Extracts text from images and PDFs using Tesseract. Supports Polish+English by default; other languages available.

## Basic usage

```bash
ocr document.pdf               # → document.txt
ocr scan.png                   # → scan.txt
ocr photo.jpg -f json          # → photo.json (with page numbers)
ocr document.pdf -f pdf        # → document_ocr.pdf (searchable PDF)
ocr *.png -o output/           # batch process images to directory
ocr file1.pdf file2.jpg        # multiple files
ocr document.pdf -o result.txt # custom output path
ocr scan.jpg --lang deu        # German text
ocr document.pdf -q            # quiet: only prints output path
```

## All flags

| Flag | Default | Description |
|------|---------|-------------|
| `-f {txt,json,pdf}` | `txt` | Output format |
| `-o OUTPUT` | same dir as input | Output file path or directory (for batch) |
| `-l / --lang LANG` | `pol+eng` | Tesseract language code(s) — combine with `+` |
| `-q` | off | Quiet: suppress all output except file path |

## Output formats

- **txt** — plain extracted text
- **json** — text with page-level metadata (useful for multi-page PDFs)
- **pdf** — searchable PDF (original layout preserved, text layer added)

## Language codes

Common codes: `eng` (English), `pol` (Polish), `deu` (German), `fra` (French), `spa` (Spanish), `ita` (Italian), `nld` (Dutch). Combine: `pol+eng`, `deu+eng`.

Default is `pol+eng` — works fine for English-only documents too.

## Tips

- Supports: PNG, JPG, TIFF, BMP, GIF (images); PDF (rendered at 300 DPI)
- For multi-page PDFs, all pages are processed and concatenated into a single output
- Searchable PDF output (`-f pdf`) is great for archiving scanned documents
- If text quality is poor, the image resolution may be too low — try scanning at higher DPI
- Requires `tesseract` installed: `brew install tesseract`
- For non-English languages: `brew install tesseract-lang`

## Common workflows

**Extract text from a scanned document:**
```bash
ocr scan.pdf
```

**Make a scanned PDF searchable:**
```bash
ocr invoice.pdf -f pdf
```

**Batch OCR a folder of images:**
```bash
ocr ~/scans/*.jpg -o ~/extracted/
```

**Get structured output for a multi-page PDF:**
```bash
ocr report.pdf -f json
```
