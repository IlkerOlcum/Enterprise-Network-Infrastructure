# Lab 01 — EtherChannel Load Balancing

**Environment:** Cisco Modeling Labs (CML) | Nordbridge Logistics (simulated enterprise)

## Problem

Despite having three physical links in an LACP EtherChannel, 99.80% of the observed packets were concentrated on Gi0/1. This traffic imbalance left the other links largely unused during the test.

![Before: traffic concentrated on Gi0/1](evidence/03-before-same-destination-mac.png)

## Solution

Analyzed the EtherChannel hashing method and traffic characteristics. The initial traffic shared the same destination MAC address. Introduced distinct destination MAC addresses while retaining destination-MAC load balancing (`dst-mac`), allowing traffic to be distributed across the three member links.

## Result

Verified the packet distribution using interface counters on the receiving switch. All three links carried traffic, with 101, 102 and 103 packets respectively. The busiest link's share decreased from **99.80% to 33.66%**.

![After: traffic distributed across all three links](evidence/05-after-diverse-destination-macs.png)

The result demonstrates improved packet distribution in the lab. Different traffic workloads were used; throughput and production performance were not measured.

[Return to enterprise project](../../../README.md)
