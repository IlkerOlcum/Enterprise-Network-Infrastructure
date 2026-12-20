# Supporting exercise — Multi-Region MST

**Environment:** Cisco Modeling Labs (CML) | Nordbridge Logistics (simulated enterprise)  
**Status:** Supporting study exercise; selected observations verified, full failover testing pending.

## Business problem

In the simulated logistics network, redundant Layer 2 links must remain usable without creating forwarding loops or unnecessary disruption to warehouse operations. Different switch regions support different VLAN ranges; a consistent spanning-tree design is required across region boundaries.

## Requirements

- Preserve redundant physical paths while preventing Layer 2 forwarding loops.
- Permit only the required VLANs on inter-switch trunks.
- Use static 802.1Q trunks with DTP explicitly disabled and VLAN 999 as a consistent unused native VLAN.
- Configure and validate MST regional membership, instance mappings and root elections.
- Record port states and test recovery after a redundant link fails.

## Lab topology

The current five-switch CML exercise uses SW1, SW3, SW4, SW5 and SW6. SW2 is omitted from the original exercise to fit the five-node lab limit.

| MST region | Switches | Required service VLANs |
| --- | --- | --- |
| Region12 | SW1 | 1–100 |
| Region34 | SW3, SW4 | 1–150 |
| Region56 | SW5, SW6 | 51–150 |

| Inter-switch link | Allowed service VLANs |
| --- | --- |
| SW1 Gi0/1 — SW3 Gi0/1 | 1–100 |
| SW3 Gi0/0 — SW4 Gi0/0 | 1–150 |
| SW3 Gi0/2 — SW5 Gi0/1 | 51–150 |
| SW4 Gi0/1 — SW6 Gi0/1 | 51–150 |
| SW5 Gi0/0 — SW6 Gi0/0 | 51–150 |

## Implementation log

### Step 1 — VLAN and trunk preparation

- Required service VLANs created on each switch (VLAN 1 exists by default).
- Static inter-switch trunks and restricted allowed VLAN ranges configured, as reported during the exercise.
- Explicit DTP disablement was required; a dynamic-mode conflict was observed on SW5 and the operational state was not fully verified.
- Native VLAN 999 was configured and verified on SW6 trunks.

Example intended configuration for the SW1–SW3 link:

```cisco
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 1-100
 switchport nonegotiate
 switchport trunk native vlan 999
```

#### SW6 trunk misconfiguration — observed and corrected

Initial `show interfaces trunk` output showed only Gi0/1 as trunking, in dynamic auto mode with negotiated 802.1Q encapsulation, native VLAN 999 and allowed VLANs 1–4094. Gi0/0 was absent from the trunk table. The output did not match the design requirement for two static trunks restricted to VLANs 51–150.

Configured both SW6 uplink interfaces as static trunks with explicit dot1q encapsulation, restricted allowed VLANs and native VLAN 999. DTP disablement was included in the corrective configuration instructions; its actual operational state requires a separate check.

The follow-up `show interfaces trunk` output confirmed the following (transcribed from the lab screenshots):

| Interface | Mode before → after | Status before → after | Allowed VLANs before → after | Native VLAN after |
| --- | --- | --- | --- | --- |
| Gi0/0 | Not listed → on | Not listed → trunking | Not listed → 51–150 | 999 |
| Gi0/1 | auto → on | trunking → trunking | 1–4094 → 51–150 | 999 |

**Observed result:** Both SW6 uplinks now appear as static 802.1Q trunks carrying only the intended service VLANs. End-to-end VLAN reachability, DTP state and MST convergence are not yet verified.

## Validation plan

| Test | Evidence required | Result |
| --- | --- | --- |
| Static trunk and required VLANs | `show interfaces trunk` | SW6 verified; remaining switches pending |
| MST region and instance mappings | `show spanning-tree mst configuration` | Pending |
| CIST and MSTI root elections | `show spanning-tree mst` | Pending |
| Boundary and redundant port roles | `show spanning-tree mst` and interface details | Pending |
| Redundant-link failure and recovery | Before/after port states and connectivity tests | Pending |

## Business impact

Expected benefit: improved Layer 2 reliability and controlled traffic forwarding across regional links. No measured availability, convergence time or connectivity outcome is claimed until the lab evidence is recorded.

## Additional verified observations

SW3 displayed Region34 (revision 1), MSTI 1 mapped to VLANs 1–75 and MSTI 2 to VLANs 76–150. Its MSTI 1 root was local and MSTI 2 root was SW4 (priority 4098). MST0 displayed CIST root priority 0 (SW5), regional root priority 4096 (SW4), and root port Gi0/0. SW3 Gi0/2 appeared as alternate/blocking in the instance output. Redundant-link recovery and full end-to-end reachability were not tested in this exercise.

[Return to lab 04 incident](README.md)
