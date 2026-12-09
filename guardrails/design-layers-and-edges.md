---
guardrail_uuid: e4862e8f-1688-466e-a3be-4cb63f3af866
guardrail_slug: design-layers-and-edges
title: "Design Layers and Edges"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: guideline, record_uuid: 7a4bee62-5750-435a-a4e8-7a6079d49acd, record_title: "Layered Functions"}
---

# Design Layers and Edges

Check C4 of `guideline:design-checks`. Does every responsibility sit at one layer, does every call edge follow the layer rules without a cycle, and do managers appear only on use-case responsibilities?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **One layer each.** Every responsibility has exactly one layer from `registry:function-layers`.
- **Allowed edges, no cycle.** Every call edge is one `guideline:function-layers` allows, and the call graph has no cycle.
- **Managers on use cases only.** Transaction, error and retry managers appear only on use-case responsibilities.
- **Carried out in code, never by hand.** A rule-based check: a hybrid guardrail whose plan settles every item in code and asks no question (the kernel's `guideline:engine-guardrails` § The Home), built by `backlog:mechanize-design-checks`. It is selected once that code exists; until then no agent applies this checklist by hand (`guideline:design-checks` § Rule-based checks are tools).

## Findings

Per `pattern:review-findings`. Each responsibility without a layer, each edge the layers forbid, each cycle and each manager off a use-case responsibility is `violation`, naming it.
