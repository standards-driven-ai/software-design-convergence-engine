---
decision_uuid: 0edd8e1e-a58d-49d6-930c-a0c1b3ee079c
decision_slug: 2026-12-08-paths-carry-a-version-from-the-first-release
title: "An HTTP path carries its version from the first release"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [vocabulary]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T16:16:50Z"}
extends:
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary", section: Decision}
---

# An HTTP path carries its version from the first release

## Challenge Statement

`guideline:data-contracts-and-validation` § HTTP contracts said a contract is versioned in the path only on breaking changes. That can be read as "no version segment until the first break", which leaves the first version's paths unversioned and makes the first breaking change move every client from `/players` to `/v2/players`, while the old unversioned paths stay as the odd one out. The http-apis standard module versions every path from `/v1` ({record_kind: guideline, record_uuid: f05f62a5-8b31-4813-a8cd-54e327a17bf8, record_title: "RESTful Endpoint Structure"}, § Versioning), so the two standards disagreed.

## Decision

Every HTTP API path carries its major version from the first release (`/v1/…`). A breaking change takes the next major version, run beside the old until clients have moved; an additive change takes none. The rule: `guideline:data-contracts-and-validation` § HTTP contracts.

## Rationale

A version segment present from the start costs nothing and makes the first break the same as every later one: a new segment beside the old, with the old paths unchanged. Without it, the first break needs either an unversioned set of paths kept beside a versioned one or a rename of every route, and gateways, clients and documentation must treat the unversioned paths as a special case for as long as they live. Versioning only on breaking changes still holds for when a new version is made; what changes is only that the first version is named.

**When to revisit:** when a product's API is versioned by another means its clients require, such as a media type.

## Options Considered

### `/v1` from the first release (chosen)

**Advantages**

- The first breaking change works like every later one.
- Agrees with the http-apis standard module.

**Disadvantages**

- A segment that may never change for an API that never breaks.

### A version segment only once a breaking change is made

**Advantages**

- Shorter paths until then.

**Disadvantages**

- The first break leaves unversioned paths as a lasting special case.

## Consequences

- Every path in a design's contract files starts with its version segment.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
