# VLANs (Part 1) – Access Ports and Multi-Link Inter-VLAN Routing Lab

## Objective
Configure three separate VLANs (Engineering, HR, and Sales) on a Layer 2 switch (`SW1`) using `/26` subnets and enable inter-VLAN connectivity between all PCs using router `R1`.

## Topology
![Topology](screenshots/topology.png)

## Configuration
| Device | Interface | VLAN | IP Address | Subnet Mask | Notes / Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R1 | G0/0 | VLAN 10 (Engineering) | 10.0.0.62 | 255.255.255.192 | VLAN 10 gateway (last usable, /26) |
| R1 | G0/1 | VLAN 20 (HR) | 10.0.0.126 | 255.255.255.192 | VLAN 20 gateway (last usable, /26) |
| R1 | G0/2 | VLAN 30 (Sales) | 10.0.0.190 | 255.255.255.192 | VLAN 30 gateway (last usable, /26) |
| SW1 | F3/1, F4/1, G0/1 | VLAN 10 (Engineering) | - | - | Access ports (`PC1`, `PC2`, and `R1 G0/0`) |
| SW1 | F5/1, F6/1, G1/1 | VLAN 20 (HR) | - | - | Access ports (`PC3`, `PC4`, and `R1 G0/1`) |
| SW1 | F7/1, F8/1, G2/1 | VLAN 30 (Sales) | - | - | Access ports (`PC5`, `PC6`, and `R1 G0/2`) |
| PC1 | NIC | VLAN 10 | 10.0.0.1 | 255.255.255.192 | Gateway: `10.0.0.62` |
| PC2 | NIC | VLAN 10 | 10.0.0.2 | 255.255.255.192 | Gateway: `10.0.0.62` |
| PC3 | NIC | VLAN 20 | 10.0.0.65 | 255.255.255.192 | Gateway: `10.0.0.126` |
| PC4 | NIC | VLAN 20 | 10.0.0.66 | 255.255.255.192 | Gateway: `10.0.0.126` |
| PC5 | NIC | VLAN 30 | 10.0.0.129 | 255.255.255.192 | Gateway: `10.0.0.190` |
| PC6 | NIC | VLAN 30 | 10.0.0.130 | 255.255.255.192 | Gateway: `10.0.0.190` |

## Verification
- VLAN assignment check (`show vlan brief`):
![VLAN Table](screenshots/show-vlan-brief.png)

- Inter-VLAN connectivity check (`ping`):
![Ping Result](screenshots/ping-result.png)

## What I learned
- How to create and name VLANs on a Cisco switch and assign host and router links to access ports (`switchport mode access`, `switchport access vlan <id>`).
- How each VLAN acts as a separate broadcast domain and requires a Layer 3 router interface (default gateway) to communicate with other VLANs.
- Why using one physical router port per VLAN does not scale well compared to 802.1Q trunking (Router-on-a-Stick).

## Files
- `vlans-part1-lab.pkt`: Cisco Packet Tracer lab file
- `screenshots/`: Verification screenshots (`topology.png`, `show-vlan-brief.png`, `ping-result.png`)