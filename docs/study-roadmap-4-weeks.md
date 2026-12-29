# CompTIA Network+ (N10-009 V9) — 4-Week Study Roadmap

This 4-week plan allocates study hours in proportion to CompTIA's official N10-009 domain weights: **Troubleshooting (24%)**, **Networking Concepts (23%)**, **Network Implementation (20%)**, **Network Operations (19%)**, and **Network Security (14%)**. Target ~90–120 minutes per day.

---

## Week 1: Networking Concepts (Domain 1.0 — 23%)

- **Day 1–2 (Obj 1.1 & 1.4):** Master the OSI 7-layer model, encapsulation/PDUs, and the core ports & protocols table. Drill port numbers daily with flashcards.
- **Day 3 (Obj 1.2 & 1.3):** Compare appliances (L2 vs L3 switches, routers, NGFW, IDS/IPS, load balancers, proxies) and cloud connectivity (VPC, VPN, Direct Connect/ExpressRoute, SD-WAN).
- **Day 4 (Obj 1.5 & 1.6):** Media & transceivers (Cat5e/6/6A/8, SMF vs MMF fiber, LC/SC/ST, SFP/SFP+/QSFP, PoE 802.3af/at/bt) and topologies (mesh, spine-leaf, hub-and-spoke).
- **Day 5–6 (Obj 1.7):** IPv4 subnetting & VLSM practice until you can compute network ID, broadcast, and usable host range for `/24`–`/30` in under 30 seconds. Review IPv6 address types.
- **Day 7 (Obj 1.8 + Review):** Modern environments (Zero Trust, SASE, IaC) + timed Domain 1 quiz.

## Week 2: Network Implementation (Domain 2.0 — 20%)

- **Day 8–9 (Obj 2.1):** Static vs dynamic routing (OSPF areas/cost, BGP AS-path, EIGRP, FHRP: VRRP/HSRP, NAT/PAT, multicast).
- **Day 10–11 (Obj 2.2):** VLANs, 802.1Q trunking, native VLANs, RSTP root bridge election & port states, LACP link aggregation, port mirroring (SPAN), jumbo frames.
- **Day 12–13 (Obj 2.3):** Wi-Fi 4/5/6/6E/7 standards, 2.4 GHz non-overlapping channels (1, 6, 11), 5/6 GHz channel bonding, WPA2 vs WPA3-SAE, omnidirectional vs directional antennas, site surveys.
- **Day 14 (Obj 2.4 + Review):** Rack layout, MDF/IDF, patch panels, UPS/PDU, HVAC/humidity, EMI avoidance + Domain 2 review.

## Week 3: Network Operations (19%) & Network Security (14%)

- **Day 15–16 (Obj 3.1 & 3.2):** Physical vs logical diagrams, change management, SOPs, SNMPv3 (authPriv), Syslog severities 0–7, NetFlow/IPFIX, packet capture, baselining.
- **Day 17 (Obj 3.3):** RPO, RTO, MTTR, MTBF, cold/warm/hot sites, active-active vs active-passive HA, 3-2-1 backup strategy.
- **Day 18 (Obj 3.4 & 3.5):** DNS record types (A, AAAA, CNAME, MX, PTR, TXT/SPF/DKIM/DMARC), DHCP DORA & relay (IP helper), NTP stratum, IPAM, out-of-band vs in-band management.
- **Day 19–20 (Obj 4.1 & 4.2):** CIA triad, least privilege, AAA (RADIUS vs TACACS+), Layer 2/3 attacks (ARP spoofing, MAC flooding, VLAN hopping, DNS poisoning, rogue DHCP, DoS/DDoS).
- **Day 21 (Obj 4.3 + Review):** Defense-in-depth: 802.1X, DHCP snooping, Dynamic ARP Inspection, port security, ACLs, DMZ/microsegmentation, VPN (IPsec tunnel vs transport, SSL/TLS).

## Week 4: Network Troubleshooting (24%) & Exam Readiness

- **Day 22 (Obj 5.1 & 5.2):** Memorize CompTIA's 7-step methodology in exact order. Cable & physical faults: attenuation, crosstalk, duplex mismatch, TX/RX swap, dirty fiber, PoE budget exhaustion.
- **Day 23 (Obj 5.3):** Service faults: APIPA (`169.254.x.x`), wrong default gateway, subnet mask mismatch, DNS misconfiguration, exhausted DHCP scope, blocked firewall ports.
- **Day 24 (Obj 5.4):** Performance faults: broadcast storms (STP loop), congestion, high latency/jitter, wireless co-channel interference, asymmetrical routing, MTU black holes.
- **Day 25 (Obj 5.5):** Hands-on CLI lab practice: `ping`, `traceroute`/`tracert`, `nslookup`/`dig`, `ipconfig`/`ip addr`, `arp -a`, `netstat`/`ss`, `tcpdump`, `iperf3`, `show interface`, `show mac address-table`, `show vlan`, `show ip route`.
- **Day 26–28 (Mock Exams & Weak-Domain Polish):** Take 2 full-length timed practice exams (90 questions / 90 minutes), including PBQ-style scenarios (VLAN/subnetting/troubleshooting diagrams). Review every missed objective and drill your Anki deck to zero due cards.
