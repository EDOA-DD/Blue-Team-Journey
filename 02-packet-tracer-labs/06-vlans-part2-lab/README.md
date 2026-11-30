# VLANs (Part 2) – 802.1Q Trunking and Router-on-a-Stick Lab

## Objective
Configure access ports across two switches (`SW1` and `SW2`), establish an 802.1Q trunk link between `SW1` and `SW2` using **VLAN 1001** as a custom unused native VLAN with allowed VLAN filtering, and configure Router-on-a-Stick subinterfaces on `R1` (`G0/0`) to enable inter-VLAN routing across all PCs.

## Topology
![Topology](screenshots/topology.png)

## Configuration
| Device | Interface | VLAN / Mode | IP Address | Subnet Mask | Notes / Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R1 | G0/0 | Physical Trunk Parent | - | - | Enabled (`no shutdown`) for subinterfaces |
| R1 | G0/0.10 | VLAN 10 (dot1Q) | 10.0.0.62 | 255.255.255.192 | VLAN 10 gateway (last usable, /26) |
| R1 | G0/0.20 | VLAN 20 (dot1Q) | 10.0.0.126 | 255.255.255.192 | VLAN 20 gateway (last usable, /26) |
| R1 | G0/0.30 | VLAN 30 (dot1Q) | 10.0.0.190 | 255.255.255.192 | VLAN 30 gateway (last usable, /26) |
| SW1 | G0/1 | Trunk (802.1Q) | - | - | Link to `SW2 G0/1` (Native VLAN: 1001, allowed: 10, 30) |
| SW1 | F0/1, F0/2 | VLAN 10 (Access) | - | - | Connected to `PC1` (`.1`) and `PC2` (`.2`) |
| SW1 | F0/3, F0/4 | VLAN 30 (Access) | - | - | Connected to `PC3` (`.129`) and `PC4` (`.130`) |
| SW2 | G0/1 | Trunk (802.1Q) | - | - | Link to `SW1 G0/1` (Native VLAN: 1001, allowed: 10, 30) |
| SW2 | G0/2 | Trunk (802.1Q) | - | - | Link to `R1 G0/0` (Router-on-a-Stick, VLANs 10, 20, 30) |
| SW2 | F0/1 | VLAN 20 (Access) | - | - | Connected to `PC5` (`.65`) |
| SW2 | F0/2, F0/3 | VLAN 10 (Access) | - | - | Connected to `PC6` (`.4`) and `PC7` (`.3`) |l 
| PC1 / PC2 | NIC | VLAN 10 | 10.0.0.1 / 10.0.0.2 | 255.255.255.192 | Gateway: `10.0.0.62` |
| PC6 / PC7 | NIC | VLAN 10 | 10.0.0.4 / 10.0.0.3 | 255.255.255.192 | Gateway: `10.0.0.62` |
| PC5 | NIC | VLAN 20 | 10.0.0.65 | 255.255.255.192 | Gateway: `10.0.0.126` |
| PC3 / PC4 | NIC | VLAN 30 | 10.0.0.129 / 10.0.0.130 | 255.255.255.192 | Gateway: `10.0.0.190` |

## Verification
- Trunk status, native VLAN (1001), and allowed VLANs (`show interfaces trunk`):
![Trunk Verification](screenshots/show-interfaces-trunk.png)

- Router subinterfaces check (`show ip interface brief`):
![Router Subinterfaces](screenshots/show-ip-interface-brief.png)

- End-to-end inter-VLAN connectivity check (`ping`):
![Ping Result](screenshots/ping-result.png)

## What I learned
- How to configure 802.1Q trunk links (`switchport mode trunk`), change the native VLAN from the default VLAN 1 to an unused VLAN (**VLAN 1001**) to mitigate VLAN hopping risks, and restrict traffic with `switchport trunk allowed vlan`.
- Why all active VLANs (plus the native VLAN 1001) must exist in the VLAN database of each switch along the trunk path to prevent native VLAN mismatch warnings.
- How Router-on-a-Stick uses 802.1Q subinterfaces (`encapsulation dot1Q <vlan-id>`) on a single physical router port to route traffic between multiple VLANs.

## Files
- `vlans-part2-lab.pkt`: Cisco Packet Tracer lab file
- `screenshots/`: Verification screenshots (`topology.png`, `show-interfaces-trunk.png`, `show-ip-interface-brief.png`, `ping-result.png`)