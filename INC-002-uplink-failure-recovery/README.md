# Lab 02 — Uplink Failover Failure

**Environment:** Cisco Modeling Labs (CML) | Nordbridge Logistics (simulated enterprise)

## Business Problem

Nordbridge Logistics requires two active uplinks for critical warehouse applications. During a simulated link failure, the intended backup uplinks could not take over, leaving only one active link.

Gi0/2 and Gi0/3 were suspended rather than available as standby links.

![Unavailable backup uplinks](evidence/01-standby-links-unavailable.png)

After Gi0/0 was shut down, only Gi0/1 remained bundled.

![Failed uplink recovery](evidence/02-failed-uplink-recovery.png)

## Solution

Corrected the LACP negotiation configuration on the backup links (passive/passive to active/passive). Configured a maximum of two bundled members, establishing two active links and two hot-standby links.

![Restored active and hot-standby uplinks](evidence/03-active-and-hot-standby.png)

Inspected the LACP System ID and configured port priorities to influence member selection.

![LACP system ID](evidence/05-lacp-system-id.png)

![LACP port priority configuration](evidence/06-lacp-port-priority.png)

The priority output shows Gi0/2 and Gi0/3 set to 100, but still in hot-standby at the captured instant. A change in the preferred active members was not demonstrated.

## Result

Before the repeat failure test, the corrected bundle had two active and two hot-standby members.

![Operational active and standby member selection](evidence/04-member-selection-verification.png)

After disabling Gi0/0 and Gi0/2, Gi0/3 joined the bundle. Gi0/1 and Gi0/3 remained active, and Port-channel1 was operational (SU).

![Successful standby activation after uplink failures](evidence/07-successful-uplink-failover.png)

**Business outcome:** Restored the intended automatic backup-link activation in the lab. Two active links were present after the repeat failure test, compared with only one during the original failure.

The CLI evidence confirms member recovery and Port-channel status. Application continuity, packet loss and recovery time were not measured.

[Return to enterprise project](../README.md)
