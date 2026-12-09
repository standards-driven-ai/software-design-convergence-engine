---
registry_uuid: 60e63f1a-6aac-4f38-bf3d-a830ea49e098
registry_slug: guardrails
title: "Guardrail Registry"
record_schema_version: 1
standing: active
---

# Guardrail Registry

This engine's own guardrails, beside the kernel's, which are read at the pinned kernel commit (the kernel's `guideline:engine-guardrails`). `.engine-review.yaml` selects which run. Create one with `task record -- new guardrail --slug … --title … --review-pass …`.

| Guardrail | Title |
| --- | --- |
| `guardrail:design-intake` | Design Intake |
| `guardrail:design-completeness` | Design Completeness |
| `guardrail:design-traceability` | Design Traceability |
| `guardrail:design-layers-and-edges` | Design Layers and Edges |
| `guardrail:design-explicit-interfaces` | Design Explicit Interfaces |
| `guardrail:design-boundary-rules` | Design Boundary Rules |
| `guardrail:design-negative-tests` | Design Negative Tests |
| `guardrail:design-deferrals` | Design Deferrals |
| `guardrail:design-no-invention` | No Invention in a Design |
| `guardrail:design-vendor-independence` | Vendor Independence in a Design |
| `guardrail:design-precision` | Design Precision |
