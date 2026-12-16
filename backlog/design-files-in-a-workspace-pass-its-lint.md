---
backlog_item_uuid: 8c0c23c5-820c-4b3c-b009-9163230e6d70
backlog_item_slug: design-files-in-a-workspace-pass-its-lint
title: "A technical design's files pass a workspace's lint, and the workspace can run it"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session designing a product in a workspace, 2026-12-09"
trigger: "The next design is written in a workspace, or a workspace gains a lint task of its own"
concerns: [repository-structure, guardrails]
related_records:
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
---

# A technical design's files pass a workspace's lint, and the workspace can run it

## What

A technical design is written in a workspace, as a record with companion files (contracts, semantics, item schemas, event definitions, test specifications). When the first one was linted there:

- every companion file, and the record itself, was `CONTENT_OUTSIDE_KINDS`, because no record kind in reach covered a design or its files;
- lint could see the result kind's definition only after `engine-module sync` had been run in the workspace;
- the workspace had no lint task of its own, so the session ran this engine's.

Category: gap.

## Why It Matters

`guideline:design-checks` offers a design for ratification only once its checks pass. A design that cannot be linted where it lives reaches ratification with its structural findings either unchecked or drowned among expected failures, and the session learns to ignore lint.

## Context to Resume

- **Settled since:** the kernel's lint accepts, in a workspace only, the files a record lists in `owned_files` inside its folder (the kernel's `decision:2026-12-09-a-record-owns-the-files-it-lists-in-a-workspace`; in the kernel this engine pins). The technical-design result kind, with its `owned_files` field, is in `convergence-engine-standards` (`standard-modules/result-kind/technical-design/`, at commit `577b0f806148b0de1063f072f9dfc6843fb2369e` on its `main`).
- **Still open, and not this engine's to build:** a workspace selects and syncs the technical-design result-kind module before lint can recognize the record (the kernel's `guideline:standard-modules`; `decision:2026-12-02-modules-are-declared-pinned-and-loaded-by-the-kernel`), and a workspace has a `task lint` of its own. Searched in the pinned kernel: its `Taskfile.yml` template is under `templates/engine-repository/`, for engine repositories only, and `backlog:sample-workspace-from-the-kernel` generates a workspace's folders and records but names no tasks. Meanwhile the kernel's `guideline:configuration` § Configuration in a Workspace, rule 4, has the session that changes a workspace run `engine-lint` over it. This item depends on both.
- **Defined target:** `guideline:technical-design` (or `guideline:design-checks`) states, as a step before a design is offered: the workspace has the technical-design result-kind module selected and synced, every companion file is listed in the record's `owned_files`, and the workspace's own lint passes over the design with no finding on its files.
- **Known gap meanwhile:** a session runs `engine-module sync` in the workspace, runs lint with this engine's or the kernel's copy, lists the findings on the design's own files in its pull request, and fixes those it can.

## Intended Shape

One step in this engine's design guideline, backed by a Decision, citing the kernel's lint and the workspace's lint task once both exist.
