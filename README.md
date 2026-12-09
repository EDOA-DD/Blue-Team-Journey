# Blue Team Journey

Hands-on Cisco CCNA networking labs, protocol analysis, and technical English documentation.

## Repository Structure

| Directory | Focus Area | Status |
| :--- | :--- | :--- |
| [`01-ccna/`](01-ccna/) | CCNA theoretical notes, subnetting formulas, and protocol breakdowns | Active |
| [`02-packet-tracer-labs/`](02-packet-tracer-labs/) | Configured Cisco Packet Tracer topologies, IP addressing tables, and CLI verification outputs | Active (7 Labs Completed) |
| [`03-english/`](03-english/) | Technical networking vocabulary, CLI documentation syntax, and study notes | Active |

## Completed Packet Tracer Labs

1. **[VLSM & VLAN Design](02-packet-tracer-labs/01-vlsm-vlan-lab/)** — Subnet design, IP allocation, and initial VLAN segmentation.

2. **[Static Routes](02-packet-tracer-labs/02-static-routes-lab/)** — Manual IPv4 static routing configuration and next-hop verification.

3. **[Troubleshooting Static Routes](02-packet-tracer-labs/03-troubleshooting-static-routes-lab/)** — Routing table analysis (`show ip route`) and static route repair.

4. **[VLSM & Static Routes](02-packet-tracer-labs/04-vlsm-static-routes-lab/)** — End-to-end static routing across multiple variable-length subnets.

5. **[VLANs Part 1](02-packet-tracer-labs/05-vlans-part1-lab/)** — Access port assignment and dedicated router physical links.

6. **[VLANs Part 2](02-packet-tracer-labs/06-vlans-part2-lab/)** — 802.1Q trunking, custom native VLAN, and Router-on-a-Stick inter-VLAN routing.

7. **[Multilayer Switch (Layer 3)](02-packet-tracer-labs/07-layer3-switch-lab/)** — Inter-VLAN routing via Switch Virtual Interfaces (SVIs), routed `/30` uplink, and default routing.

8. **[Spanning Tree Protocol (PVST+)](02-packet-tracer-labs/08-stp-lab/)** — Per-VLAN Root Bridge election, path cost & port priority tuning, PortFast, and BPDU Guard.

9. **[Rapid Spanning Tree Protocol (RSTP)](02-packet-tracer-labs/09-rapid-stp-lab/)** — Root Bridge election, RSTP port roles, hub/shared segment behavior, and `point-to-point` vs `shared` link types.

10. **[EtherChannel (LACP, PAgP & Layer 3 Static)](02-packet-tracer-labs/10-etherchannel-lab/)** — LACP and PAgP Layer 2 trunks, Layer 3 static port-channel, inter-subnet routing, and `src-dst-ip` load balancing.

## Tools & Environment
- **Network Simulation:** Cisco Packet Tracer
- **Version Control:** Git & GitHub
- **Target Certification:** Cisco Certified Network Associate (CCNA 200-301)