---
registry_uuid: 05411b0d-3f07-4a22-9520-eb38434b07d3
registry_slug: stack-layers
title: "Stack Layers"
record_schema_version: 1
standing: active
---

# Stack Layers

The layers of a product's stack, in the order a selection takes them; each is a slot of this engine's selection, a stack bundle is a filled set of them, and "none" is an answer for any layer. The method that fills them is `guideline:stack-selection`; why: `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`.

| Value | Meaning |
| --- | --- |
| `provider` | The platform the product runs on and is billed through. Hard to reverse; a standing choice of the group where it has one |
| `client-platform` | Where the product's interface runs: browser, mobile, desktop, or none. Hard to reverse |
| `language` | The language each part of the product is written in |
| `framework` | The application framework each part is built with, including how pages are rendered and delivered |
| `compute` | What runs the product's code: functions, containers, instances, static delivery |
| `operational-data` | The store that holds the product's working records. Hard to reverse |
| `search` | What answers text and open-ended queries the operational store cannot |
| `file-storage` | Where files and other large objects are kept |
| `email` | What sends and receives the product's email |
| `payments` | What takes and records payments |
| `observability` | What collects the product's logs, metrics and traces, and raises its alerts |
| `build-and-release` | What builds, tests and releases the product |
| `secrets` | Where the product's secrets are kept and how its code reads them |
