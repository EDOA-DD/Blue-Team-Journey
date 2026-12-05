# Spanning Tree Protocol (PVST+) – Per-VLAN Root Bridge, Path Cost, PortFast & BPDU Guard Lab

## Objective
Analyze and manipulate Per-VLAN Spanning Tree Plus (PVST+) behavior across a redundant four-switch topology (`SW1`–`SW4`). Configure per-VLAN primary and secondary Root Bridges for VLAN 1 and VLAN 2, modify interface path cost and port priority to observe Root Port selection logic, and secure end-host access ports using PortFast and BPDU Guard.

## Topology
![Topology](screenshots/topology.png)

## Configuration & STP Tuning Summary

| Device | Interface / Scope | Command Applied | Purpose / Effect |
| :--- | :--- | :--- | :--- |
| `SW1` | Global (`VLAN 1`) | `spanning-tree vlan 1 root primary` | Lowers bridge priority so `SW1` becomes the Root Bridge for VLAN 1. |
| `SW1` | Global (`VLAN 2`) | `spanning-tree vlan 2 root secondary` | Sets backup bridge priority for VLAN 2 in case `SW2` fails. |
| `SW2` | Global (`VLAN 2`) | `spanning-tree vlan 2 root primary` | Lowers bridge priority so `SW2` becomes the Root Bridge for VLAN 2. |
| `SW2` | Global (`VLAN 1`) | `spanning-tree vlan 1 root secondary` | Sets backup bridge priority for VLAN 1 in case `SW1` fails. |
| `SW4` | `FastEthernet0/2` | `spanning-tree vlan 1 cost 100` | Increases path cost for VLAN 1 from `19` to `100`, forcing `SW4` to select `F0/1` as its new Root Port. |
| `SW1` | `FastEthernet0/1` | `spanning-tree vlan 1 port-priority 240` | Raises sender port priority (default `128`) to make `F0/1` less preferred in tie-breaker scenarios. |
| `SW3` & `SW4` | `FastEthernet0/3` | `spanning-tree portfast` | Transitions access ports immediately to `Forwarding` state for end hosts (`PC1`, `PC2`). |
| `SW3` & `SW4` | `FastEthernet0/3` | `spanning-tree bpduguard enable` | Places the port into `err-disabled` state if an unexpected BPDU is received, preventing rogue switch loops. |

## Verification

- Per-VLAN Root Bridge and port roles on `SW1` (`show spanning-tree vlan 1` & `vlan 2`):
![SW1 Per-VLAN STP](screenshots/sw1-stp-vlan1-vlan2.png)

- Root Port failover after path cost manipulation on `SW4` (`show spanning-tree vlan 1`):
![SW4 Cost Change](screenshots/sw4-cost-change.png)

- PortFast and BPDU Guard verification on host access port `F0/3`:
![PortFast and BPDU Guard](screenshots/portfast-bpduguard.png)

## Key Technical Takeaways (Clarified)

1. **Why a single physical port can hold different roles across VLANs (PVST+):**
   - Cisco switches run an independent STP instance for each VLAN.
   - A physical trunk link carries traffic for multiple VLANs simultaneously, meaning the same physical port can act as a **Designated Port (`Desg`)** for VLAN 1 (where `SW1` is the Root Bridge) and as a **Root Port (`Root`)** for VLAN 2 (pointing toward `SW2`, the Root Bridge for VLAN 2). This enables Layer 2 load balancing across redundant links.

2. **Root Port Selection & Path Cost (`SW4`):**
   - Non-root switches elect one **Root Port** based on the lowest cumulative **Root Path Cost** to the Root Bridge (default FastEthernet cost = `19`, GigabitEthernet = `4`, Ethernet = `100`).
   - Increasing `SW4`'s `F0/2` cost to `100` for VLAN 1 made that path more expensive than the alternative path via `F0/1`, causing `SW4` to switch its Root Port to `F0/1`.

3. **Port Priority Tie-Breaker (`SW1` & `SW3`):**
   - Port priority (default `128`, lower is preferred) is only evaluated when two paths share the exact same **Root Path Cost** and **Sender Bridge ID**. Raising `SW1 F0/1` priority to `240` lowers its preference during tie-breaking.

4. **Edge Port Protection (`PortFast` + `BPDU Guard`):**
   - End-device ports (`PC1`, `PC2`) never need to participate in STP convergence; `PortFast` bypasses `Listening` and `Learning` delays, while `BPDU Guard` shuts down the port (`err-disabled`) if another switch is plugged in.

## Files
- `stp-pvst-lab.pkt`: Cisco Packet Tracer lab file
- `screenshots/`: Verification screenshots (`topology.png`, `sw1-stp-vlan1-vlan2.png`, `sw4-cost-change.png`, `portfast-bpduguard.png`)