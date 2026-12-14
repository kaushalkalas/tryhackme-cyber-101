# Firewall Fundamentals

- protects from unwanted traffic
<img width="1140" height="250" alt="image" src="https://github.com/user-attachments/assets/8101b99b-a842-4b77-90e6-e0b040038483" />

- Types of firewall
  1. stateless - works on layer 3 and 4 osi model
  2. statefull
  3. Proxy Firewall
  4. Next-Generation Firewall (NGFW) -This is the most advanced type of firewall that operates from layer 3 to layer 7 of the OSI model
 
  <img width="1140" height="1140" alt="image" src="https://github.com/user-attachments/assets/902325c7-2080-4c5a-b2d1-a37a81ec17b8" />

- rules
  1. Source address: The machine’s IP address that would originate the traffic.
  2. Destination address: The machine’s IP address that would receive the data.
  3. Port: The port number for the traffic.
  4. Protocol: The protocol that would be used during the communication.
  5. Action: This defines the action that would be taken upon identifying any traffic of this particular nature.
  6. Direction: This field defines the rule’s applicability to incoming or outgoing traffic.

 - Types of actions
   1. allow
   2. deny
   3. forward

- Directionality of Rules
  1. inbound
  2. outbound
  3. forwarding
 
- Windows Defender Firewall
- Built in microsoft tool

- Linux
  1. Netfilter
  2. ufw

