---
guardrail_uuid: ee39580b-4d22-4d5b-b169-adbbe0906540
guardrail_slug: design-vendor-independence
title: "Vendor Independence in a Design"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: guideline, record_uuid: 53089c73-9b7c-4041-a48e-213ffd09073f, record_title: "Design Principles"}
  - {record_kind: guideline, record_uuid: 8cb7d5e0-a5d0-4a76-a970-39c1e67c7c77, record_title: "Interfaces and Naming"}
---

# Vendor Independence in a Design

Check C10 of `guideline:design-checks`. Is every domain name, path and contract in the design free of vendor and transport identity?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **No vendor or transport identity** in a domain name, path or contract (`guideline:design-principles` § Vendor independence; `guideline:interfaces-and-naming` § Naming). Vendor identity appears only in provenance fields.
- **Never applied by the session that drafted the design** (`guideline:design-checks` § Who runs a model-run check): the reviewer is a second agent, a different model, or a closed question.

## Findings

Per `pattern:review-findings`. A vendor or transport identity in a domain name, path or contract is `violation`, naming where it appears.
