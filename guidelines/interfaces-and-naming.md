---
guideline_uuid: 8cb7d5e0-a5d0-4a76-a970-39c1e67c7c77
guideline_slug: interfaces-and-naming
title: "Interfaces and Naming"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 2fefa4a4-da93-4d90-91af-c91c571e8263, record_title: "Interfaces name every input, and names describe themselves"}
---

# Interfaces and Naming

How a design gives its functions ids, names its fields and results, and states every input of an interface. Read it before naming anything a design fixes or writing any interface or contract. Why: `decision:2026-11-27-interfaces-and-naming`.

## Ids, names and spelling

1. **A design gives each function a language-neutral id**, built by rule from its responsibility type and the design's own names: `decide-is-affordable` from a `decide` step whose result is `is_affordable`. The id rule belongs to each type definition, which the design-format work defines after the trials (`guideline:technical-design` § Working principle: typed steps). Until then, each responsibility in a design's inventory (`pattern:technical-design-parts` § Shape, part 3) carries such an id, built from the design's own names.
2. **A design fixes the names of data fields and results.** They are part of its contracts and record shapes, and the ids above are built from them.
3. **The stack adapter owns spelling, by fixed rule** (`guideline:function-layers` § Language variance): how an id is spelled in the language, the parameter-order convention, module placement, and whether a function is declared asynchronous. A design does not fix these, since they shift by language. What each function takes and returns stays the design's.

The rules below govern every id, name and interface the design fixes, and implementation applies them to the functions it writes.

## Explicit interfaces

- Inputs are individually named and typed, with required versus optional visible at the signature.
- An opaque aggregate standing in for a known field set is not used. Fields that travel together and recur become a named, typed structure.
- An aggregate is used only for a genuinely open or uniform input, and the interface says so.
- This applies at every layer and to every external contract: requests, responses, template variables, message payloads and component props.

## Naming

- Self-description test: a reader needs neither a person nor a glossary. A misleading name is renamed, not documented around.
- Verbose when it aids understanding (`customer_account_id` over `ca_id`); verbosity that adds nothing is noise.
- Industry terms only when they genuinely fit; otherwise a precise internal term.
- Qualify only what the namespace does not already say; a field keeps its entity qualifier (`order_id` stays `order_id`).
- No role or mechanism baked into a broader concept (`is_suspended`, not `is_admin_suspended`).
- Declarative names state what is (`supported_formats`), not what should happen.
- Related fields are grouped under a parent key (`address.street`) rather than prefixed siblings.
- Actor fields carry a typed suffix (`created_by_user_id`).
- No vendor or transport identity in domain names.
- Packages are named for the capability they provide, never a consumer; a package with one consumer belongs to that consumer.
- Code is grouped by responsibility, never by consumer.
