# CCNA 200-301 – Study Notes & Domain Progress

Structured theoretical notes, protocol summaries, and subnetting references aligned with the Cisco Certified Network Associate (CCNA 200-301) curriculum.

## Domain Progress Matrix

| Exam Domain | Core Topics | Status | Practical Verification |
| :--- | :--- | :--- | :--- |
| **1. Network Fundamentals** | OSI/TCP-IP models, cabling, IPv4 addressing, VLSM subnetting | Completed | [Lab 01](../02-packet-tracer-labs/01-vlsm-subnetting-lab/) |
| **2. Network Access** | VLANs, 802.1Q trunking, native VLANs, DTP, STP, EtherChannel | In Progress | [Lab 05](../02-packet-tracer-labs/05-vlans-part1-lab/), [Lab 06](../02-packet-tracer-labs/06-vlans-part2-lab/) |
| **3. IP Connectivity** | Static routing, administrative distance, Router-on-a-Stick, Layer 3 switching (SVIs), OSPF | In Progress | [Lab 03](../02-packet-tracer-labs/03-troubleshooting-static-routes/), [Lab 04](../02-packet-tracer-labs/04-vlsm-static-routes-lab/), [Lab 07](../02-packet-tracer-labs/07-layer3-switch-lab/) |
| **4. IP Services** | DHCP, DNS, NAT/PAT, NTP, SNMP, Syslog | Planned | - |
| **5. Security Fundamentals** | Port security, DHCP snooping, DAI, ACLs, AAA | Planned | - |
| **6. Automation & Programmability** | REST APIs, JSON, SDN, Ansible/Puppet/Chef overview | Planned | - |

## Core CLI Verification Cheatsheet

| Command | Mode | Purpose |
| :--- | :--- | :--- |
| `show ip interface brief` | Privileged EXEC | Verify interface IP addresses, Layer 1 status, and Layer 2 protocol state |
| `show ip route` | Privileged EXEC | Inspect active routing table, connected networks (`C`), static routes (`S`), and default gateway |
| `show vlan brief` | Privileged EXEC | Verify VLAN database and access port assignments |
| `show interfaces trunk` | Privileged EXEC | Confirm active 802.1Q trunk links, native VLANs, and allowed VLAN lists |
| `show running-config` | Privileged EXEC | Audit active device configuration in RAM |