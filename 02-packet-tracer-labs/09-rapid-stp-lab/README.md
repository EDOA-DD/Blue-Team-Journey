# Rapid Spanning Tree Protocol (RSTP / 802.1w) – Root Bridge, Port Roles & Link Types Lab

## Objective
Analyze Rapid Spanning Tree Protocol (RSTP) behavior across a switched and hub-connected topology (`SW1`–`SW4`, `Hub0`, `Hub1`), identify the Root Bridge and port roles/states, understand why a port on the Root Bridge can be blocked when hubs/shared segments are present, and configure RSTP link types (`point-to-point` vs `shared`).

## Topology
![Topology](screenshots/topology.png)

## Switch Bridge IDs & RSTP Observations

| Switch | Priority | MAC Address | Role in Topology | Key Port Role / Link Type Notes |
| :--- | :--- | :--- | :--- | :--- |
| `SW1` | `32769` | `0005.5E4E.714B` | **Root Bridge** (lowest MAC) | `F0/1` (`D`), `F0/3` (`B`/Alternate due to hub/shared segment); `F0/24` connected to `Hub0` (`shared` link type). |
| `SW2` | `32769` | `00D0.5882.4834` | Non-Root Switch | `F0/1` (`R` Root Port toward `SW1`), `G0/1` (`A` Alternate), `F0/2` (`D` Designated). |
| `SW3` | `32769` | `000C.8519.6EBA` | Non-Root Switch | `F0/2` (`R` Root Port), `F0/1` (`D`), `G0/1` (`D`). |
| `SW4` | `32769` | `00E0.A381.AD46` | Non-Root Switch | `F0/1` (`R` Root Port), `F0/2` (`A` Alternate). |

## RSTP Link Type Configuration

| Link Context | RSTP Link Type Command | Reason |
| :--- | :--- | :--- |
| Switch-to-Switch full-duplex links | `spanning-tree link-type point-to-point` | Enables fast RSTP state transitions (`Discarding` -> `Learning` -> `Forwarding`) between two switches. |
| Hub-connected links (e.g., `SW1 F0/24` to `Hub0`, `Hub1` segments) | `spanning-tree link-type shared` | Hubs operate as shared/non-point-to-point physical media rather than a dedicated point-to-point link between two switches. |

## Verification
- Root Bridge and interface roles/states on `SW1` (`show spanning-tree`):
![SW1 Root RSTP](screenshots/sw1-root-rstp.png)

- Port roles and states across non-root switches (`show spanning-tree` on `SW2`, `SW3`, `SW4`):
![RSTP Roles Verification](screenshots/rstp-roles-verification.png)

- RSTP link-type configuration verification (`point-to-point` and `shared`):
![RSTP Link Types](screenshots/rstp-link-types.png)

## Key Technical Takeaways
- **Root Bridge Election:** When bridge priorities are equal (`32769`), RSTP elects the switch with the lowest MAC address (`SW1` with `0005.5E4E.714B`).
- **Blocked Port on Root Bridge (`SW1 F0/3`):** Even on the Root Bridge, a port can end up in a non-forwarding/blocked state (`B`/Alternate) when connected through a hub (`Hub1`) or shared segment that introduces a loop/BPDU conflict on that segment.
- **RSTP Link Types (`point-to-point` vs `shared`):** RSTP relies on link types for fast convergence; point-to-point links allow rapid negotiation, whereas links connected to hubs use `shared` (`spanning-tree link-type shared`).

## Files
- `rapid-stp-lab.pkt`: Cisco Packet Tracer lab file
- `screenshots/`: Verification screenshots (`topology.png`, `sw1-root-rstp.png`, `rstp-roles-verification.png`, `rstp-link-types.png`)