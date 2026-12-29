# CompTIA Network+ (N10-009 V9) — Sample Self-Quiz Flashcards

30 original self-quiz flashcards (6 per official exam domain) from the free 90-card CertAtlas Anki sample deck. Click **Show answer** to reveal each explanation, why it matters, and common exam traps.

> **Disclaimer:** Unofficial independent study aid created with AI assistance and human review. Not affiliated with, sponsored by, or endorsed by CompTIA, Inc. Zero exam dumps or recalled exam questions.

---

## Domain 1.0: Networking Concepts (23%)

### 1.1 (Objective 1.1)

**Q:** Which OSI layer is responsible for logical addressing and routing packets between networks?

<details>
<summary>Show answer</summary>

**Answer:** **Layer 3 (Network)**. Routers forward packets using IP addresses at this layer.

- **Why it matters:** Many troubleshooting questions hinge on knowing which device and address belong to which layer.
- **Watch out / Compare:** Layer 2 uses MAC addresses and frames (switches); Layer 4 uses ports and segments/datagrams (TCP/UDP).

</details>

### 1.2 (Objective 1.1)

**Q:** In the OSI model, a [____] is the PDU at Layer 2, a [____] is the PDU at Layer 3, and a [____] is the TCP PDU at Layer 4.

<details>
<summary>Show answer</summary>

**Answer:** In the OSI model, a **frame** is the PDU at Layer 2, a **packet** is the PDU at Layer 3, and a **segment** is the TCP PDU at Layer 4.

UDP's Layer 4 PDU is commonly called a datagram; Layer 1 carries bits.

- **Why it matters:** PDU names help you read protocol analyzer output and map problems to layers.
- **Watch out / Compare:** Do not call a Layer 2 unit a packet; switches forward frames, routers forward packets.

</details>

### 1.3 (Objective 1.1)

**Q:** What happens during encapsulation as data moves down the OSI layers?

<details>
<summary>Show answer</summary>

**Answer:** Each lower layer **adds its own header** (Layer 2 also adds a trailer) around the data from the layer above. The receiver reverses this by **decapsulation**.

- **Why it matters:** Understanding encapsulation explains where addresses, ports and error checks are added.
- **Watch out / Compare:** Encapsulation adds information going down the stack; it is not compression or encryption by itself.

</details>

### 1.4 (Objective 1.2)

**Q:** Scenario: A security team wants a device that sits inline and automatically blocks malicious traffic, not just alert on it. Should they choose an IDS or an IPS?

<details>
<summary>Show answer</summary>

**Answer:** An **IPS (intrusion prevention system)**. It is deployed inline and can drop or block traffic. An **IDS** monitors a copy of traffic and alerts but does not block inline.

- **Why it matters:** Deployment mode (inline vs passive) is the key difference between IPS and IDS.
- **Watch out / Compare:** An IDS connected to a SPAN port or tap sees traffic but cannot stop it directly.

</details>

### 1.5 (Objective 1.2)

**Q:** What is the difference between NAS and SAN?

<details>
<summary>Show answer</summary>

**Answer:** **NAS** provides **file-level** storage over the regular network (e.g., SMB or NFS). A **SAN** provides **block-level** storage over a dedicated storage network (e.g., Fibre Channel or iSCSI).

- **Why it matters:** Storage questions often test file vs block and shared LAN vs dedicated network.
- **Watch out / Compare:** DAS (direct-attached storage) is connected straight to one server and is not shared over a network.

</details>

### 1.6 (Objective 1.2)

**Q:** What does TTL do in an IP packet?

<details>
<summary>Show answer</summary>

**Answer:** **Time to live (TTL)** is a hop limit. Each router decreases it by one, and the packet is discarded when it reaches zero, which stops packets from looping forever.

- **Why it matters:** TTL explains traceroute behavior and routing-loop symptoms.
- **Watch out / Compare:** TTL is not a timer in seconds on modern IP forwarding; it is decremented per hop.

</details>

## Domain 2.0: Network Implementation (20%)

### 2.1 (Objective 2.1)

**Q:** In what order does a router evaluate longest prefix match, administrative distance and metric?

<details>
<summary>Show answer</summary>

**Answer:** First the **longest prefix (most specific) match** wins. Among routes to the same prefix from different sources, the lowest **administrative distance** wins. If still tied, the lowest **metric** wins.

- **Why it matters:** Route selection explains why traffic takes an unexpected path.
- **Watch out / Compare:** Administrative distance compares trust between route sources; metric compares paths within one routing protocol.

</details>

### 2.2 (Objective 2.1)

**Q:** How do OSPF, EIGRP and BGP differ?

<details>
<summary>Show answer</summary>

**Answer:** **OSPF** is a link-state interior gateway protocol using cost. **EIGRP** is an advanced distance-vector interior protocol. **BGP** is a path-vector exterior protocol that exchanges routes between autonomous systems.

- **Why it matters:** Knowing protocol roles helps interpret routing designs.
- **Watch out / Compare:** Interior protocols route within an organization; BGP is used between autonomous systems, including on the Internet.

</details>

### 2.3 (Objective 2.1)

**Q:** Scenario: Dozens of internal hosts share one public IPv4 address for Internet access. Which translation technique makes this possible?

<details>
<summary>Show answer</summary>

**Answer:** **PAT (port address translation)**, also called NAT overload. It tracks sessions by port numbers so many inside hosts can share one public address.

- **Why it matters:** Address translation is central to IPv4 Internet access.
- **Watch out / Compare:** Basic one-to-one NAT maps one private address to one public address.

</details>

### 2.4 (Objective 2.1)

**Q:** What is the purpose of a first hop redundancy protocol (FHRP)?

<details>
<summary>Show answer</summary>

**Answer:** An FHRP lets two or more routers share a **virtual IP address** used as the hosts' default gateway. If the active router fails, another takes over the virtual IP.

- **Why it matters:** Gateway redundancy improves availability without changing host settings.
- **Watch out / Compare:** A VIP is also used by load balancers as the shared address clients connect to.

</details>

### 2.5 (Objective 2.1)

**Q:** Scenario: A router uses one physical interface with multiple logical subinterfaces, each tagged for a different VLAN, to route between VLANs. What is this design called?

<details>
<summary>Show answer</summary>

**Answer:** **Router-on-a-stick**. Each **subinterface** is assigned to a VLAN and uses 802.1Q tagging on the trunk link.

- **Why it matters:** Subinterfaces are listed in routing technologies (objective 2.1).
- **Watch out / Compare:** A Layer 3 switch can route between VLANs using SVIs instead of a separate router.

</details>

### 2.6 (Objective 2.2)

**Q:** What is the difference between an access port and a trunk port?

<details>
<summary>Show answer</summary>

**Answer:** An **access port** belongs to one VLAN and carries untagged frames, usually to an end device. A **trunk port** carries multiple VLANs and tags frames with **802.1Q**.

- **Why it matters:** VLAN design depends on correct port modes.
- **Watch out / Compare:** The native VLAN on a trunk is untagged; both ends must use the same native VLAN.

</details>

## Domain 3.0: Network Operations (19%)

### 3.1 (Objective 3.1)

**Q:** What is the difference between a physical and a logical network diagram?

<details>
<summary>Show answer</summary>

**Answer:** A **physical diagram** shows actual devices, ports, cables and locations. A **logical diagram** shows relationships such as IP subnets, VLANs and traffic paths, regardless of physical placement.

- **Why it matters:** Good documentation speeds troubleshooting and change planning.
- **Watch out / Compare:** Rack diagrams and cable maps focus on physical layout.

</details>

### 3.2 (Objective 3.1)

**Q:** [____] means a vendor stops selling a product, while [____] means the vendor stops providing support such as updates.

<details>
<summary>Show answer</summary>

**Answer:** **End-of-life (EOL)** means a vendor stops selling a product, while **end-of-support (EOS)** means the vendor stops providing support such as updates.

Life-cycle planning should replace or isolate EOS equipment.

- **Why it matters:** Unsupported devices become security and reliability risks.
- **Watch out / Compare:** EOL and EOS are different milestones; a product can be EOL but still supported for a time.

</details>

### 3.3 (Objective 3.1)

**Q:** What are production, backup and baseline configurations?

<details>
<summary>Show answer</summary>

**Answer:** **Production** is the configuration currently running. A **backup** is a saved copy used for recovery. A **baseline (golden)** configuration is the approved standard used for comparison.

- **Why it matters:** Configuration management supports recovery and drift detection.
- **Watch out / Compare:** A backup may contain an old mistake; the baseline is the approved reference.

</details>

### 3.4 (Objective 3.1)

**Q:** Scenario: A firewall rule change caused an outage last month. Which process helps ensure future changes are requested, assessed, approved and tracked?

<details>
<summary>Show answer</summary>

**Answer:** **Change management**, including request process tracking, risk assessment, approval, a rollback plan and documentation.

- **Why it matters:** Change control reduces unplanned downtime.
- **Watch out / Compare:** Configuration management tracks configurations; change management governs how changes are made.

</details>

### 3.5 (Objective 3.2)

**Q:** How do SNMP traps differ from SNMP polling?

<details>
<summary>Show answer</summary>

**Answer:** With **polling**, the manager periodically queries agents (UDP 161). With **traps**, the agent sends an unsolicited alert to the manager (UDP 162) when an event occurs.

- **Why it matters:** Monitoring design uses both scheduled checks and event alerts.
- **Watch out / Compare:** Traps are not acknowledged in the same way as informs; polling can miss brief events between checks.

</details>

### 3.6 (Objective 3.2)

**Q:** Scenario: A monitoring system must authenticate and encrypt management data from network devices. Which SNMP version should be used?

<details>
<summary>Show answer</summary>

**Answer:** **SNMPv3**. It supports authentication and encryption. SNMPv2c uses community strings sent without encryption.

- **Why it matters:** SNMP versions differ mainly in security.
- **Watch out / Compare:** Community strings in v2c act like shared passwords and are exposed in cleartext.

</details>

## Domain 4.0: Network Security (14%)

### 4.1 (Objective 4.1)

**Q:** What are the three parts of the CIA triad?

<details>
<summary>Show answer</summary>

**Answer:** **Confidentiality** (only authorized access), **integrity** (data is not altered improperly), and **availability** (systems and data are accessible when needed).

- **Why it matters:** Security controls are often mapped to CIA goals.
- **Watch out / Compare:** Encryption mainly supports confidentiality; hashing supports integrity checks.

</details>

### 4.2 (Objective 4.1)

**Q:** How do RADIUS and TACACS+ differ?

<details>
<summary>Show answer</summary>

**Answer:** **RADIUS** uses UDP (1812/1813), encrypts only the password, and is common for network access such as 802.1X. **TACACS+** uses TCP 49, encrypts the full packet body, and separates authentication, authorization and accounting; it is often used for device administration.

- **Why it matters:** AAA protocol choice depends on use case and security needs.
- **Watch out / Compare:** Both provide AAA services, but their transport and encryption differ.

</details>

### 4.3 (Objective 4.1)

**Q:** Scenario: IoT sensors and building control systems cannot be patched often. How should they be placed on the network?

<details>
<summary>Show answer</summary>

**Answer:** On **separate network segments** (VLANs) with strict firewall rules limiting access to and from critical systems.

- **Why it matters:** Segmentation limits the impact if vulnerable devices are compromised.
- **Watch out / Compare:** Guest and BYOD networks should also be segmented from internal resources.

</details>

### 4.4 (Objective 4.1)

**Q:** A [____] is a single decoy system, while a [____] is a network of decoy systems designed to attract and study attackers.

<details>
<summary>Show answer</summary>

**Answer:** A **honeypot** is a single decoy system, while a **honeynet** is a network of decoy systems designed to attract and study attackers.

Deception technologies help detect and analyze attacker behavior.

- **Why it matters:** They are detective/deception controls, not primary prevention.
- **Watch out / Compare:** A honeynet is broader than one honeypot.

</details>

### 4.5 (Objective 4.2)

**Q:** Scenario: Several switch ports suddenly receive traffic meant for other hosts, and the switch's MAC address table is full of random entries. Which attack is likely?

<details>
<summary>Show answer</summary>

**Answer:** **MAC flooding**. The attacker floods fake source MAC addresses so the switch floods frames like a hub.

- **Why it matters:** This attack undermines the switch's normal forwarding privacy.
- **Watch out / Compare:** Port security limits how many MAC addresses a port may learn.

</details>

### 4.6 (Objective 4.2)

**Q:** How does ARP poisoning enable an on-path attack?

<details>
<summary>Show answer</summary>

**Answer:** The attacker sends forged ARP replies that associate the attacker's MAC address with another host's IP (often the gateway). Traffic is then sent to the attacker, who can read or alter it.

- **Why it matters:** ARP has no built-in authentication.
- **Watch out / Compare:** Dynamic ARP inspection and DHCP snooping help defend against ARP poisoning.

</details>

## Domain 5.0: Network Troubleshooting (24%)

### 5.1 (Objective 5.1)

**Q:** List the seven steps of the CompTIA troubleshooting methodology in order.

<details>
<summary>Show answer</summary>

**Answer:** 1) **Identify the problem**. 2) **Establish a theory of probable cause**. 3) **Test the theory** to determine the cause. 4) **Establish a plan of action** and identify potential effects. 5) **Implement the solution or escalate**. 6) **Verify full system functionality** and apply preventive measures. 7) **Document findings, actions, outcomes and lessons learned**.

- **Why it matters:** The methodology gives a repeatable order for troubleshooting scenarios.
- **Watch out / Compare:** Testing the theory comes before planning and implementing a fix.

</details>

### 5.2 (Objective 5.1)

**Q:** Scenario: A technician has tested a theory of probable cause and found it is not correct. What should happen next according to the methodology?

<details>
<summary>Show answer</summary>

**Answer:** **Establish a new theory** or **escalate**. Do not implement a fix based on a theory that was not confirmed.

- **Why it matters:** The test step decides whether to proceed or rethink.
- **Watch out / Compare:** If the theory is confirmed, the next step is to determine next steps to resolve the problem.

</details>

### 5.3 (Objective 5.1)

**Q:** When establishing a theory, approaches include [____] of the OSI model and [____].

<details>
<summary>Show answer</summary>

**Answer:** When establishing a theory, approaches include **top-to-bottom / bottom-up** of the OSI model and **divide and conquer**.

Questioning the obvious is also part of establishing a theory.

- **Why it matters:** Structured approaches narrow the search quickly.
- **Watch out / Compare:** Bottom-up starts at the physical layer; top-to-bottom starts at the application layer.

</details>

### 5.4 (Objective 5.1)

**Q:** Why should technicians determine whether anything has changed when identifying a problem?

<details>
<summary>Show answer</summary>

**Answer:** Recent changes (updates, new devices, moved cables, configuration edits) are common causes of new problems and point to where to investigate.

- **Why it matters:** Change history shortens diagnosis.
- **Watch out / Compare:** Also gather information, question users, identify symptoms and duplicate the problem if possible.

</details>

### 5.5 (Objective 5.2)

**Q:** Scenario: A fiber link between two switches does not come up after a patch. The cable tester shows continuity, but the two fiber strands were swapped at one end. What is the issue?

<details>
<summary>Show answer</summary>

**Answer:** **TX/RX transposed**. The transmit strand is connected to transmit instead of receive, so the link cannot establish.

- **Why it matters:** Fiber polarity mistakes are common after patching.
- **Watch out / Compare:** Swapping the two strands at one end corrects the polarity.

</details>

### 5.6 (Objective 5.2)

**Q:** What do increasing CRC errors on an interface often indicate?

<details>
<summary>Show answer</summary>

**Answer:** Frames are arriving corrupted, often due to **noise, interference, a damaged cable, bad termination or a duplex mismatch**.

- **Why it matters:** Interface counters help localize physical-layer problems.
- **Watch out / Compare:** CRC errors differ from drops caused by congestion, though both can reduce performance.

</details>

