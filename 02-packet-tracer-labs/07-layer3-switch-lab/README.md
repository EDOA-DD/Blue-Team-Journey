# Multilayer Switch (Layer 3) – Inter-VLAN Routing via SVIs Lab

## Objective
Migrate from a Router-on-a-Stick topology to Layer 3 switching on `SW2` (Cisco 3560-24PS) by configuring Switch Virtual Interfaces (SVIs) for VLANs 10, 20, and 30, establishing a routed point-to-point link (`10.0.0.192/30`) between `SW2` and `R1`, configuring a default route on `SW2`, and verifying inter-VLAN and Internet (`1.1.1.1`) reachability.

## Topology
![Topology](screenshots/topology.png)

## Configuration
| Device | Interface | VLAN / Mode | IP Address | Subnet Mask | Notes / Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R1 | G0/0 | Routed Port | 10.0.0.194 | 255.255.255.252 | Point-to-point link to `SW2 G1/0/2` (`/30`) |
| SW2 | G1/0/2 | Routed Port (`no switchport`) | 10.0.0.193 | 255.255.255.252 | Point-to-point link to `R1 G0/0` (`/30`) |
| SW2 | Vlan10 | SVI (Layer 3) | 10.0.0.62 | 255.255.255.192 | VLAN 10 default gateway (last usable, `/26`) |
| SW2 | Vlan20 | SVI (Layer 3) | 10.0.0.126 | 255.255.255.192 | VLAN 20 default gateway (last usable, `/26`) |
| SW2 | Vlan30 | SVI (Layer 3) | 10.0.0.190 | 255.255.255.192 | VLAN 30 default gateway (last usable, `/26`) |
| SW2 | G1/0/1 | Trunk (802.1Q) | - | - | Trunk link to `SW1 G0/1` |
| SW2 | G1/0/3 | VLAN 20 (Access) | - | - | Connected to `PC5` (`.65`) |
| SW2 | G1/0/4, G1/0/5 | VLAN 10 (Access) | - | - | Connected to `PC6` (`.4`) and `PC7` (`.3`) |
| SW1 | G0/1 | Trunk (802.1Q) | - | - | Trunk link to `SW2 G1/0/1` |
| SW1 | F0/1, F0/2 | VLAN 10 (Access) | - | - | Connected to `PC1` (`.1`) and `PC2` (`.2`) |
| SW1 | F0/3, F0/4 | VLAN 30 (Access) | - | - | Connected to `PC3` (`.129`) and `PC4` (`.130`) |
| PC1 / PC2 | NIC | VLAN 10 | 10.0.0.1 / 10.0.0.2 | 255.255.255.192 | Gateway: `10.0.0.62` |
| PC6 / PC7 | NIC | VLAN 10 | 10.0.0.4 / 10.0.0.3 | 255.255.255.192 | Gateway: `10.0.0.62` |
| PC5 | NIC | VLAN 20 | 10.0.0.65 | 255.255.255.192 | Gateway: `10.0.0.126` |
| PC3 / PC4 | NIC | VLAN 30 | 10.0.0.129 / 10.0.0.130 | 255.255.255.192 | Gateway: `10.0.0.190` |

## Verification
- SVI and routed port status (`show ip interface brief` on `SW2`):
![Interfaces Check](screenshots/show-ip-interface-brief.png)

- Multilayer switch routing table and default route (`show ip route` on `SW2`):
![Routing Table](screenshots/show-ip-route.png)

- Inter-VLAN and Internet (`1.1.1.1`) connectivity check (`ping`):
![Ping Result](screenshots/ping-result.png)

## What I learned
- How to enable Layer 3 routing on a Cisco multilayer switch using `ip routing`.
- How to configure Switch Virtual Interfaces (`interface vlan <id>`) as hardware-accelerated default gateways for each VLAN instead of relying on Router-on-a-Stick subinterfaces.
- How to convert a physical switch port into a Layer 3 routed interface using `no switchport` and configure a static default route (`ip route 0.0.0.0 0.0.0.0 10.0.0.194`) toward the upstream router (`R1`).

## Files
- `layer3-switch-lab.pkt`: Cisco Packet Tracer lab file
- `screenshots/`: Verification screenshots (`topology.png`, `show-ip-interface-brief.png`, `show-ip-route.png`, `ping-result.png`)