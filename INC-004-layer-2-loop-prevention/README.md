# Lab 04 — Layer 2 Loop Prevention and Multi-Region MST

**Environment:** Cisco Modeling Labs (CML) | Nordbridge Logistics (simulated enterprise)  
**Status:** In progress — configuration and validation are ongoing.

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
- DTP disabled on static trunk interfaces.
- Native VLAN 999 configuration in progress.

Example intended configuration for the SW1–SW3 link:

```cisco
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 1-100
 switchport nonegotiate
 switchport trunk native vlan 999
```

Configuration verification output is not yet attached.

## Validation plan

| Test | Evidence required | Result |
| --- | --- | --- |
| Static trunk and required VLANs | `show interfaces trunk` | Pending |
| MST region and instance mappings | `show spanning-tree mst configuration` | Pending |
| CIST and MSTI root elections | `show spanning-tree mst` | Pending |
| Boundary and redundant port roles | `show spanning-tree mst` and interface details | Pending |
| Redundant-link failure and recovery | Before/after port states and connectivity tests | Pending |

## Business impact

Expected benefit: improved Layer 2 reliability and controlled traffic forwarding across regional links. No measured availability, convergence time or connectivity outcome is claimed until the lab evidence is recorded.

[Return to enterprise project](../README.md)
