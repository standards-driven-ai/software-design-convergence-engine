---
backlog_item_uuid: c42d1d34-86cd-4bb5-a67a-2dfbaeb37dbe
backlog_item_slug: review-at-selection-outcomes-and-reach
title: "Widen what the review at selection reaches and the outcomes it can give"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session testing the stack-selection method on invented briefs, 2026-12-09"
trigger: "The next review at selection runs"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
  - {record_kind: registry, record_uuid: 05411b0d-3f07-4a22-9520-eb38434b07d3, record_title: "Stack Layers"}
  - {record_kind: pattern, record_uuid: 66b80629-032f-404e-80da-17bff2dc737c, record_title: "The Parts of a Technical Design"}
---

# Widen what the review at selection reaches and the outcomes it can give

## What

Four changes to the review at selection and the stack line it reads: mark hard to reverse by a stated criterion, not three fixed layers; give the review a "cannot tell" answer and an "unresolved" outcome; put on each stack line the tier, size or configuration its cost and targets rest on; and let a layer hold several parts or several cooperating products. Category: gap.

## Why It Matters

**The known gap meanwhile:** the review reaches only `provider`, `client-platform` and `operational-data`, can answer only yes or no, and reads stack lines that name a product with no size. An independent reviewer given four proposed stacks returned three of its twelve reviewed layers as neither passed nor misfit, and named eight hard-to-reverse components it was not asked to review.

1. **Hard to reverse is marked too narrowly.** Components outside the three marked layers were as hard to undo:
   - *Locked retention in file storage* (field mobile app, seven-year retention; regulated API, ten-year audit). "In compliance mode, a protected object version can't be overwritten or deleted by any user, including the root user in your AWS account" (*Locking objects with Object Lock*, Amazon S3 User Guide, Amazon Web Services, https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html, read 2026-12-09). Of a locked time-based policy: "You can extend the retention period, but you can't decrease it" (*Immutable Storage for Blob Data Overview - Azure Storage*, Microsoft Learn, https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview, read 2026-12-09). For the field app this needed review against erasure requests for members of the public in photos, and nobody was asked to review it.
   - *Encryption keys a client holds* (regulated API): "If the external key is lost or deleted, ciphertext encrypted under the associated KMS key is unrecoverable" (*External key stores*, AWS Key Management Service Developer Guide, Amazon Web Services, https://docs.aws.amazon.com/kms/latest/developerguide/keystore-external.html, read 2026-12-09).
   - *A framework that holds the users' work* (internal analytics: a BI tool keeps the analysts' saved queries and dashboards in its own metadata), the region, the identity and client-authentication contract, the public API contract, and an offline sync protocol on installed apps. Several of these have no layer yet (`backlog:needs-no-stack-layer-covers`).
2. **No outcome for "cannot tell".** The outcomes are passed, or misfits returned. For three layers the reviewer could neither say yes nor no, and invented an outcome, "unresolved", returned with its question:
   - *Field mobile app, `client-platform`:* whether "visible to supervisors within 10 minutes" includes the photos and must hold while the app is in the background; the input did not say.
   - *Regulated API, `operational-data`:* which reading of per-client keys is meant, who runs each external key manager and to what availability, and whether the recovery targets are zonal or regional.
   - *Internal analytics, the warehouse:* whether its sizing meets the ceilings; see 3.
3. **No tier or size on a stack line.** Lines name a product but not its tier, instance class, plan or base capacity, so the cost question cannot be closed where the margin is narrow. For a serverless warehouse, base capacity can be set "from 4 RPUs to 512 RPUs" and "The default base capacity for Amazon Redshift Serverless is 128 RPUs" (*Compute capacity for Amazon Redshift Serverless*, Amazon Redshift Management Guide, Amazon Web Services, https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-capacity.html, read 2026-12-09); the page's example compute rate is $0.375 per RPU-hour for US East (N. Virginia) (*Amazon Redshift Pricing*, Amazon Web Services, https://aws.amazon.com/redshift/pricing/, read 2026-12-09). The rate in the brief's region is **unverified**; reading that region on the same page would verify it. Which base capacity the selection assumed decides whether a USD 4,000 "now" ceiling holds. The same was true of the field app's relational tier and the regulated API's instance class and cluster count.
4. **One value per layer, one product per line.** `client-platform` holds one value, and the field app has native mobile apps and a browser back office. The recommendation's conformance question asks for "exactly one choice (or none)" per layer, and the runs needed several cooperating products in one line (build-and-release: CI, registry, infrastructure as code, deployment; observability: telemetry and paging). The registry's `language` and `framework` already say "each part"; the other layers and the line's shape do not.

Also: question 3 tests "each written constraint", which the method does not define. *Where readers split:* the reviewer counted team skills and time to first version as constraints; the selecting sessions did not filter on them. Settled by `backlog:stack-selection-inputs-with-no-stated-use`.

## Context to Resume

- **Where the rules live:** on `main`, `guideline:stack-selection` § The Review at Selection, § Putting It to the Member (rule 1, the one-line-per-layer recommendation) and § The Record a Selection Leaves; the marks are in `registry:stack-layers`; the record is `pattern:technical-design-parts` § Shape, part 25. Pull request #2 (branch `records/guidelines-to-patterns`), not merged when this item was written, moves the review into {record_kind: pattern, record_uuid: b3d96ee8-d98a-4992-9b77-698528135050, record_title: "The Review at Selection"} § Shape and the line's shape into {record_kind: pattern, record_uuid: 18ea774a-9b43-44bc-978f-0e3b10e855b6, record_title: "A Stack Recommendation"} § Shape and § Conformance Question.
- **The review's cost question per layer** against a whole-product ceiling is part of `backlog:stack-cost-rules-need-defined-terms`.
- **Proposed fixes:**
  - *Criterion:* a choice is hard to reverse when leaving it needs data migrated that cannot be exported unchanged, a contract held by outside parties broken, or a setting undone that cannot be undone. Layers are marked by the criterion, and the review also covers any choice in an unmarked layer whose configuration meets it (a locked retention policy, a client-held key).
  - *Outcomes:* each question answers yes, no, or cannot tell; a "cannot tell" names the input or the stack detail that would settle it, and the layer's outcome is "unresolved", returned to the selection with that question. An unresolved layer is settled, or accepted by the member as a recorded risk (part 23), before the stack is put to the member.
  - *Sizing on the line:* each line carries the tier, size or configuration its cost and targets were judged at, as one of the assumptions part 25 already records "as numbers where the inputs give numbers". A later change of size within one technology stays outside the stack review, as now.
  - *Several parts:* a layer may hold one line per part of the product (mobile app, back office), and a line may name cooperating products under one choice where the layer's meaning includes them.
- **Open:** whether "cannot tell" may go to the member directly when only the member can answer; whether the sizing belongs on the line or only in part 25.

## Intended Shape

- **Defined target:** `registry:stack-layers` states the criterion and marks by it; the review procedure (`guideline:stack-selection` § The Review at Selection on `main`, {record_kind: pattern, record_uuid: b3d96ee8-d98a-4992-9b77-698528135050, record_title: "The Review at Selection"} after pull request #2 (branch `records/guidelines-to-patterns`) merges) has three answers and the "unresolved" outcome, and reaches every hard-to-reverse choice; the recommendation's shape ({record_kind: pattern, record_uuid: 18ea774a-9b43-44bc-978f-0e3b10e855b6, record_title: "A Stack Recommendation"}) carries sizing and allows several parts; `pattern:technical-design-parts` § Shape, part 25 records the review's outcome with its open question. A Decision records the change, since the review's reach and outcomes are ruled in `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` § Decision.
- **Done when** a reviewer can give every reviewed layer one of the defined outcomes without inventing one, and the cost question can be closed from the line alone.
- **Trigger that reopens it:** the next review at selection.
