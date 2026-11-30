# Container Security Status

This file is generated automatically by the
**Trivy Security Scan** GitHub Actions workflow.

Manual edits may be overwritten.

## Current Status

**Status:** `ATTENTION REQUIRED`

One or more CRITICAL or HIGH vulnerabilities were detected.

## Latest Scan

| Property | Value |
|:---|:---|
| Scan time | `2026-11-30 12:06:15 UTC` |
| Commit | `04166e67b2c88e7e53612f84b35fb37df6adcba5` |
| Scanner | `Trivy` |
| Scan type | Container image vulnerability scan |
| Policy gate | `CRITICAL,HIGH` |

## Vulnerability Summary

| Severity | Findings |
|:---|---:|
| Critical | 0 |
| High | 3 |
| Medium | 7 |
| Low | 4 |
| Unknown | 0 |
| **Total** | **14** |

## Scanned Targets

- `github-logs-collector:security-scan (alpine 3.24.2)`
- `Python`

## Security Policy

Release publication is blocked when the release-gate scan
detects one or more `CRITICAL` or `HIGH` vulnerabilities.

`MEDIUM`, `LOW`, and `UNKNOWN` findings are reported for
visibility but do not currently block publication.

The repository is also scanned separately for accidentally
committed secrets such as credentials, API tokens, private
keys, and other sensitive values.

Vulnerability data changes over time as scanner databases and
upstream advisories are updated. A clean result is therefore
a point-in-time assessment rather than a permanent guarantee.

## Detailed Results

High and Critical container vulnerability findings and
repository secret findings are uploaded separately to the
GitHub repository Security / Code Scanning interface.

[View this workflow run](https://github.com/webbie003/github-logs-collector/actions/runs/46415245125)
