---
registry_uuid: b650eb32-11e7-4a95-87fb-3f45d883e4b3
registry_slug: function-layers
title: "Function Layers"
record_schema_version: 1
standing: active
---

# Function Layers

The layer each responsibility in a technical design, and each function that fulfils it, belongs to. The rules over them, including when a responsibility is split out, which atomics are generic, and where a third-party package is called, are `guideline:function-layers`; why: `decision:2026-11-27-layered-function-architecture` and `decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function`. The layers are a selectable standards package that a design selects.

| Value | Meaning |
| --- | --- |
| `atomic-pure` | One concern, no composition, deterministic, no I/O. Calculations, transforms and field validators are generic operations with their specifics passed in; a business check or decision is one function per rule |
| `atomic-effect` | One operation, no composition, one class of interaction: a generic, reusable operation such as getting an item from a key-value table, calling one downstream service, or publishing one event type; the use-case function supplies the specific store, item type and validated parameters |
| `composed` | Owns one responsibility it fulfils by arranging atomic and composed units, such as validating an input by arranging its one-rule atomic validators, or one batch-get request that returns what it got and what is left, with no I/O and no policy of its own; created for the responsibility, not only when code is shared |
| `use-case` | A function that fulfils a use case through the responsibilities the design maps it to; only arranges composed and atomic units, doing no work of its own; the only layer where transaction, error and retry managers appear |
| `entry-shell` | Not a layer: the thin handler that calls a factory and invokes one use-case function |
