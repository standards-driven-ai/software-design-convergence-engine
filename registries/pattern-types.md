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
| `test-case-set` | The test cases every unit of one category must be given: the category's scope, its base cases, each with a UUID and a permanent word-based identifier (`{set}#{words}`) that is never reused; a removed case leaves its identifier retired, the rules that select one variant and the cases of each variant, the extensions that may attach with the trigger of each, and the surviving mutants acceptable for the category. Categories never nest; variants live inside their category. Membership test: does the shape state which test cases a kind of code unit must have, independent of any one unit? It is not questions put to a person (`question-set`), steps of a piece of work (`repeatable-procedure`) or data exchanged between parties (`data-shape`) |
