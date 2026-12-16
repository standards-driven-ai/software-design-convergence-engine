---
backlog_item_uuid: ed708d68-4fb5-4b9f-b017-0c1688073395
backlog_item_slug: measure-the-review-battery-cost-on-a-design
title: "Measure what the review battery costs on a technical design"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session designing a product in a workspace, 2026-12-09"
trigger: "The next full battery run over a technical design"
concerns: [efficiency]
related_records:
  - {record_kind: guideline, record_uuid: b6624dfb-6539-4f3f-81c1-980891733735, record_title: "Design Checks"}
---

# Measure what the review battery costs on a technical design

## What

The review battery ran twice over the first technical design, with about a dozen model-run guards each time (the design session's report, 2026-12-09), and its cost was not measured. The kernel already measures a battery run's cost when the member opts in: `engine-review report-costs` reads each review agent's fresh and cached tokens, requests and time from the harness's transcripts (the kernel's `guideline:review-battery` § Costs; `decision:2026-12-07-guardrails-cost-is-measured-by-phase-from-the-session-transcript`). What is missing is that measurement for designs: it was not switched on or not run, and it cannot run where designs live. Category: gap.

## Why It Matters

A design is the largest result this engine reviews, and the battery runs on every one before ratification. Without a measure, nobody can say whether a run is affordable, which guards dominate, or whether reviewing a design in parts would pay.

## Context to Resume

- Software Product recorded the same kind of measurement for its reproducibility check in its `backlog/reproducibility-check-method.md` (proposed in that repository's pull request 6, "Record the intake gaps from the first routed use cases", standards-driven-ai, https://github.com/standards-driven-ai/software-product-convergence-engine/pull/6, an open draft when read on 2026-12-15; cite it at the merged commit once that request merges (the kernel's `guideline:versioning` § Citations, rule 2)).
- The battery cannot yet run over results kept in a workspace (this engine's side: `backlog:design-guardrails-where-designs-live`), so `report-costs` has no battery run there to measure.
- **Defined target:** for the next full battery over a design, with `advanced.measurement.battery_costs` on: the `report-costs` table per guard and in total, kept in the run log's `cost` block, beside the design's size (parts, owned files); and a recommendation to the maintainer if any guard is out of proportion.
- **Known gap meanwhile:** no design battery has a measured cost; when a run is not measured, `report-costs` says so and the run log carries no `cost` block (`guideline:review-battery` § Costs).

## Intended Shape

Measured costs for at least the next two designs, and a ruling on whether the battery's shape for designs changes.
