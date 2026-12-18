# Enterprise Network Infrastructure

A hands-on enterprise networking portfolio focused on solving business problems through reliable network design, implementation, troubleshooting, and validation.

All projects are simulated lab environments, not production deployments. Work is developed in Cisco Modeling Labs (CML) alongside CCNP Enterprise (ENCOR and ENARSI) preparation.

## Portfolio roadmap

### 1. Layer 2 Switching

**Business objective:** Reliable VLAN connectivity and loop-free switching.

- VLANs, 802.1Q trunking, DTP and VTP
- EtherChannel: LACP, PAgP and static aggregation
- STP, RSTP, MST and protection mechanisms

**Status:** DTP timeout and LACP configuration tested; further troubleshooting labs and documentation in progress.

### 2. Network High Availability

**Business objective:** Reduce service disruption caused by link and gateway failures.

- Link redundancy, LACP system and port priorities
- LACP maximum bundle, hot standby and minimum links
- HSRP and VRRP
- Failover testing and service continuity measurement

**Status:** LACP active/standby selection verified on IOSvL2. Traffic failover measurement pending; minimum links covered theoretically.

### 3. Advanced Routing

**Business objective:** Reliable reachability, scalable routing and controlled path selection.

- OSPFv2 and OSPFv3
- EIGRP
- BGP (iBGP and eBGP)
- Route redistribution, filtering and summarization
- Route maps and policy-based routing (PBR)

**Status:** Planned.

### 4. Network Virtualization & WAN

**Business objective:** Secure, scalable connectivity and network segmentation across locations.

- VRF and VRF-Lite
- GRE, DMVPN and MPLS
- VXLAN
- SD-WAN and SD-Access

**Status:** Planned; some technologies may require additional lab platforms.

### 5. Infrastructure Security

**Business objective:** Restrict unauthorized access and protect network infrastructure.

- IPv4 and IPv6 ACLs
- AAA, RADIUS and TACACS+
- Control Plane Policing (CoPP)
- Unicast Reverse Path Forwarding (uRPF)
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Port Security

**Status:** Planned.

### 6. Network Services

**Business objective:** Deliver reliable addressing, time synchronization and network services.

- NAT and PAT
- DHCP and DHCP relay
- NTP and PTP
- Multicast: IGMP, PIM and RPF

**Status:** Planned.

### 7. Network Monitoring & Assurance

**Business objective:** Improve operational visibility and identify connectivity or performance problems.

- SNMP
- Syslog
- NetFlow and IPFIX
- IP SLA and tracking
- Network telemetry

**Status:** Planned.

### 8. Network Automation

**Business objective:** Reduce repetitive manual work and improve configuration consistency.

- Ansible
- Python
- REST APIs
- NETCONF and RESTCONF
- Configuration backups, deployment and validation

**Status:** Planned.

### 9. Enterprise Network Design

**Business objective:** Translate business requirements into a resilient, secure and cost-conscious enterprise architecture.

- Integrated enterprise network projects
- Business requirements and design alternatives
- Current-state and target-state architecture
- Cost and risk analysis (CAPEX, OPEX and TCO)
- Performance, reliability and security validation
- Executive summary and business impact

**Status:** Planned.

## Project documentation standard

Each project will include:

- Business problem and requirements
- Network architecture and design decisions
- Implementation and relevant configurations
- Test scenarios and troubleshooting workflow
- Validation evidence and measured results
- Business impact and limitations

Only observed test results will be reported. Unmeasured outcomes will be marked as pending, and business benefits will be identified as intended or demonstrated in the lab.

## Related portfolio

FortiGate, Palo Alto and Cisco FTD firewall and cloud security projects are maintained separately in [Network-Security](https://github.com/IlkerOlcum/Network-Security).
