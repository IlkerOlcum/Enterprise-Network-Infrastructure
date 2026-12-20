# Lab 03 — Restoring Department Network Connectivity

**Environment:** Cisco Modeling Labs (CML) | Nordbridge Logistics (simulated enterprise)

## Incident 1 — Department-wide connectivity failure

### Business Problem

Following a simulated switch configuration change, neither the IT department (VLAN 10) nor the Finance department (VLAN 20) could communicate across the inter-switch link. Both test destinations returned 0/5 successful ping replies.

![Failed connectivity in both department VLANs](evidence/01-department-connectivity-failure.png)

DTP troubleshooting revealed that both ends were configured as dynamic auto. No trunk was negotiated; the interface remained in access mode.

![DTP state showing ACCESS/AUTO/ACCESS](evidence/02-dtp-negotiation-failure.png)

### Solution

Changed one end to dynamic desirable while leaving the other in dynamic auto. This initiated negotiation and established the 802.1Q trunk.

### Result

The DTP state changed to TRUNK/DESIRABLE/TRUNK, confirming successful trunk negotiation.

![Restored 802.1Q trunk negotiation](evidence/03-dtp-negotiation-restored.png)

## Incident 2 — Finance VLAN connectivity failure

### Business Problem

The trunk was operational, but Finance could not communicate across it because VLAN 20 was excluded from the allowed VLAN list on S1. IT remained reachable (4/5 replies), while Finance returned 0/5.

![Selective Finance connectivity failure](evidence/04-finance-vlan-connectivity-failure.png)

### Solution

Restored VLAN 20 to the allowed list without removing the existing VLANs.

![Adding VLAN 20 to the trunk allowed list](evidence/06-allow-vlan-20.png)

### Result

Connectivity was restored to both departments. The final ping test recorded 5/5 successful replies for IT and 4/5 for Finance.

![Restored IT and Finance connectivity](evidence/05-finance-vlan-connectivity-restored.png)

**Business outcome:** Restored inter-switch reachability for both departments in the simulated warehouse network. The screenshots verify trunk state and ICMP reachability; application availability and sustained packet loss were not measured.

[Return to enterprise project](../README.md)
