---
decision_uuid: 433ae0f9-8d3c-4734-96d8-887cace9b3e7
decision_slug: 2026-12-08-validation-reports-every-failure-it-can
title: "Validation runs in its fixed order and reports every failure it can determine"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [vocabulary]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T16:16:50Z"}
revises:
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary", section: Decision}
---

# Validation runs in its fixed order and reports every failure it can determine

## Challenge Statement

`decision:2026-11-27-data-contracts-and-validation` set validation at every boundary in a fixed order that stops at the first failure, and the intake of a use case and the composed validator of `guideline:function-layers` repeated it. A client that sends a form with three wrong fields then learns of one per attempt, and a person corrects them one round trip at a time. The same rule sits uneasily with rules already in force: a use case that fails intake is returned naming each requirement it misses (`guideline:boundaries-and-intake`), and the shared error block reports every failing field in one response (the http-apis standard module's {record_kind: pattern, record_uuid: d438acdb-3315-47ae-a2d0-1619d5c1ad63, record_title: "The Error Block"}). The shared principle awaits the same revision, not yet selectable here (`backlog:select-the-standard-modules-these-standards-cite`) (the design-principles standard module's {record_kind: decision, record_uuid: c1737023-31c7-4da1-aefb-0586b66b0dce, record_title: "Validation keeps its fixed order and reports every failure it can determine in one response"}).

## Decision

Validation keeps its fixed order, presence → type → format → domain → cross-field → business rules, but no longer stops at the first failure: it reports every failure it can determine, in one response. A check that depends on an earlier one passing is skipped for that field when the earlier one fails, and a cross-field or business rule is skipped when a field it reads has failed. This applies at every boundary, the intake of a use case included. The rules: `guideline:data-contracts-and-validation` § Validation, `guideline:boundaries-and-intake` § Intake order, and the validating example of `guideline:function-layers` § Examples.

## Rationale

The fixed order was never there to hide failures; it is there so the same input meets the same verdict everywhere, and so no check runs on a value an earlier check would have refused. Both purposes survive when every independent failure is reported: the order still decides which checks run, and skipping a check whose precondition failed keeps it from running on a value it cannot judge. What changes is only that failures on other fields, or on other independent checks, are no longer thrown away.

Reporting everything at once serves the people who send the input: they correct it in one pass. It also brings the rule into line with what the error block and the intake rule already promise, so a design no longer meets two standards that disagree.

**When to revisit:** when a boundary's checks are costly enough (a call per check) that running the later ones after an early failure costs more than another round trip would.

## Options Considered

### Fixed order, every failure that can be determined reported (chosen)

**Advantages**

- The sender corrects every independent failure in one pass.
- The same input still meets the same verdict, and no check runs on a value its precondition refused.
- Agrees with the error block and with intake's naming of each requirement missed.

**Disadvantages**

- A composed validator arranges its validators to collect failures, not to stop, and its tests assert the set of failures.
- Every check that can run does run, even after a failure.

### Fixed order, stopping at the first failure

**Advantages**

- The simplest validator: the first failure returns.

**Disadvantages**

- One failure per round trip.
- Disagrees with the error block and with intake.

## Consequences

- `guideline:data-contracts-and-validation` § Validation, `guideline:boundaries-and-intake` § Intake order and `guideline:function-layers` § Examples state the new rule.
- A composed validator's test specification asserts the full set of failures for input that breaks several rules, and that a dependent check is skipped (`pattern:case-set-api-endpoint-handler`, `api-endpoint-handler#rejects-invalid-input-reporting-every-failure`; `pattern:case-set-orchestration-function`, `orchestration-function#stops-and-propagates-on-delegate-failure`).
- The implementation side's own statement of the validation order is carried over there.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
