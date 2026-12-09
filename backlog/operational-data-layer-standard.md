---
backlog_item_uuid: 79defd3c-9cd7-49fa-aea7-24b6682b540f
backlog_item_slug: operational-data-layer-standard
title: "Write the operational-data layer standard"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-08
discovered_by: "A Software Design session, 2026-12-08"
trigger: "Standards for modelling data in a key-value store are written"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
---

# Write the operational-data layer standard

## What

The layer standard for `operational-data` (`registry:stack-layers`): its closed questions, conditions, default and order of preference for each posture, in a guideline backed by its own Decision whose Options Considered hold the weighing. Category: gap.

## Why It Matters

The operational store is hard to reverse, and where no condition speaks the default decides it. In an experiment on eight ordinary products described by a writer who saw neither rule set, a key-value default and a relational default chose different stores for five, each session citing "default". Until the standard is written, a session choosing this layer follows `guideline:stack-selection` § The Layered Evaluation, rule 5, and records the choice under the design's design choices.

## Context to Resume

- **Defined target, ruled with `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`:** the ecosystem default is a serverless relational store that pauses when idle; a group may select the key-value default as its standing choice. Conditions come before the default under either: where every way of reading the data can be listed and the product idles, spikes or must grow without operations work, the key-value store is selected whichever default is in force.
- **Why it waits for modelling standards:** modelling in a key-value store is a different discipline from relational modelling: data is laid out, and duplicated, for each way it is read. The experiments so far gave agents no key-value modelling standard, so what they measured of later changes in the key-value store (a new way of reading meant rewriting stored items) does not show what those changes cost under such a standard, and is not carried into this standard as a cost of the store.
- **The condition "every way of reading can be listed" is rewritten and checked first:** four sessions under opposite defaults read the same briefs until they read them the same way. In the experiment, "filter by any combination of five fields" was read as listable under one default and not under the other.
- **Pairing with search:** a store that cannot answer a required text query forces the search layer (`guideline:stack-selection` § Three Tests Across Layers, the pairing test). A small product can skip a serverless search tier with a fixed minimum; a search path with no fixed minimum is priced when this standard is written.
- **Cost figures for small products, each `TODO(verify)` (not yet read at the provider's own pricing page):** a small relational instance about 14 US dollars a month; a single search instance about 27; a serverless relational cluster up to about 50. A pausing relational store resumes in about 15 seconds after idling `TODO(verify)` and its owner does not position it for a strict service level `TODO(verify)`, so a `long-term` product may run it unpaused. Each figure is read at the provider's pricing page, with the date, before it enters the standard.
- **An option to weigh, untested:** a default that differs by posture (relational under `experimental`, key-value under `long-term`).
- **A reason to weigh once tested:** whether agents work more safely on narrowly constrained, independent parts of a system (`backlog:test-whether-narrow-independent-parts-are-safer-for-agents`).

## Intended Shape

A guideline for the operational-data layer and its Decision. The Decision's options include at least a relational default, a key-value default, no default, and a default by posture; the reasons for a key-value store (low cost at small and large steady load, scaling without instance work, little engine upkeep, design work done up front) are weighed under its option beside the costs found, each figure cited or marked.
