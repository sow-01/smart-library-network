# Addressing, devices and ports

Taken from the final Packet Tracer file.

## Routers and servers

| Device | Interface | Address | Connects to |
| --- | --- | --- | --- |
| LIB_ROUTER | Gi0/0 | 10.10.10.2/30 | ISP_ROUTER |
| LIB_ROUTER | Gi0/1.10 | 192.168.10.1/24 | VLAN 10 |
| LIB_ROUTER | Gi0/1.20 | 192.168.20.1/24 | VLAN 20 |
| LIB_ROUTER | Gi0/1.30 | 192.168.30.1/24 | VLAN 30 |
| LIB_ROUTER | Gi0/1.40 | 192.168.40.1/24 | VLAN 40 |
| ISP_ROUTER | Gi0/0 | 10.10.10.1/30 | LIB_ROUTER |
| ISP_ROUTER | Gi0/1 | 10.20.0.1/24 | Server switch |
| Core switch | VLAN 10 | 192.168.10.254/24 | Management |
| Library Server | Fa0 | 10.20.0.10/24 | Server switch |
| Payment Server | Fa0 | 10.20.0.11/24 | Server switch |
| Remote IoT Server | Fa0 | 192.168.40.10/24 | Core switch |

![ISP router, servers and cloud link](../images/external-servers.png)

`LIB_ROUTER` sends all other traffic to 10.10.10.1. `ISP_ROUTER` has a static route back to each VLAN.

## Fixed addresses

| Device | Address |
| --- | --- |
| Admin PC (PC Staff 5 - 9) | 192.168.10.150 |
| Printer 4.1 | 192.168.10.45 |
| Printer 2.1 | 192.168.10.46 |
| Kiosks 2.1 to 2.4 | 192.168.30.11 to .14 |
| Kiosk 3.2 | 192.168.30.15 |
| Kiosk 3.1 | 192.168.30.16 |
| Kiosk 5.1 | 192.168.30.17 |
| Kiosks 4.1 to 4.3 | 192.168.30.18 to .20 |
| Payment terminal 2 | 192.168.30.21 |
| Payment terminal 1 | 192.168.30.22 |
| Payment terminal 3 | 192.168.30.23 |

## DHCP pools on LIB_ROUTER

| Pool | Network | Reserved addresses | DNS |
| --- | --- | --- | --- |
| STAFF | 192.168.10.0/24 | .1 to .20, .150, .201 to .202 | 8.8.8.8 |
| STUDENT | 192.168.20.0/24 | .1 to .20 | 8.8.8.8 |
| IOT | 192.168.40.0/24 | .1 to .20 | 8.8.8.8 |

## Devices per floor

| Device | Floor 2 | Floor 3 | Floor 4 | Floor 5 | Total |
| --- | --- | --- | --- | --- | --- |
| Access points | 4 | 3 | 2 | 2 | 11 |
| Kiosks | 4 | 2 | 3 | 1 | 10 |
| Payment terminals | 3 | 0 | 0 | 0 | 3 |
| Staff PCs (icons) | 2 | 0 | 1 | 1 | 4 |
| Printers | 1 | 0 | 1 | 0 | 2 |
| Cameras | 3 | 4 | 4 | 4 | 15 |
| RFID readers | 4 | 2 | 3 | 1 | 10 |
| Smart lights | 2 | 2 | 3 | 3 | 10 |
| Temperature sensors | 1 | 3 | 3 | 2 | 9 |

Smart devices are counted by the floor network they connect to. One icon can stand for several real devices. For example, five laptop icons represent the 100 planned student devices.

## Core switch ports

| Port | Connects to | Mode |
| --- | --- | --- |
| Fa0/1 | LIB_ROUTER | Trunk |
| Fa0/2 | Remote IoT Server | Access, VLAN 40 |
| Fa0/3 | Floor 4 switch | Trunk |
| Fa0/4 | Floor 5 switch | Trunk |
| Fa0/5 | Floor 2 switch | Trunk |
| Fa0/6 | Floor 3 switch | Trunk |

Trunks carry VLANs 10, 20, 30 and 40. Floor switch ports are in [`configs/`](../configs).
