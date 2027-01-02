---
slug: weakness/CWE-78
title: "CWE-78 — Improper Neutralization of Special Elements used in an OS Command"
page_type: weakness
tags: [cwe, weakness, mitre]
cwe_ids: [CWE-78]
related: [concept/cve-anatomy]
provenance: imported
import_source: mitre-cwe
import_id: CWE-78
updated_at: 2027-01-02
summary: "The product constructs all or part of an OS command using externally-influenced input from an upstream component, but it does not neutralize or incorrectly neutralizes special elements that could modi"
sources:
  - name: MITRE CWE
    url: https://cwe.mitre.org/data/definitions/78.html
---

# CWE-78: Improper Neutralization of Special Elements used in an OS Command

**MITRE CWE weakness**

| | |
|--|--|
| Kind | Weakness |
| Abstraction | Base |
| Status | Stable |
| Likelihood of exploit | High |

## Description

The product constructs all or part of an OS command using externally-influenced input from an upstream component, but it does not neutralize or incorrectly neutralizes special elements that could modify the intended OS command before it is sent to a downstream component.



## Common consequences

- Confidentiality, Integrity, Availability, Non-Repudiation: Execute Unauthorized Code or Commands, DoS: Crash, Exit, or Restart, Read Files or Directories, Modify Files or Directories, Read Application Data, Modify Application Data, Hide Activities

## Mitigations

**Architecture and Design** — If at all possible, use library calls rather than external processes to recreate the desired functionality.

**Architecture and Design** — Run the code in a "jail" or similar sandbox environment that enforces strict boundaries between the process and the operating system. This may effectively restrict which files can be accessed in a particular directory or which commands can be executed by the software. OS-level examples include the Unix chroot jail, AppArmor, and SELinux. In general, managed code may provide some protection. For example, java.io.FilePermission in the Java SecurityManager allows the software to specify restrictions on file operations. This may not be a feasible solution, and it only limits the impact to the operating system; the rest of the application may still be subject to compromise. Be careful to avoid CWE-243 and other weaknesses related to jails.

**Architecture and Design** — For any data that will be used to generate a command to be executed, keep as much of that data out of external control as possible. For example, in web applications, this may require storing the data locally in the session's state instead of sending it out to the client in a hidden form field.

**Architecture and Design** — For any security checks that are performed on the client side, ensure that these checks are duplicated on the server side, in order to avoid CWE-602. Attackers can bypass the client-side checks by modifying values after the checks have been performed, or by changing the client to remove the client-side checks entirely. Then, these modified values would be submitted to the server.

**Architecture and Design** — Use a vetted library or framework that does not allow this weakness to occur or provides constructs that make this weakness easier to avoid. For example, consider using the ESAPI Encoding control [REF-45] or a similar tool, library, or framework. These will help the programmer encode outputs in a manner less prone to error.

## References

- CWE page: https://cwe.mitre.org/data/definitions/78.html
- CWE list: https://cwe.mitre.org/data/index.html
