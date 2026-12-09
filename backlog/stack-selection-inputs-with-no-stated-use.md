---
backlog_item_uuid: 9db0500a-1710-45a2-8ecb-cbc2df1144a9
backlog_item_slug: stack-selection-inputs-with-no-stated-use
title: "Give every stack-selection input a stated use in the evaluation"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session testing the stack-selection method on invented briefs, 2026-12-09"
trigger: "The next stack selection runs, or the evaluation's filters or tests are next changed"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
---

# Give every stack-selection input a stated use in the evaluation

## What

Three inputs the method asks for are used by no step: the time to first version, who builds and runs the product (roles and what each knows), and the group's tolerance for a vendor ending a product. Posture is used only through a layer standard and the posture test across layers, never by the filters. Each input should have a stated use: a filter, an order, or a question the review at selection asks. Category: gap.

## Why It Matters

- **The known gap meanwhile:** the filters exclude only options that fail "a requirement, a target or the run-cost ceiling", and the tests across layers check only budget, posture and pairing. The other inputs can act only through a layer standard, and none exists, so a session either ignores them or uses them on its own authority. The answers are gathered from the member and then have no defined effect; a review can never find that a selection "ignored a written input" if the input had no rule to ignore.
- **Evidence, by the kind of brief:**
  - *Regulated business-to-business API, low tolerance for a vendor ending a product, `long-term`:* both independent runs excluded options at the filter step on lifetime (a managed service whose owner had ended it, a service whose availability to new customers was in doubt, an alerting product with an announced end of sale), and each wrote that the filter as written does not allow it. Both used the team's knowledge and the 24-week time to first version to order options, again as their own weighing.
  - *Offline-first field mobile app, low tolerance:* the session excluded a sync product because its owner states it "has reached its end-of-life status" (*Atlas App Services Device Sync Deprecation*, MongoDB, https://www.mongodb.com/docs/atlas/app-services/sync/device-sync-deprecation/, read 2026-12-09), and another because its connector for the store chosen is marked Beta (*Source Database Setup*, PowerSync, https://docs.powersync.com/installation/database-setup, read 2026-12-09: MySQL and SQL Server sources are Beta). Neither exclusion has a rule behind it. The brief's two mobile developers each knew a different native language and both knew some of a cross-platform framework: who builds it is the input that should decide between native and cross-platform, and no step consumes it.
  - **Where two careful readers split:** the selecting sessions treated the builders' knowledge and the time to first version as ordering preferences only; the independent reviewer at selection counted both as "written constraints" its third question tests. The same input is a filter to one reader and a preference to the other.
- **The posture test has no criteria:** `long-term` "does not ... choose a stack known not to last" ({record_kind: registry, record_uuid: 7486671a-5f2c-460a-aea1-740cb7003ea1, record_title: "Product Postures"} § `long-term`, in the Software Product engine), but nothing says what makes a stack "known not to last", so "allowed by the posture" is a judgement against prose.

## Context to Resume

- **Where the rules live:** on `main`, `guideline:stack-selection` § Inputs (the table), § The Layered Evaluation (rule 3, the filters) and § Three Tests Across Layers (test 2, posture). Pull request #2 (branch `records/guidelines-to-patterns`), not merged when this item was written, moves the questions into {record_kind: pattern, record_uuid: 73e51141-03d6-4781-bca7-ee64adfa3d88, record_title: "The Questions for a Stack Selection's Inputs"} § Shape and the steps into {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"} (step 2, the filters; step 6.2, the posture test).
- **Proposed uses:**
  - *Lifetime and vendor-ending tolerance:* a filter. An option whose owner has announced its end of sale or end of life is excluded under `long-term` or a low or medium tolerance; under a low tolerance, so is an option its owner labels beta, preview or early access. Each status is cited to the owner's page with the date read, or the exclusion is marked unverified. This also gives the posture test its criterion for "known not to last".
  - *Who builds and runs it:* an order (the builders' knowledge before what they would have to learn), and a filter only where the time to first version cannot be met without knowledge no role has.
  - *Time to first version:* a filter where an option cannot be in use by then (for example a provider onboarding or a procurement that alone takes longer), otherwise an order.
  - *Posture:* also a filter at step 2, not only a test after the choice.
  - The review at selection's third question names these inputs among the "written constraints" it tests (`backlog:review-at-selection-outcomes-and-reach`).
- **Related:** the interim order where no layer standard decides uses these inputs as ordering keys (`backlog:interim-order-where-no-layer-standard-decides`); this item decides which of them become filters for every selection, with or without a layer standard.
- **Open:** how lifetime is judged for an option whose owner has announced nothing; whether a medium tolerance excludes beta.

## Intended Shape

- **Defined target:** each of the nine inputs in `guideline:stack-selection` § Inputs carries a "used by" column naming the step that consumes it (filter, order, test, or review question); the filter step lists lifetime, posture and the time to first version beside requirements, targets and the run-cost ceiling; the posture test cites the lifetime rule. A Decision records the change, since `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` ruled the nine inputs without ruling their use.
- **Records to change:** `guideline:stack-selection` § Inputs, § The Layered Evaluation, § Three Tests Across Layers on `main`; after pull request #2 (branch `records/guidelines-to-patterns`) merges, {record_kind: pattern, record_uuid: 73e51141-03d6-4781-bca7-ee64adfa3d88, record_title: "The Questions for a Stack Selection's Inputs"} § Shape, {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"} steps 2 and 6, and {record_kind: pattern, record_uuid: b3d96ee8-d98a-4992-9b77-698528135050, record_title: "The Review at Selection"} step 3.
- **Trigger that reopens it:** the next stack selection, or the next change to the filters or tests.
