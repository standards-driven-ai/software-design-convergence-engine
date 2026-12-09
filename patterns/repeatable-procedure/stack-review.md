---
pattern_uuid: 74e57807-22d1-47b9-a442-2a8cf24949a4
pattern_slug: stack-review
title: "Running a Stack Review"
record_schema_version: 2
scope: repository
standing: active
pattern_type: repeatable-procedure
governed_by:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
related_records:
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
---

# Running a Stack Review

## Applies To

A review of a product's stack, opened by any of the events in `guideline:stack-selection` § The Stack Review, What opens one. The reviewing session carries it out against the inputs recorded with the stack in the product's technical design (`pattern:technical-design-parts` § Shape, part 25). What makes a selection poor, and the table that names each cause and the home of its lesson, are judgements kept in that guideline section. Why: `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`.

## Shape

1. **Ask first whether the member departed from a recorded recommendation.** Where they did, check the consequence the layer standard predicted against what happened.
2. **Name the causes,** one or more, each a row of the cause table in `guideline:stack-selection` § The Stack Review, What it answers, and with it whether the selection was poor and the home of the lesson. A cause no row describes is "none of these".
3. **For each cause marked "Yes" (a poor selection):**
   1. Write a backlog item in the home of its lesson.
   2. Add a case to the layer standard's case bank: the inputs as they were at selection and the right answer, written so it reveals nothing about the product. Until the case bank has a home of its own, the case is kept in that backlog item (`backlog:stack-recommendation-bar-after-launch`).
4. **Answer separately whether the stack should change** (`guideline:stack-selection` § The Stack Review, What it answers).

## Example

```text
Opened by: a proposal to move operational-data from a key-value store to a relational one; inputs and owner terms unchanged.
1. Departure from a recorded recommendation? No.
2. Causes: "The layer standard's rule chose a sub-optimal option from correct inputs" (poor: yes; home: the operational-data layer standard).
3. Backlog item written in the operational-data layer standard's repository;
   case added: inputs (three ad hoc reporting queries in the use cases, load 50 req/min, experiment posture), right answer: relational store.
4. Change the stack? Yes, decided apart from the finding that the selection was poor.
```
