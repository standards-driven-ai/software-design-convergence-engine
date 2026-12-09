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

A technical design is offered for ratification only after these checks pass. Each is a guardrail, which states its question, its checklist and how its findings are classed; each finding names the part of the design and the standard it breaks.

| # | Check | Guardrail | Kind |
| --- | --- | --- | --- |
| C1 | Intake | `guardrail:design-intake` | rule-based |
| C2 | Completeness | `guardrail:design-completeness` | rule-based |
| C3 | Traceability | `guardrail:design-traceability` | rule-based |
| C4 | Layers and edges | `guardrail:design-layers-and-edges` | rule-based |
| C5 | Explicit interfaces | `guardrail:design-explicit-interfaces` | model-run |
| C6 | Boundary rules | `guardrail:design-boundary-rules` | model-run |
| C7 | Negative tests | `guardrail:design-negative-tests` | rule-based |
| C8 | Deferrals | `guardrail:design-deferrals` | rule-based |
| C9 | No invention | `guardrail:design-no-invention` | model-run |
| C10 | Vendor independence | `guardrail:design-vendor-independence` | model-run |
| C11 | Precision | `guardrail:design-precision` | model-run, by independent readers |

The guardrails are selected in `.engine-review.yaml` over the surface that holds technical designs once designs have a home in this repository, and the rule-based ones once their code exists (`backlog:select-the-design-check-guardrails`).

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
