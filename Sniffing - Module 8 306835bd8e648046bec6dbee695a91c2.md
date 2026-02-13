# Sniffing - Module 8

- **Focus on "Fail-Open":** Remember that MAC flooding turns a switch into a hub. This is a classic exam question.
- **Tool Identification:** Be able to identify `Wireshark` for analysis, `Tcpdump` for command-line capture, and `Ettercap` for MITM.
- **OSI Layer:** Remember that Sniffing primarily operates at **Layer 2 (Data Link)** and **Layer 3 (Network)**.

### **Tools for sniffing**

### 1. General Packet Sniffing & Analysis

These tools are used to monitor, capture, and decode network traffic.

- **Wireshark:** The industry-standard tool for capturing and interactively browsing network traffic.
    - **Key Feature (Follow TCP Stream):** Used to reconstruct a data stream as the application layer sees it, often revealing cleartext credentials (e.g., in Telnet or HTTP sessions).
- **Capsa Portable Network Analyzer:** A portable diagnostics tool used for performance analysis and detecting attacks like ARP poisoning or flooding.
- **OmniPeek:** Provides real-time visibility and expert analysis; it can display the geographical location of public IP addresses from captured packets on a map.
- **Hardware Protocol Analyzers:** High-end devices like the **Xgig 1000** or **SierraNet M1288** that capture data at the physical layer without dropping packets during high traffic.

### 2. MAC & Switch Attack Tools

These are used to manipulate switch behavior to facilitate sniffing in a switched environment.

- **macof:** A utility from the **dsniff** suite used for **MAC Flooding**. It floods a switch with random MAC/IP pairs to fill its CAM table and force it into "fail-open" mode.

### 3. DHCP Attack Tools

Used for exhausting IP pools (starvation) or setting up malicious servers to intercept traffic.

- **Yersinia:** A multi-protocol framework frequently cited for performing **DHCP Starvation** attacks.
- **Other DHCP Tools:** Metasploit, Hyenae, DHCPig, and Gobbler.
- **mitm6:** Specifically used for IPv6-based DHCP attacks.

### 4. ARP Spoofing & Poisoning Tools

These tools allow an attacker to sit in the middle of a connection (MITM) by spoofing address mappings.

- **arpspoof:** Redirects packets on a LAN by forging ARP replies to place the attacker between two hosts.
- **bettercap / Ettercap:** Comprehensive MITM frameworks used for ARP poisoning, sniffing, and session hijacking.
- **Habu:** A hacking toolkit that provides commands for ARP poisoning, sniffing, and DHCP starvation.

### 5. DNS Poisoning Tools

Used to redirect users to malicious websites by providing false IP address resolutions.

- **DerpNSpoof:** A specific tool for DNS poisoning that assists in spoofing DNS query packets for targeted hosts.

### 6. MAC Spoofing (Identity Theft)

Tools used to change a machine's hardware address to impersonate another device or bypass filtering.

- **Technitium MAC Address Changer (TMAC):** A common tool for changing the MAC address of a network adapter.
- **SMAC:** Another widely cited tool for Windows-based MAC address spoofing.