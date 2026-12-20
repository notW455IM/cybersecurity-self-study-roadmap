
# 03 — Networking Fundamentals

Networking is the foundation of modern cybersecurity. Computers, servers, phones, and other devices communicate through networks. Understanding how this communication works is essential for penetration testing, network security, and digital forensics.

## Learning Objectives

By completing this phase, you should be able to:

- Explain how computer networks work.
- Understand the OSI and TCP/IP models.
- Understand IPv4 and IPv6 addressing.
- Explain TCP and UDP.
- Identify common network ports and protocols.
- Understand DNS, DHCP, ARP, and routing.
- Use basic network troubleshooting commands.
- Capture and inspect network traffic.
- Understand the fundamentals of network security.

## 1. Network Fundamentals

Study these concepts:

- What is a computer network?
- LAN, WAN, WLAN, and PAN.
- Client-server architecture.
- Peer-to-peer networks.
- Network topologies.
- Network devices: routers, switches, access points, and firewalls.
- Bandwidth, latency, and throughput.
- MAC addresses.

## 2. Network Models

Learn the two important networking models.

### OSI Model

Understand all seven layers:

1. Physical
2. Data Link
3. Network
4. Transport
5. Session
6. Presentation
7. Application

### TCP/IP Model

Understand its four layers:

1. Network Access
2. Internet
3. Transport
4. Application

Learn how data moves through these layers and why the models are useful for troubleshooting.

## 3. IP Addressing and Subnetting

Topics:

- What is an IP address?
- IPv4 addressing.
- IPv6 addressing.
- Public vs. private IP addresses.
- Static vs. dynamic IP addresses.
- Subnet masks.
- CIDR notation.
- Default gateways.
- Network and broadcast addresses.
- Basic subnetting calculations.

Practice identifying the network and host portions of an IPv4 address.

## 4. Network Protocols and Ports

Understand the purpose of common protocols.

| Protocol | Default Port | Purpose |
|---|---:|---|
| FTP | 21 | File transfer control |
| SSH | 22 | Secure remote access |
| Telnet | 23 | Remote terminal access |
| SMTP | 25 | Email transfer |
| DNS | 53 | Domain name resolution |
| DHCP | 67/68 | Automatic IP configuration |
| HTTP | 80 | Web communication |
| POP3 | 110 | Email retrieval |
| NTP | 123 | Time synchronization |
| IMAP | 143 | Email access |
| HTTPS | 443 | Encrypted web communication |
| SMB | 445 | Network file sharing |
| RDP | 3389 | Remote desktop access |

Learn the differences between TCP and UDP, and understand that port numbers identify services rather than individual devices.

## 5. Essential Network Services

Study:

- DNS: Domain Name System.
- DHCP: Dynamic Host Configuration Protocol.
- ARP: Address Resolution Protocol.
- NAT: Network Address Translation.
- ICMP: Internet Control Message Protocol.
- HTTP and HTTPS.
- TLS fundamentals.

Understand how a browser uses DNS, TCP, and TLS when connecting to a website.

## 6. Routing and Switching

Topics:

- What is a router?
- What is a network switch?
- Routing tables.
- Default routes.
- Static vs. dynamic routing.
- Ethernet frames.
- VLAN fundamentals.
- How devices communicate across different networks.

## 7. Network Troubleshooting Commands

Practice these commands in your own environment.

| Command | Purpose |
|---|---|
| `ip addr` | Display network interfaces and IP addresses |
| `ip route` | Display routing information |
| `ping` | Test network reachability |
| `traceroute` | Trace a network path |
| `ss -tuln` | Display listening TCP and UDP sockets |
| `ip neigh` | Display the neighbor table |
| `dig` | Query DNS records |
| `nslookup` | Query DNS information |
| `curl` | Make HTTP and other URL requests |
| `tcpdump` | Capture and inspect network packets |

On Windows, also learn:

- `ipconfig`
- `tracert`
- `nslookup`
- `netstat`

## 8. Network Traffic Analysis

Introduction to packet analysis:

- What is a packet?
- What is a packet capture?
- What is Wireshark?
- Understanding Ethernet, IP, TCP, and UDP headers.
- DNS request and response analysis.
- TCP three-way handshake.
- HTTP request and response inspection.
- Recognizing normal network communication.

Only capture traffic from your own devices or networks where you have permission.

## Practical Exercises

### Exercise 1 — Discover Your Network Configuration

- [ ] Run `ip addr` on Linux.
- [ ] Identify your network interface.
- [ ] Find your IPv4 address.
- [ ] Identify your default gateway using `ip route`.
- [ ] Find your DNS resolver configuration.
- [ ] Explain the difference between your IP address and MAC address.

### Exercise 2 — Test Network Connectivity

- [ ] Ping your default gateway.
- [ ] Ping a public IP address.
- [ ] Trace a route to a public destination.
- [ ] Compare the results.
- [ ] Explain what latency and packet loss mean.

### Exercise 3 — Understand DNS

- [ ] Query a domain using `dig`.
- [ ] Query the same domain using `nslookup`.
- [ ] Identify its A record.
- [ ] Find out what an AAAA record does.
- [ ] Explain the difference between a DNS resolver and an authoritative DNS server.

### Exercise 4 — Inspect Network Connections

- [ ] Run `ss -tuln`.
- [ ] Identify listening ports.
- [ ] Learn the difference between TCP and UDP.
- [ ] Identify at least five common network protocols.
- [ ] Explain why exposed services can create security risks.

### Exercise 5 — Introduction to Wireshark

- [ ] Install Wireshark from its official website.
- [ ] Capture traffic from your own machine.
- [ ] Identify DNS queries.
- [ ] Find TCP packets.
- [ ] Observe a TCP three-way handshake.
- [ ] Explain the source and destination IP addresses.

### Exercise 6 — Subnetting Practice

- [ ] Understand subnet masks.
- [ ] Convert an IPv4 address into binary.
- [ ] Identify network and host portions.
- [ ] Calculate the network address for a small example.
- [ ] Practice CIDR notation.

## Free Learning Resources

### 1. Cisco Networking Academy — Networking Basics

https://www.netacad.com/courses/networking-basics

- Beginner-friendly networking course.
- Network devices, protocols, and communication.
- IPv4 and IPv6 fundamentals.
- Wireless networking.
- Network troubleshooting and practical activities.

Self-paced course. Check the current course page for availability and enrollment conditions.

### 2. Cisco — CCNA: Introduction to Networks

https://www.netacad.com/courses/ccna-introduction-networks

- Network architectures and protocols.
- IP addressing and subnetting.
- Ethernet and switching.
- Routing fundamentals.
- Practical network configuration.

Use this as additional study material after completing Networking Basics.

### 3. Cloudflare Learning Center — DNS

https://www.cloudflare.com/learning/dns/what-is-dns/

- Understand DNS resolution.
- Learn about DNS servers.
- Understand DNS records.
- Explore recursive and authoritative DNS.

### 4. Wireshark Official Documentation

https://www.wireshark.org/docs/

- Learn packet capture fundamentals.
- Understand display filters.
- Inspect network protocols.
- Analyze captured traffic.

### 5. Practical Networking

https://www.practicalnetworking.net/

- Visual explanations of networking.
- IP addressing and subnetting.
- Routing and switching.
- Networking fundamentals.

## Recommended Tools

- Wireshark — Network traffic analysis.
- Cisco Packet Tracer — Network simulation.
- tcpdump — Command-line packet capture.
- dig — DNS troubleshooting.
- traceroute — Network path analysis.

Download tools only from their official websites.

## Completion Checklist

- [ ] I understand LAN, WAN, and network devices.
- [ ] I can explain the OSI and TCP/IP models.
- [ ] I understand IPv4 and IPv6.
- [ ] I can perform basic subnetting.
- [ ] I understand TCP and UDP.
- [ ] I recognize common ports and protocols.
- [ ] I understand DNS, DHCP, and ARP.
- [ ] I can use basic network troubleshooting commands.
- [ ] I can inspect basic network traffic with Wireshark.
- [ ] I completed the practical exercises.

## Next Phase

**04 — Programming and Scripting**

Learn Python, Bash, programming fundamentals, automation, and basic scripting for cybersecurity.
