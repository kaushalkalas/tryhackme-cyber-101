# SIEM

- Security Information and Event Management System
  
<img width="921" height="801" alt="image" src="https://github.com/user-attachments/assets/cf6a5fa1-6312-48de-8311-b2a80db793d7" />

- Log source divided into 2 categories
  1. host centric
  2. network
 
- Log sources
  1. windows Machine
     1. Event Viewer
  2. Linux Machine
     1. /var/log/httpd: Contains HTTP Request  / Response and error logs.
     2. /var/log/cron: Events related to cron jobs are stored in this location.
     3. /var/log/auth.log and /var/log/secure: Stores authentication-related logs.
     4. /var/log/kern: This file stores kernel-related events.
  3. Web Server
     1. basically they are just linux machines using apache web hosting so logs contain in /var/log/apache or /var/log/http

<img width="850" height="561" alt="image" src="https://github.com/user-attachments/assets/ae05ac79-8b78-422e-86a2-f851011f5e36" />

- Log Ingestion
- the process of collecting log data from servers, apps, network devices, and cloud services, then transporting and accepting it into a central platform for storage and analysis
  1. Agent / Forwarder - lightweight tool called agent that get installed in the endpoint
  2. syslogs
  3. manual uploads
  4. port forwarding

- **SIEM solution has detection rules that catch threats**

