# Smart Library Network

A simulated network for a four-floor university library, built in Cisco Packet Tracer. It connects staff, students, self-service kiosks, payment terminals and 44 smart devices, and splits their traffic across four VLANs.

![Network topology, one zone per floor](images/topology.png)

**Team project (4 people)** · Computer Networks module, Taylor's University · 2025

## What it does

- Serves floors 2 to 5 from one core router and one core switch, with a separate switch on each floor
- Uses a separate VLAN for staff, students, library services and IoT
- Gives staff, student and IoT devices their addresses automatically with DHCP
- Uses access control lists (ACLs) to limit what staff, students and library services can reach
- Covers study areas with 11 wireless access points, planned for up to 100 students
- Monitors cameras, RFID readers, lights and temperature sensors from one admin PC

## Built with

Cisco Packet Tracer 9.0 · Cisco 2911 routers · Catalyst 2960 switches · 802.1Q trunking · DHCP · extended ACLs · static routing · IoT gateways

## Topology

```mermaid
flowchart TD
    LS[Library Server<br/>10.20.0.10] --- SS[Server Switch]
    PS[Payment Server<br/>10.20.0.11] --- SS
    SS --- ISP[ISP_ROUTER]
    ISP ---|"10.10.10.0/30"| LIB[LIB_ROUTER]
    LIB ---|"802.1Q trunk"| CORE[Core Switch]
    CORE --- IOT[Remote IoT Server<br/>192.168.40.10]
    CORE --- F2[Floor 2 switch]
    CORE --- F3[Floor 3 switch]
    CORE --- F4[Floor 4 switch]
    CORE --- F5[Floor 5 switch]
```

It is an extended star. If one floor switch fails, the other floors keep working. `LIB_ROUTER` routes between VLANs over a single trunk link (router-on-a-stick).

## VLANs and addressing

| VLAN | Name | Subnet | Gateway | Addresses | Used by |
| --- | --- | --- | --- | --- | --- |
| 10 | STAFF | 192.168.10.0/24 | 192.168.10.1 | DHCP, static for admin PC and printers | Staff PCs, printers |
| 20 | STUDENT | 192.168.20.0/24 | 192.168.20.1 | DHCP | Student Wi-Fi |
| 30 | LIB_SERVICES | 192.168.30.0/24 | 192.168.30.1 | Static | Kiosks, payment terminals |
| 40 | IOT | 192.168.40.0/24 | 192.168.40.1 | DHCP, static for the IoT server | IoT server and floor gateways |

The full address list, device counts and switch ports are in [docs/addressing-and-ports.md](docs/addressing-and-ports.md).

## Security

| Access list | Applied to | Main rules |
| --- | --- | --- |
| `STAFF_ACL` | VLAN 10, inbound | Of the staff devices, only the admin PC (192.168.10.150) can reach the IoT and payment servers |
| `STUDENT_ACL` | VLAN 20, inbound | Library server allowed. Payment server and staff network blocked |
| `SERVICES_ACL` | VLAN 30, inbound | Library, payment and IoT servers allowed. Ping to the other VLANs blocked |

Both routers and the core switch also have an encrypted enable password, console and remote access passwords, and a warning banner. Wi-Fi uses WPA2-PSK, with one network for students and a separate one for the smart devices on each floor.

## Floor plans

| Floor 2: service hub | Floor 3: group study |
| --- | --- |
| ![Floor 2](images/floor-2.png) | ![Floor 3](images/floor-3.png) |
| **Floor 4: books and quiet study** | **Floor 5: offices and quiet study** |
| ![Floor 4](images/floor-4.png) | ![Floor 5](images/floor-5.png) |

The floor plan backgrounds come from the Taylor's Library StackMap.

## IoT monitoring

Each floor has an IoT gateway. Smart devices join it over Wi-Fi and report to the central IoT server, where the admin PC can monitor them.

![Admin PC showing registered IoT devices](images/iot-monitor.png)

## Test results

| From | To | Replies |
| --- | --- | --- |
| Staff PC | Library server | 3 of 4 |
| Staff PC | ISP gateway | 4 of 4 |
| Student laptop | Library server | 4 of 4 |
| Student laptop | ISP gateway | 4 of 4 |
| Kiosk 2.2 | Library server | 4 of 4 |
| Payment terminal 1 | Payment server | 3 of 4 |
| Admin PC | IoT server | 3 of 4 |

Every path works. Where one reply is missing it is the first ping, which is normal while devices look up each other's hardware address (ARP). Screenshots are in [docs/testing.md](docs/testing.md).

## Run it

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) 9.0 or later.
2. Download [`packet-tracer/smart-library-network.pkt`](packet-tracer/smart-library-network.pkt) and open it.
3. Wait about a minute for the links to turn green.
4. To try a test, click a PC, open **Desktop > Command Prompt** and run `ping 10.20.0.10`.

The router and core switch command lines ask for a password. It is `cisco123`, used only in this simulation.

## Files

```
packet-tracer/   The network simulation
configs/         Router and switch configurations, password hashes removed
docs/            Addressing, ports and test screenshots
images/          Topology, floor plans and screenshots
```

## Possible improvements

- Give the IoT network its own access list
- Block students from the kiosks, payment terminals and smart devices
- Move access points 2.2 to 2.4 from the IoT VLAN to the student VLAN
- Add passwords to the floor switches
