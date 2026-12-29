# CompTIA Network+ (N10-009 V9) — Quick-Reference Tables

Standalone reference sheets covering the highest-yield facts across all 5 official N10-009 domains.

---

## 1. OSI 7-Layer Model & PDUs

| Layer | Name | PDU | Addressing | Key Protocols & Devices |
| --- | --- | --- | --- | --- |
| **7** | Application | Data | Hostnames / URIs | HTTP/S, DNS, DHCP, SSH, SNMP, SMTP, NTP |
| **6** | Presentation | Data | Encoding / Format | TLS/SSL encryption, UTF-8, JPEG, compression |
| **5** | Session | Data | Session IDs | NetBIOS, RPC, SIP session control |
| **4** | Transport | Segment (TCP) / Datagram (UDP) | Port numbers | TCP (reliable, 3-way handshake), UDP (fast, connectionless) |
| **3** | Network | Packet | Logical IP (IPv4/IPv6) | IP, ICMP, IPSec, OSPF, BGP; Routers, Layer 3 switches |
| **2** | Data Link | Frame | Physical MAC (48-bit) | Ethernet (802.3), Wi-Fi (802.11), ARP, 802.1Q, STP; Switches, Bridges |
| **1** | Physical | Bits | Electrical / Light / RF | Cat6/6A, SMF/MMF fiber, RJ45, SFP+, Hubs, Repeaters |

---

## 2. Essential Ports & Protocols (Objective 1.4)

| Port(s) | Transport | Protocol | Purpose |
| --- | --- | --- | --- |
| 20 / 21 | TCP | FTP | File transfer (20 data, 21 control) — cleartext |
| 22 | TCP | SSH / SFTP / SCP | Encrypted remote CLI and secure file transfer |
| 23 | TCP | Telnet | Unencrypted remote CLI (replace with SSH) |
| 25 | TCP | SMTP | Mail relay between servers |
| 53 | UDP / TCP | DNS | Name resolution (UDP queries; TCP zone transfers / large responses) |
| 67 / 68 | UDP | DHCP | Dynamic IP assignment (67 server, 68 client) |
| 69 | UDP | TFTP | Lightweight unauthenticated file transfer (configs, PXE) |
| 80 / 443 | TCP | HTTP / HTTPS | Web traffic (443 encrypted via TLS) |
| 123 | UDP | NTP | Clock synchronization (critical for logs & Kerberos) |
| 161 / 162 | UDP | SNMP | Network monitoring (161 polling, 162 traps) — use SNMPv3 |
| 389 / 636 | TCP | LDAP / LDAPS | Directory queries (636 over TLS) |
| 445 | TCP | SMB | Windows file/printer sharing |
| 514 | UDP | Syslog | Centralized log forwarding (6514 TCP for Syslog over TLS) |
| 3389 | TCP/UDP | RDP | Windows Remote Desktop |

---

## 3. IPv4 CIDR / Subnetting Quick Sheet (Objective 1.7)

| CIDR | Subnet Mask | Total IPs | Usable Hosts | Common Use |
| --- | --- | --- | --- | --- |
| /24 | 255.255.255.0 | 256 | 254 | Standard office VLAN |
| /25 | 255.255.255.128 | 128 | 126 | Split /24 in half |
| /26 | 255.255.255.192 | 64 | 62 | Small department / Wi-Fi subnet |
| /27 | 255.255.255.224 | 32 | 30 | Branch office / server tier |
| /28 | 255.255.255.240 | 16 | 14 | Management or DMZ segment |
| /29 | 255.255.255.248 | 8 | 6 | ISP static block |
| /30 | 255.255.255.252 | 4 | 2 | Point-to-point router link |

**Key Special IPv4 Ranges:**
- RFC 1918 Private: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
- Loopback: `127.0.0.0/8` | APIPA (DHCP failure): `169.254.0.0/16` | CGNAT: `100.64.0.0/10`

**Key IPv6 Prefixes:**
- Global Unicast: `2000::/3` | Unique Local (ULA): `fc00::/7` (`fd00::/8`) | Link-Local: `fe80::/10` | Multicast: `ff00::/8` | Loopback: `::1/128`

---

## 4. Routing Protocols Comparison (Objective 2.1)

| Protocol | Type | Scope | Metric | Default AD (Cisco ref) | Notes |
| --- | --- | --- | --- | --- | --- |
| **Static** | Manual | Any | N/A | 1 | Predictable, no CPU overhead; does not scale alone |
| **OSPF** | Link-State | IGP | Cost (bandwidth) | 110 | Open standard (RFC 2328/5340), uses Area 0 backbone, Dijkstra SPF |
| **EIGRP** | Advanced Distance-Vector | IGP | Bandwidth + Delay | 90 (internal) | Fast DUAL convergence; supports unequal-cost load balancing |
| **BGP** | Path-Vector | EGP | AS-Path & attributes | 20 (eBGP) / 200 (iBGP) | Runs the Internet; TCP port 179; policy-based routing |

---

## 5. Switching, Wireless & Security Essentials (Objectives 2.2, 2.3, 4.1–4.3)

| Feature / Standard | Key Exam Fact |
| --- | --- |
| **802.1Q** | VLAN trunking standard; inserts 4-byte tag (native VLAN untagged — mismatch causes security/connectivity issues) |
| **RSTP (802.1w)** | Rapid Spanning Tree; prevents Layer 2 broadcast storms with sub-second convergence |
| **LACP (802.3ad / 802.1AX)** | Aggregates multiple physical links into one logical port channel for throughput & redundancy |
| **802.1X** | Port-based NAC (Supplicant -> Authenticator -> RADIUS Authentication Server) |
| **Wi-Fi 6 / 6E (802.11ax)** | OFDMA, MU-MIMO, 2.4/5 GHz (+ 6 GHz on 6E), WPA3 mandatory for 6 GHz |
| **RADIUS vs TACACS+** | RADIUS: UDP 1812/1813, encrypts password only, combines Auth+Authz. TACACS+: TCP 49, encrypts full packet, separates A/A/A (device admin) |
| **Syslog Severities (0–7)** | 0 Emergency, 1 Alert, 2 Critical, 3 Error, 4 Warning, 5 Notice, 6 Informational, 7 Debug |
| **DR Metrics** | **RPO** = max acceptable data loss (time); **RTO** = max downtime; **MTTR** = avg repair time; **MTBF** = avg time between failures |

---

## 6. CompTIA 7-Step Troubleshooting Methodology (Objective 5.1)

1. **Identify the problem** (gather info, question users, identify symptoms, check recent changes, duplicate if possible)
2. **Establish a theory of probable cause** (question the obvious; consider OSI top-to-bottom or bottom-to-top)
3. **Test the theory to determine cause** (if confirmed, move to step 4; if not, establish a new theory or escalate)
4. **Establish a plan of action** to resolve the problem and identify potential effects
5. **Implement the solution** or escalate as necessary
6. **Verify full system functionality** and, if applicable, implement preventive measures
7. **Document findings, actions, outcomes, and lessons learned**
