---
registry_uuid: be79b218-87e1-45e6-a2bc-5e8bb5fa3486
registry_slug: decisions
title: "Decision Registry"
record_schema_version: 1
standing: active
---

# Decision Registry

This engine's Decisions: rulings on how its discipline is practised. What every engine shares is ruled in the kernel. Create one with `task record -- new decision --slug … --title …`; it is listed here automatically.

| Decision | Title |
| --- | --- |
| `decision:2026-11-27-what-design-produces` | A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph |
| `decision:2026-11-27-taking-in-a-use-case` | Design takes in a use case that meets its intake requirements, whoever made or supplied it |
| `decision:2026-11-27-design-principles` | Designs separate responsibilities by owner, share by intent, and build only what a confirmed need requires |
| `decision:2026-11-27-layered-function-architecture` | Every design decomposes into atomic, composed and use-case functions behind a thin entry shell |
| `decision:2026-11-27-interfaces-and-naming` | Interfaces name every input, and names describe themselves |
| `decision:2026-11-27-data-contracts-and-validation` | Data, contracts and validation follow one set of rules at every boundary |
| `decision:2026-11-27-design-checks` | A technical design passes its checks before it is offered for ratification |
| `decision:2026-11-27-design-boundary` | Software Design's side of its boundaries |
| `decision:2026-12-04-complete-typed-steps-expanded-by-design` | Working principle: a design lists every step that carries behaviour as a typed line, expanded by type definitions |
| `decision:2026-12-05-a-package-used-in-several-places-is-wrapped-in-our-own-function` | A design wraps a third-party package used in several places in one function of our own that states our intent |
| `decision:2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed` | How a product's stack is selected, recorded and reviewed |
| `decision:2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns` | Design's checks are guardrails, and the stack-selection method's steps and records are patterns |
