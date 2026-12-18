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
| INC-001 | A failed warehouse uplink interrupts access to the order management system. | LACP EtherChannel and redundant links | Active/standby selection and traffic distribution demonstrated; traffic failover testing pending |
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

### Implementation & Validation

#### 1. Establishing LACP EtherChannel

Configured LACP between two switches using four physical links and verified successful aggregation.

```cisco
show etherchannel summary
```

**Evidence:** Screenshot of all four member ports in the bundled (P) state — pending upload.

#### 2. Identifying the Controlling Switch

Compared LACP system IDs to identify which switch controls active and standby link selection. The lower system priority wins; if priorities are equal, the lower system MAC address determines the controlling switch.

```cisco
show lacp sys-id
```

**Evidence:** CLI screenshots showing system priority and MAC address on both switches — pending upload.

#### 3. Configuring Link Priorities

Configured LACP port priorities to determine which physical interfaces should be preferred for active membership. A lower numerical port priority indicates a higher preference.

```cisco
lacp port-priority <priority>
show lacp internal
```

**Evidence:** CLI screenshot showing member port priorities — pending upload.

#### 4. Implementing Active and Standby Links

Limited the EtherChannel to two active interfaces, leaving two additional interfaces in hot-standby mode.

```cisco
interface Port-channel1
 lacp max-bundle 2
```

Verified the operational state:

```text
1  Po1(SU)  LACP  Gi0/0(P)  Gi0/1(P)  Gi0/2(H)  Gi0/3(H)
```

**Evidence:** Two bundled (P) and two hot-standby (H) members confirmed by CLI output. Screenshot — pending upload.

#### 5. Simulating a Physical Link Failure

Simulate an active link failure and verify that a standby interface takes over while the Port-channel remains operational.

**Evidence:** Before-and-after CLI outputs — pending validation and upload.

#### 6. Measuring Network Availability

- Packet loss
- Failover time
- Service continuity
- Link recovery

**Evidence:** Continuous ping tests and measured recovery results — pending testing and upload.

#### 7. Business Impact

The intended benefit is to reduce operational disruption caused by individual uplink failures and improve warehouse network availability. The verified active/standby link selection supports this design objective; the actual service continuity and recovery performance will be assessed using the pending traffic tests. Device-level failures require additional resilience beyond link aggregation.

### 8. EtherChannel Load Balancing — Lab 01

Investigated concentrated member-link traffic and demonstrated a more balanced packet distribution across three LACP links by introducing distinct destination MAC addresses while retaining `dst-mac` hashing. The busiest member's observed packet share decreased from 99.80% to 33.66%. The runs used different traffic volumes and destinations; this is a distribution demonstration, not a throughput or failover benchmark.

[Read the complete lab, measured results, troubleshooting steps and five CLI screenshots](cases/INC-001/etherchannel-load-balancing/README.md).

## Technical coverage

The following nine technical domains address Nordbridge Logistics' infrastructure challenges and business requirements.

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
