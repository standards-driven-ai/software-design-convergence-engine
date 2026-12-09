---
guideline_uuid: 5940022d-e85a-4bf7-8536-83e3b83df9f2
guideline_slug: browser-origin-allowlist
title: "Browser-Origin Trust Is an Environment-Scoped Allowlist"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 2d87aefa-d7ab-4e3a-99b5-6beccbbbdee7, record_title: "An API edge admits browser origins only from an allowlist per environment, on every response"}
---

# Browser-Origin Trust Is an Environment-Scoped Allowlist

How an API's edge decides which browser origins it admits, on every response it emits. Read it before designing an API edge, its error responses (including those the edge generates itself, before any handler runs), or the configuration of its cross-origin resource sharing (CORS). Why: `decision:2026-12-08-browser-origins-are-an-environment-scoped-allowlist`.

## Every Response Follows the Allowlist

- Every response the edge emits, successes and every error the edge itself generates alike (refusals of authentication or authorization, unknown routes, throttling, and failures or timeouts of what stands behind the edge), puts in `Access-Control-Allow-Origin` nothing but an origin listed for that environment.
- When a response allows credentials (`Access-Control-Allow-Credentials: true`), it never echoes back whatever `Origin` the caller sent.
- Where the granted origin varies from one request to the next (the allowlist holds more than one origin), the response carries `Vary: Origin`, so no cache serves one origin's grant to another.
- Admission fails closed. A request whose `Origin` is not on the list, or that carries none, receives no CORS grant: the header is left out, never set to the caller's value or to `*`.

## Where the Allowlist Lives

- The allowlist is configuration per environment, owned by the infrastructure design of the edge (`pattern:technical-design-parts` § Shape, part 10).

## Verification

For each environment, the design's test specifications hold cases that show:

- an allowed origin on an error response receives exactly that origin, with credentials allowed where the edge allows them, except on the errors a front door generates itself where a section below for that front door says otherwise;
- where the allowlist holds more than one origin, every response that grants an origin carries `Vary: Origin`;
- an origin not on the list, and a request with no origin, receive no allow-origin header on any response;
- no response reflects an origin that is not on the allowlist.

## When the API Front Door Is Amazon API Gateway

This section holds only where the facet `api-front-door-aws-api-gateway` is in force and the API is a REST API; it becomes a conditional part keyed to that facet once this engine holds conditional parts (`backlog:condition-sections-become-conditional-parts`). An HTTP API with CORS configured takes a list of allowed origins, answers preflight itself and ignores the CORS headers its integration returns (AWS, "Configure CORS for HTTP APIs in API Gateway", https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html, read 2026-12-09), so this section does not hold for one.

- The responses API Gateway generates itself (gateway responses) take each header from a literal string or from an incoming request parameter (AWS, "x-amazon-apigateway-gateway-responses.responseParameters object", https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-swagger-extensions-gateway-responses.responseParameters.html, read 2026-12-09), and their mapping supports only simple variable substitutions (AWS, "Gateway responses for REST APIs in API Gateway", https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-gatewayResponse-definition.html, read 2026-12-09), so they cannot check the request's origin against a list. Where the environment's allowlist holds more than one origin, they carry no `Access-Control-Allow-Origin`; with a proxy integration, the integration returns the CORS headers on its own responses (AWS, "CORS for REST APIs in API Gateway" § Enabling CORS support for proxy integrations, https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html, read 2026-12-09). The integration also answers preflight, so that the preflight response, like every other, grants only an origin on the list; a fixed preflight response could grant only one.
- The consequence is accepted and stated in the design (`decision:2026-12-08-browser-origins-are-an-environment-scoped-allowlist` § Consequences): a browser cannot read the errors API Gateway itself raises, among them an authorizer's refusal (`UNAUTHORIZED`, `ACCESS_DENIED`), throttling (`THROTTLED`) and an integration timeout (`INTEGRATION_TIMEOUT`) (AWS, "Gateway response types for API Gateway", https://docs.aws.amazon.com/apigateway/latest/developerguide/supported-gateway-response-types.html, read 2026-12-09), and the client shows them as a generic failure. Where the allowlist holds one origin, those responses carry it as a fixed header value (AWS, "Set up gateway response customization in OpenAPI", https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-gateway-responses-in-swagger.html, read 2026-12-09) and stay readable.
- The verification case for an allowed origin on an error response therefore excludes API Gateway's own responses when more than one origin is allowed, and instead shows that they carry no allow-origin header.
