---
pattern_uuid: 73e51141-03d6-4781-bca7-ee64adfa3d88
pattern_slug: stack-selection-inputs
title: "The Questions for a Stack Selection's Inputs"
record_schema_version: 1
scope: repository
standing: active
pattern_type: question-set
related_records:
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: guideline, record_uuid: c73d1e5c-dbd3-4d1c-89b9-f690d013114b, record_title: "Stack Selection"}
---

# The Questions for a Stack Selection's Inputs

## Applies To

The inputs a stack selection rests on, gathered before `pattern:layered-stack-evaluation` runs, whether it recommends a stack or judges the fit of one in hand. The selecting session reads each input where it is recorded and asks the member only for what it cannot read there. Why the method asks these inputs: `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed`; how the method is used: `guideline:stack-selection`.

## Shape

**Who is asked:** the member who requested the selection, about one product. A session asks nothing it can read from a record.

**The questions,** one per input, each closed: the answer takes the form given, or the question is asked again.

| Input | Question | A valid answer | Read first from |
| --- | --- | --- | --- |
| Requirements | Which use cases does the product's first version hold? | The use cases, with their quality criteria and Constraints | The use cases taken in (`guideline:boundaries-and-intake`) |
| Posture | What is the product's posture? | One posture value | The product's posture, as Software Product records it |
| Targets | At each stated load, what measure must the product meet, and at what target; for an experiment, what is its success measure? | Scenarios with numbers | The product's targets, recorded by Software Product beside its posture |
| Run-cost ceiling | What may the product cost to run each month at each stated load, idle included? | An amount a month per load | As for targets |
| Load | What is the load now and at the growth target, and is it idle, spiky or steady? | Numbers, and one of idle, spiky, steady | As for targets |
| Time to first version | How many weeks until the first version? | A number of weeks | As for targets |
| Compliance and data location | Which compliance and data-location rules bind the product? | Stated rules, or none | Use-case Constraints; the design's security part (`pattern:technical-design-parts` § Shape, part 19) |
| Who builds and runs it | Which roles build and run the product, and what does each know? | Roles with what each knows; never named people | The group's standing choices |
| The group's standing choices | Which provider, shared services, existing systems and data does the group stand on, and how far does it tolerate a vendor ending a product? | Each choice, by the workspace Decision that records it | The workspace Decisions that record them, each with its own review triggers |

**Follow-ups:**

- An answer that gives no number where the form asks for one is put again, naming the number missing. It is never estimated by the session.
- An input not yet recorded where the table says to read it is asked, and the answer is recorded: targets, run-cost ceiling, load and time to first version in the design's quality targets and capacity and cost (`pattern:technical-design-parts` § Shape, parts 16 and 17), stating that they were asked.

**Done when** every input has a valid answer or a recorded reading.

## Example

```text
Read: requirements (use cases UC-1 to UC-4), posture (experiment), standing choices (provider decision).
Asked: "At 50 requests a minute, what latency must a search meet at the 95th percentile?"
Answer: "Fast." -> asked again: "In milliseconds, at the 95th percentile?" -> "400 ms."
Asked: "What may it cost to run each month when idle, and at 50 requests a minute?" -> "5 when idle, 40 at that load."
Recorded in part 16 (targets) and part 17 (cost), each marked as asked at selection.
```
