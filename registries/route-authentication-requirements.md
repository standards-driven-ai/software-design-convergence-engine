---
registry_uuid: 9257a9e4-21b8-4b99-83f3-257d4125bd0f
registry_slug: route-authentication-requirements
title: "Route Authentication Requirements"
record_schema_version: 1
standing: active
---

# Route Authentication Requirements

Whether a route authenticates its caller, as a route's semantics document gives it (`guideline:endpoint-specification`) and its test specification declares it (`pattern:case-set-api-endpoint-handler` § Authentication Declaration). Why: `decision:2026-12-08-endpoints-are-specified-in-a-contract-file-and-a-semantics-document`.

| Value | Meaning |
| --- | --- |
| `authenticated` | The caller is authenticated before the route's handler acts; the mechanism is named in the route entry |
| `unauthenticated` | The route has no authentication of any kind |
