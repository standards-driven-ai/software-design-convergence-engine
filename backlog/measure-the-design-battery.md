---
backlog_item_uuid: ed708d68-4fb5-4b9f-b017-0c1688073395
backlog_item_slug: measure-the-design-battery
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

The review battery ran twice over the first technical design, with about a dozen model-run guards each time, and its cost was not measured: no tokens, fresh or cached, and no time per guard or per run. Category: gap.

## Why It Matters

A design is the largest result this engine reviews, and the battery runs on every one before ratification. Without a measure, nobody can say whether a run is affordable, which guards dominate, or whether reviewing a design in parts would pay.

## Context to Resume

- The kernel's `task measure` records observed events (intake, requests, questions, blind-reader agreement); it has no measure for a battery run's token cost or time, so for now the cost is collected from each guard agent's reported usage.
- The same gap was found in Software Product, which has since measured its reproducibility check (in its backlog item on what its reproducibility check costs).
- The battery cannot yet run over results kept in a workspace, where designs live (a kernel gap; this engine's side is `backlog:design-guardrails-where-designs-live`), so a measurement made before then measures guards run by hand.
- **Defined target:** for the next full battery over a design: tokens (fresh and cached) and time, per guard and in total, with the design's size (parts, owned files); reported in the pull request and kept with the run log; and a recommendation to the maintainer if any guard is out of proportion.
- **Known gap meanwhile:** a session records each guard agent's reported token use in its pull request.

## Intended Shape

Measured costs for at least the next two designs, and a ruling on whether the battery's shape for designs changes.
