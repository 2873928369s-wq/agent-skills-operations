---
name: pdf-safe-handling
description: Extract, transform, create, merge, split, redact and verify PDF documents while preserving the source file and visual fidelity. Use when text or tables must come out of a PDF, pages must be rearranged, sensitive content must be removed for real, or a generated PDF must be checked before delivery. Not for signing documents or bypassing document passwords.
---

# PDF Safe Handling

A PDF is a rendered page, not a text file. Extract carefully, redact permanently, and look at the result before calling it done.

## Rules
1. Keep the source untouched; every operation writes a new file.
2. Extracted text is a draft until checked against the page: multi-column layouts, tables, headers/footers and hyphenation all scramble naive extraction.
3. Redaction means removing the underlying content, not drawing a black box over it. After redacting, verify the removed text is absent from extraction and search.
4. Scanned pages need OCR, and OCR output needs a confidence check on names, numbers and dates before anyone relies on it.
5. Metadata is content too: author, title, creation tool and embedded attachments are checked and cleaned when a document leaves the building.

## Procedure
1. Inspect first: page count, page sizes, whether text is embedded or scanned, encryption/permissions, form fields, annotations.
2. Choose the operation path (extract text/tables, merge/split/reorder/rotate, fill a form, redact, compress, create) and state what fidelity loss, if any, it risks.
3. Execute on the copy with a maintained library or tool; never hand-edit raw PDF streams.
4. Verify visually: render affected pages and compare against the source — layout, fonts, table alignment, page order, nothing clipped.
5. Verify structurally: page count as expected, extracted text spot-checked, redactions unrecoverable by copy/search, links and bookmarks still resolve.
6. Report file sizes before/after for compression, and list anything that could not be preserved.

## Limits
- Password-protected documents are opened only with a password the user legitimately provides; no cracking, no permission stripping.
- Fillable-form values are data: confirm field names and values with the user before flattening, since flattening is irreversible.

## Output
The new PDF, a one-line summary of the operation, and the verification results (visual + structural) with any fidelity loss named.
