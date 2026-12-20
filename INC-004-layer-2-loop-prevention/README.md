# Lab 04 — Restoring Warehouse Connectivity After a PVST Simulation Failure

**Environment:** Cisco Modeling Labs (CML) | Nordbridge Logistics (simulated enterprise)  
**Status:** Completed — VLAN 120 reachability restored in the focused incident lab.

## Business problem

Following a simulated switch maintenance change, the warehouse network (VLAN 120) can no longer reach a peer in the same VLAN. The physical trunk is still connected, but traffic is blocked at the boundary between the MST and Rapid-PVST+ domains. The scenario represents a potential interruption to warehouse applications, not a measured production outage.

## Requirements

- Identify why the existing inter-switch link is not forwarding user traffic.
- Restore VLAN 120 connectivity without bypassing spanning-tree protections or moving the CIST root.
- Verify recovery with CLI evidence and an end-to-end ICMP test.

## Incident topology

The incident was reproduced in a focused two-switch configuration using SW3 and SW5 from the earlier five-switch exercise. Only the direct inter-switch path is in scope for the ICMP test.

```mermaid
flowchart LR
  A["SW3 · MST<br/>CIST priority 8192<br/>VLAN 120: 192.168.120.3"] ---|"Gi0/2 ↔ Gi0/1<br/>802.1Q · VLANs 1, 120"| B["SW5 · Rapid-PVST+<br/>VLAN 120: 192.168.120.5"]
```

## 1. Incident assessment

A ping from SW3 to SW5 returned zero successful responses out of five. This establishes the observed connectivity failure.

![VLAN 120 ICMP failure — 0/5 replies](evidence/01-connectivity-failure.png)

## 2. Troubleshooting and root cause

`show spanning-tree inconsistentports` on SW3 identified one inconsistent port: Gi0/2, in MST0, marked **PVST Sim. Inconsistent**.

![MST0 boundary port in PVST simulation inconsistent state](evidence/02-pvst-inconsistent-port.png)

On SW5, `show spanning-tree vlan 120` showed that SW5 considered itself the VLAN 120 root with effective bridge priority **4216** (configured priority 4096 + VLAN ID 120). This was superior to the MST CIST root priority of 8192 on SW3, while the PVST VLAN 1 priority remained 24576 (configured value).

![SW5 claiming VLAN 120 root with priority 4216](evidence/03-vlan120-root-cause.png)

MST uses VLAN 1 information from the adjacent PVST domain for CIST root selection. The per-VLAN BPDU for VLAN 120 contradicted the expected designated boundary role. PVST simulation therefore blocked the MST boundary port to prevent inconsistent Layer 2 forwarding decisions. The CIST root did not need to be changed.

## 3. Corrective action

Restored the intended VLAN 120 bridge priority on SW5, making it numerically higher than the MST CIST root priority.

```cisco
spanning-tree vlan 120 priority 24576
```

![Corrective priority configuration on SW5](evidence/04-correct-priority.webp)

The spanning-tree safety mechanism was retained; no BPDU filtering, STP disablement or forced forwarding was used.

## 4. Validation and measured results

SW3 reported `%SPANTREE-2-PVSTSIM_OK`, confirming that the inconsistency was cleared on Gi0/2. Two subsequent ping attempts still returned 0/5 while recovery was ongoing; the final test returned **5/5** successful replies with a reported round-trip time of **2/2/4 ms (min/avg/max)**.

![Inconsistency cleared and VLAN 120 connectivity restored — 5/5 replies](evidence/05-connectivity-restored.png)

| Metric | During incident | After correction |
| --- | --- | --- |
| ICMP success | 0/5 (0%) | 5/5 (100%) |
| PVST simulation | Inconsistent on SW3 Gi0/2 | Cleared in system log |
| ICMP RTT (min/avg/max) | No successful replies | 2/2/4 ms |

Exact recovery time was not measured. The final ping is a limited reachability test; it does not demonstrate long-term packet loss, actual application availability or production SLA compliance.

## Business outcome and prevention

Restored Layer 2 reachability for the simulated warehouse VLAN while preserving spanning-tree protection. For future changes, maintain an agreed root bridge policy across MST/PVST boundaries and verify per-VLAN priorities, boundary states and reachability before closing a maintenance window.

**Reference:** [Cisco — PVST Simulation on MST Switches](https://www.cisco.com/c/en/us/support/docs/lan-switching/multiple-instance-stp-mistp-8021s/116464-configure-pvst-00.html).

[Related multi-region MST exercise (separate study notes)](multi-region-mst-notes.md) · [Return to enterprise project](../README.md)
