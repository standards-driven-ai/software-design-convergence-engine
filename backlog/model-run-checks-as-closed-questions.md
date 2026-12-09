---
backlog_item_uuid: 1b47dfb8-5f9b-41b3-ad15-c51bc460b8e1
backlog_item_slug: model-run-checks-as-closed-questions
title: "Test which model-run checks can be asked as closed questions"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [idea]
discovered_on: 2026-11-27
discovered_by: "A Software Design session, 2026-11-27"
trigger: "The first technical design's model-run checks have run as agents"
concerns: [guardrails, efficiency]
related_records:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
---

# Test which model-run checks can be asked as closed questions

## What

Test which model-run checks of `decision:2026-11-27-design-checks` (C5, C6, C9, C10, C11) can be asked as closed questions to the closed-question service rather than run as agents. Category: idea.

## Why It Matters

Model-run checks cost the most tokens and time. A check that a closed question settles reliably costs less and reaches the same finding on every run.

## Context to Resume

- Review of the first standards (2026-11-27): test which checks may move to closed questions.
- The kernel's hybrid mode asks such questions and measures them against agents (the kernel's `guideline:review-battery` § Battery Modes).
- Until tested, the model-run checks run as agents.

## Intended Shape

Per check, a shadow comparison against agent findings and a recorded verdict: moved, kept as agents, or split.
