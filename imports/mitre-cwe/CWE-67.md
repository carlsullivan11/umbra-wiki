---
slug: weakness/CWE-67
title: "CWE-67 — Improper Handling of Windows Device Names"
page_type: weakness
tags: [cwe, weakness, mitre]
cwe_ids: [CWE-67]
related: [concept/cve-anatomy]
provenance: imported
import_source: mitre-cwe
import_id: CWE-67
updated_at: 2027-01-02
summary: "The product constructs pathnames from user input, but it does not handle or incorrectly handles a pathname containing a Windows device name such as AUX or CON. This typically leads to denial of servic"
sources:
  - name: MITRE CWE
    url: https://cwe.mitre.org/data/definitions/67.html
---

# CWE-67: Improper Handling of Windows Device Names

**MITRE CWE weakness**

| | |
|--|--|
| Kind | Weakness |
| Abstraction | Variant |
| Status | Incomplete |
| Likelihood of exploit | High |

## Description

The product constructs pathnames from user input, but it does not handle or incorrectly handles a pathname containing a Windows device name such as AUX or CON. This typically leads to denial of service or an information exposure when the application attempts to process the pathname as a regular file.



## Common consequences

- Availability, Confidentiality, Other: DoS: Crash, Exit, or Restart, Read Application Data, Other

## Mitigations

**Implementation** — Be familiar with the device names in the operating system where your system is deployed. Check input for these device names.

## References

- CWE page: https://cwe.mitre.org/data/definitions/67.html
- CWE list: https://cwe.mitre.org/data/index.html
