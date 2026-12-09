---
backlog_item_uuid: 33fafc71-36f1-49ac-83bd-41d58642b103
backlog_item_slug: needs-no-stack-layer-covers
title: "Add layers for the needs every tested product had outside the stack layers"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session testing the stack-selection method on invented briefs, 2026-12-09"
trigger: "A selection raises a need no stack layer covers, the Decision's own revisit condition"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: registry, record_uuid: 05411b0d-3f07-4a22-9520-eb38434b07d3, record_title: "Stack Layers"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
---

# Add layers for the needs every tested product had outside the stack layers

## What

Layers for the needs every tested product had and no layer of `registry:stack-layers` covers: identity, key management, an analytical store, ingestion and messaging, offline sync with its device store, the API edge with mutual TLS, and backup and disaster recovery; and a place for the region within a provider. Category: gap.

## Why It Matters

- **The known gap meanwhile:** a need no layer covers "is raised on the feedback path ..., never fitted into another layer". So it is never selected, never costed in the budget test, never paired, and never reviewed at selection, however hard to reverse it is. For two of the four tested products the most important component of the product sat outside every layer.
- **This meets the Decision's own revisit condition:** `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` § Rationale, "When to revisit", lists "when a product's needs repeatedly fall outside `registry:stack-layers`". All four invented briefs did.
- **Evidence, by need and the kind of brief that exposed it:**
  - *Identity* (every brief): email-link sign-in for a small public web app; an organisation's workforce directory for a field mobile app; client certificates and signed requests for a regulated API, which become a contract with every client; single sign-on for an internal analytics tool. No layer holds sign-in, the identity provider or the client PKI.
  - *Key management* (regulated API with customer-managed keys that the provider's staff must not be able to use): the `secrets` layer ("where the product's secrets are kept") is not encryption keys a client controls. The key design decides availability and cost: with a provider's external key store, "AWS KMS cannot decrypt any ciphertext encrypted by a KMS key in an external key store without access to your external keys", "You are responsible for the availability, durability, and latency of key operations", and the provider allows "up to 10 custom key stores in each AWS account and Region" (*External key stores*, AWS Key Management Service Developer Guide, Amazon Web Services, https://docs.aws.amazon.com/kms/latest/developerguide/keystore-external.html, read 2026-12-09), so 60 client-held key managers need several accounts or a shared key manager. *Where readers split:* per-client keys at the storage level (a store per client) against envelope encryption in the application in one store; the cost and the targets differ between them.
  - *Analytical store* (internal analytics, 3 TB now and 10 TB at growth): `operational-data` is "the store that holds the product's working records". The warehouse is the product's core and hardest-to-reverse component, yet the method cannot select it; the session listed it under `operational-data` against step 1, and the reviewer reviewed it there while noting it did not belong.
  - *Ingestion and messaging:* the analytics tool's 15-minute freshness over 50 million events a day; the regulated API's nightly batch of up to a million lines in 30 minutes. No layer holds a queue, a stream or job orchestration.
  - *Offline sync and its device store* (field mobile app, out of signal for up to three days, zero records lost): the sync engine and the store on the device have no layer. Because the registry takes `operational-data` before a need with no layer, the pairing test cannot see that the sync choice constrains the store: one sync product supports Postgres and MongoDB as sources and marks MySQL and SQL Server as Beta (*Source Database Setup*, PowerSync, https://docs.powersync.com/installation/database-setup, read 2026-12-09). Once apps are installed, the sync protocol must stay backward-compatible, so it is hard to reverse.
  - *API edge and mutual TLS* (regulated API): termination of client certificates, trust stores, request-signature checks, rate limiting. One provider's managed API front end needs "A Regional custom domain name", "At least one certificate configured in AWS Certificate Manager" and "A truststore configured and uploaded to Amazon S3", and "doesn't verify if a certificate has been revoked" (*Require client certificates for your API with mutual TLS authentication in API Gateway*, Amazon API Gateway Developer Guide, Amazon Web Services, https://docs.aws.amazon.com/apigateway/latest/developerguide/rest-api-mutual-tls.html, read 2026-12-09), which a design must make up for.
  - *Backup and disaster recovery* (regulated API with a 5-minute recovery point, 1-hour recovery time and operational-resilience duties; the field app's seven-year retention): copies, locked backup vaults, a second region and restore drills have no layer. *Where readers split:* whether the recovery targets cover the loss of a zone or of a whole region, which decides a standing second-region cost.
  - *Region within a provider* (all three briefs with data-location rules): residency is decided by the region, not the provider, and a region is hard to move once data is there. Both runs folded it into the `provider` line. A region's pair matters as well, since copies kept in it must meet the same rule: one provider lists UK West (Cardiff) as the paired region of UK South (London) (*List of Azure Regions*, Microsoft Learn, https://learn.microsoft.com/en-us/azure/reliability/regions-list, read 2026-12-09).
  - Also raised by the runs, to weigh before adding a layer for each: networking and private connectivity, DNS and certificates, compliance-evidence tooling, a provider support plan, push notifications, device management and app distribution, paging, infrastructure as code and a container registry.

## Context to Resume

- **Where the rules live:** the layers are `registry:stack-layers`; the rule that a need no layer covers is raised and never fitted elsewhere is `guideline:stack-selection` § The Layered Evaluation, rule 1 on `main`, and {record_kind: pattern, record_uuid: 366b7e14-be76-4550-846b-78d7877a4d06, record_title: "Evaluating a Stack Layer by Layer"} step 1 after pull request #2 (branch `records/guidelines-to-patterns`) merges. The stack's record is `pattern:technical-design-parts` § Shape, part 25, which lists one entry per layer of the registry.
- **A layer is a slot of this engine's selection** (`registry:stack-layers`, opening sentence), so a new layer also needs its own layer standard in time; until then it falls under `backlog:interim-order-where-no-layer-standard-decides`.
- **Proposed layers, each allowing "none",** in a place in the registry's order that lets pairing see what each constrains:
  - `region` within `provider`, or a region field on the provider line: where the product's data and processing are held. Hard to reverse.
  - `identity`: how people and client systems prove who they are, and the provider that holds them. Hard to reverse where outside parties hold credentials against it.
  - `key-management`: encryption keys and who controls them. Hard to reverse.
  - `analytical-data`: the store that answers analytical queries over history. Hard to reverse.
  - `messaging`: queues, streams, ingestion and scheduled jobs.
  - `offline-sync`: the device store and how it syncs, placed before `operational-data`. Hard to reverse once apps are installed.
  - `api-edge`: what terminates clients' connections and applies their authentication and limits.
  - `backup-and-recovery`: copies, their location and lock, and how a restore meets the recovery targets.
- **Names are proposals:** each is checked against the registry's naming and against `guideline:design-principles` § Vendor independence before it is added.
- **Open:** whether the list of layers grows per product kind or stays one list (the Decision chose one list shared with the slots); which of the "also raised" needs become layers and which fold into an existing layer's meaning.

## Intended Shape

- **Defined target:** a new Decision, made under the revisit condition above, that adds the layers it accepts to `registry:stack-layers` with their meanings and hard-to-reverse marks; `pattern:technical-design-parts` § Shape, part 25 covers them; the recommendation's shape and example ({record_kind: pattern, record_uuid: 18ea774a-9b43-44bc-978f-0e3b10e855b6, record_title: "A Stack Recommendation"}) list them. The hard-to-reverse marks follow the criterion `backlog:review-at-selection-outcomes-and-reach` proposes.
- **Done when** the four kinds of product above can be selected with no need left outside the layers except ones the Decision names as deliberately outside.
- **Trigger that reopens it:** a selection raises a need no layer covers. It was met on 2026-12-09, when every one of four tested products had needs outside the stack layers.
