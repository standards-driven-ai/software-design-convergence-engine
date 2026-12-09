---
backlog_item_uuid: 42cd55f1-4033-48a2-8e12-6fa589a3e690
backlog_item_slug: stack-recommendation-bar-after-launch
title: "Raise the bar a layer standard passes before its recommendation is applied for general users"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-08
discovered_by: "A Software Design session, 2026-12-08"
trigger: "The standards repository's evaluation protocol is ruled, or the first three products have been through the review at selection"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
---

# Raise the bar a layer standard passes before its recommendation is applied for general users

## What

A stronger bar for applying a layer standard's recommendation for general users without the walk-through offer, and a durable home for the case bank. The bar in force (`guideline:stack-selection` § Putting It to the Member, rule 4) is the minimum. Category: improvement.

## Why It Matters

Sessions agree on wrong answers as readily as on right ones: in experiments, a written standard was followed exactly, including where it sent a small documentation site to a paid host when every session without the standard chose a free one. The bar is what stops a consistently wrong standard reaching general users, and three products is a small sample.

## Context to Resume

- Agreement between blind runs alone was weighed and rejected as the bar (`decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`, its options on the bar).
- The case bank's durable home is the standards repository's planned evaluation protocol, not yet ruled. Until then, each case a poor selection adds is kept in the backlog item that selection writes.
- Candidate cases exist from the experiments behind the Decision (thirteen product briefs, twenty-nine review stories, eight fit cases); each needs an expected answer written by someone other than the author of the standard it tests before it joins a bank.
- Untested so far: subtler misfits in the review at selection, such as a cost that breaks the ceiling only at the growth load.

## Intended Shape

A stated pass rate on a case bank of a stated minimum size, with boundary cases answered by someone other than the standard's author; subtle-misfit cases in the bank for the review at selection; and a count of real products past the review without a poor selection, raised from three as products accumulate.
