---
registry_uuid: 2a7c30d5-e386-4054-ac1d-636f379e97cf
registry_slug: pattern-types
title: "Pattern Types"
record_schema_version: 1
standing: active
---

# Pattern Types

The kinds of shape this engine's patterns state beyond the kernel's own types, which this vocabulary extends (the kernel's `registry:pattern-types`, read at the pinned kernel commit, and read with this one as one vocabulary); a pattern's `pattern_type` also names the directory it sits in (`patterns/{pattern_type}/`). Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

| Value | Meaning |
| --- | --- |
| `test-case-set` | The test cases a kind of code unit must be given, independent of any one unit: a case set for one category of unit (its scope, base cases, variants, the extensions that may attach, acceptable survivors) or an extension that adds cases to any category when its documented trigger holds. Each case carries a UUID and a permanent identifier, `{set}#{words}`, where `{set}` is the slug without `case-set-` or `test-`, and `{words}` say what the unit does with the unit as implied subject; neither is reused, and a removed case leaves its identifier retired. It is not questions put to a person (`question-set`), steps of a piece of work (`repeatable-procedure`) or data exchanged between parties (`data-shape`) |
