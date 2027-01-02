---
slug: weakness/CWE-62
title: "CWE-62 — UNIX Hard Link"
page_type: weakness
tags: [cwe, weakness, mitre]
cwe_ids: [CWE-62]
related: [concept/cve-anatomy]
provenance: imported
import_source: mitre-cwe
import_id: CWE-62
updated_at: 2027-01-02
summary: "The product, when opening a file or directory, does not sufficiently account for when the name is associated with a hard link to a target that is outside of the intended control sphere. This could all"
sources:
  - name: MITRE CWE
    url: https://cwe.mitre.org/data/definitions/62.html
---

# CWE-62: UNIX Hard Link

**MITRE CWE weakness**

| | |
|--|--|
| Kind | Weakness |
| Abstraction | Variant |
| Status | Incomplete |
| Likelihood of exploit | — |

## Description

The product, when opening a file or directory, does not sufficiently account for when the name is associated with a hard link to a target that is outside of the intended control sphere. This could allow an attacker to cause the product to operate on unauthorized files.



## Common consequences

- Confidentiality, Integrity: Read Files or Directories, Modify Files or Directories

## Mitigations

**Architecture and Design** — Follow the principle of least privilege when assigning access rights to entities in a software system. Denying access to a file can prevent an attacker from replacing that file with a link to a sensitive file. Ensure good compartmentalization in the system to provide protected areas that can be trusted.

## References

- CWE page: https://cwe.mitre.org/data/definitions/62.html
- CWE list: https://cwe.mitre.org/data/index.html
