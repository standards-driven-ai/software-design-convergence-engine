---
pattern_uuid: 4b308c76-ac67-444d-86ae-0b1ab2cb5482
pattern_slug: undecided-choice-report
title: "The Undecided-Choice Report"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
  - {record_kind: guideline, record_uuid: b320b6b3-e157-4191-b609-f42edecbc854, record_title: "Technical Design"}
---

# The Undecided-Choice Report

## Applies To

The list of choices no document decided, written by every implementation session that builds against a design, and by a design session that meets a need no standard decides, such as a stack layer no layer standard covers. It is the feedback path of `guideline:technical-design` § Who decides: the owner its home names rules on each entry, after the reports are de-duplicated. Who rules for each home, and when a ruling reaches code, stay in that guideline. Why: `decision:2026-11-27-what-design-produces`.

## Shape

One entry per choice:

| Field | Holds | Present |
| --- | --- | --- |
| Choice | The choice no document decided, as the question the session faced, naming where it arose: the design part, the responsibility's id or the file | Always |
| Found by | `reading` or `running` | Always |
| Effect | `blocks`: the session stopped and raised it; or `proceeds`: the session went on inline (`guideline:technical-design` § Who decides says which) | Always |
| Done meanwhile | What the session did inline | When the effect is `proceeds` |
| Home | One home of the feedback path's table in `guideline:technical-design` § Who decides, worded as it is there | Always |

An entry never holds the session's preferred answer as if it were decided.

## Example

```text
- Choice: Does fetch-member-holds wait for the catalogue lookup or return holds without titles when it times out? (part 4; fetch-member-holds)
  Found by: reading
  Effect: blocks
  Home: This design, or a type definition
- Choice: What page size does the store's query return when none is given? (src/holds/store_queries.py)
  Found by: running
  Effect: proceeds
  Done meanwhile: passed the design's page limit of 50 explicitly
  Home: A platform fact learned by running
```

## Conformance Question

> Does every entry state the undecided choice and where it arose, whether it was found by reading or running, whether it blocks or proceeds (with what was done meanwhile when it proceeds), and one home from the feedback path's table?
