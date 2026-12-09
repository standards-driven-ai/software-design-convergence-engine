---
guardrail_uuid: 530c6c0f-4de4-419d-a322-f566718baf8f
guardrail_slug: design-traceability
title: "Design Traceability"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: pattern, record_uuid: 66b80629-032f-404e-80da-17bff2dc737c, record_title: "The Parts of a Technical Design"}
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
---

# Design Traceability

Check C3 of `guideline:design-checks`. Does every acceptance criterion trace to positive and negative test specifications, through the responsibilities that map the use case to the design?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **Both directions tested.** Every acceptance criterion the design covers has positive and negative test specifications (`pattern:technical-design-parts` § Shape, part 12).
- **Through the responsibilities.** Criteria map to responsibilities many to many, so a responsibility may serve several criteria; full coverage of the behaviour is reached through the responsibilities that map the use case to the design.
- **Carried out in code, never by hand.** A rule-based check: a hybrid guardrail whose plan settles every item in code and asks no question (the kernel's `guideline:engine-guardrails` § The Home), built by `backlog:mechanize-design-checks`. It is selected once that code exists; until then no agent applies this checklist by hand (`guideline:design-checks` § Rule-based checks are tools).

## Findings

Per `pattern:review-findings`. A criterion without a positive or a negative test specification is `violation`, naming the criterion and the missing side.
