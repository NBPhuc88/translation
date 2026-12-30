# Word and PDF delivery

## Select the output format

Honor an explicit format request. Otherwise, apply these defaults to each source file and target language.

| Input | Deliverable |
| --- | --- |
| Word (`.doc`, `.docx`) or editable text such as `.rtf`, `.txt`, or `.md` | An editable Word document (`.docx`) |
| PDF, scanned PDF, or a photo of a document | A PDF with selectable, searchable translated text |
| Text pasted in chat with a request for a file and no specified format | An editable Word document (`.docx`) |

For other inputs, favor Word when the main content needs editing and PDF when a fixed page layout matters. If conversion would lose an important feature such as formulas or interactive form fields, clarify the user's needs first. Preserve the original.

## Folder structure and naming

- **Mirror document folders from `input/` to `output/`.** When the user places a document's files in `input/<document-folder>/` (for example, `input/tai-lieu-1/contract.pdf`), save every translated output into the matching folder `output/<document-folder>/` (for example, `output/tai-lieu-1/contract_en.docx`), preserving the original subfolder hierarchy and base filenames.
- If a source file is placed directly in `input/<filename>` without a subfolder, save its translated output into a dedicated folder `output/<stem>/<stem>_<lang>.<ext>` (unless the user specifies another output path) so every document stays in its own folder.
- When asked to translate a folder under `input/<document-folder>/`, process all source files in that folder and write the corresponding translated files to `output/<document-folder>/`.
- Use distinct filenames with a target-language suffix such as `notice_vi.docx` or `notice_ja.pdf`, adding a suffix if necessary to avoid collisions. Never overwrite or modify files in `input/`.

## Read the source and build the translation

1. Use the `documents` skill for Word and the `pdf` skill for PDF when available. Otherwise use suitable local tools for the format. Account for pages, paragraphs, tables, captions, notes, headers, footers, text boxes, and meaningful text in images. Keep track of original locations even when the translation changes the page breaks.
2. For scans and images, use optical character recognition if necessary and verify the result against the original image. Check minus signs, decimal marks, handwriting, names, and numbers carefully. Distinguish intentionally blank fields from lost text. Mark unreadable content without filling it from a familiar pattern.
3. For Word, work on a copy when possible. Preserve paragraph styles, emphasis, editable tables, lists, links, and reading order. Check `word/numbering.xml` for source-language `lvlText` strings (e.g., `Điều %1.` → `Article %1.`) so auto-numbering is localized. When updating cached Table of Contents entries (`TOC1`/`TOC2`), replace narrow tabs after multi-digit labels like `Article 10.` with a single space so titles never jump past the tab stop, then run a 2-pass LibreOffice PDF export and match every heading against rendered page numbers (confirming 0 mismatches). **Strictly never invent or add tables where the source document does not have an actual table** — do not use tables (even borderless layout tables) for inline form fields (such as “Year of birth / Ethnicity / Nationality”), headers, or plain-text lines; use normal paragraphs and Word tab stops (`<w:tabs>` / `<w:tab/>`) instead. Only create a Word table when the source itself contains a real table. For PDF, reconstruct the reading order and keep labels with their values and illustrations. Use fonts that cover the target script and embed them in the PDF. Allow text to wrap and add pages as needed to preserve the full meaning.
4. **Strictly never put translator notes into the translated file.** Do not insert inline markers (such as `[G1]`), translator comments, status banners (e.g. “Pending Confirmation”), or a **Points to confirm** section into the output Word or PDF file. Instead, highlight only the unclear, illegible, or conflicting wording in **yellow** (e.g. `<w:highlight w:val="yellow"/>` in Word) so the user can locate it immediately while keeping the text clean. Preserve original identifiers, paths, and variables. Report all highlighted/unresolved passages separately in the chat message with exact source locations (page, article, clause, or table cell). Do not leave contradictions between internal working `notes`, `highlights`, and the actual text in the delivered file.

For example, if the number of days is illegible, keep the translated file clean and report the issue in chat as follows:

> **Source page 2, “Submission deadline.”** The number before “days” is illegible. Please confirm the number of days allowed.

## Verify before delivery

- Reopen the saved file in a reader for its format. Check that all content is present and in order. Compare numbers, names, table cells, and symbols with the source. Verify that the file is completely clean and contains **no** translator notes, inline markers, status banners, or **Points to confirm** sections.
- Render and inspect every page. Fix missing diacritics or glyphs, overflowing or overlapping text, clipped tables, and missing page endings. Render and inspect the corrected pages again. Confirm the Word text is editable and the PDF text displays and extracts correctly.
- Deliver the verified file and briefly identify any outstanding questions. If file creation or verification is blocked, explain the specific limitation and what remains unfinished. Changing a filename extension does not convert a file. Never claim that a document exists when only chat text was produced.
