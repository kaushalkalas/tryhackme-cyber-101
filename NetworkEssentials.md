# Network Essentials

- DHCP (Dynamic Host Configuration Protocol) is an application-level protocol that relies on UDP; the server listens on UDP port 67, and the client sends from UDP port 68
- It follow 4 steps (DORA)
  1. DHCP Discover: The client broadcasts a DHCPDISCOVER message seeking the local DHCP server if one exists.
  2. DHCP Offer: The server responds with a DHCPOFFER message with an IP address available for the client to accept.
  3. DHCP Request: The client responds with a DHCPREQUEST message to indicate that it has accepted the offered IP.
  4. DHCP Acknowledge: The server responds with a DHCPACK message to confirm that the offered IP address is now assigned to this client.
     
 <img width="1280" height="793" alt="image" src="https://github.com/user-attachments/assets/b86565f0-cb6d-4036-ba0c-488ab7950b53" />

-------
- ARP (Address Resolution Protocol) makes it possible to find mac address of device on a same ethernet,
- to match a device's IP address to its physical MAC address on a local network so data can be delivered to the right hardware
- ICMP (Internet Control Message Protocol) Internet Control Message Protocol (ICMP) is mainly used for network diagnostics and error reporting
- 2 commands
  1. ping - It uses ICMP to test connectivity to a target system and measures the round-trip time (RTT)
  2. traceroute - It uses ICMP to discover the route from your host to the target
- The Internet protocol has a field called Time-to-Live (TTL) that indicates the maximum number of routers a packet can travel through before it is dropped.
- Routing algorithms
  1. OSPF (Open Shortest Path First) - routing protocol that finds the efficient path for data transfer contain network topology info
  2. EIGRP (Enhanced Interior Gateway Routing Protocol) - cisco, combination of different algo, contains network they can reach and cost, and then calculate most efficient path
  3. BGP (Border Gateway Protocol) - primary protocol, allows different networks to share data
  4. RIP (Routing Information Protocol) - simple protocol, contains network they can reach and no. of hops means routers required to get there
 - NAT (Network Address Translation) - idea is to use one public ip address to provide internet access to multiple private ip address
