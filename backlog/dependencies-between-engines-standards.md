---
backlog_item_uuid: 1df6e940-b197-487d-904c-ff66c8a14147
backlog_item_slug: dependencies-between-engines-standards
title: "Dependencies between engines' standards: provided and fulfilled type values"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [idea]
discovered_on: 2026-12-08
discovered_by: "A Software Design session, 2026-12-08"
trigger: "The standards repository's modules work begins, or a design uses a type value another engine must act on"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
---


# Dependencies between engines' standards: provided and fulfilled type values

## What

A proposal, agreed as a proposal and not yet ratified: a way to check that every type value a design uses is one the selected standards both define and say how to build. Category: idea, for the kernel and the standards repository.

- **Two manifest fields on a standards module.** `provides_types`: the type values the module defines, with which engines must act on each, stated once on the module that declares the type. `fulfils_types`: the type values the module says how to build, for which engine and, where two could differ, which technology.
- **One more rule in the selection check.** For every type value the lock provides, and every engine the selection lists that must act on it, exactly one locked module fulfils it. A design may use only values its lock provides. A fulfilment with no provider is a notice.
- **When it runs.** When the lock changes and when a design changes, because a new value in a design can make a valid lock insufficient.
- **No new kind of file.** The rule has the shape of "one per slot" and "required slots filled", with a type value as the slot.

## Why It Matters

Type definitions belong to the standard that introduces them, and a type a design uses must be built by another engine's standards. Without a check, a design can use a type no selected standard builds, and the gap shows only when an implementation stops on it.

## Context to Resume

- From the third responsibilities pass, agreed as a proposal on 2026-12-08. Prior art: Terraform, where each module declares the providers it needs, one command checks the whole tree, and a lock records the result (developer.hashicorp.com, read 2026-12-03).
- Before ratifying, run the check once on the first real catalog; the trial's counts were true by construction.
- The kernel and standards repository own the manifest fields and the selection check; this item is filed here until it is raised there, and is the one home of the proposal: the Software Implementation engine's item of the same slug keeps only that engine's part and references this one.

## Intended Shape

The two fields in the standards module manifest, the selection-check rule in the kernel's tooling, and a first run on a real catalog.
