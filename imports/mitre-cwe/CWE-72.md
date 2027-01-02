---
slug: weakness/CWE-72
title: "CWE-72 — Improper Handling of Apple HFS+ Alternate Data Stream Path"
page_type: weakness
tags: [cwe, weakness, mitre]
cwe_ids: [CWE-72]
related: [concept/cve-anatomy]
provenance: imported
import_source: mitre-cwe
import_id: CWE-72
updated_at: 2027-01-02
summary: "The product does not properly handle special paths that may identify the data or resource fork of a file on the HFS+ file system."
sources:
  - name: MITRE CWE
    url: https://cwe.mitre.org/data/definitions/72.html
---

# CWE-72: Improper Handling of Apple HFS+ Alternate Data Stream Path

**MITRE CWE weakness**

| | |
|--|--|
| Kind | Weakness |
| Abstraction | Variant |
| Status | Incomplete |
| Likelihood of exploit | — |

## Description

The product does not properly handle special paths that may identify the data or resource fork of a file on the HFS+ file system.



## Common consequences

- Confidentiality, Integrity: Read Files or Directories, Modify Files or Directories, Bypass Protection Mechanism

## Mitigations

(none listed)

## References

- CWE page: https://cwe.mitre.org/data/definitions/72.html
- CWE list: https://cwe.mitre.org/data/index.html
