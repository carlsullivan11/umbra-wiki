---
slug: weakness/CWE-8
title: "CWE-8 — J2EE Misconfiguration: Entity Bean Declared Remote"
page_type: weakness
tags: [cwe, weakness, mitre]
cwe_ids: [CWE-8]
related: [concept/cve-anatomy]
provenance: imported
import_source: mitre-cwe
import_id: CWE-8
updated_at: 2027-01-02
summary: "The J2EE application exposes a remote interface for an entity bean, but it also exposes methods that get or set the bean's data."
sources:
  - name: MITRE CWE
    url: https://cwe.mitre.org/data/definitions/8.html
---

# CWE-8: J2EE Misconfiguration: Entity Bean Declared Remote

**MITRE CWE weakness**

| | |
|--|--|
| Kind | Weakness |
| Abstraction | Variant |
| Status | Incomplete |
| Likelihood of exploit | — |

## Description

The J2EE application exposes a remote interface for an entity bean, but it also exposes methods that get or set the bean's data.



## Common consequences

- Confidentiality, Integrity: Read Application Data, Modify Application Data

## Mitigations

**Implementation** — Declare Java beans "local" when possible. When a bean must be remotely accessible, make sure that sensitive information is not exposed, and ensure that the application logic performs appropriate validation of any data that might be modified by an attacker.

## References

- CWE page: https://cwe.mitre.org/data/definitions/8.html
- CWE list: https://cwe.mitre.org/data/index.html
