# ADP-0003 — Canonical Versioning Standard

**Document ID:** ADP-0003  
**Document Type:** Architectural Documentation Policy  
**Version:** 1.00.0  
**Status:** Proposed — Initial Standard  
**Canonical Language:** English (US)

## 1. Purpose
Defines how canonical document versions communicate change impact while preserving historical traceability.

## 2. Version format
Canonical versions use MAJOR.MINOR.PATCH, represented in filenames with a v prefix, for example v1.00.0.

## 3. Increment rules
- MAJOR: incompatible change to established identity, normative model, scope, or contract.
- MINOR: backward-compatible addition or expansion that does not invalidate existing interpretation.
- PATCH: correction, clarification, formatting, or editorial change that does not alter normative meaning.

When impact is uncertain, document the rationale and choose the more conservative increment.

## 4. Status is independent
A version number does not indicate approval or implementation. Declare lifecycle status separately: Proposed, Under Review, Established, Deprecated, or Retired. Implementation maturity is also separate: Proposed, Specified, In Development, Implemented, Verified, or Released.

## 5. Historical continuity
Published versions MUST remain traceable through Git history. Identifiers remain stable across ordinary revisions. Material identity changes require an explicit migration or successor record. Version numbers MUST NOT be reused.

## 6. Changelog
Material changes SHOULD appear in document history. Changes affecting governance, canonical structure, or cross-domain relationships SHOULD also appear in the root CHANGELOG.md.

## 7. Status and adoption
This initial publication is Proposed. It becomes Established only through an explicit governance decision.

## 8. Document history
| Version | Status | Description |
|---|---|---|
| 1.00.0 | Proposed | Initial canonical versioning standard. |

---
Robert Software Labs, Inc.  
Human First. Privacy by Default. Technology Adapter.
