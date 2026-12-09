---
pattern_uuid: a2c37f16-73d4-4582-9803-9f34b559118e
pattern_slug: test-case-identifiers
title: "Test Case Identifiers"
record_schema_version: 2
scope: repository
standing: active
pattern_type: naming-format
---

# Test Case Identifiers

## Applies To

The identifier each case of a `test-case-set` pattern carries (`registry:pattern-types`), written once when the case is added and cited by every test specification that requires the case (`guideline:test-specifications`). Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

| Part | Holds |
| --- | --- |
| UUID | Minted once for the case; never reused |
| `{set}` | The pattern's slug without its `case-set-` or `test-` prefix (`api-endpoint-handler`, `extension-idempotency`) |
| `#` | The separator |
| `{words}` | What the unit does in the case, lowercase and hyphenated, verb first, with the unit as implied subject (`rejects-stale-if-match`) |

An identifier is permanent: it is never renamed once its Decision is ratified, never reused, and a removed case leaves it retired. It never names the test, the tester or a technique of testing.

## Example

```
persistence-adapter#builds-exact-keys
```

## Conformance Question

> Is the identifier the pattern's slug without its `case-set-` or `test-` prefix, then `#`, then lowercase hyphenated words that begin with a verb whose subject is the unit?
