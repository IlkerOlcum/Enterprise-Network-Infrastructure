# Lab 01 — Resolving Uplink Traffic Imbalance

**Environment:** Cisco Modeling Labs (CML) | Nordbridge Logistics (simulated enterprise)

## Business Problem

Despite having three physical links in an LACP EtherChannel, 99.80% of the observed packets were concentrated on Gi0/1. This traffic imbalance left the other links largely unused during the test.

![Before: traffic concentrated on Gi0/1](evidence/03-before-same-destination-mac.png)

The baseline above used `dst-mac`. Switching to `src-dst-ip` also failed to spread traffic in the subsequent test. The configuration below was recreated after testing to illustrate that unsuccessful attempt.

![Recreated configuration of unsuccessful src-dst-ip test](evidence/06-src-dst-ip-recreated.png)

## Solution

Evaluated the EtherChannel load-balancing configuration and tested `src-dst-ip` and `dst-ip`. Neither improved distribution in this lab. Reconfigured the hashing method to `dst-mac` and introduced distinct destination MAC addresses, enabling traffic to spread across the three member links.

![Verified final EtherChannel load-balancing configuration](evidence/04-final-dst-mac.png)

## Result

Verified the packet distribution using interface counters on the receiving switch. All three links carried traffic, with 101, 102 and 103 packets respectively. The busiest link's share decreased from **99.80% to 33.66%**.

![After: traffic distributed across all three links](evidence/05-after-diverse-destination-macs.png)

The result demonstrates improved packet distribution in the lab. Different traffic workloads were used; throughput and production performance were not measured.

[Return to enterprise project](../README.md)
