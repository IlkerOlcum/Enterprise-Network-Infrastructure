# Lab 02 — Uplink Failover Failure

**Status: In progress — draft lab notes; traffic failover not yet verified.**

### Business problem

Nordbridge Logistics requires at least two active uplinks to support critical warehouse applications. In the simulated incident, one active link failed and a standby link did not automatically take over. The network continued operating with only one active uplink, below the required capacity and redundancy level.

### Requirements and solution

- Maintain two active links and two hot-standby links under normal conditions.
- Automatically activate a standby link when an active link fails.
- Take the Port-channel down when fewer than two links can remain active.
- Investigate LACP system priority, port priority, maximum bundle and minimum links; reproduce the failure, identify its cause and validate the fix.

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

Reproduce the failed standby takeover. Identify and correct the cause, then simulate an active link failure again and verify standby takeover. Also verify the Port-channel goes down if fewer than two links can remain active.

**Evidence:** Before-and-after CLI outputs — pending validation and upload.

#### 6. Measuring Network Availability

- Packet loss
- Failover time
- Service continuity
- Link recovery

**Evidence:** Continuous ping tests and measured recovery results — pending testing and upload.

#### 7. Business Impact

The intended benefit is to reduce operational disruption caused by individual uplink failures and improve warehouse network availability. The verified active/standby link selection supports this design objective; the actual service continuity and recovery performance will be assessed using the pending traffic tests. Device-level failures require additional resilience beyond link aggregation.


[Return to enterprise project](../../../README.md)
