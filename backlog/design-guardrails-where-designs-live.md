---
backlog_item_uuid: 8d2c8dd5-a18c-40ba-932b-d29a4fd39dca
backlog_item_slug: design-guardrails-where-designs-live
title: "The design guardrails run where designs live, not only in an engine repository"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session designing a product in a workspace, 2026-12-09"
trigger: "The kernel's review battery can run over a workspace's results, or the next design written in a workspace"
concerns: [guardrails]
related_records:
  - {record_kind: guideline, record_uuid: b6624dfb-6539-4f3f-81c1-980891733735, record_title: "Design Checks"}
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
---

# The design guardrails run where designs live, not only in an engine repository

## What

This engine's guardrails (listed in `guideline:design-checks` § The Checks) are written for this engine's review battery: `guardrail:design-precision` reviews a design "through the diff that adds or changes it", the battery selects guardrails over `.engine-review.yaml`'s surfaces, and the rule-based ones are to be hybrid guardrails whose code lives in this engine's `guardrails/` package (the kernel's `guideline:engine-guardrails` § The Home; not yet built, `backlog:mechanize-design-checks`). A technical design is written in a workspace, which has none of that tooling, so the first design's guards were run by hand, as agents told which files to read. Category: gap.

## Why It Matters

Run by hand, each guard is briefed differently and reads a different part of the design, so a pass means less and costs more. The rule-based checks are never run by hand (`guideline:design-checks` § Rule-based checks are tools), so in a workspace they do not run at all.

## Context to Resume

- **Depends on a kernel gap:** the kernel's review battery cannot yet be run over results kept in a workspace: the first design's guards were run by hand for that reason (the design session's report, 2026-12-09), and a kernel item for it is being recorded under the same steward request, `01a27cc1-6a21-72aa-b14b-cdf3a0253245`. Once it can, the remaining work here is this engine's: the guard definitions and their hybrid code must take a workspace's design as their input.
- `backlog:select-the-design-check-guardrails` selects the guards for this engine's own battery and names a surface for designs; this item is about running them where designs actually live. Two texts assume designs live in this repository and are revised with this item: `guideline:design-checks` § The Checks and that backlog item's context ("no design has been written").
- **Defined target:** each design guardrail states its input as a technical design record and its owned files, wherever they live, not as a diff in this repository; the hybrid guardrails are runnable against a workspace path; and the battery a workspace runs selects them for its designs.
- **Known gap meanwhile:** a session in a workspace runs the model-run guards as agents briefed from each guardrail's checklist, names in its pull request which guards ran and which files each read, and states that the rule-based checks did not run; a design whose rule-based checks did not run is not offered as passing them (`decision:2026-11-27-design-checks`).

## Intended Shape

Guardrail definitions that name their input by record kind, and a way for a workspace's battery to select this engine's guardrails, built once the kernel's workspace battery exists.
