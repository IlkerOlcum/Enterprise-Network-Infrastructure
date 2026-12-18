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

## Incident and project roadmap

| Case | Business problem | Proposed solution | Status |
| --- | --- | --- | --- |
| INC-001 | A failed warehouse uplink interrupts access to the order management system. | LACP EtherChannel and redundant links | Active/standby selection verified; traffic failover testing pending |
| INC-002 | A trunk negotiation failure prevents department VLANs from communicating across switches. | 802.1Q, DTP troubleshooting and consistent trunk configuration | DTP timeout reproduced; documentation pending |
| INC-003 | Redundant switch connections create a Layer 2 loop and disrupt operations. | RSTP, MST and STP protections | Planned |
| INC-004 | A gateway outage disconnects users from critical applications. | HSRP or VRRP with failover testing | Planned |
| INC-005 | A WAN link failure isolates a branch from internal services. | Multi-area OSPF, redundant paths and convergence testing | Planned |
| INC-006 | The internet connection depends on a single service provider. | eBGP multihoming and routing policy | Planned |
| INC-007 | Newly integrated networks use different routing protocols and have incomplete reachability. | Redistribution, route maps, route filtering and loop prevention | Planned |
| INC-008 | Departments require isolated networks and secure communication between sites. | VRF, GRE, DMVPN, MPLS or SD-WAN, selected according to requirements | Planned |
| INC-009 | Unauthorized endpoints or users can access restricted network resources. | ACLs, AAA, Layer 2 security and control-plane protection | Planned |
| INC-010 | Address assignment failures, inconsistent device clocks and inefficient multicast distribution affect services. | DHCP, NAT/PAT, NTP/PTP and multicast troubleshooting | Planned |
| INC-011 | Network faults are detected only after users report them. | SNMP, Syslog, NetFlow, IP SLA and telemetry | Planned |
| INC-012 | Manual configuration changes are slow and prone to inconsistency. | Ansible, Python, APIs, automated backup and validation | Planned |
| PRJ-013 | Management requires a resilient, secure and cost-conscious enterprise architecture. | Integrated network modernization design, risk assessment and business case | Planned |

## First case: INC-001 — Critical Uplink Failure

### Business problem

The fictional Berlin warehouse relies on a single uplink to reach its central order management system. A physical link failure would interrupt access to critical workflows.

### Requirements and solution

- Remove the individual uplink as a single point of failure.
- Use LACP link aggregation with consistent member configuration.
- Evaluate active/standby link selection and the trade-off between available bandwidth and standby capacity.
- Validate service continuity during a simulated physical link failure.

### Validation status

In Cisco Modeling Labs, two IOSvL2 switches were connected using four physical interfaces. LACP maximum bundle was configured to permit two active links, and the CLI displayed two bundled and two hot-standby ports:

```text
1  Po1(SU)  LACP  Gi0/0(P)  Gi0/1(P)  Gi0/2(H)  Gi0/3(H)
```

This confirms link selection, not end-to-end availability. Continuous traffic testing, packet-loss measurement, recovery time and final configuration evidence are still pending. Minimum-links behavior has been covered theoretically but was not verified on the available IOSvL2 image.

**Intended business impact:** Reduce disruption from individual physical link failures and support continuity of warehouse operations. Device-level failures require additional resilience beyond link aggregation.

## Technical coverage

The cases are developed alongside CCNP Enterprise ENCOR and ENARSI preparation. The following nine domains organize the technologies used to solve the company's problems.

| Domain | Technologies |
| --- | --- |
| Layer 2 Switching | VLANs, 802.1Q, DTP, VTP, LACP, PAgP, static EtherChannel, STP, RSTP, MST, PortFast, BPDU Guard, Root Guard, Loop Guard |
| Network High Availability | LACP system/port priority, maximum bundle, minimum links, hot standby, HSRP, VRRP and failover measurement |
| Advanced Routing | OSPFv2/v3, EIGRP, iBGP/eBGP, BFD, redistribution, route maps, filtering, summarization and PBR |
| Network Virtualization & WAN | VRF-Lite, GRE, DMVPN, IPsec, MPLS, VXLAN, SD-WAN and SD-Access |
| Infrastructure Security | IPv4/IPv6 ACLs, AAA, TACACS+, RADIUS, CoPP, uRPF, DHCP Snooping, DAI and Port Security |
| Network Services | Static/dynamic NAT, PAT, DHCP/relay, NTP, PTP, IGMP, PIM, RPF and multicast |
| Network Monitoring & Assurance | SNMP, Syslog, NetFlow/IPFIX, IP SLA, tracking and telemetry |
| Network Automation | Ansible, Python, REST APIs, NETCONF, RESTCONF, backups and configuration validation |
| Enterprise Network Design | Requirements, alternative designs, current/target architecture, CAPEX/OPEX/TCO, risk assessment and executive reporting |

Some technologies may require additional lab platforms or licensed images.

## Case documentation standard

Each incident or project will document:

1. Business problem and operational impact
2. Requirements and acceptance criteria
3. Current architecture and root-cause analysis
4. Alternative solutions and design rationale
5. Implementation and relevant configurations
6. Change plan and rollback procedure where applicable
7. Testing, troubleshooting and validation evidence
8. Measured technical results and limitations
9. Intended or demonstrated business impact

No unmeasured metrics will be presented as achieved results. Sanitized CLI outputs, screenshots, topology files and configurations will be added as cases are completed.

## Lab environment

- Cisco Modeling Labs (CML)
- Cisco IOSvL2 and other suitable virtual network devices
- Additional tools and platforms as required by the scenario

## Related portfolio

Firewall and cloud security projects are maintained separately in [Network-Security](https://github.com/IlkerOlcum/Network-Security).
