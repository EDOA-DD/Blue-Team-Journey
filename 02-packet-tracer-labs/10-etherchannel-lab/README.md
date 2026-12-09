# EtherChannel (LACP, PAgP & Layer 3 Static) – Link Aggregation & Inter-Subnet Routing Lab

## Objective
Configure and verify Layer 2 EtherChannel trunk bundles using LACP (`ASW1`–`DSW1`) and PAgP (`ASW2`–`DSW2`), configure a Layer 3 static EtherChannel routed link between `DSW1` and `DSW2` (`10.0.0.0/30`), enable IP routing between subnets (`172.16.1.0/24`, `172.16.2.0/24`, and `10.0.0.0/30`) so hosts in `172.16.1.0/24` (`PC1`, `PC2`) can reach `SRV1` in `172.16.2.0/24`, identify the default load-balancing method, and configure load balancing based on source and destination IP addresses (`src-dst-ip`)[cite: 5].

## Topology
![Topology](screenshots/topology.png)

## EtherChannel & Routing Architecture

| Segment / Device | Interfaces | Protocol & Mode | Layer / Type | Addressing / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `ASW1` – `DSW1` | `G0/1 - 2` (`ASW1`), `G1/0/3 - 4` (`DSW1`) | LACP (`active` / `passive`) | Layer 2 Trunk (`SU`) | Bundles access/distribution trunk links for `172.16.1.0/24` (`PC1`: `.1`, `PC2`: `.2`, `DSW1` SVI: `.254`)[cite: 5] |
| `ASW2` – `DSW2` | `G0/1 - 2` (`ASW2`), `G1/0/3 - 4` (`DSW2`) | PAgP (`desirable` / `auto`) | Layer 2 Trunk (`SU`) | Bundles access/distribution trunk links for `172.16.2.0/24` (`SRV1`: `.1`, `DSW2` SVI: `.254`)[cite: 5] |
| `DSW1` – `DSW2` | `G1/0/1 - 2` on both switches | Static (`on` / `on`) | Layer 3 Routed (`RU`, `no switchport`) | Point-to-point routed link `10.0.0.0/30` (`10.0.0.1` on `DSW1`, `10.0.0.2` on `DSW2`)[cite: 5] |
| Inter-Subnet Routing | `DSW1` ↔ `DSW2` over `Port-channel` | Static / Default Routes | Layer 3 Routing | Enables `PC1`/`PC2` (`172.16.1.x`) to reach `SRV1` (`172.16.2.1`)[cite: 5] |

## Load-Balancing Configuration

| Parameter | Value / Command | Technical Purpose |
| :--- | :--- | :--- |
| Default Load-Balancing Method | Source MAC (`src-mac`) | Default hashing behavior on Cisco switches prior to manual tuning[cite: 5]. |
| Configured Load-Balancing Method | `port-channel load-balance src-dst-ip` | Distributes traffic across member interfaces based on both source and destination IP addresses[cite: 5]. |

## Verification
- EtherChannel bundle status across switches (`show etherchannel summary` showing `SU`/`RU` on Port-Channels and `P` on member ports):
![EtherChannel Summary](screenshots/etherchannel-summary.png)

- Load-balancing algorithm verification (`show etherchannel load-balance` confirming `src-dst-ip`):
![Load Balance Config](screenshots/load-balance-config.png)

- Routing table (`show ip route`) and end-to-end reachability (`PC1`/`PC2` to `SRV1`):
![Routing Reachability](screenshots/routing-reachability.png)

## Key Technical Takeaways
- **Protocol & Mode Compatibility:** LACP (`active`/`passive`) and PAgP (`desirable`/`auto`) negotiate EtherChannel formation dynamically, whereas static EtherChannel (`on`) forces bundling without negotiation protocol frames and must be configured on both ends[cite: 5].
- **Layer 2 vs. Layer 3 Port-Channels:** Layer 2 port-channels (`SU`) carry switched/trunked traffic while STP treats the bundle as a single logical link; Layer 3 port-channels (`RU`) use `no switchport` and carry routed IP traffic between subnets[cite: 5].
- **Load-Balancing Tuning:** Changing the load-balancing algorithm from default source MAC (`src-mac`) to `src-dst-ip` improves link distribution across member ports when traffic flows involve multiple source/destination IP pairs[cite: 5].

## Files
- `etherchannel-lab.pkt`: Cisco Packet Tracer lab file
- `screenshots/`: Verification screenshots (`topology.png`, `etherchannel-summary.png`, `load-balance-config.png`, `routing-reachability.png`)