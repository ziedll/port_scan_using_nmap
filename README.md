# port_scan_using_nmap
## Objective :  

The objective of this lab is to discover the Recon-ng tool to perform passive reconnaissance on an authorized target domain, gathering publicly available information such as subdomains, hosts, and contacts, and to understand how that exposed information could be used in later stages of an attack. 
## Tools used: 

Kali Linux VM  
## Lab execution:
### 1) Using nmap to scan open openports on the nmap official test domain “scanme.nmap.org” 
<img width="945" height="407" alt="image" src="https://github.com/user-attachments/assets/6c3032a7-dd73-485c-974c-5d92664ca639" />

### As we can see here, we were able to find four open ports: SSH (22), SMTP (25), HTTP (80), and nping-echo (9929). This corresponds to the Reconnaissance phase of the Cyber Kill Chain, where an attacker gathers information about the target's exposed services and potential entry points. 
### 2)	Using multiple flags to have detailed informations about the target we’re scanning

<img width="945" height="937" alt="image" src="https://github.com/user-attachments/assets/ba594466-adba-409c-85f5-9936cabed22a" />

### I switched to the root user because OS detection requires privileged access and won't work otherwise. I then ran “nmap -v -sT -sV -O scanme.nmap.org”, where -v enables verbose output printing extra information of the target, -sT performs a TCP connect scan, -sV detects service versions on open ports, and -O attempts to identify the operating system. The scan found three open ports: SSH (22), HTTP (80), and nping-echo (9929), plus a filtered SMTP port (25). It also identified the target as running on Linux.

### 3)	Trying multiple flags  from the nmap website to have a global understanding of nmap’s capabilities depending on the target we’re confronted to
<img width="945" height="451" alt="image" src="https://github.com/user-attachments/assets/2b963e7a-ca47-4072-9a33-5044d8f3f8e5" />


I tested several additional flags to see how each one changes the scan. “-p 22” limits the scan to a single port and “-p http” scans ports by service name. -sA runs an ACK scan, which doesn't find open ports but reveals firewall rules showing port 25 as filtered, meaning a firewall is blocking it. “-sI” is an idle scan, a stealth technique scanning a target without sending packets, but it didn’t work because it requires a zombie host to scan through. This showed me that each flag serves a specific purpose, so the right one depends on the situation.

## Conclusion: 
This lab showed me that port scanning is far more than just listing open ports: it is the foundation of how an attacker, or a defender, understands a system's exposure. By experimenting with different Nmap flags, I saw that every option reveals a different layer of information. This work supports several CompTIA Security+ SY0-701 objectives, notably those on attack surfaces and threat vectors (2.2), vulnerability management and scanning (4.3), security monitoring (4.4), and security assessments (5.5).

## Sources : 
•	Command-line Flags | NMAP Network Scanning. (s. d.). <a>https://nmap.org/book/port-scanning-options.html</a> 

•	NMAP - 101Labs.net. (s. d.). 101Labs.net. <a>https://www.101labs.net/comptia-security/lab-2-nmap/</a> 

