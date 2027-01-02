---
slug: weakness/CWE-69
title: "CWE-69 — Improper Handling of Windows ::DATA Alternate Data Stream"
page_type: weakness
tags: [cwe, weakness, mitre]
cwe_ids: [CWE-69]
related: [concept/cve-anatomy]
provenance: imported
import_source: mitre-cwe
import_id: CWE-69
updated_at: 2027-01-02
summary: "The product does not properly prevent access to, or detect usage of, alternate data streams (ADS)."
sources:
  - name: MITRE CWE
    url: https://cwe.mitre.org/data/definitions/69.html
---

# CWE-69: Improper Handling of Windows ::DATA Alternate Data Stream

**MITRE CWE weakness**

| | |
|--|--|
| Kind | Weakness |
| Abstraction | Variant |
| Status | Incomplete |
| Likelihood of exploit | — |

## Description

The product does not properly prevent access to, or detect usage of, alternate data streams (ADS).



## Common consequences

- Access Control, Non-Repudiation, Other: Bypass Protection Mechanism, Hide Activities, Other

## Mitigations

**Implementation** — Ensure that the source code correctly parses the filename to read or write to the correct stream.

## References

- CWE page: https://cwe.mitre.org/data/definitions/69.html
- CWE list: https://cwe.mitre.org/data/index.html
