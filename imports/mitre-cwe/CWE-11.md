---
slug: weakness/CWE-11
title: "CWE-11 — ASP.NET Misconfiguration: Creating Debug Binary"
page_type: weakness
tags: [cwe, weakness, mitre]
cwe_ids: [CWE-11]
related: [concept/cve-anatomy]
provenance: imported
import_source: mitre-cwe
import_id: CWE-11
updated_at: 2027-01-02
summary: "The product has an ASP .NET component that contains a debug binary."
sources:
  - name: MITRE CWE
    url: https://cwe.mitre.org/data/definitions/11.html
---

# CWE-11: ASP.NET Misconfiguration: Creating Debug Binary

**MITRE CWE weakness**

| | |
|--|--|
| Kind | Weakness |
| Abstraction | Variant |
| Status | Draft |
| Likelihood of exploit | — |

## Description

The product has an ASP .NET component that contains a debug binary.



## Common consequences

- Confidentiality: Read Application Data

## Mitigations

**System Configuration** — Avoid releasing debug binaries into the production environment. Change the debug mode to false when the application is deployed into production.

## References

- CWE page: https://cwe.mitre.org/data/definitions/11.html
- CWE list: https://cwe.mitre.org/data/index.html
