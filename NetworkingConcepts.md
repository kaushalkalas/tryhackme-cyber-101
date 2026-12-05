# OSI Model
- International Organization for Standardization (ISO) 
- The OSI (Open Systems Interconnection) model is a conceptual model developed by the International Organization for Standardization (ISO) that describes how communications should occur in a computer network. In other words, the OSI model defines a framework for computer network communications. Although this model is theoretical, it is vital to learn and understand as it helps grasp networking concepts on a deeper level. The OSI model is composed of seven layers:
  1. Physical Layer
  2. Data Link Layer
  3. Network Layer
  4. Transport Layer
  5. Session Layer
  6. Presentation Layer
  7. Application Layer
 
mnemonic: *P*lease *D*o *N*ot *T*hrow *S*hahi *P*anner *A*way
----
- Layer 1 - contains wires, physical devices
- Layer 2 - represents the protocol that enables data transfer between nodes on the same network segment
- Layer 3 - is concerned with sending data between different networks. In more technical terms, the network layer handles logical addressing and routing, i.e., finding a path to transfer the network packets between the diverse networks.
- Layer 4 - enables end-to-end communication between running applications on different hosts. Your web browser is connected to the TryHackMe web server over the transport layer, which can support various functions like flow control, segmentation, and error correction. Examples of layer 4 are Transmission Control Protocol (TCP) and User Datagram Protocol (UDP).
- Layer 5 - responsible for establishing, maintaining, and synchronising communication between applications running on different hosts. Examples of the session layer are Network File System (NFS) and Remote Procedure Call (RPC).
- Layer 6 - ensures the data is delivered in a form the application layer can understand. Layer 6 handles data encoding, compression, and encryption. An example of encoding is character encoding, such as ASCII or Unicode.
- Layer 7 - provides network services directly to end-user applications. Your web browser would use the HTTP protocol to request a file, submit a form, or upload a file.
- 
<img width="1441" height="596" alt="image" src="https://github.com/user-attachments/assets/d0c3c385-d8f4-4b7a-b975-5b9b59539e55" />

# TCP/IP
- TCP/IP stands for Transmission Control Protocol/Internet Protocol and was developed in the 1970s by the Department of Defense (DoD)
- Layers
  1. Application Layer: The OSI model application, presentation and session layers, i.e., layers 5, 6, and 7, are grouped into the application layer in the TCP/IP model.
  2. Transport Layer: This is layer 4.
  3. Internet Layer: This is layer 3. The OSI model’s network layer is called the Internet layer in the TCP/IP model.
  4. Link Layer: This is layer 2.
  
<img width="1746" height="475" alt="image" src="https://github.com/user-attachments/assets/28bf8b7d-6085-431f-827f-2cf406b3b43e" />

# IP Address and Subnetting
- An IP address comprises four octets, i.e., 32 bits. Being 8 bits, an octet allows us to represent a decimal number between 0 and 255. An IP address is shown in the image below
<img width="1140" height="487" alt="image" src="https://github.com/user-attachments/assets/08584ad4-4cf1-426e-b82d-31fa1cc2a30a" />
- 192.168.1.0 is the network address
- 192.168.1.255 is the broadcast address
- Both are reserved
- Private IP Address
  1. 10.0.0.0 - 10.255.255.255 (10/8)
  2. 172.16.0.0 - 172.31.255.255 (172.16/12)
  3. 192.168.0.0 - 192.168.255.255 (192.168/16)
- Routing passes data to forward networks

# UDP
- UDP (User Datagram Protocol) allows us to reach a specific process on this target host. UDP is a simple connectionless protocol that operates at the transport layer, i.e., layer 4. Being connectionless means that it does not need to establish a connection. UDP does not even provide a mechanism to know that the packet has been delivered.
- An IP address identifies the host; we need a mechanism to determine the sending and receiving process. This can be achieved by using port numbers. A port number uses two octets; consequently, it ranges between 1 and 65535; port 0 is reserved. (The number 65535 is calculated by the expression 216 − 1.)

# TCP
- TCP (Transmission Control Protocol) is a connection-oriented transport protocol
- 3 way Handshake
  1. SYN Packet: The client initiates the connection by sending a SYN packet to the server. This packet contains the client’s randomly chosen initial sequence number.
  2. SYN-ACK Packet: The server responds to the SYN packet with a SYN-ACK packet, which adds the initial sequence number randomly chosen by the server.
  3. ACK Packet: The three-way handshake is completed as the client sends an ACK packet to acknowledge the reception of the SYN-ACK packet.
     
 <img width="1280" height="640" alt="image" src="https://github.com/user-attachments/assets/56430243-5aea-485a-bdb2-e347a3f3a08e" />

# Encapsulation
- encapsulation refers to the process of every layer adding a header (and sometimes a trailer) to the received unit of data and sending the “encapsulated” unit to the layer below

# TELNET
- The TELNET (Teletype Network) protocol is a network protocol for remote terminal connection
- why we use telnet when SSH exists. TELNET sends everything, including passwords, in cleartext, which is why SSH, an encrypted protocol, replaced it for remote administration
