# CyrusAsha PDF Translator Pro — PDF extraction, translation and review

[All products](index.html) · [فارسی](fa/pdf-translator.md) · [HTML](pdf-translator.html)

**Preserve the original. Review the draft. Deliver with confidence.**

A configurable PDF workflow designed for digital and scanned documents. Extract text and structure, optionally recognize image text, choose a supported translation endpoint and review draft outputs with visibility into warnings. The goal is not merely fluent machine translation but a reviewable document whose layout and critical information can be checked against the original.

## Who it is for

Translation teams, engineering consultants, document-intensive businesses, students and organizations handling multilingual specifications, manuals and reports.

## Capabilities

### Native extraction and conversion

Use a supported extraction runtime for text-bearing PDFs, preserving available structure; choose OCR when the source is scanned. The controlled converter demonstrated extraction of sample text and numeric markers.

### Optional independent OCR

Configure a trusted local secondary OCR engine for selected image regions. For English/Persian test samples, raw alternative candidates and disagreement are retained for review rather than silently changing a sign or amount. Optional integrations and broader script coverage need separate qualification.

### Configurable translation

Choose the supported local/remote endpoint, translation language and relevant settings. Keep external processing disabled for confidential workloads unless approved. Model output is a draft; evaluate terminology, association of labels and semantic fidelity.

### Jobs and review

Inspect job state, extracted source and translation drafts, warnings and sidecar reports. Partial or Review Required means manual checking is still needed. Compare numbers, dates, names, negation, currencies and text in images.

### Layout and archive

Inspect converted/output pages and archive authorized job files when configured. Preserve the source, manage your output and test searchable text separately from visual appearance. Exact original-layout replication is not guaranteed.

## How it works

Illustrative workflow, not a screenshot

1. **Choose:** Use a small non-sensitive PDF; select Convert or Translate.
2. **Extract:** Prefer native text; enable scanning/OCR only when appropriate.
3. **Translate:** Select target language and an approved endpoint. Review extracted content first.
4. **Compare:** Inspect each output page, warnings, OCR and sensitive values against the source.
5. **Export:** Keep the original and approved output; verify legibility and searchable text independently.

![PDF processing workflow illustration, not a screenshot.](assets/pdf-cover.png)

*PDF processing workflow illustration, not a screenshot.*

## Example workflows

- Digital technical manual → convert → inspect heading/table/text → translate → check terminology and numbers.
- Image-only scanned invoice → OCR → inspect independent reading and disagreement → confirm negative signs, identifiers and dates → human-approved draft.
- Multilingual reference PDF → job history → retrieve original and draft → layout/text-layer comparison before handover.

## Product evidence · synthetic lab

Actual screenshots are from synthetic lab captures; earlier branding is identified in captions.

![Actual synthetic OCR review screen showing disagreement, raw alternatives and a human-verification warning. The partial result is not an approved translation.](assets/pdf-review.png)

*Actual synthetic OCR review screen showing disagreement, raw alternatives and a human-verification warning. The partial result is not an approved translation.*

## Availability and acceptance

> Unsigned controlled local demo. Native conversion and review UI were tested with synthetic PDFs; a Persian scan correctly remained partial/review-required when OCR candidates disagreed. Real-world semantic accuracy, Persian searchable text layer, broader OCR languages, reliable clean-machine packaging, approvals and backup still need acceptance. Not a certified translation service; legal or financial outputs must be independently reviewed.

## Administrator and deployment guide

Configure extraction and optional OCR runtime paths, models and approved endpoint; prefer local execution where required. Verify dependencies and model licenses, keep private documents out of external services without authorization, define storage and archive policies, test output comparison and recovery. Conduct a representative corpus evaluation for each required language and document type before use.

## Why this matters

Consolidate extraction, OCR, translation and review; make uncertainties visible; reduce repetitive processing while protecting the meaning of high-risk data.

## Discuss a controlled demonstration

Visit the official website to discuss a pilot and your language, workflow, deployment and acceptance criteria.

[Official website](https://hamzeh-asadi.runasp.net/cyrusasha)

Print or save as PDF from your browser. Pages are designed for A4 and mobile.
