---
slug: weakness/CWE-7
title: "CWE-7 — J2EE Misconfiguration: Missing Custom Error Page"
page_type: weakness
tags: [cwe, weakness, mitre]
cwe_ids: [CWE-7]
related: [concept/cve-anatomy]
provenance: imported
import_source: mitre-cwe
import_id: CWE-7
updated_at: 2027-01-02
summary: "The product has a J2EE component that does not have a custom error page."
sources:
  - name: MITRE CWE
    url: https://cwe.mitre.org/data/definitions/7.html
---

# CWE-7: J2EE Misconfiguration: Missing Custom Error Page

**MITRE CWE weakness**

| | |
|--|--|
| Kind | Weakness |
| Abstraction | Variant |
| Status | Incomplete |
| Likelihood of exploit | — |

## Description

The product has a J2EE component that does not have a custom error page.



## Common consequences

- Confidentiality: Read Application Data

## Mitigations

**Implementation** — Handle exceptions appropriately in source code. Catch java.lang.Throwable exceptions to prevent attackers from mining information from the application container's built-in error response.

**Implementation** — Always define appropriate error pages, including for 4xx errors (e.g. 404) and 5xx (e.g. 500) errors. The application configuration should specify a default error page in order to guarantee that the application will never leak error messages to an attacker. Handling standard HTTP error codes is useful and user-friendly in addition to being a good security practice, and a good configuration will also define a last-chance error handler that catches any exception that could possibly be thrown by the application.

**Implementation** — Do not attempt to process an error or attempt to mask it.

**Implementation** — Verify return values are correct and do not supply sensitive information about the system.

## References

- CWE page: https://cwe.mitre.org/data/definitions/7.html
- CWE list: https://cwe.mitre.org/data/index.html
