# Security Policy

## Supported Versions

This repository is currently supported on the `0.1.x` release line only.

| Version | Supported |
| ------- | --------- |
| `0.1.x` | Yes |
| `< 0.1.0` | No |
| unreleased local modifications | No |

Security fixes are issued against the latest supported release line. If you are
running an older tag or a locally modified copy, reproduce the issue against
the current supported release before reporting it as a framework vulnerability.

## What To Report

Report issues that could materially reduce the security or evidential safety of
the framework, including:

- command injection or arbitrary code execution
- path traversal or writes outside the intended case or analysis roots
- unsafe handling of secrets, credentials, or authentication material
- tampered third-party tool staging or trust-bypass issues
- report or export behaviour that discloses workstation-only or case-sensitive
  data unexpectedly
- evidence-handling flaws that could alter source material or break
  traceability

The following are usually not security vulnerabilities for this repository on
their own:

- Sigma or third-party detection content triggering Defender or other AV/EDR
  products
- false positives in analytical detections
- missing product features or deferred integrations
- operator workflow mistakes that do not arise from a framework defect

## Reporting A Vulnerability

Do not open a public GitHub issue for an unpatched vulnerability if the report
contains exploit detail, secrets, case data, or workstation information.

Preferred reporting path:

1. Use GitHub private vulnerability reporting for the repository if it is
   available.
2. If private vulnerability reporting is not available, contact the repository
   owner through GitHub and request a private disclosure channel.
3. If you have no private route at all, open a minimal public issue that asks
   for a private contact path and include no technical details beyond the fact
   that you need to report a security issue.

When reporting, include:

- affected version or tag
- a short impact statement
- exact reproduction steps
- expected behaviour and actual behaviour
- whether the issue can expose case data, modify outputs, or execute code
- any temporary mitigation you have already confirmed

Do not include:

- real case evidence
- customer or suspect data
- credentials, API keys, or tokens
- workstation-specific secrets or internal network details

Sanitise proofs of concept so they are safe to store and review.

## Response Expectations

This project is maintained on a best-effort basis. The target handling model
for valid security reports is:

- acknowledgement within 5 business days
- follow-up status update within 10 business days after acknowledgement
- coordinated remediation and disclosure timing when a fix is required

Complex issues, third-party tool defects, or issues requiring upstream vendor
coordination may take longer. If the issue turns out to belong to a bundled
third-party tool rather than this framework, you may be asked to report it to
that upstream project as well.

## Disclosure Guidance

Please do not publish exploit details until:

- the issue has been reviewed, and
- a fix, mitigation, or documented workaround has been released, or
- the maintainer confirms coordinated disclosure timing

If a vulnerability has already been exploited in the wild, say so in the
initial report so remediation can be prioritised appropriately.

## Operational Safety Note

This framework processes forensic and incident-response data. Security reports
should preserve evidential hygiene:

- use synthetic or scrubbed samples wherever possible
- avoid moving live case material into the repository
- confirm whether the issue affects code only, generated outputs, or both

If you are unsure whether something is a security issue or a functional bug,
err on the side of reporting it privately first.
