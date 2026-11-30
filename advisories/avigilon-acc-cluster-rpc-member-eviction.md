# Avigilon ACC Server: unauthenticated cluster member eviction on the cluster RPC service

| Field | Value |
|-------|-------|
| CVE | requested (pending MITRE assignment) |
| CVSS 3.1 | 7.5 (High). CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H |
| CWE | CWE-306 Missing Authentication for Critical Function |
| Vendor | Motorola Solutions (Avigilon) |
| Product | Avigilon Unity Video (ACC) Server |
| Affected | 7.14.40.12 (confirmed) |
| Finder | Clearnet Labs |
| Status | Published 2026-11-24. Coordinated disclosure complete. Vendor case closed without a fix. |

## Summary

Avigilon ACC Server exposes a cluster RPC service on TCP port 38881 whose
`Cluster.Leave` method requires no authentication. An attacker with network
access to the service can evict a member from a clustered site and disrupt the
availability of that site.

## Affected

Avigilon Unity Video (formerly Avigilon Control Center, ACC 7), ACC Server
component. Version 7.14.40.12 was confirmed affected and reproduced on 2026-10-08.
The same cluster RPC handlers were assessed as present across the 7.14.x line
(7.14.42.10, 7.14.44.0, 7.14.44.4). Those versions were not tested.

## Description

The ACC Server cluster RPC service listens on TCP port 38881 over TLS. The
service does not request or validate a client certificate, and it does not
authenticate the caller of its methods. The `Cluster.Leave` method is reachable
without authentication. An unauthenticated client can invoke it against a cluster
member.

## Impact

An unauthenticated attacker with network access to TCP 38881 can cause a targeted
member to leave the cluster. This splits the clustered site and disrupts its
availability. Restoring the cluster requires administrative action on the
affected nodes.

## Reproduction

Connect to TCP 38881 on an ACC Server cluster node over TLS. No client
certificate is requested. Invoke `Cluster.Leave` for a cluster member. The member
leaves the cluster, and the clustered site splits.

## Remediation

Require authentication on all cluster control methods, including `Cluster.Leave`.
Where the service is intended only for communication between nodes, restrict TCP
38881 to trusted cluster peers at the network layer and require mutual TLS between
nodes.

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
