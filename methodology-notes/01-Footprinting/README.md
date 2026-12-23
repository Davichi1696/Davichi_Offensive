🔍 Phase 01: Footprinting

⬅️ Back to Main Portfolio
Prerequisites: Basic understanding of TCP/IP, DNS, and how web browsers/servers communicate.
Goal: Learn how to gather publicly available information (OSINT) and map out a target's external footprint from a first-timer's perspective.
methodology-notes/01-Footprinting/README.md
📑 Table of Contents

• 1. What is Reconnaissance? (First-Timer Overview)
• 2. Passive vs. Active Recon
• 3. Essential Commands & Step-by-Step Breakdown
• 4. Visual Walkthrough

1. What is Reconnaissance? (First-Timer Overview)

Before running any port scans or testing for vulnerabilities, you need to understand what you are looking at. Reconnaissance (or Footprinting) is the process of collecting information about a target domain, IP range, or organization—such as subdomains, email addresses, technologies used, and exposed servers.

2. Passive vs. Active Recon

• Passive Recon: Gathering data from public sources without ever sending traffic directly to the target's servers (e.g., WHOIS lookups, search engine dorking, certificate transparency logs). The target has no way of knowing you are looking.
• Active Recon: Interacting directly with the target's infrastructure to observe responses (e.g., querying their DNS servers directly or checking HTTP headers).

3. Essential Commands & Step-by-Step Breakdown


Domain & DNS Enumeration

📌 Click to expand WHOIS & DNS Commands
bash
# 1. Check domain registration details and name servers
whois example.com

# 2. Query DNS records (A, MX, NS, TXT) to see where services are hosted
dig example.com ANY +noall +answer

# 3. Perform a reverse DNS lookup on an IP address
dig -x 93.184.216.34 +short
Usa el código con precaución.
• Why this matters: DNS records often reveal mail servers (MX), third-party cloud providers (TXT), and internal naming conventions before you even scan a single port.

Subdomain Discovery

📌 Click to expand Subdomain Enumeration Commands
bash
# Paste your custom subdomain tools here (e.g., subfinder, amass, assetfinder, gobuster dns)
subfinder -d example.com -silent
Usa el código con precaución.
• First-Timer Tip: Main websites (example.com) are usually heavily monitored, while forgotten subdomains (example.com or example.com) often run outdated software.

4. Visual Walkthrough

(Once you upload screenshots into assets/images/, link them here using ../../assets/images/your-image.png)

Figure 1: Sample DNS and subdomain enumeration output in a lab environment.
