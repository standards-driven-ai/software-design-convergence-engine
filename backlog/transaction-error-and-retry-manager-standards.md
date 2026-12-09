---
backlog_item_uuid: 5b7e5585-b13e-4adc-895c-fee3e217b243
backlog_item_slug: transaction-error-and-retry-manager-standards
title: "Selectable standards for transaction, error and retry managers"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-01
discovered_by: "A Software Design session, 2026-12-01"
trigger: "The managers' design is supplied for writing up"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: e963fbb9-7b40-4265-a7e5-bb5ee057f057, record_title: "Every design decomposes into atomic, composed and use-case functions behind a thin entry shell"}
---

# Selectable standards for transaction, error and retry managers

## What

Fully define the standards for transaction, error and retry managers, as selectable standards. The design is to be supplied by the standards maintainer. Category: gap.

## Why It Matters

The transaction and error managers are the basis of monitoring and alerting; the retry manager gives a configurable approach to retrying transient failures. Today the managers appear only as layer rules (`decision:2026-11-27-layered-function-architecture`), with no standard saying what each does.

## Context to Resume

- "Manager" is the name in Python, where each is a context manager; it is not necessarily the best general name. A naming pass is due when the standards are written.
- Selectable, so a project chooses them like any other standard.
- Named so far as roles only, in `decision:2026-11-27-layered-function-architecture` § Managers, failures and re-attempts: the error manager, and two ledgers a use-case function may record to, a transactions ledger for successful and failed transactions and an errors ledger for errors, which can occur in either. Their design is part of this item.

## Intended Shape

One selectable standard per manager, under a general name, designed from the supplied design.
