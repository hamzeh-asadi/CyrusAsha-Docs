# CyrusAsha Private AI — Local-first document intelligence

[All products](index.html) · [فارسی](fa/private-ai.md) · [HTML](private-ai.html)

**From your own documents to reviewable answers.**

Private AI is designed for teams that want to process, organize and query documents with configurable local tools and models. Instead of treating an AI answer as a source of truth, the workflow keeps the original document, review state and supporting evidence close to the answer. A controlled lab is available for demonstrations using synthetic documents only.

## Who it is for

Legal and contract teams, engineering offices, research groups and organizations evaluating local document workflows. Healthcare and legal records are potential use cases, not approved for confidential processing at this stage.

## Capabilities

### Flexible local archive

Organize workspaces, folders and indexed records. Select original-copy or reference ingestion, preserve originals and search archive metadata. Deletion, relocation and recovery must follow approved retention policies.

### Document ingestion and OCR

Extract digital text or use configurable OCR for scanned pages. Retain source text and page-level evidence. Optional local tools and external models are not interchangeable, and no engine is assumed to work equally well across languages.

### Review before indexing

Inspect candidate text, numbers, dates, signs, labels, document layout and uncertain recognition. Review-required pages do not become approved evidence automatically. A synthetic Persian scanned table demonstrated the manual review workflow.

### Retrieval-assisted questions

Ask about approved document content and inspect the supporting source/page. The controlled retrieval workflow has evidence and scope checks; unsupported or ambiguous answers require abstention or human review. Accuracy varies by corpus and model.

### Configurable deployment

Use supported installed local runtimes and model paths or select optional adapters. Configure roles, access and approved endpoints, not a mandatory cloud dependency. Local deployment is not a security certification.

## How it works

Illustrative workflow, not a screenshot

1. **Create:** Open a non-sensitive sample workspace or collection.
2. **Import:** Choose copy/reference and retain the original.
3. **Review:** Compare OCR or extraction with the original page; verify signed values and dates.
4. **Ask:** Query only approved passages; inspect citations rather than trusting the model alone.
5. **Export:** Retrieve the authorized source or reviewed output and assess backup/recovery.

![Local document review workflow illustration, not a screenshot.](assets/private-ai-cover.png)

*Local document review workflow illustration, not a screenshot.*

## Example workflows

- Search engineering records: register a synthetic drawing or specification; approve an exact extraction; ask where the stated requirement appears.
- Scanned forms: review OCR for sample amounts, negative signs, dates and identifiers before approval.
- Knowledge lookup: find a relevant approved page, inspect the actual cited text, and record unanswered or uncertain queries.

## Product evidence · synthetic lab

Actual screenshots are from synthetic lab captures; earlier branding is identified in captions.

![Actual Persian-language lab screen: synthetic scanned form, raw OCR candidates and human review required. No model response or customer document shown.](assets/private-ai-review.png)

*Actual Persian-language lab screen: synthetic scanned form, raw OCR candidates and human review required. No model response or customer document shown.*

## Availability and acceptance

> Unsigned controlled personal lab, using synthetic or public non-sensitive documents only. The archive, local OCR and human review workflow have been exercised; limited synthetic retrieval results are not representative of real customer records. Active storage encryption, OS/worker network isolation, signed clean-machine deployment, representative OCR/retrieval evaluation and recovery still require acceptance. Do not place patient, legal-client or confidential business records in the current pilot.

## Administrator and deployment guide

Define who may import, approve, search and export. Select approved OCR/model engines with commercial licenses where required, configure explicit local paths, restrict outbound connections, protect the storage volume and test encrypted recovery separately. Confirm the actual isolation and data-retention requirements; an offline hint or local address is not proof of isolation. Review citations and model failure modes before any operational rollout.

## Why this matters

Retain control over processing choices and preserve original evidence; reduce repetitive search and review work; create a structured pathway for responsible use of local AI.

## Discuss a controlled demonstration

Visit the official website to discuss a pilot and your language, workflow, deployment and acceptance criteria.

[Official website](https://hamzeh-asadi.runasp.net/cyrusasha)

Print or save as PDF from your browser. Pages are designed for A4 and mobile.
