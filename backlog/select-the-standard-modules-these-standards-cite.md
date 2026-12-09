---
backlog_item_uuid: ea4d5201-91e2-4cae-b74a-ddce08564893
backlog_item_slug: select-the-standard-modules-these-standards-cite
title: "Select the standard modules this engine's standards cite"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A Software Design session, 2026-12-09"
trigger: "The standard modules this engine's standards cite have a release this engine can pin"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary"}
---

# Select the standard modules this engine's standards cite

## What

This engine's standards cite records and facets of four standard modules it does not yet select: http-apis (the RESTful endpoint structure, the response envelope, the error block, error types and error detail codes), events-and-messaging (the consumed-event marker and the event payload floor), design-principles (the validation principle) and technology-facets (the facets every "When …" section is keyed to). An engine cites only the kernel and the standard modules it selects and pins (the kernel's `guideline:repository-routing` § Citing Across Repositories), so until they are selected these citations do not resolve here.

Category: gap.

## Why It Matters

A citation that does not resolve cannot be checked by lint or by a reviewer, and a facet section keyed to a facet this engine cannot read may never be found to apply.

## Context to Resume

- **Defined target:** `task module` selects and pins http-apis, events-and-messaging, design-principles and technology-facets at released versions; every citation of their records then resolves, and the reviewers check each against the pinned text.
- **Known gap meanwhile:** the citations stand as reference objects naming each record's UUID and title, unresolved; a reviewer reads them from the standards repository by hand.
- **Blocker:** the standards repository has no release tag this engine can pin (searched: its remote tags and GitHub releases, 2026-12-09), and the four modules are in a pull request not yet merged (standards-driven-ai, "Add the HTTP, events, DynamoDB, Lambda and technology-facets modules", https://github.com/standards-driven-ai/convergence-engine-standards/pull/7, open when read 2026-12-09).
- `backlog:condition-sections-become-conditional-parts` waits on this item for the technology-facets module.
- **Progress:** `selected-modules.yaml` selects the four at a full commit of the standards repository, with principles and naming-rules, which they require and which have no release tag to be taken at. The commit is the head of the standards pull request that brings their manifests to the pinned kernel's shape (https://github.com/standards-driven-ai/convergence-engine-standards/pull/8); the pin moves to the commit it merges as, and this item closes then.

## Intended Shape

`engine.yaml` names the four modules, the lock pins each, and lint resolves every citation of them.
