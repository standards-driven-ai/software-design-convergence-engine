---
guardrail_uuid: 4ac07f6b-c7a8-4307-9e84-546c40b6e133
guardrail_slug: design-boundary-rules
title: "Design Boundary Rules"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: guideline, record_uuid: 9022c13c-4412-4bc8-9104-3262bd1ad27c, record_title: "Data, Contracts and Validation"}
---

# Design Boundary Rules

Check C6 of `guideline:design-checks`. Do the design's boundaries hold the rules of data, contracts and validation: validation order, the error envelope, schema versions and the rest?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **Every rule of `guideline:data-contracts-and-validation`** holds at each boundary the design draws: validation order, the error envelope, schema versions on what is persisted, and the guideline's other rules.
- **Never applied by the session that drafted the design** (`guideline:design-checks` § Who runs a model-run check): the reviewer is a second agent, a different model, or a closed question.

## Findings

Per `pattern:review-findings`. A boundary that breaks a rule is `violation`, naming the boundary and the rule.
