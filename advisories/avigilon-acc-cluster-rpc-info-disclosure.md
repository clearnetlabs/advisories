# Avigilon ACC Server: unauthenticated information disclosure on the cluster RPC service

| Field | Value |
|-------|-------|
| CVE | requested (pending MITRE assignment) |
| CVSS 3.1 | 5.3 (Medium). CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N |
| CWE | CWE-306 Missing Authentication for Critical Function |
| Vendor | Motorola Solutions (Avigilon) |
| Product | Avigilon Unity Video (ACC) Server |
| Affected | 7.14.40.12 (confirmed) |
| Finder | Clearnet Labs |
| Status | Published 2026-11-24. Coordinated disclosure complete. Vendor case closed without a fix. |

## Summary

Avigilon ACC Server exposes a cluster RPC service on TCP port 38881 that answers
topology queries without authentication. An attacker with network access to the
service can enumerate site and cluster topology without credentials.

## Affected

Avigilon Unity Video (formerly Avigilon Control Center, ACC 7), ACC Server
component. Version 7.14.40.12 was confirmed affected and reproduced on 2026-10-08.
The same cluster RPC handlers were assessed as present across the 7.14.x line
(7.14.42.10, 7.14.44.0, 7.14.44.4). Those versions were not tested.

## Description

The ACC Server cluster RPC service listens on TCP port 38881 over TLS. The
service does not request or validate a client certificate, and it does not
require authentication for its methods. An unauthenticated client can call
`Cluster.GetSiteEndpoints` and related methods. The service responds with site
and cluster topology, including cluster member endpoints.

## Impact

An unauthenticated attacker with network access to TCP 38881 can map the ACC
Server site and its cluster members. The disclosed topology supports further
targeting of the cluster. The confidentiality impact is limited to topology and
endpoint data.

## Reproduction

Connect to TCP 38881 on an ACC Server cluster node over TLS. No client
certificate is requested. Issue a `Cluster.GetSiteEndpoints` request. The service
returns site and cluster endpoint data with no authentication step.

## Remediation

Require authentication on all cluster RPC methods. Where the service is intended
only for communication between nodes, restrict TCP 38881 to trusted cluster peers
at the network layer and require mutual TLS between nodes.

## Disclosure timeline

- 2026-10-20: Reported to Motorola Solutions (Avigilon) support. Case 2610-11194565.
- 2026-10-23: Vendor requested environment details.
- 2026-10-24: Environment details provided.
- 2026-10-26: Vendor confirmed receipt and forwarded the report to engineering.
- 2026-11-09: Vendor closed the support case without sharing remediation detail.
- 2026-11-16: Advisory prepared for publication.
- 2026-11-24: Advisory published.

## Credit

Clearnet Labs.

## References

- CWE-306: https://cwe.mitre.org/data/definitions/306.html
- Product: https://www.avigilon.com/
