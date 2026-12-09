---
guideline_uuid: b6624dfb-6539-4f3f-81c1-980891733735
guideline_slug: design-checks
title: "Design Checks"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
---

# Design Checks

The checks a technical design passes before it is offered for ratification, who runs them, and when. Read it before checking a design or offering one for ratification. Why: `decision:2026-11-27-design-checks`.

## The Checks

A technical design is offered for ratification only after these checks pass. Each finding names the part of the design and the standard it breaks.

| # | Check | Passes when | Kind |
| --- | --- | --- | --- |
| C1 | Intake | Every use case designed met `guideline:boundaries-and-intake` | rule-based |
| C2 | Completeness | Every part of `pattern:technical-design-parts` is present, or stated as not applicable with a reason | rule-based |
| C3 | Traceability | Every acceptance criterion has positive and negative test specifications; criteria map to responsibilities many-to-many, so a responsibility may serve several criteria; full coverage of the behaviour is reached through the responsibilities that map the use case to the design | rule-based |
| C4 | Layers and edges | Every responsibility has one layer from `registry:function-layers`; every call edge is allowed and the graph has no cycles; managers appear only on use-case responsibilities (`guideline:function-layers`) | rule-based |
| C5 | Explicit interfaces | No responsibility's inputs or outputs, and no contract, use an opaque aggregate for a known field set (`guideline:interfaces-and-naming`) | model-run |
| C6 | Boundary rules | Validation order, error envelope, schema versions and the other rules of `guideline:data-contracts-and-validation` hold | model-run |
| C7 | Negative tests | Every validation rule, authorization gate and documented error has a negative test specification | rule-based |
| C8 | Deferrals | Every deferred item has a target, a trigger and the gap meanwhile | rule-based |
| C9 | No invention | Every requirement traces to a use case, a standard or a ruling; anything else is an open question | model-run |
| C10 | Vendor independence | No vendor or transport identity in a domain name, path or contract | model-run |
| C11 | Precision | Two readers, given only the design and its standards, independently derive the responsibility inventory, layers and call graph, and the derivations match | model-run, by independent readers |

**Every check runs on everything it applies to.** No check is sampled, C11 included.

## Who runs a model-run check

Never the session that drafted the design: a second agent, a different model, or a closed question. The drafting model applying a test to its own work is not a check.

## Failing checks

A design with a failing check is revised, or the finding is put to the ratifier with options; it is not offered as passing.

## Rule-based checks are tools

C1–C4, C7 and C8 are built as tools before first use (`backlog:mechanize-design-checks`); agents do not run them by hand meanwhile.

## Re-runs

A check does not run again on the same content unless a check found something. Model-run checks cost the most tokens and time: they run once the content is settled, and only what a finding changed is run again.

## Before hand-off

C11 and the full battery run after this engine completes its portion of a request and before its branch merges to the request branch.

## Logs and attestation

Check results are logged through the kernel's run log (`engine-review new-run-log`, the kernel's `guideline:review-battery` § Run Log). Each check's completion is attested in the planned kernel request record, which holds the request, its intents, intake attestations and check-completion attestations.
