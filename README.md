![Enterprise Network Infrastructure — project cover](assets/cover.jpg)

# Enterprise Network Infrastructure

## Nordbridge Logistics — Enterprise Network Modernization & Troubleshooting

An evolving, scenario-based network engineering portfolio built around the operational challenges of a fictional German logistics company. Each case begins with a business problem, evaluates technical solutions, and validates the proposed implementation in a lab.

**Scope:** Nordbridge Logistics is fictional. Its incidents, employee counts and business requirements are simulated scenario assumptions. All technical results are obtained from lab exercises or explicitly marked as pending. This is not a production deployment or a claim of employment.

## Target enterprise architecture

![Nordbridge Logistics target enterprise network topology](architecture/nordbridge-target-topology.svg)

[View the full-size architecture diagram](architecture/nordbridge-target-topology.svg)

The diagram represents the **proposed end-state architecture**, not a fully deployed network. Each incident is reproduced in a focused Cisco CML lab using the relevant subset of devices, while retaining the same company context and design objectives. Individual component tests do not establish end-to-end availability of the combined architecture.

## Company profile

| Attribute | Scenario assumption |
| --- | --- |
| Industry | Logistics and warehousing |
| Headquarters | Berlin, Germany |
| Branch offices | Hamburg and Munich |
| Employees | 300 |
| Departments | IT, Finance, HR and Operations |
| Critical services | Order processing, shipment tracking and internal applications |
| Cloud infrastructure | AWS-hosted applications |
| Primary objectives | Availability, security, scalability and operational efficiency |

## Documented Projects

| Case | Business problem | Proposed solution | Status / result |
| --- | --- | --- | --- |
| INC-001 · [Lab 01 — Resolving Uplink Traffic Imbalance](INC-001-uplink-traffic-imbalance-resolution/README.md) | Traffic is concentrated on a single aggregated uplink. | EtherChannel traffic distribution optimization | Completed — busiest link's observed packet share reduced from 99.80% to 33.66% in the lab. |
| INC-002 · [Lab 02 — Uplink Failover Failure](INC-002-uplink-failure-recovery/README.md) | A standby uplink fails to take over after an active link failure, leaving fewer than the required two active links. | LACP redundancy and failover troubleshooting | Completed — standby recovery restored; two members bundled even after two links were shut down. |
| INC-003 · [Lab 03 — Restoring Department Network Connectivity](INC-003-department-network-connectivity-restoration/README.md) | IT and Finance VLANs lose inter-switch connectivity after trunk configuration changes. | DTP negotiation and allowed VLAN troubleshooting | Completed — connectivity restored to both departments in the lab. |
| INC-004 · [Lab 04 — Restoring Warehouse Connectivity After a PVST Simulation Failure](INC-004-layer-2-loop-prevention/README.md) | A spanning-tree inconsistency blocks connectivity in the warehouse VLAN. | MST/Rapid-PVST+ boundary troubleshooting and priority correction | Completed — ICMP reachability restored from 0/5 to 5/5 in the lab. |
| INC-005 | A gateway outage disconnects users from critical applications. | HSRP or VRRP with failover testing | Planned |
| INC-006 | A WAN link failure isolates a branch from internal services. | Multi-area OSPF, redundant paths and convergence testing | Planned |
| INC-007 | The internet connection depends on a single service provider. | eBGP multihoming and routing policy | Planned |
| INC-008 | Newly integrated networks use different routing protocols and have incomplete reachability. | Redistribution, route maps, route filtering and loop prevention | Planned |
| INC-009 | Departments require isolated networks and secure communication between sites. | VRF, GRE, DMVPN, MPLS or SD-WAN, selected according to requirements | Planned |
| INC-010 | Unauthorized endpoints or users can access restricted network resources. | ACLs, AAA, Layer 2 security and control-plane protection | Planned |
| INC-011 | Address assignment failures, inconsistent device clocks and inefficient multicast distribution affect services. | DHCP, NAT/PAT, NTP/PTP and multicast troubleshooting | Planned |
| INC-012 | Network faults are detected only after users report them. | SNMP, Syslog, NetFlow, IP SLA and telemetry | Planned |
| INC-013 | Manual configuration changes are slow and prone to inconsistency. | Ansible, Python, APIs, automated backup and validation | Planned |
| PRJ-014 | Management requires a resilient, secure and cost-conscious enterprise architecture. | Integrated network modernization design, risk assessment and business case | Planned |

## Project scope

Each published case presents the problem, solution and validation evidence. See [planned technical coverage](docs/project-scope.md) for the broader study roadmap.

## Lab environment

- Cisco Modeling Labs (CML)
- Cisco IOSvL2 and other suitable virtual network devices

## Related portfolio

[Network-Security](https://github.com/IlkerOlcum/Network-Security) — firewall and cloud security projects.
