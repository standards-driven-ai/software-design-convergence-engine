---
backlog_item_uuid: eba53156-edd8-45f5-b7ac-47a347585b71
backlog_item_slug: select-the-design-check-guardrails
title: "Select the design-check guardrails once designs have a home and the rule-based checks have code"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session, 2026-12-09"
trigger: "The first technical design is written in this repository, or a rule-based design check's code is built"
concerns: [guardrails]
related_records:
  - {record_kind: guideline, record_uuid: b6624dfb-6539-4f3f-81c1-980891733735, record_title: "Design Checks"}
  - {record_kind: backlog_item, record_uuid: 02d5c672-ce63-47ab-b7f4-e29d705e852b, record_title: "Carry out the rule-based design checks in code"}
---

# Select the design-check guardrails once designs have a home and the rule-based checks have code

## What

The design checks C1–C11 are guardrails (`guardrail:design-intake` to `guardrail:design-precision`, listed in `guideline:design-checks` § The Checks), but none is selected in `.engine-review.yaml`, so no review battery runs them yet. Category: gap.

## Why It Matters

Until they are selected, a technical design can reach ratification with no check having run in the battery; the guideline's rule that a design is offered only after its checks pass rests on sessions running them by other means.

## Context to Resume

- Came from `decision:2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns`.
- No surface holds technical designs: no design has been written and no path is ruled for one. Selecting the guardrails over `all` would spawn eleven reviewers on every change to this engine's own standards, each with nothing to read.
- The rule-based checks (C1–C4, C7, C8) are never applied by hand (`guideline:design-checks` § Rule-based checks are tools); they wait on `backlog:mechanize-design-checks`.
- `guardrail:design-precision` uses the blind-reading pass; its two readers need a pairing of different models, as `guardrail:explain-back` has in `agent_models`.

## Intended Shape

- A surface in `.engine-review.yaml` naming where technical designs live.
- The model-run guardrails (C5, C6, C9, C10, C11) selected over it, with `guard-design-precision-reader-a` and `-b` on different models in `agent_models`, and `task review -- write-reviewers` run.
- Each rule-based guardrail selected as its hybrid code lands in `guardrails/software_design_guardrails/`.
