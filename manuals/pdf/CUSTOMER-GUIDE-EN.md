# Customer evaluation guide — CyrusAsha PDF Translator Pro
**Version 1.0.0 | local single-user controlled evaluation, synthetic documents only**

This user guide describes the visible workflow in the currently reviewed interface. Availability depends on the installed environment, selected engines and enabled features. It is not a developer, host operator or local administrative manual. Do not treat the trial as a commercial release or upload customer documents.

## 1. Before first use

1. Obtain the authorized evaluation package from CyrusAsha Technologies; an unsigned or modified archive is not a trusted production installer.
2. Prefer a separate evaluation machine/account with sufficient disk, memory and a tested backup. Use only a synthetic sample you can visually verify.
3. On Windows, use the provided Start launcher after the package prerequisites are ready. The application opens a browser-style local window. The exact first-time setup/verification requirements vary by package; obtain administrator help rather than changing model/runtime/network settings yourself.
4. If startup indicates that OpenDataLoader or Java is unavailable, stop and ask the authorized operator to verify the environment. Do not download unverified runtimes or disable protections.
5. On the toolbar choose English or Persian and the preferred theme. The app is local; do not expose it to an internet-facing host, reverse proxy or LAN.
6. Do not provide API credentials, private PDFs or sensitive data to a public support bot. Only synthetic material should be used in the current pilot.

## 2. Pages and shortcuts

| Shortcut | Page | Purpose |
| --- | --- | --- |
| Alt+1 | Convert & translate | Source files, extraction/translation choices, destination and job start |
| Alt+2 | Jobs | Queue, progress, previews, reports and downloads |
| Alt+3 | Archive | Optional local managed copies and lifecycle |
| Alt+4 | Hybrid server | Runtime status (operator-managed configuration) |
| Alt+5 | Setup & updates | Read environment status; installer actions are operator managed |
| Alt+6 | Sanitize rules | User-defined matching/redaction rules; validate on synthetic data |
| Alt+7 | Settings | Interface preferences and approved settings |
| Alt+8 | Help | Product and support information |

Ctrl+O opens the file selection workflow; Ctrl+Enter initiates the conversion workflow when available. Prefer visible controls if keyboard shortcuts conflict with the browser/OS. The Translate settings are within Convert & translate rather than a separate top-level page.

## 3. Extract only (recommended first job)

1. Open Convert & translate. Select extraction/conversion only rather than translation.
2. Use **Input files**, file chooser or drag-and-drop. Select one known PDF first. A folder can contain multiple PDFs; check the displayed file count before starting. Remove unintended inputs.
3. Select the desired extraction output format (JSON, Markdown, HTML, plain text, or annotated PDF as supported). Structured JSON and readable HTML/Markdown are useful for comparison.
4. Keep the default settings initially. Advanced extraction settings include line breaks, header/footer inclusion, hyperlinks, table detection, reading order, image output, image resolution and RTL handling. Exact availability depends on the installed engine. Keep safety filters enabled.
5. Choose the default job output destination. A custom output destination, if offered, must be approved and backed up; avoid shared/unknown folders or overwriting unrelated files.
6. Click Start after the input count, format and environment are ready. In Jobs, select the new item and watch its state.
7. Compare the output with the original. Verify page order, text, headings, tables, labels, IDs, amounts and symbols. Do not regard a successful extraction as a certificate of completeness.

## 4. Convert & translate

1. Return to Convert & translate; choose the translation task. The selected input and output destination are retained when switching tasks, but review them again.
2. Choose source and target languages (for example, EN → FA). Select a known authorized model configuration provided by the operator. Language choices or model names in the UI are not claims of validated coverage.
3. Where offered, specify glossary entries and technical terms using only non-sensitive material. Test a small sample before a full document.
4. Select translated output formats (e.g., HTML, Markdown, DOCX, PDF or structured JSON, depending on installed requirements) and review/report output. Reflow is the default: exact original pagination and pixel matching are not assured.
5. Use the approved local model. Provider availability, model setup, external access and data processing decisions belong to the authorized operator. Do not switch external sending on yourself.
6. Where applicable select OCR/vision settings under the approved evaluation profile. A deterministic native PDF may not need OCR; scanned/image-only pages require careful inspection. OCR candidates never establish an approved result.
7. Start, then check the job and individual file outputs. If partial/failed/review-required, retain the warning/report; do not relabel a file as accepted. Retry only after resolving a specific cause, using a new output destination if needed.
8. If source and target are the same language, clean conversion may be reported as skipped (translation coverage N/A). A skipped result is not an accuracy measure.

## 5. OCR, layout and trust

- Keep the normal engine profile selected by the operator. Native selectable text is distinct from an image-derived reading. Hybrid may process complex tables and scans; the optional runtime is not installed in every package.
- For scanned documents, review each original page for unrecognized characters, blank/missing regions, mixed scripts, poor contrast, skew, and row/column associations.
- A detected OCR text block remains a draft even when confidence is high or it contains no detected numbers. Human checking for wholly omitted fields is required. Optional independent OCR can disagree, be unavailable or corroborate literal tokens only; it cannot guarantee correctness. Do not replace source data automatically with a guessed sign/date/number.
- Persian/Arabic/Dari, historical fonts, handwriting, degraded scans, dense formulas and tables can be difficult. Arabic and Dari image OCR are experimental, not accuracy-certified.
- PDF output is reflowed and may visually differ from source. A readable PDF is not necessarily searchable or accessible. PDF/UA or accessibility certification is not provided. Inspect canonical draft and original, including text selection/extraction if needed.

## 6. Jobs and reviewing results

1. Open Jobs; select the specific job, then the file/result of interest. Search/filter the history if needed.
2. Read the status: **Queued** means waiting for scheduling; **Waiting for server** means a required runtime is not ready; **Running** means processing. **Done** means the job finished, not that translation meaning or completeness is approved. **Done with errors / Partial / Review required** means unresolved conditions. **Failed** means do not use as delivered output; inspect the reason. **Canceled** means interruption, not completion.
3. Inspect progress and file/page counts. A job can have multiple formats. Open its output preview where supported, or download the output and use a trusted local viewer. Some previews may be truncated or unavailable; this does not prove a file is complete.
4. Read the per-document/job review report (JSON and optional readable report/sidecar). Check warnings for incorrect or uncertain text, numeric or sign mismatch, date formatting/order, glossary/proper nouns, review regions and page omissions.
5. Compare each sensitive fact to the original visual source, not merely the OCR or translation: leading/trailing negatives, grouping separators, currency, percentages, leading-zero IDs, mixed-script IDs, dates and calendars; labels and corresponding table cells; page sequence; headings and footnotes; captions and embedded image text.
6. The ordinary comparison/preview view does not record a final formal approval. Any named local attestation is a separate controlled feature and not a substitute for semantic verification. If a discrepancy remains, retain the draft; request human review.
7. Download only the intended output and preserve the original PDF and review report; avoid sharing traces or reports containing document content. Use a new output name if correcting a result. Do not send partial or failed drafts automatically.
8. **Do not use Delete job or Clear finished merely to tidy the list.** Their confirmation text says jobs and logs are removed; generated job-folder outputs are deleted, whereas custom-folder outputs are kept. Download and verify required originals, outputs and reports first, and request operator authorization before deletion. Cancellation is supported; restart after interruption does not promise mid-job resume. Rerun a failed item only after resolving the concrete issue; check destination and source again.

### Review checklist (repeat for every delivered draft)

| Item | Review |
| --- | --- |
| Document identity | Original file and intended version match |
| Pages and layout | No blank/missing pages; reading order and table cells correct |
| Numbers/dates/signs | Literal and semantic meaning unchanged including calendar, negative signs and currency |
| Words and terminology | No untranslated/missing passages, instruction text inserted, or invented terms |
| Visual preview and PDF | No clipping; selected text order manually checked where needed |
| Reports | Every remaining warning documented; unresolved items not accepted |
| Outcome | Draft retained; authorized human decision separate from automated status |

## 7. Archive

The Archive page stores optional managed copies locally, not automatically. It is not a substitute for backups or a secure records-management product.

1. Use **Add documents** to import a supported file or **From completed job** to select a source/output offered by the application.
2. Check which copy is being added. A selected job source is copied as it exists now, not as a historical source snapshot. Individual import copies are limited to 512 MiB; local capacity and policy may impose lower limits.
3. Enter an optional label and group; choose Copy to archive, then check the managed record. Search filename/label and filter by group. Open PDF preview or download a managed copy.
4. Hiding a record keeps its archive copy. Moving a managed archive copy to Trash affects that copy, not the original source or original job output. Restore operations depend on record state.
5. Permanent deletion specifically affects the managed copy, is irreversible, and requires a separate confirmation. Verify target and backups before deletion. Do not delete original documents or evidence from the evaluation.
6. Request operator-managed backup/recovery when needed. Do not assume that a copied document is encrypted, immutable, recoverable after all failures, or commercially compliant.

## 8. Other pages

- **Hybrid server:** Shows local managed/off status. Request operator help if required runtime is unavailable; do not change remote URLs or start installation.
- **Setup & updates:** Observe prerequisites and messages. Request verified operator actions for setup, updates and runtime reuse. Do not use untrusted binaries.
- **Sanitize rules:** Where authorized, create simple matching/redaction rules and test them against synthetic examples. Redaction does not prove private data is absent from all outputs, images, reports or caches; never upload the results automatically.
- **Settings:** Use language, theme and supported non-sensitive preferences. Storage/model/network/credential/cache deletion and installation settings belong to a separately authorized local operator. No customer self-service host administration is provided.
- **Help:** Product guidance and official contact links. Use the public support channel for generic product questions, not confidential files or credentials.

## 9. Trouble and safe exit

| Symptom | Next step |
| --- | --- |
| Application will not open / server unreachable | Check local launch and request operator assistance. Do not expose local services. |
| Missing Java/OpenDataLoader | Request prerequisite verification via Setup; do not repair/update a shared runtime without authorization. |
| Required hybrid/model not ready | Wait or cancel; ask the operator for the approved configuration. |
| Password-protected or unreadable PDF | Confirm authorization and obtain a readable synthetic sample; do not try to bypass passwords. |
| Partial result or numeric warning | Keep review report; compare to original, do not send as final. |
| PDF text selection looks reordered | Treat text layer as unverified; compare canonical draft and original. |
| Preview unavailable | Download the intended file for a trusted local viewer; check the warning first. |
| Archive capacity/error | Preserve originals; ask the operator to verify storage and backup before changes. |

Finish or cancel queued work intentionally; use Exit when ready, noting that active/queued jobs will be canceled if the app exits. Reopen using the authorized launcher. Contact https://hamzeh-asadi.github.io/CyrusAsha-Docs/ or cyrusasha.tech@gmail.com / cyrusasha.tech@outlook.com for generic assistance. Do not send private document content, tokens, local paths or raw logs to public support.

## Release boundary

Controlled synthetic evaluation only. Real multilingual held-out accuracy, clean-machine installation, signed distribution, dependency/model licences, hostile-host and data-isolation checks, and broader commercial acceptance remain to be verified. No production or confidential use is approved.
