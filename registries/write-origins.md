---
registry_uuid: 4d414ead-cfcd-4558-afcc-a8e6a48ab0d4
registry_slug: write-origins
title: "Write Origins"
record_schema_version: 1
standing: active
---

# Write Origins

The origin of a write, which decides the guard against concurrent writers a design gives it (`guideline:concurrency-control-by-write-origin`). Why: `decision:2026-12-08-concurrency-control-follows-the-origin-of-a-write`.

| Value | Meaning |
| --- | --- |
| `user-initiated` | A person editing through an interface, or an API call made directly on that person's behalf |
| `system-initiated` | A workflow, a state machine, an event consumer, a scheduler or a background job |
