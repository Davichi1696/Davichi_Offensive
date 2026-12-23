🔍 Phase 01: Footprinting

[⬅️ Back to Main Portfolio](../README.md)

# OSINT & Footprinting (Reconnaissance)

> **⚠️ Disclaimer:** All tools, commands, and techniques documented in this repository are strictly for **educational purposes** and authorized security assessments. Unauthorized scanning or information gathering against targets without explicit written permission is illegal.

**Prerequisites:** Basic familiarity with the Linux command line, DNS concepts, and how web applications and IP addressing work.

---

## Most Used Tools & Commands

### Search Engines & Threat Intelligence
* **[Google Hacking Database (GHDB)](https://exploit-db.com):** A searchable database of specialized Google search queries ("dorks") used to locate exposed files, login portals, webcams, PDFs, or misconfigured directories.
* **Shodan (`shodan`):** A search engine for internet-connected devices (servers, routers, webcams, IoT) and open ports.
* **Hunter (`hunter.io`):** An OSINT tool used to find and verify professional email addresses associated with a specific domain.

### Email & Host Harvesting (`theHarvester`)
Gathers emails, subdomains, hosts, and employee names from public search engines and certificate logs:
```bash
theHarvester -d example.com -b bing,crtsh,duckduckgo -l 300
```

Queries a comprehensive list of data sources simultaneously for maximum coverage:
```bash
theHarvester -d example.com -l 200 -b anubis,baidu,bevigil,binaryedge,bing,bingapi,bufferoverun,brave,censys,certspotter,criminalip,crtsh,dnsdumpster,duckduckgo,fullhunt,github-code,hackertarget,hunter,hunterhow,intelx,netlas,onyphe,otx,pentesttools,projectdiscovery,rapiddns,rocketreach,securityTrails,sitedossier,subdomaincenter,subdomainfinderc99,threatminer,tomba,urlscan,virustotal,yahoo,zoomeye
```

### DNS Enumeration & Reverse Lookups (`dnsrecon` & `dig`)
Performs a reverse DNS lookup across an IP address range to discover associated hostnames/URLs:
```bash
dnsrecon -r 190.1.1.1-190.255.255.255
```

Performs standard DNS enumeration on a target domain (NS records, MX records, zone transfers, etc.):
```bash
dnsrecon -d https://example.com
```

Queries DNS records and returns the IP address of the DNS server responding for the target domain:
```bash
dig https://example.com
```

Queries specifically for the Name Servers (`NS`) of a target domain:
```bash
dig ns example.com
```

### Web-Based Recon & Infrastructure Analysis
* **[DNSDumpster](https://dnsdumpster.com):** Free domain research tool to map an organization's external attack surface, DNS records, and public IPs *(search using `example.com` without `www.`)*.
* **[Netcraft Research Tools](https://netcraft.com):** Commercial platform for deep infrastructure, hosting, and subdomain discovery.
* **[Netcraft Search DNS](https://netcraft.com):** Identifies the underlying operating system, web server technology, and hosting history of a domain.
* **[IP2Location](https://ip2location.com):** Identifies geographical location, ISP, ASN, and proxy details for a given IP address.
* **MHA (Mail Header Analyzer):** Analyzes raw email headers to trace the sender's path, mail servers, and timestamps.

### Network Path & Domain Registration
Traces the network route to a target using TCP packets instead of ICMP (useful when firewalls block standard ping/traceroute):
```bash
sudo tcptraceroute example.com
```
*(Note: Depending on your Kali package setup, the binary is typically spelled `tcptraceroute`).*

Discovers subdomains passively without needing `www.`:
```bash
subfinder -d example.com
```

Queries domain registration records to uncover registrar details, creation/expiration dates, and public contact info:
```bash
whois example.com
```

---

## Recon-ng Framework

**Recon-ng** is a modular, command-line OSINT framework (similar in interface to Metasploit) built for automating intelligence gathering on domains, contacts, and hosts.

### Initial Setup
Launch Recon-ng, install all available marketplace modules first, and search modules:
```bash
recon-ng
marketplace install all
modules search
```

### 1. Reverse Hostname Lookup from an IP
```bash
modules load reverse_resolve
modules load recon/hosts-hosts/reverse_resolve
options set SOURCE 192.0.2.1
run
```

### 2. Harvesting Domain Contacts & Hosts
```bash
recon-ng
modules load recon/domains-contacts/hunter_io
options set SOURCE example.com
run
```
*(Tip: You can also use `recon/domains-hosts/brute_hosts` to brute-force subdomains associated with the target).*

### 3. Working with Workspaces & Generating an HTML Report
Create and verify an isolated workspace, then insert your target domain:
```bash
workspaces
workspaces create my_workspace
workspaces list

db insert domains
# domain (TEXT): example.com
# notes (TEXT): [Press Enter]

show domains
```

Harvest hosts using brute-force and Bing modules, then resolve IPs and view results:
```bash
modules load recon/domains-hosts/brute_hosts
run

back
modules load recon/domains-hosts/bing_domain_web
run

modules load recon/hosts-hosts/reverse_resolve
run

show hosts
```

Export the gathered intelligence to an HTML report:
```bash
back
modules load reporting/html
options set FILENAME /home/attacker/Desktop/results.html
options set CREATOR YourName
options set CUSTOMER ClientName
run
```

### 4. Harvesting Personal / Contact Information
```bash
recon-ng
workspaces create recon_contacts
db insert domains
# domain (TEXT): example.com
# notes (TEXT): [Press Enter]

modules load recon/domains-contacts/whois_pocs
info
options set SOURCE example.com
run
```

### 5. Subdomains & IP Discovery via HackerTarget
```bash
recon-ng
modules load recon/domains-hosts/hackertarget
options set SOURCE example.com
run
```

---

## Subdomain, DNS & Username Enumeration

### Knockpy (Subdomain Scanner)
*Prerequisites: `python3`, `pip3`, `git`*
```bash
git clone https://github.com
cd knock
pip3 install -r requirements.txt
python3 knockpy.py example.com
```

### Fierce (DNS Reconnaissance)
Performs DNS scanning and locates non-contiguous IP space and hostnames:
```bash
fierce --domain example.com --wide
```

### Sherlock (Social Media Username OSINT)
Searches across hundreds of social networks to check where a specific username is registered:
```bash
sherlock target_username
```

Displays all checked platforms (including sites where the username was not found):
```bash
sherlock --print-all "target_username"
```

---

## Additional & Breach Intelligence Tools

* **[Pentest-Tools](https://pentest-tools.com):** Commercial web-based platform for subdomain enumeration, port scanning, and attack surface mapping.
* **[Wayback Machine (Archive.org)](https://archive.org):** Views historical snapshots of websites to uncover old endpoints, removed pages, or legacy technologies.
* **[BreachDirectory](https://breachdirectory.org):** Checks if email addresses or usernames have appeared in known password leaks.
* **[Have I Been Pwned](https://haveibeenpwned.com):** Checks if an email address or domain has been compromised in public data breaches.
* **[DeHashed](https://dehashed.com):** Search engine for leaked credentials and breach records.
* **[Have I Been Sold](https://haveibeensold.app):** Checks whether an email address has been exposed or traded on data-broker lists.

### Dark Web Search (Tor)
*(Requires Tor Browser or a Brave Private Window with Tor enabled)*
* **[OnionLand Search](https://onionland.io):** Search engine for indexing `.onion` hidden services on the Tor network.

---

## Google Dorking

**Google Dorking** uses advanced search operators to uncover sensitive files, exposed directories, or misconfigured servers indexed by search engines.

Searches for exposed directory listings containing SCADA-related files:
```text
intitle:"index of" scada
```
