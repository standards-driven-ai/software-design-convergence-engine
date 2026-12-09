---
registry_uuid: 9cf8e89d-03a7-417d-b8d6-7894a7ac35cd
registry_slug: integration-test-scopes
title: "Integration Test Scopes"
record_schema_version: 1
standing: active
---

# Integration Test Scopes

The scope each integration test case carries, so a pipeline can select cases by scope and participants alone, without the specification saying anything about how cases are run (`guideline:test-specifications`). Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

| Value | Meaning |
| --- | --- |
| `single-service` | One service and the infrastructure it owns, runnable on its own |
| `cross-service` | Two or more services, joined through the bus or through synchronous calls |
| `platform` | Shared systems such as the gateway and authentication |
| `infrastructure` | DNS, accounts and pipelines |
