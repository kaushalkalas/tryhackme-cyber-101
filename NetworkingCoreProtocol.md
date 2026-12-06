# Networking Core Protocol

- Domain Name System (DNS) which is responsible for properly mapping a domain name to an IP address
- A record: The A (Address) record maps a hostname to one or more IPv4 addresses. For example, you can set example.com to resolve to 172.17.2.172.
- AAAA Record: The AAAA record is similar to the A Record, but it is for IPv6. Remember that it is AAAA (quad-A), as AA and AAA would refer to a battery size; furthermore, AAA refers to Authentication, Authorization, and Accounting; neither falls under DNS.
- CNAME Record: The CNAME (Canonical Name) record maps a domain name to another domain name. For example, www.example.com can be mapped to example.com or even to example.org.
- MX Record: The MX (Mail Exchange) record specifies the mail server responsible for handling emails for a domain.
- File Transfer Protocol (FTP) is designed to transfer files ( ftp ip )
- Simple Mail Transfer Protocol (SMTP) defines how a mail client talks with a mail server and how a mail server talks with another ( telnet ip 25 )
- Post Office Protocol version 3 (POP3) is designed to allow the client to communicate with a mail server and retrieve email messages ( telnet ip 110 )
- to maintaining a synchronized mailbox across multiple devices is Internet Message Access Protocol (IMAP) ( telnet ip 143 )
  
  <img width="1266" height="582" alt="image" src="https://github.com/user-attachments/assets/637c1b00-6db9-485a-8339-c12423a3696b" />
