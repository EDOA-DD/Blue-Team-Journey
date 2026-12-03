# Technical English – Networking & CLI Documentation

Reference glossary and technical phrasing built from daily Cisco Packet Tracer labs and English study sessions.

## Core Networking Vocabulary

| Term | Context / Usage | Technical Definition |
| :--- | :--- | :--- |
| **Subnetting / VLSM** | IP Addressing | Dividing a network into variable-sized subnetworks to prevent IP address waste |
| **Default Gateway** | End Hosts / Routing | Router or SVI IP address used by a host to reach destinations outside its local subnet |
| **Next Hop** | Static / Dynamic Routing | The IP address of the adjacent Layer 3 device to which a packet is forwarded |
| **Trunking (802.1Q)** | Switching | Carrying traffic for multiple VLANs over a single physical link using frame tagging |
| **Native VLAN** | 802.1Q Trunks | The single VLAN whose frames traverse an 802.1Q trunk link untagged |
| **Routed Port** | Multilayer Switching | A physical switch port converted into a Layer 3 interface using `no switchport` |
| **SVI (Switch Virtual Interface)** | Multilayer Switching | A virtual Layer 3 interface (`interface vlan <id>`) acting as the gateway for a VLAN |
| **Reachability / Connectivity** | Verification | Confirmation that packets travel end-to-end between source and destination (`ping`) |
| **Convergence** | STP / Routing Protocols | The state in which all switches or routers share a consistent, loop-free view of the topology |

## Documentation Action Verbs (for READMEs & Git Commits)

- **Configure:** Set up interfaces, IP addresses, VLANs, or routing rules (`Configure SVIs on SW2`).
- **Verify / Validate:** Confirm expected behavior using `show` commands or `ping` (`Verify inter-VLAN reachability`).
- **Troubleshoot / Resolve:** Identify and fix misconfigurations (`Troubleshoot missing static routes`).
- **Migrate / Replace:** Transition from one architecture to another (`Migrate from Router-on-a-Stick to Layer 3 switching`).
- **Isolate:** Separate broadcast domains or restrict traffic (`Isolate VLANs using access ports`).