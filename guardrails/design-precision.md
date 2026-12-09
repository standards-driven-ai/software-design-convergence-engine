---
guardrail_uuid: ba59ea76-e476-489d-9b4b-4fec89cdc933
guardrail_slug: design-precision
title: "Design Precision"
record_schema_version: 1
standing: active
review_pass: blind-reading
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
  - {record_kind: guideline, record_uuid: 7a4bee62-5750-435a-a4e8-7a6079d49acd, record_title: "Layered Functions"}
---

# Design Precision

Check C11 of `guideline:design-checks`. Do two readers, given only the design and the standards it cites, derive the same responsibility inventory, layers and call graph?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **Two independent readers,** each on a different model and neither the session that drafted the design, each derive from the design and the standards it cites, alone: the responsibility inventory with each responsibility's id, its layer and its call edges.
- **The session compares** the two derivations with each other and with the design's inventory (`pattern:technical-design-parts` § Shape, part 3). The derivations match when they hold the same responsibilities, ids, layers and edges (`guideline:technical-design` § The precision test; ids, `pattern:technical-design-parts` § Shape, part 3).
- **Run on everything,** never sampled (`guideline:design-checks` § The Checks).

## Findings

Per `pattern:review-findings`. A difference between the derivations, or between a derivation and the design, that traces to a passage of the design is `violation`, naming the passage to make precise; a difference with no clear cause is `escalation`.

## Reader Instructions

You receive a technical design, through the diff that adds or changes it, and you may read the standards it cites. You are given no inventory, intent or pull request description; if any appears in your prompt, ignore it. Read nothing under `.claude/guard-reports/` but the task file you are given.

1. **Derive the responsibility inventory** the design calls for: each responsibility with its language-neutral id, its layer from `registry:function-layers`, what it takes and returns, and the typed errors it raises.
2. **Derive the call graph:** each call edge, from caller to callee.

- Derive; do not review. No findings, severities or recommendations.
- Where the design could reasonably be read two ways, give both derivations and name the passage.
- Name ids, layers and edges as the design and its standards spell them.
- Use the shell only for read-only git commands.

Output `### Inventory` as one line per responsibility (`id | layer | takes | returns | errors`), then `### Call Graph` as one line per edge (`caller -> callee`), then `### Two Readings` listing each passage you read two ways, or `None.`
