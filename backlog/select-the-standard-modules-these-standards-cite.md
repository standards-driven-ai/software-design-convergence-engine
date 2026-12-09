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
trigger: "The standards pull request that brings the technology modules to the pinned kernel's shape merges"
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

- **Defined target:** `selected-modules.yaml` selects http-apis, events-and-messaging, design-principles and technology-facets, with the principles and naming-rules modules they require, at the full commit the standards pull request below merges as, and `selected-modules.lock` pins each; every citation of their records then resolves, and the reviewers check each against the pinned text. A move to released versions, once the standards repository tags one, is a later change of the pin, not a condition of this item.
- **Known gap meanwhile:** the pin names the head of that unmerged pull request, a commit that may change before it merges; the citations resolve against it.
- **Blocker:** the standards pull request that the pin waits on is not merged (standards-driven-ai, "Post-launch review: facet-instance manifests, active technology modules, review fixes", https://github.com/standards-driven-ai/convergence-engine-standards/pull/8, a draft, open when read 2026-12-09). The standards repository has no release tag this engine can pin (searched: its remote tags and GitHub releases, 2026-12-09).
- `backlog:condition-sections-become-conditional-parts` waits on this item for the technology-facets module.
- **Progress:** `selected-modules.yaml` selects the four at the head of the pull request named in the Blocker, and principles and naming-rules beside them: the four require those two, and since the standards repository has no release tag, `engine-module` takes a required module only when the selection names it at a commit. The pin moves to the commit that pull request merges as, and this item closes then.

## Intended Shape

`selected-modules.yaml` names the four modules and the two they require at the merged commit, the lock pins each, and lint resolves every citation of them.
