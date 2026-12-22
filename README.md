# Project Overview
A network security simulation developed using Cisco Packet Tracer. The project demonstrates network segmentation and traffic control using Extended Access Control Lists (ACLs).

# Problem Statement
Unrestricted access from external networks to internal devices and servers can expose network resources to unauthorized access.

This project addresses this issue by separating network resources into security zones and applying access control policies.

#Network Architecture

The network consists of three main zones:

- LAN: Contains internal user devices.
- DMZ: Hosts servers that provide services while remaining separated from the internal LAN.
- WAN: Simulates an external network connected through an ISP router.

#Security Policies

Extended ACLs were configured to enforce the following rules:

| Source | Destination | Policy |
| WAN | Web Server (Server0) | Allow HTTP only |
| WAN | Web Server (Server0) | Block other traffic |
| WAN | Server1 | Deny all traffic |
| WAN | LAN devices | Deny all traffic |
| LAN | DMZ Servers | Allow communication |

# Technologies & Tools
- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 Addressing
- Static Routing
- Extended Access Control Lists (ACLs)
- Network Segmentation
- HTTP Service

#Testing & Results

| Test | Expected Result | Status |
| WAN to Web Server (HTTP) | Allowed | Passed |
| WAN to Web Server (Ping) | Blocked | Passed |
| WAN to Server1 | Blocked | Passed |
| WAN to LAN devices | Blocked | Passed |
| LAN to DMZ Servers | Allowed | Passed |

# Screenshots
The following screenshots demonstrate the project:
- `00-Network-Topology.png` – Final network topology.
- `01-HTTP-Access-Success.png` – Successful HTTP access from WAN.
- `02-WAN-Access-Blocked.png` – Blocked WAN access to internal resources.
- `03-LAN-Connectivity-Success.png` – Successful LAN communication with DMZ servers.

#Project Objective
To gain practical experience in network design, routing, network segmentation, and access control through a hands-on network security simulation.

*Note: This is an educational simulation developed using Cisco Packet Tracer, not a production network deployment.
