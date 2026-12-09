---
decision_uuid: 027bef80-9e39-47fd-985b-fe5b15608880
decision_slug: 2026-11-27-design-checks
title: "A technical design passes its checks before it is offered for ratification"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [guardrails]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# A technical design passes its checks before it is offered for ratification

## Challenge Statement

Design's first standards must say how a design is checked. A discipline is held to one set of checks (kernel term `discipline`). Testing is a design check, and every rule implies a negative test. Without stated checks, whether a design meets the precision test is a matter of the ratifier's reading alone.

## Decision

A technical design is offered for ratification only after eleven checks pass, from intake to precision by two independent readers. Every check runs on everything it applies to; a model-run check is never run by the session that drafted the design; rule-based checks are built as tools; a check runs again only on what a finding changed; and results are logged and attested. The checks and how they run: `guideline:design-checks`.

## Rationale

A design is offered for ratification as precise enough for independent implementers to converge. The checks test that claim before the ratifier reads it, so the ratifier weighs findings rather than hunting for every gap alone. Each check cites one standard, so a finding names the part of the design and the line it breaks.

The kinds of check follow what can be read mechanically. C1 to C4, C7 and C8 can be read off the design's structure, so they are cheap and repeatable, and they are built as tools rather than run by agents by hand, which would be slower and less reliable. C11 is the precision test itself, run the way a clean-room comparison of two independent passes works. The remaining checks apply standards that cannot yet be read mechanically, and they are run by someone other than the drafter, because a model applying a test to its own work tends to confirm it.

Traceability is many-to-many because acceptance criteria and responsibilities do not map one to one: a responsibility may serve several criteria, and full coverage of the behaviour comes through the responsibilities that map the use case to the design, with positive and negative tests for each criterion.

Cost shapes when checks run. Model-run checks cost the most tokens and time, so they run once content is settled and are not repeated on unchanged content unless a check found something; checks before a Decision is ratified may still run more than once if the Decisions change. Sampling would cut cost further, but a sampled check can miss exactly the part that diverges, so every check runs on everything it applies to. Ratifier review alone would cost nothing extra, but nothing would test the precision claim before ratification. Results are logged and attested so the ratifier, and anyone later, can see what ran and what it found.

**When to revisit:** when a ratified design is found to have let implementers diverge (a check is missing or too weak); when `backlog:mechanize-design-checks` turns the rule-based checks into a tool.

## Options Considered

### A fixed table of checks, independent readers for judgment (chosen)

Eleven checks, each citing one standard: intake (C1), completeness of the design's parts (C2), traceability of criteria to positive and negative tests through responsibilities (C3), layers and edges (C4), explicit interfaces (C5), boundary rules (C6), negative tests (C7), deferrals (C8), no invention (C9), vendor independence (C10) and precision (C11), where two readers given only the design and its standards derive the same responsibility inventory, layers and call graph. C1 to C4, C7 and C8 read the design's structure and are built as tools; the others are model-run by someone other than the drafter, C11 by two independent readers. Every check runs on everything it applies to, and a failing check sends the design back for revision or puts the finding to the ratifier with options.

**Advantages**

- Each check cites one standard; findings are specific.
- The precision claim is tested before ratification, by readers independent of the drafter.
- Mechanical checks become tools: cheap, repeatable and reliable.
- Re-runs only where something changed keep the costliest checks from repeating.

**Disadvantages**

- C11 costs two extra derivations per design, on every design.
- Model-run checks still rely on a model's reading until they can be asked as closed questions.

### Sampled checks

**Advantages**

- Lower cost on large designs.

**Disadvantages**

- A sampled check can miss exactly the part that diverges.

### Ratifier review only

**Advantages**

- No extra cost.

**Disadvantages**

- Nothing tests the precision claim before ratification; the ratifier must find every gap alone.

## Consequences

- Model-run checks run as agents until `backlog:model-run-checks-as-closed-questions` shows which can be asked as closed questions.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
