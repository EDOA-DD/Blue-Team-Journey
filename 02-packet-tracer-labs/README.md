# Cisco Packet Tracer Labs

Hands-on network engineering and Layer 2/Layer 3 security labs built and verified in **Cisco Packet Tracer**. Each lab directory contains the `.pkt` topology file, CLI verification screenshots, and technical documentation covering design decisions, protocols, and troubleshooting outcomes.

## Lab Index

| # | Lab Directory | Core Topics & Protocols | Status |
| :--- | :--- | :--- | :--- |
| 01 | **[VLSM & VLAN Design](01-vlsm-vlan-design/)** | Variable Length Subnet Masking (VLSM), subnet allocation, VLAN segmentation | Completed |
| 02 | **[Static Routes](02-static-routes/)** | IPv4 static routing, next-hop & exit-interface configuration, end-to-end reachability | Completed |
| 03 | **[Troubleshooting Static Routes](03-troubleshooting-static-routes/)** | Routing table analysis, missing/misconfigured static routes, asymmetric routing fixes | Completed |
| 04 | **[VLSM & Static Routes](04-vlsm-static-routes/)** | Combined VLSM addressing architecture and multi-router static routing | Completed |
| 05 | **[VLANs Part 1 (Access Ports & Dedicated Router Links)](05-vlans-part1-lab/)** | Access port assignment, VLAN isolation, inter-VLAN routing via dedicated physical router interfaces | Completed |
| 06 | **[VLANs Part 2 (802.1Q Trunking & Router-on-a-Stick)](06-vlans-part2-trunking-roas/)** | IEEE 802.1Q trunking, custom native VLAN (`VLAN 1001`), Router-on-a-Stick (ROAS) subinterfaces | Completed |
| 07 | **[Multilayer Switch (Layer 3 Routing via SVIs)](07-layer3-switch-lab/)** | Switch Virtual Interfaces (SVIs), `ip routing`, routed `/30` uplinks (`no switchport`) | Completed |
| 08 | **[Spanning Tree Protocol (PVST+ Tuning, PortFast & BPDU Guard)](08-stp-lab/)** | Per-VLAN STP Root Bridge tuning, path cost manipulation, PortFast, BPDU Guard (`err-disabled` protection) | Completed |
| 09 | **[Rapid Spanning Tree Protocol (RSTP)](09-rapid-stp-lab/)** | IEEE 802.1w Root Bridge election, RSTP port roles (`Root`, `Designated`, `Alternate`), hub/shared segments, `point-to-point` vs. `shared` link types | Completed |
| 10 | **[EtherChannel (LACP, PAgP & Layer 3 Static)](10-etherchannel-lab/)** | Layer 2 LACP & PAgP trunk aggregation, Layer 3 static `Port-channel`, inter-subnet routing, `src-dst-ip` load balancing | Completed |

## Standard Lab Structure

Each lab folder follows a consistent layout for reproducibility:
- `*.pkt` — Complete Cisco Packet Tracer simulation file
- `README.md` — Objective, topology diagram, addressing/protocol summary, verification outputs, and technical takeaways
- `screenshots/` — CLI and topology verification captures (`topology.png` and command outputs)