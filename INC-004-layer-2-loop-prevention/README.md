# Lab 04 — Restoring Warehouse Connectivity After a PVST Simulation Failure

**Environment:** Cisco Modeling Labs (CML) | Nordbridge Logistics (simulated enterprise)

```mermaid
flowchart LR
  A["SW3 · MST<br/>CIST priority 8192<br/>VLAN 120: 192.168.120.3"] ---|"Gi0/2 ↔ Gi0/1<br/>802.1Q · VLANs 1, 120"| B["SW5 · Rapid-PVST+<br/>VLAN 120: 192.168.120.5"]
```

## Business Problem

After a configuration change, the warehouse network (VLAN 120) lost connectivity. The physical connection was active, but a spanning-tree inconsistency blocked network traffic. The initial ping test returned 0/5 successful replies.

![VLAN 120 connectivity failure](evidence/01-connectivity-failure.png)

The command `show spanning-tree inconsistentports` on SW3 identified a PVST simulation inconsistency on Gi0/2.

![PVST simulation inconsistency on SW3](evidence/02-pvst-inconsistent-port.png)

On SW5, `show spanning-tree vlan 120` showed that VLAN 120 had become root with an effective priority of 4216 (4096 + VLAN ID 120). This was lower than the MST CIST root priority of 8192 on SW3. As a result, MST received a superior BPDU for VLAN 120 and blocked the boundary port to prevent inconsistent forwarding.

![Incorrect VLAN 120 priority on SW5](evidence/03-vlan120-root-cause.png)

## Solution

Restored the VLAN 120 bridge priority on SW5 to 24576 so that it was higher than the CIST root priority. The CIST root and spanning-tree protections were preserved.

```cisco
spanning-tree vlan 120 priority 24576
```

![Corrected VLAN 120 priority](evidence/04-correct-priority.webp)

## Result

SW3 reported that the PVST simulation inconsistency was cleared on Gi0/2. Once the network recovered, the final ping test returned 5/5 successful replies.

![Restored connectivity after clearing the inconsistency](evidence/05-connectivity-restored.png)

| Metric | During incident | After correction |
| --- | --- | --- |
| ICMP success | 0/5 (0%) | 5/5 (100%) |
| PVST simulation | Inconsistent | Cleared |
| ICMP RTT (min/avg/max) | No replies | 2/2/4 ms |

**Business outcome:** Restored connectivity for the simulated warehouse VLAN while keeping spanning-tree loop protection enabled. Exact recovery time and application availability were not measured.

[Return to enterprise project](../README.md)
