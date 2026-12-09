---
backlog_item_uuid: 1b59f4c9-d52f-480e-b853-be8ebf2ec552
backlog_item_slug: stack-selection-test-on-invented-briefs
title: "Retest the stack-selection method once the gaps its first test found are resolved"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session testing the stack-selection method on invented briefs, 2026-12-09"
trigger: "Every item it cites is resolved, or the method is next tested"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
  - {record_kind: backlog_item, record_uuid: 8e0816c2-ef15-4331-aaa2-8888b3c089ad, record_title: "Order a layer's options by a stated interim order where no layer standard decides"}
  - {record_kind: backlog_item, record_uuid: 9db0500a-1710-45a2-8ecb-cbc2df1144a9, record_title: "Give every stack-selection input a stated use in the evaluation"}
  - {record_kind: backlog_item, record_uuid: de966566-bd27-4446-ae4c-f82d78d1094e, record_title: "Define the terms the stack cost rules and the budget test rest on"}
  - {record_kind: backlog_item, record_uuid: 33fafc71-36f1-49ac-83bd-41d58642b103, record_title: "Add layers for the needs every tested product had outside the stack layers"}
  - {record_kind: backlog_item, record_uuid: c42d1d34-86cd-4bb5-a67a-2dfbaeb37dbe, record_title: "Widen what the review at selection reaches and the outcomes it can give"}
  - {record_kind: backlog_item, record_uuid: 1c34eab1-f162-4921-a2f0-0837c2bb2951, record_title: "Make the stack-selection inputs answerable for a product that so far has only a brief"}
  - {record_kind: backlog_item, record_uuid: 8baa4e50-aef2-4226-ac6d-9f68ff39547a, record_title: "Correct the stack-selection records' vocabulary and citation drift"}
  - {record_kind: backlog_item, record_uuid: d45c9857-d25a-4ec1-89b4-be82640a583a, record_title: "Give a missing layer or a missing layer standard a home on the feedback path"}
---

# Retest the stack-selection method once the gaps its first test found are resolved

## What

Test the stack-selection method (`guideline:stack-selection`, `registry:stack-layers`) again, once the gaps its first test on four invented product briefs found are resolved, and on a case with a layer standard in force. § Context to Resume holds the first test's briefs, verdict and the index of the items its findings were written into, as the background for the retest; each finding is in the item that would change with it. Category: gap.

## Why It Matters

The method was ruled on 2026-12-08 and had not been applied end to end. The test shows what it does when no layer standard exists, which is the state every selection is in until `backlog:layer-defaults-for-the-first-products` is done, and which questions a brief, as such briefs are usually written, leaves to the member.

## Context to Resume

- **The briefs,** invented so that each stresses a different part of the method, each in two parts: the brief as such a brief is usually written, and the member's answers to the questions the brief did not answer:
  - a small, cost-sensitive public demo web app (`experimental`, an idle ceiling of zero, a forum-traffic burst at the growth target);
  - an offline-first field mobile app (`long-term`, days out of signal, zero records lost, a standing provider and identity directory, seven-year retention, a low tolerance for a vendor ending a product);
  - a regulated business-to-business API with data residency (`long-term`, customer-held keys, mutual TLS and signed requests, ten-year audit, operational-resilience duties, no standing provider);
  - an internal analytics tool (`long-term`, a warehouse over 3 TB now and 10 TB at growth, 15-minute freshness, a standing provider and region).
- **What was run, all on 2026-12-09, by the method as written on `main` and on the branch of pull request #2 (`records/guidelines-to-patterns`), which moves its steps into patterns:**
  - one selecting session applied the method to all four briefs;
  - two further sessions, each blind to the other and to the first, applied it to the regulated API brief, steps 1 to 5 (inputs to recommendation, without the review at selection);
  - an agent that made none of the selections ran the review at selection on all four proposed stacks, given the briefs and the stacks and no layer standard;
  - each vendor claim a finding rests on was read at the vendor's own page: of fourteen, thirteen were confirmed and one could not be from the pages read; of three claims in `backlog:operational-data-layer-standard`, two were confirmed and its prices cannot be checked as written. Each item cites the pages its claims rest on and marks what stays unverified.
- **The two blind runs agreed on every layer** of the regulated API: the same provider and primary region, language, framework, compute, operational store, no search, file storage with locked retention, no email or payments, the provider's own observability, the same build-and-release tools, the provider's secrets store. They also raised the same needs outside every layer and most of the same ambiguities.
- **Why that agreement is not evidence:** both runs, and the first selecting session, came from the same model with no layer standard to apply, so they share its priors; both wrote that another run could pick a different stack and still conform, and neither tied its choices to a rule. Converging on the popular answer without a standard is what `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` § Challenge Statement found sessions do; `backlog:stack-recommendation-bar-after-launch` records that agreement alone was rejected as the bar for the same reason. The agreement shows the runs are repeatable, not that their choices are right.
- **The review at selection** passed nine of the twelve layers it reviewed (three hard-to-reverse layers for each of four products), returned three as "cannot tell" under an outcome the method lacks, found no misfit, and named eight hard-to-reverse components outside the layers it was asked to review.
- **The verdict:** the method's shape holds (closed inputs, filters then an order per layer, tests across layers, an independent review that reads the inputs), and the review found real open questions a selection would otherwise have hidden. As written it cannot yet produce a selection that two sessions would make for the same reason: with no layer standard every layer is the session's choice, three inputs have no use, the cost terms are undefined, the layers miss needs every product had, and the review cannot report what it cannot decide. Until the items below are resolved, a selection made by it is a session's recommendation, to be put to the member with the walk-through, never applied without it (`guideline:stack-selection` § Putting It to the Member, rule 4, already requires this).
- **The inputs briefs usually lack:** none of the four briefs, as usually written, gave a posture, a success measure, loads with numbers at "now" and at the growth target, a traffic pattern, targets as numbers at each load, a run-cost ceiling with an idle amount, the roles that build and run the product, the group's standing choices, or its tolerance for a vendor ending a product; all came from the member's answers. Even with those answers, the briefs left out: the query shapes (which decide search), whether recovery targets cover a zone or a region, who holds a client's key, whether a freshness target includes large attachments, data volumes at the idle ceiling, bytes scanned per query, and the share of a burst that reaches dynamic code.
- **Where each finding went:**
  - Every layer falls to the session, and the interim order proposed until layer standards exist: `backlog:interim-order-where-no-layer-standard-decides` (the lasting fix stays `backlog:layer-defaults-for-the-first-products`, whose trigger this test met).
  - Inputs asked and never used (time to first version, builders and operators, vendor-ending tolerance, posture as a filter): `backlog:stack-selection-inputs-with-no-stated-use`.
  - Cost rules (the ceiling as a per-layer filter, idle, free, every option paid, currency, tests on unverified figures): `backlog:stack-cost-rules-need-defined-terms`.
  - Needs outside every layer (identity, key management, analytical store, ingestion and messaging, offline sync with its device store, API edge and mutual TLS, backup and recovery, region), which meet the Decision's own revisit condition: `backlog:needs-no-stack-layer-covers`.
  - The review at selection (hard-to-reverse marking, no "cannot tell" outcome, no size on a line, a product with several parts): `backlog:review-at-selection-outcomes-and-reach`.
  - Inputs a brief cannot answer (use cases before any exist, untestable compliance rules, standing choices without Decisions, narrow closed forms): `backlog:stack-selection-inputs-a-brief-cannot-answer`.
  - Vocabulary and citation drift, and unverifiable prices in `backlog:operational-data-layer-standard`: `backlog:stack-selection-vocabulary-and-citation-drift`.
  - No home on the feedback path for a missing layer or layer standard: `backlog:feedback-path-home-for-stack-gaps`.

## Intended Shape

- **Defined target:** each item above resolved or deliberately closed, and the method tested again on these four kinds of brief (rewritten so they reveal nothing of this test's answers) and on a case with a layer standard in force, with expected answers written by someone other than the author of the method's changes.
- **Done when** the retest's blind runs agree for reasons their Rules name, and the review at selection gives every reviewed layer a defined outcome.
- **Trigger that reopens it:** every item it cites is resolved, or the method is next tested.
