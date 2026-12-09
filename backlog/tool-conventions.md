---
backlog_item_uuid: ca47b46b-fb71-42a4-bd6c-06a6ac72e6df
backlog_item_slug: tool-conventions
title: "Write the tool conventions: subcommands, effects and one inventory per engine"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "A Software Design session, 2026-11-27"
trigger: "A technical design that includes a command-line tool, or the next change to the kernel's tool conventions"
concerns: [documentation]
related_records:
  - {record_kind: decision, record_uuid: b5fd20a5-193c-4eb4-b9c4-388072bca904, record_title: "Software Design's side of its boundaries"}
---

# Write the tool conventions: subcommands, effects and one inventory per engine

## What

Design standards for command-line tools. Category: idea. Ruled on 2026-11-25: programs with subcommands for different kinds of work and arguments for how the work is done, following least surprise. Proposed and never ruled:

- an effect guard: an argument may choose the target, form or output format, but may not add an effect the job lacks (sending outside, spending tokens or money, writing beyond the tool's own output);
- one inventory per engine, one line per tool stating its job and effects, so permissions, spend limits and privacy gates can be set per tool;
- agent-ready tools: no interactive input, quiet parseable output, errors that name the tool or argument to use;
- shared code, not shared executables: common flags from one library module;
- a test for "one capability": the actions share one store or set of inputs, and a session doing one job reaches for more than one.

## Why It Matters

Tools are software this engine designs; without conventions, two designs of one tool would split subcommands and arguments differently.

## Context to Resume

- Any tooling this ecosystem creates for itself gets a technical design from Design (ruled 2026-11-28; `decision:2026-11-27-design-boundary`).
- The 2026-11-25 ruling on tools (subcommands kept; least surprise, separation of concerns and DRY of intent belong in this engine).
- The unruled ideas come from the second and third naming passes; the 1984 reasoning behind "options belong in a program that already has the right functionality" does not fully carry over to today's programs, so it is not adopted as it stands.

## Intended Shape

A Decision stating the conventions, with the effect guard and inventory put forward as options.
