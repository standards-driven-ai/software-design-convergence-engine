---
backlog_item_uuid: 4d4cd2a2-094f-4b48-81a7-e0de7e57e1d1
backlog_item_slug: visible-details-proposed-before-building
title: "Propose every visible interface detail before building it"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [idea]
discovered_on: 2026-11-12
discovered_by: "A Software Design session, 2026-11-12"
trigger: "The standards reorganization of Design's Decisions (in progress)"
concerns: [session-conduct]
related_records:
  - {record_kind: decision, record_uuid: b5fd20a5-193c-4eb4-b9c4-388072bca904, record_title: "Software Design's side of its boundaries"}
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
---

# Propose every visible interface detail before building it

## What

A Design standard. Every detail a reader will see (labels such as a section heading, copy, layout, visual treatment) is proposed to the owner before it is built: described or sketched, then built only once the owner rules on it. Nothing reader-visible is added on the way. Changes to behaviour only, and test changes, proceed without waiting.

## Why It Matters

A reader-visible detail added unasked, such as a section label, can be unwanted, and an owner who reviews by clicking through a site rather than by reading use cases first sees such a detail already built, so it has to be undone.

## Context to Resume

- First adopted as a working rule for a content site (2026-11-12); ruled on 2026-12-03 to become a Design standard.
- Open: where the proposal is made. A technical design that already names every visible label, string and layout would satisfy the rule by its review; a detail the design left open is proposed before it is built.
- Open: whether the rule binds every project or is a selectable standard a project pins.

## Intended Shape

A Decision, written in the standards reorganization of Design's Decisions, stating the rule, its exemption for behaviour-only and test changes, and how a proposal is made and ruled on.
