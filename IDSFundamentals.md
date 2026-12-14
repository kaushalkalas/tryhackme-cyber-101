# IDS Fundamentals

- Intrusion Detection System (IDS)
- Types of ids
  1. Host Intrusion Detection System (HIDS) - installed in the particular host and detects only for that host
  2. Network Intrusion Detection System (NIDS) - detect in whole network
     
     <img width="859" height="1207" alt="image" src="https://github.com/user-attachments/assets/2636d0c7-a140-42ae-8024-d8d5195e5c78" />

- Detection Modes
  1. Signature-Based IDS
  2. Anomaly-Bases IDS
  3. Hybrid IDS
 
- Snort
- Snort is one of the most widely used open-source IDS solutions developed in 1998
- It uses signature-based and anomaly-based detections to identify known threats

<img width="3371" height="1028" alt="image" src="https://github.com/user-attachments/assets/3f8675a1-44cc-4d05-b2fa-82d3398898d2" />

- Rule format
- <img width="1140" height="279" alt="image" src="https://github.com/user-attachments/assets/30836017-ffda-4e5f-9c80-a8c3d14db3a4" />

- Rule Creation
- /etc/snort/rules/local.rules in this (use sudo)

- Rule Testing
- sudo snort -q -l /var/log/snort -i lo -A alert_fast -c /etc/snort/snort.lua

- Running Snort on PCAP Files
- sudo snort -q -l /var/log/snort -r YOUR_FILE.pcap -A alert_fast -c /etc/snort/snort.lua




