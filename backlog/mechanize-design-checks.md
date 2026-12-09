---
backlog_item_uuid: 02d5c672-ce63-47ab-b7f4-e29d705e852b
backlog_item_slug: mechanize-design-checks
title: "Turn the rule-based design checks into a tool"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-11-27
discovered_by: "A Software Design session, 2026-11-27"
trigger: "Before the first technical design is checked: the rule-based checks are built before first use"
concerns: [guardrails]
related_records:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
  - {record_kind: backlog_item, record_uuid: f825b52b-0540-4d05-8121-ff640a8de04f, record_title: "Decide which presentation formats a technical design requires"}
  - {record_kind: guideline, record_uuid: b6624dfb-6539-4f3f-81c1-980891733735, record_title: "Design Checks"}
---

# Turn the rule-based design checks into a tool

## What

A `software-design-…` tool that runs the rule-based checks of `decision:2026-11-27-design-checks` (C1–C4, C7, C8) over a technical design. Category: improvement.

## Why It Matters

Run by hand, rule-based checks cost model turns and can be missed; a tool is cheaper and repeatable.

## Context to Resume

- Needs a machine-readable design format (function inventory, layers, edges, criteria), which the shared technical-design definition may provide.
- Not deferred: the review of the first standards (2026-11-27) asks that the rule-based checks be built as tools before first use; agents do not run them by hand meanwhile.

## Intended Shape

One hybrid guardrail per rule-based check, in `guardrails/software_design_guardrails/` (the kernel's `guideline:engine-guardrails`), whose plan settles every item in code and asks no question: the code behind `guardrail:design-intake`, `guardrail:design-completeness`, `guardrail:design-traceability`, `guardrail:design-layers-and-edges`, `guardrail:design-negative-tests` and `guardrail:design-deferrals` (`decision:2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns`). Each is selected as it lands (`backlog:select-the-design-check-guardrails`).
