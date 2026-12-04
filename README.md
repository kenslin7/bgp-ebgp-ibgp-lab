# Basic eBGP + iBGP Lab (Physical Homelab)

## Objective

This lab demonstrates eBGP and iBGP peering between two autonomous systems in my home lab, built on physical Cisco hardware.

## Hardware

Two Cisco Catalyst 3650 switches and two Cisco ISR 4331 routers, racked as shown below (listed top to bottom).

![Rack](images/rack.jpeg)

| Rack Position (top to bottom) | Model | Device |
|---|---|---|
| 1 | c3650 | SW-R1 |
| 2 | c3650 | SW-R2 |
| 3 | isr4331 | R3 |
| 4 | isr4331 | R4 |

## Topology and Addressing

![Topology](images/screenshots/topology.png)

### Addressing

| Device | AS | Loopback0 | Link | Interface | Address |
|---|---|---|---|---|---|
| SW-R1 | 65001 | 1.1.1.1/32 | SW-R1 to R3 | G1/0/1 | 10.0.0.1/30 |
| R3 | 65001 | 3.3.3.3/32 | R3 to SW-R1 | G0/0/0 | 10.0.0.2/30 |
| R3 | 65001 | | R3 to R4 | G0/0/1 | 10.0.0.5/30 |
| R4 | 65002 | 4.4.4.4/32 | R4 to R3 | G0/0/1 | 10.0.0.6/30 |
| R4 | 65002 | | R4 to SW-R2 | G0/0/0 | 10.0.0.9/30 |
| SW-R2 | 65002 | 2.2.2.2/32 | SW-R2 to R4 | G1/0/1 | 10.0.0.10/30 |

## Design Decisions

- iBGP peers between loopbacks, which allows for an always-up relationship as long as a path exists for the TCP session.
- This lab uses OSPF to advertise loopbacks within each AS. OSPF passive interfaces are used on the interfaces leading to a different AS so IGP routes are not shared with an external AS.
- eBGP peers use their directly connected links for peering. This is best practice because if the link connecting the eBGP peers goes down, the routes are removed if there is no additional path. This prevents traffic from being blackholed on its way to a destination that can't be reached.
- Each router advertises its own loopback into BGP for reachability, alongside OSPF.

## Configuration

Configuration snippets from the build are shown below. The full device configurations are available to copy or view in the [`configs`](configs/) folder (see [Full Configurations](#full-configurations)).

### iBGP (AS 65001)

**SW-R1 to R3 peering:**

![SW-R1 iBGP](images/screenshots/ibgp_as65001_sw_r1.png)

This is the iBGP peering configuration on SW-R1 going to R3, using `update-source lo0` to source BGP updates from the loopback address. Without this command, the BGP updates would come from the exit interface address, which the neighbor does not recognize.

**R3 to SW-R1 peering:**

![R3 iBGP](images/screenshots/ibgp_as65001_r3.png)

`next-hop-self` tells the neighbor 1.1.1.1 (SW-R1) to use R3 as the next hop for BGP routes, since SW-R1 may not know how to reach the original next hop.

### eBGP (AS 65001 to AS 65002)

![eBGP](images/screenshots/ebgp_r3_r4.png)

This is the eBGP peering between R3 (AS 65001) and R4 (AS 65002).

![Network statements](images/screenshots/network_statements.png)

This is the advertisement of R3's and R4's connected networks into BGP. Only one router needs to advertise the shared link between R3 and R4.

### iBGP (AS 65002)

**R4 to SW-R2 peering:**

![R4 iBGP](images/screenshots/ibgp_as65002_r4.png)

This is the iBGP peering configuration on R4 going to SW-R2. It includes `next-hop-self` for the iBGP peer, which tells the neighbor to use R4 as the next hop for any learned BGP routes since it may not know about the original next hop.

**SW-R2 to R4 peering:**

![SW-R2 iBGP](images/screenshots/ibgp_as65002_sw_r2.png)

## Verification

✅ **Established BGP peerings on R3 and R4:**

![BGP summary](images/screenshots/verify_bgp_summary.png)

✅ **`show ip bgp` on SW-R1 lists 2.2.2.2/32 with a valid next hop:**

![SW-R1 BGP table](images/screenshots/verify_bgp_table_sw_r1.png)

✅ **`show ip bgp` on SW-R2 lists 1.1.1.1/32 with a valid next hop:**

![SW-R2 BGP table](images/screenshots/verify_bgp_table_sw_r2.png)

✅ **BGP routes appear in the routing table with the correct AD:**

![R3 routing table](images/screenshots/verify_ip_route_r3.png)

✅ **Loopback-to-loopback ping works in both directions:**

![Ping test](images/screenshots/verify_ping.png)

## Full Configurations

The device configurations are available to copy or view in the [`configs`](configs/) folder:

- [SW-R1](configs/SW-R1.txt)
- [SW-R2](configs/SW-R2.txt)
- [R3](configs/R3.txt)
- [R4](configs/R4.txt)

Some output has been omitted from these configuration files. What remains is the configuration needed to recreate the lab. The interface names come from the physical hardware so they may need to be changed to match your image if you rebuild this in an emulator. 

## Repository Contents

```
.
├── README.md
├── configs/
│   ├── SW-R1.txt
│   ├── SW-R2.txt
│   ├── R3.txt
│   └── R4.txt
└── images/
    ├── rack.jpeg
    └── screenshots/
```

## Next Steps

My next steps will be using the BGP configurations I've learned to create a larger lab topology that simulates an enterprise network. It will include eBGP peers, VLANs, OSPF, NAT, and other technologies found in an enterprise environment.
