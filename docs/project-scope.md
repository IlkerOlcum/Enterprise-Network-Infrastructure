# Project scope and documentation standard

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


[Return to enterprise project](../README.md)
