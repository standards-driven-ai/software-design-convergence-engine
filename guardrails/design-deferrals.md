---
guardrail_uuid: 9052bb12-6814-4606-8128-ae59ab143290
guardrail_slug: design-deferrals
title: "Design Deferrals"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: guideline, record_uuid: 53089c73-9b7c-4041-a48e-213ffd09073f, record_title: "Design Principles"}
---

# Design Deferrals

Check C8 of `guideline:design-checks`. Does every item the design defers record its target, its trigger and the gap meanwhile?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **Target, trigger, gap.** Every deferred item states its defined target, the trigger that reopens it and the known gap meanwhile (`guideline:design-principles` § YAGNI with intent capture).
- **Carried out in code, never by hand.** A rule-based check: a hybrid guardrail whose plan settles every item in code and asks no question (the kernel's `guideline:engine-guardrails` § The Home), built by `backlog:mechanize-design-checks`. It is selected once that code exists; until then no agent applies this checklist by hand (`guideline:design-checks` § Rule-based checks are tools).

## Findings

Per `pattern:review-findings`. A deferral missing its target, trigger or gap is `violation`, naming what is missing.
