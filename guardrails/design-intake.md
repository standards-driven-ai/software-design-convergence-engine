---
guardrail_uuid: 2fb25591-3eb2-4b1f-b6ed-11656c808e5d
guardrail_slug: design-intake
title: "Design Intake"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: guideline, record_uuid: 57d55eb8-6170-4b45-94ae-a8dd24bfde3d, record_title: "Design's Boundaries and Intake"}
---

# Design Intake

Check C1 of `guideline:design-checks`. Did every use case the design covers pass intake before it was designed?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **Intake met.** Every use case the design lists among its inputs (`pattern:technical-design-parts` § Shape, part 1) met `guideline:boundaries-and-intake`: it carries what intake requires, cited in the form intake states.
- **Carried out in code, never by hand.** A rule-based check: a hybrid guardrail whose plan settles every item in code and asks no question (the kernel's `guideline:engine-guardrails` § The Home), built by `backlog:mechanize-design-checks`. It is selected once that code exists; until then no agent applies this checklist by hand (`guideline:design-checks` § Rule-based checks are tools).

## Findings

Per `pattern:review-findings`. A use case designed without meeting intake is `violation`, naming the use case and the requirement it misses.
