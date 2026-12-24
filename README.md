# Multi-Branch Enterprise Network (Huawei eNSP)

A simulated enterprise network connecting a headquarters (HQ) with two branches.

## Features
- VLAN segmentation per department (HR, IT, Finance)
- Inter-VLAN routing (router-on-a-stick)
- OSPF (area 0) between HQ and both branches
- ACL on the access switches blocking HR from the branch Finance networks
- Static IPv4 addressing on end hosts

## Topology
![Topology](screenshots/topology.png)

| Device | Role | WAN | LAN |
|---|---|---|---|
| R1-HQ | HQ router | G0/0/0 (to BR1), G0/0/1 (to BR2) | G0/0/2 |
| R2-BR1 | Branch 1 router | G0/0/0 | E0/0/0 |
| R3-BR2 | Branch 2 router | G0/0/1 | E0/0/0 |

## IP Plan
| Site | Department | VLAN | Subnet | PC address |
|---|---|---|---|---|
| HQ | HR | 10 | 192.168.10.0/24 | 192.168.10.10 |
| HQ | IT | 20 | 192.168.20.0/24 | 192.168.20.10 |
| BR1 | HR | 10 | 192.168.110.0/24 | 192.168.110.10 |
| BR1 | Finance | 30 | 192.168.130.0/24 | 192.168.130.10 |
| BR2 | IT | 20 | 192.168.220.0/24 | 192.168.220.10 |
| BR2 | Finance | 30 | 192.168.230.0/24 | 192.168.230.10 |

WAN links: `10.0.12.0/30` (HQ–BR1), `10.0.13.0/30` (HQ–BR2).

## Tests
| Test | Expected result |
|---|---|
| HR (HQ) to HR (BR1) | Success |
| HR (HQ) to IT (BR2) | Success |
| HR to Finance | Blocked by ACL |
| IT to Finance | Success |

Screenshots of the results are in [`screenshots/`](screenshots/).

## Repository Structure
- `*.topo`: eNSP topology file
- `configs/`: device configurations
- `screenshots/`: topology and test results

## Future Improvements
- DHCP for automatic addressing
- SSH for remote management
- NAT for Internet access
-
