---
decision_uuid: 2d87aefa-d7ab-4e3a-99b5-6beccbbbdee7
decision_slug: 2026-12-08-browser-origins-are-an-environment-scoped-allowlist
title: "An API edge admits browser origins only from an allowlist per environment, on every response"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [vocabulary]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T16:16:50Z"}
---

# An API edge admits browser origins only from an allowlist per environment, on every response

## Challenge Statement

A browser client served from one origin that calls an API on another needs the API's edge to grant its origin (cross-origin resource sharing). An edge generates some responses itself, before any handler runs: refusals of authentication or authorization, unknown routes, throttling, and failures or timeouts of what stands behind it. Where those responses are configured apart from the handler's, they are easily left with no grant, which the browser shows as an opaque network failure instead of the real error, or with a grant that echoes whatever origin was sent, which with credentials lets any site read the response. No standard of this engine said which.

## Decision

Every response an API edge emits, success or any error it generates, grants an origin only when that origin is on the allowlist for the environment; a request from an origin not on the list, or with none, gets no grant; a response that allows credentials never echoes the caller's origin, and no response grants `*`. The allowlist is configuration per environment, owned by the edge's infrastructure design. The rules: `guideline:browser-origin-allowlist`.

## Rationale

Failing closed is the rule for every boundary (`guideline:data-contracts-and-validation` § Validation), and an origin grant is a boundary: it decides which other sites may read a response. An allowlist is the allow-list form that rule prefers; reflecting the caller's origin is a deny-nothing list in disguise, and with credentials it hands any site the caller's data.

Covering the edge's own error responses is what makes the rule hold in practice. A client that receives an error without a grant cannot read it, so a validation error, an expired session or an outage all look the same to it, and people see a generic failure; a designer who configures only the success path produces exactly that. Making the allowlist per environment lets a local stand-in, a test environment and production each admit only their own clients, without any of them widening another.

**When to revisit:** when a product's API must be callable from origins not known in advance (a public API meant for any site), which would need its own rule for responses without credentials.

## Options Considered

### An allowlist per environment, on every response (chosen)

**Advantages**

- Errors reach the client readable, so it can show the real failure.
- No site outside the list can read a response, with or without credentials.
- Each environment admits only its own clients.

**Disadvantages**

- The allowlist must be kept for each environment, and a forgotten origin blocks a legitimate client until it is added.
- Where the front door cannot check an origin on the responses it generates itself and more than one origin is allowed, those responses stay unreadable to the browser (§ Consequences).

### Reflect the request's origin

**Advantages**

- Nothing to configure.

**Disadvantages**

- Any site may read responses; with credentials, a caller's data is exposed.

### Grant on success responses only

**Advantages**

- Nothing extra to set on the edge's own responses.

**Disadvantages**

- Every error the edge generates reaches the client as an unreadable failure.

## Consequences

- A design's infrastructure (`pattern:technical-design-parts` § Shape, part 10) holds the allowlist for each environment and the grant on each response the edge generates.
- A design's test specifications hold the verification cases the guideline lists, for each environment.
- Where the front door cannot check an origin on the responses it generates itself and the allowlist holds more than one origin, those responses carry no grant, and a browser cannot read them; this is accepted, the design states it, and the verification cases show the absent header (`guideline:browser-origin-allowlist` § When the API Front Door Is Amazon API Gateway). Errors stay readable wherever the handler answers, and on every response where the allowlist holds one origin.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
