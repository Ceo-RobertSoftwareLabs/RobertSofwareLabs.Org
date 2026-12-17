# ADP-0002 — Canonical Naming Standard

**Document ID:** ADP-0002  
**Document Type:** Architectural Documentation Policy  
**Version:** 1.00.0  
**Status:** Proposed — Initial Standard  
**Canonical Language:** English (US)

## 1. Purpose
Establishes predictable naming rules for canonical documents, domains, architecture references, and repository organization.

## 2. Core rules
1. Every canonical document MUST have a stable, unique identifier.
2. Canonical names MUST remain consistent across headers, indexes, and references.
3. Existing identifiers MUST NOT be silently changed, reassigned, or reused.
4. Domain, document, product, and component identifiers are distinct namespaces.
5. Names MUST NOT imply approval, implementation, certification, or release without evidence.

## 3. Versioned filename pattern
Use the following pattern where applicable:

    <IDENTIFIER>—<Canonical_Subject>.v<MAJOR>.<MINOR>.<PATCH>.<TYPE>.md

Use an em dash between identifier and subject, underscores between words in the filename subject, a three-part version, and a stable lowercase document-type suffix.

Examples:
- ADP-0001—Documentation_Standard.v1.00.0.ds.md
- DR—0000_Domain_Registry.v1.00.0.dr.md

## 4. Canonical terminology
Preserve the distinctions between PRSL-AI Ecosystem, PRSL-AI Ecosystem Platform, and PRSL-AI Agent. Preserve the spellings iRiel, iApps, and i.F.Ms. Product and domain names must follow their authoritative specifications.

## 5. Directories and links
Directory names SHOULD be descriptive and stable. Numbered prefixes MAY communicate a governed sequence; a directory name alone does not establish a domain. Use repository-relative links for internal references and update inbound links when paths change.

## 6. Exceptions
Exceptions require a documented rationale and MUST preserve identifier stability and traceability.

## 7. Status and adoption
This initial publication is Proposed. It becomes Established only through an explicit governance decision.

## 8. Document history
| Version | Status | Description |
|---|---|---|
| 1.00.0 | Proposed | Initial canonical naming standard. |

---
Robert Software Labs, Inc.  
Human First. Privacy by Default. Technology Adapter.
