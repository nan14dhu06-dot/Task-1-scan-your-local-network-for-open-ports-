Scan Your Local Network for Open Ports

Cyber Security Internship – Task 1

This project focuses on identifying active hosts, open ports, and exposed services within a local network using Nmap. The goal is to understand network visibility, evaluate potential security risks, and document findings professionally.

📌 Objectives

   -Discover devices active in the local network

   -Identify open TCP/UDP ports

   -Enumerate running services and versions

   -Detect potential security risks

  -Build foundational cybersecurity scanning skills



🛠 Tools Used

-Nmap – Port scanning & service enumeration

-Wireshark (optional) – Packet inspection

-Terminal / CMD / PowerShell



🚀 Steps Performed

1. Identified local IP range (e.g., 192.168.1.0/24)


2. Ran SYN scan:

nmap -sS 192.168.1.0/24


3. Performed version detection:

nmap -sV 192.168.1.10


4. Executed default scripts:

nmap -sC 192.168.1.10


5. Saved results and analyzed open services


6. Documented findings with screenshots




📊 Example Outputs Included

-SYN scan results

-Version detection output

-Script scan output

-Grepable and HTML-style summaries

-Network topology diagram

-Vulnerability summary mockups


🛡 Security Insights

-Identify unnecessary or risky services

-Check for outdated or vulnerable service versions

-Restrict sensitive ports like SSH, SMB, or HTTP

-Enforce patching and firewall rules


📝 Deliverables

-Detailed port scan report

-Multiple realistic screenshots

-Combined PDF report

-README documentation

✔ Outcome

This task demonstrates practical skills in:

-Ethical network scanning

-Reconnaissance & enumeration

-Identifying attack surfaces

author 
NANDHITHA V N 

Professional security reporting
