# Network Reconfiguration — VLAN Segmentation and Traffic Shaping

This document covers the VLAN design, switch port assignments, and firewall traffic shaping rules implemented during the network reconfiguration lab. All changes are evaluated against CIA triad impact.

---

## VLAN Design

The network was redesigned to segment departments into isolated broadcast domains, reducing lateral movement potential and enabling granular access control between segments.

| VLAN ID | Segment | Subnet |
|---------|---------|--------|
| 10 | Sales | 192.168.10.0/24 |
| 20 | Customer Service | 192.168.20.0/24 |
| 30 | HR | 192.168.30.0/24 |
| 40 | Web Server | 192.168.40.0/24 |
| 99 | Management | 192.168.99.0/24 |

---

## Switch Port Assignments

Ports were assigned to VLANs based on departmental location. Uplink ports to the pfSense firewall were configured as 802.1Q trunks carrying all VLANs.

| Port Range | Assignment | Mode |
|------------|------------|------|
| 1–8 | Sales (VLAN 10) | Access |
| 9–16 | Customer Service (VLAN 20) | Access |
| 17–22 | HR (VLAN 30) | Access |
| 23 | Web Server (VLAN 40) | Access |
| 24 | pfSense uplink | Trunk (all VLANs) |
| 25 | Management (VLAN 99) | Access |

---

## Firewall Traffic Shaping Rules

The primary traffic shaping objective was to restrict access to the web server to legitimate web traffic only, while blocking all other segment-to-web-server communication.

### Web Server Access Policy

**Permitted:**
- Any internal segment → Web Server, **TCP port 80 (HTTP)** — Pass
- Any internal segment → Web Server, **TCP port 443 (HTTPS)** — Pass

**Blocked:**
- Any internal segment → Web Server, **any other port** — Block (logged)
- Web Server → any internal segment (initiated from server side) — Block (logged)

### Rationale
The web server should only receive and respond to standard web requests. Allowing unrestricted access to the server segment would expose management interfaces, SSH, database ports, and other services to potential misuse from internal hosts. Logging blocked traffic allows detection of misconfigured applications or internal reconnaissance activity.

### Inter-Segment Rules Summary

| Source | Destination | Permitted Traffic |
|--------|-------------|------------------|
| Sales | Customer Service | All (explicit allow — see troubleshooting doc) |
| Any | Web Server | TCP 80, TCP 443 only |
| Any | Any | Per-interface rules; default deny |
| Any | Management | Management hosts only (VLAN 99 restricted) |

---

## CIA Triad Impact

### Confidentiality
VLAN segmentation ensures that HR, Sales, and Customer Service broadcast traffic is not visible to hosts in other segments. Without segmentation, a host in any segment could passively capture traffic from all others on a flat network. Isolation limits the exposure of sensitive data (HR records, customer information, sales pipeline data) to the segment where it belongs.

### Integrity
Restricting web server access to ports 80 and 443 prevents unauthorized administrative access to the server from internal hosts. Without this rule, a compromised Sales workstation could attempt to connect to server management interfaces and modify web content or server configuration. Port restriction contains what a compromised internal host can do to the server.

### Availability
Segmentation reduces the blast radius of a compromised host. On a flat network, a host running a port scan or denial-of-service attack can target every device. With VLAN segmentation and inter-segment firewall rules, a compromised Sales host is limited to attacking resources that Sales is explicitly permitted to reach. The web server's availability is further protected by restricting which ports can receive traffic, reducing its exposed attack surface.
