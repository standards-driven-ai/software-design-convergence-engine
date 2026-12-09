---
guardrail_uuid: f4325b92-141d-42fa-9147-4d3b8514a647
guardrail_slug: design-no-invention
title: "No Invention in a Design"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: guideline, record_uuid: 57d55eb8-6170-4b45-94ae-a8dd24bfde3d, record_title: "Design's Boundaries and Intake"}
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
---

# No Invention in a Design

Check C9 of `guideline:design-checks`. Does every requirement in the design trace to a use case, a standard or a ruling, with anything else raised as an open question?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **Every requirement has a source.** Each requirement the design states traces to a use case, a standard or a ruling, by citation.
- **The rest is an open question.** Anything that traces to none of these is listed as an open question, not stated as a requirement.
- **Never applied by the session that drafted the design** (`guideline:design-checks` § Who runs a model-run check): the reviewer is a second agent, a different model, or a closed question.

## Findings

Per `pattern:review-findings`. A requirement with no source is `violation`, naming it; one whose source the reviewer cannot settle from the standards is `escalation`.
