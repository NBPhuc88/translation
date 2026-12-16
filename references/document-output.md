# Word and PDF delivery

## Select the output format

Honor an explicit format request. Otherwise, apply these defaults to each source file and target language.

| Input | Deliverable |
| --- | --- |
| Word (`.doc`, `.docx`) or editable text such as `.rtf`, `.txt`, or `.md` | An editable Word document (`.docx`) |
| PDF, scanned PDF, or a photo of a document | A PDF with selectable, searchable translated text |
| Text pasted in chat with a request for a file and no specified format | An editable Word document (`.docx`) |

For other inputs, favor Word when the main content needs editing and PDF when a fixed page layout matters. If conversion would lose an important feature such as formulas or interactive form fields, clarify the user's needs first. Preserve the original. Use distinct names such as `notice_vi.docx` or `notice_ja.pdf`, adding a suffix if necessary to avoid collisions.

## Read the source and build the translation

1. Use the `documents` skill for Word and the `pdf` skill for PDF when available. Otherwise use suitable local tools for the format. Account for pages, paragraphs, tables, captions, notes, headers, footers, text boxes, and meaningful text in images. Keep track of original locations even when the translation changes the page breaks.
2. For scans and images, use optical character recognition if necessary and verify the result against the original image. Check minus signs, decimal marks, handwriting, names, and numbers carefully. Distinguish intentionally blank fields from lost text. Mark unreadable content without filling it from a familiar pattern.
3. For Word, work on a copy when possible. Preserve paragraph styles, emphasis, editable tables, lists, links, and reading order. For PDF, reconstruct the reading order and keep labels with their values and illustrations. Use fonts that cover the target script and embed them in the PDF. Allow text to wrap and add pages as needed to preserve the full meaning.
4. Assign each unresolved passage a unique marker within its file, including when several agents contribute. Place the marker beside the uncertain wording or in the affected cell. Preserve original identifiers, paths, and variables. Put matching notes in a separate section at the end, in the target language unless the user requests otherwise. Make markers and notes visible in print. If the user requests a clean copy, keep the notes outside it and identify the affected locations precisely.

If the number of days is illegible, the translation might read “Please submit the application within [G1] days.” The corresponding note could read as follows.

> **[G1] Source page 2, “Submission deadline.”** The number before “days” is illegible. Please confirm the number of days allowed.

## Verify before delivery

- Reopen the saved file in a reader for its format. Check that all content is present and in order. Compare numbers, names, table cells, and symbols with the source. Match every marker to exactly one note and every note to a marker. Unless the user requested a clean copy, ensure the notes are in the document itself.
- Render and inspect every page, including the notes. Fix missing diacritics or glyphs, overflowing or overlapping text, clipped tables, and missing page endings. Render and inspect the corrected pages again. Confirm the Word text is editable and the PDF text displays and extracts correctly.
- Deliver the verified file and briefly identify any outstanding questions. If file creation or verification is blocked, explain the specific limitation and what remains unfinished. Changing a filename extension does not convert a file. Never claim that a document exists when only chat text was produced.
