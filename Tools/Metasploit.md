# Metasploit

- Metasploit is the most widely used exploitation framework. Metasploit is a powerful tool that can support all phases of a penetration testing engagement, from information gathering to post-exploitation.
- The main components of the Metasploit Framework can be summarized as follows;
  1. msfconsole: The main command-line interface.
  2. Modules: supporting modules such as exploits, scanners, payloads, etc.
  3. Tools: Stand-alone tools that will help vulnerability research, vulnerability assessment, or penetration testing. Some of these tools are msfvenom, pattern_create and pattern_offset. We will cover msfvenom within this module, but pattern_create and pattern_offset are tools useful in exploit development which is beyond the scope of this module.
- Modules and categories under each one are listed below:
  1. Auxiliary - Any supporting module, such as scanners, crawlers and fuzzers, can be found here.
  2. Encoders - Encoders will allow you to encode the exploit and payload in the hope that a signature-based antivirus solution may miss them.
  3. Evasion - While encoders will encode the payload, they should not be considered a direct attempt to evade antivirus software. On the other hand, “evasion” modules will try that, with more or less success.
  4. Exploit - Exploits, neatly organized by target system.
  5. NOPs - NOPs (No OPeration) do nothing, literally. They are represented in the Intel x86 CPU family with 0x90, following which the CPU will do nothing for one cycle. They are often used as a buffer to achieve consistent payload sizes.
  6. Payloads - Payloads are codes that will run on the target system.
  7. Post - Post modules will be useful on the final stage of the penetration testing process listed above, post-exploitation.

- Use the different options like metasploit provided you can have a look with the help of search option ( search apache )
- Then with the help of use command you will use the option ( use xyz )
- show options to check what to set
- then exploit -z or run command to run

# Exploitation

- Port Scanning
- Vulnerabilities scanning - msf6 > use auxiliary/scanner/vnc/ use auxiliary/scanner/vnc/ard_root_pw    use auxiliary/scanner/vnc/vnc_login      use auxiliary/scanner/vnc/vnc_none_auth msf6 > use auxiliary/scanner/vnc/
- Exploitation - exploit/windows/smb/ms17_010_eternalblue

# Meterpreter

- Meterpreter is a Metasploit payload that supports the penetration testing process with many valuable components. Meterpreter will run on the target system and act as an agent within a command and control architecture. You will interact with the target operating system and files and use Meterpreter's specialized commands.

- Meterpreter also aims to avoid being detected by network-based IPS (Intrusion Prevention System) and IDS (Intrusion Detection System) solutions by using encrypted communication with the server where Metasploit runs (typically your attacking machine)
