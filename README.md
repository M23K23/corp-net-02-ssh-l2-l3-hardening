**English** | [Українська](README.uk.md)

# Corporate Network Step 02: SSHv2 Migration & L2/L3 Hardening

![Cisco Packet Tracer](https://img.shields.io/badge/Simulator-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco)
![Status](https://img.shields.io/badge/Stage-02%20Completed-success?style=flat-square)

## Series Navigation & Prerequisites
* **Previous Step (Prerequisite):** [corp-net-01-core-segmentation](https://github.com/YOUR_USERNAME/corp-net-01-core-segmentation) (Core L2/L3 Segmentation & DHCP)
* **Current Step:** `corp-net-02-ssh-l2-l3-hardening` (Telnet Deactivation, SSHv2, L2 Hardening & Extended ACLs)
* **Next Step:** `corp-net-03-nat-dmz-monitoring` *(Coming soon)*

---

## Project Overview
This stage hardens the segmented corporate network built in Step 01. All insecure plaintext remote management (`Telnet`) is disabled in favor of encrypted `SSHv2` restricted strictly to the `Admins` subnet. Layer 2 vulnerabilities are mitigated via `Port Security`, `DHCP Snooping`, and changing the trunk `Native VLAN`, while inter-VLAN traffic is filtered using `Extended ACLs`.

## Network Topology
![Network Topology](topology/network-topology.png)

## IP Addressing & VLAN Plan

| VLAN ID | Segment Name | Subnet (CIDR) | Default Gateway | Assigned Devices / Role |
| :--- | :--- | :--- | :--- | :--- |
| **10** | `Admins` | `10.10.10.0/24` | `10.10.10.1` | `Admin-PC1`, `Admin-PC2` (Full access & SSH management) |
| **20** | `Users` | `10.10.20.0/24` | `10.10.20.1` | `User-PC1`, `User-PC2` (Restricted access to HTTP/DNS only) |
| **30** | `Servers` | `10.10.30.0/24` | `10.10.30.1` | `Web-DNS-Server` (`10.10.30.10`), `Syslog-NTP-Server` (`10.10.30.11`) |
| **99** | `Management` | `10.10.99.0/24` | `10.10.99.1` | `SW1` SVI (`10.10.99.2/24`) — SSHv2 management interface |
| **999** | `Blackhole` | No IP | None | Unused ports (`shutdown`) & Trunk Native VLAN |

---

## Security Policy Matrix

| Security Control | Layer / Device | Configuration Summary | Threat / Risk Mitigated |
| :--- | :--- | :--- | :--- |
| **SSHv2 & Telnet Deactivation** | L7 / `R1`, `SW1` | RSA 2048-bit keys, `ip ssh version 2`, `transport input ssh`, `login local` | Credential sniffing & Man-in-the-Middle (MitM) attacks over plaintext Telnet |
| **VTY `access-class`** | L3 / `R1`, `SW1` | Standard ACL allowing only `10.10.10.0/24` (`Admins`) on `line vty 0 15` | Unauthorized remote login attempts from `Users` or compromised segments |
| **Port Security** | L2 / `SW1` | `sticky MAC`, max `2` addresses, `violation restrict` on `Fa0/1–4` | Rogue device connections & MAC flooding (CAM table overflow) |
| **DHCP Snooping** | L2 / `SW1` | Enabled on VLAN `10,20`; `G0/1` set as `trusted`, client ports `untrusted` | Rogue DHCP servers & DHCP starvation/spoofing attacks |
| **Native VLAN Hopping Defense** | L2 / `SW1` | Trunk `G0/1` Native VLAN changed from default `1` to `999` (`Blackhole`) | Double-tagging & VLAN hopping attacks |
| **Extended ACL (`USERS_FILTER`)** | L3 / `R1` | Inbound on `G0/0/0.20`: permits `HTTP (80)` & `DNS (53)` to `10.10.30.10`; denies `Admins`, `Management`, and all other traffic | Lateral movement & unauthorized access to admin/management infrastructure |

*Full running configurations are available in [`configs/`](configs/) (`router-r1.cfg` and `switch-sw1.cfg`).*

---

## Verification Evidence

### 1. Telnet Refused (`telnet 10.10.99.2`)
![Telnet Refused](screenshots/telnet-refused.png)

### 2. SSHv2 Access & Status (`ssh -l admin 10.10.99.2` / `show ip ssh`)
![SSH Verification](screenshots/ssh-verification.png)

### 3. Port Security Status (`show port-security`)
![Port Security](screenshots/port-security.png)

### 4. DHCP Snooping Binding Table (`show ip dhcp snooping binding`)
![DHCP Snooping](screenshots/dhcp-snooping.png)

### 5. Extended ACL Counters (`show access-lists`)
![ACL Counters](screenshots/acl-counters.png)