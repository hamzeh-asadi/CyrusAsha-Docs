# CyrusAsha Private AI — Personal Lab user guide

**Release scope:** 0.2.0 V2 Personal Lab / controlled demonstration only. This is a candidate public manual, not a commercial release announcement. Use only synthetic or already public documents. Do not upload confidential, customer, employee, medical, legal or financial material. Active files and databases are not application-encrypted; host isolation and production readiness are not established. An encrypted recovery bundle does not encrypt the live workspace.

## What it does

Private AI lets you organize local files, extract/review PDF text, ask questions from reviewed passages with source citations, translate selected passages between Persian and English, and export reviewed work. The interface supports Persian RTL and English. The supplied lab does not include a managed runtime/model bundle or qualified OCR package; actual processing depends on configured and compatible existing local components. Arabic OCR-pack presence is not proof of Arabic qualification.

## Before you begin

Obtain an operator-provided copy of the Personal Lab and a test account. Ask the operator to start the workspace and confirm the local model and extraction status. Do not expose the workspace on the LAN or public internet or install unknown files. Only the workspace owner can provision documents and grant access. Closing the browser alone does not stop the service.

### 1. Sign in
1. Open the local workspace provided by your operator, choose interface language (Persian/English), and use your assigned account credentials.
2. Choose **Continue**. If the local service is unavailable, retry when the operator confirms it is running. Do not share credentials or enrollment material.
3. Sign out once finished. A new login for the same account invalidates the previous session; one-hour expiry and restart end sessions.

### 2. Know your permissions
| Task | Viewer | Reviewer | Workspace owner/admin |
|---|---|---|---|
| Browse granted documents and registered PDFs | Yes | Yes | Yes |
| Download granted original and export reviewed results | Yes | Yes | Yes |
| Ask approved pages and request translation draft | Yes | Yes | Yes |
| Correct and approve extracted text; approve translation | No | Yes | Yes |
| Configure components, register files, upload and process | No | No | Yes |
| Grant/revoke document access, archive management and recovery | No | No | Yes |

An account can only read its explicitly granted documents. The owner administers a single lab workspace, not an independently qualified enterprise multi-tenant service. Local operator/setup, identity and recovery controls are not customer-facing. Viewer/Reviewer users do not receive local administrator privileges.

### 3. Browse and inspect a document
1. Open the workbench. Expand **Registered archive files** if needed.
2. Filter by name/folder/ID; choose a granted PDF. Select **Open**. Reload the list if processing is ongoing.
3. Review pages and labels: Digital, Scanned, Mixed, Blank/unknown, Extracted, Needs review, Failed. Some pages may be unavailable; do not infer missing content is correct.
4. Use **Download original PDF** to compare each page. Inputs may be rejected by containment safeguards, even if otherwise legitimate. Original text and corrected reviewed text are distinct.

### 4. Reviewer: review and approve
1. Open **Document review** (owner) or the granted workbench. Select a document; compare extraction with original PDF visually.
2. Check each block, especially Persian joins/digits, dates, identifiers, signs, tables and layout. Correct text where provided.
3. Confirm reviewed digital page, or choose **Approve corrected text** only after full comparison. Approval makes reviewed passages eligible for retrieval. Never approve unreadable or uncertain text; leave it pending and tell the operator.
4. A changed reference original invalidates prior retrieval; ask owner to register and review its new version. No silent automatic approval.

### 5. Ask with sources
1. Choose a reviewed document; expand **Include additional approved sources** (when available) and select only relevant granted documents.
2. Enter a specific question, select **Ask approved pages** and wait. A configured local model endpoint is required.
3. Review the **Lab answer (review required)** and **Retrieved sources**. Compare quoted text, document/page and block identifiers against originals. No answer or insufficient evidence is valid; clarify scope rather than inventing facts. A structurally valid citation is not a guarantee of truth or relevance.

### 6. Translate a passage
1. Select an approved block in the workbench. Select Persian to English or English to Persian.
2. Request translation; inspect the unapproved machine draft. Compare all protected numbers, signs and identifiers and correct manually if necessary.
3. A Reviewer or owner may confirm a translation only after comparisons. Saving is final for that version/direction; automated numeric checks do not establish translation accuracy. Viewer may request a draft but not approve.
4. Unconfirmed translations are not included in exports. Translation text does not replace source retrieval text.

### 7. Export reviewed work
1. Select JSON, Markdown or DOCX in the document workbench.
2. Check reviewed portions are present and appropriate; exports contain source content/version, citations and reviewed translations where available. JSON may include review history and original extraction.
3. Save to an authorized local destination. Exports are not encrypted; no automatic generation of absent translations. Do not forward data to outside services without authorization.

### 8. Personalize or troubleshoot
- Appearance → System, Light or Dark and palette. Interface language changes the UI only, not OCR language or translation direction.
- Model unavailable: ask owner to validate the configured local model; no automatic cloud fallback.
- Failed/low-quality extraction: compare original, leave unapproved, inform operator. Processing may be queued; reload list rather than repeated upload. Lab PDF upload capped at 8 MiB; scan complexity, page/render or active-content safeguards may reject files.
- Missing document: grant revoked, file source changed, review pending or processing failed; contact owner rather than bypass.
- No production SLA, signed installer, qualified confidential profile or unrestricted archive/multi-user deployment. All outputs require human review.

**Supported scope:** Synthetic/public Personal Lab; commercial and confidential release remain blocked. Public contact: cyrusasha.tech@gmail.com | cyrusasha.tech@outlook.com. Product documentation: https://hamzeh-asadi.github.io/CyrusAsha-Docs/ .
