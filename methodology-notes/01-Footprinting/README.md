# 🔍 Phase 01: Footprinting

[⬅️ Back to Main Portfolio](../../README.md)

> **Prerequisites:** Basic familiarity with the Linux command line, DNS concepts, and how web applications and IP addressing work.

> **⚠️ Disclaimer:** All tools, commands, and techniques documented in this repository are strictly for **educational purposes** and authorized security assessments. Unauthorized scanning or information gathering against targets without explicit written permission is illegal.

### What is Footprinting?
**Footprinting (Reconnaissance)** is the first phase of an ethical hack. Think of it like researching a building's blueprints and public directory before walking up to the front door:
* **Passive Recon:** Gathering public information without ever touching the target's servers (e.g., Google Dorks, `whois`, Shodan). The target cannot detect this.
* **Active Recon:** Directly interacting with the target's systems to gather info (e.g., `tcptraceroute`, DNS zone transfers). This leaves traces in logs.

### Quick Navigation
* [Most Used Tools & Commands](#most-used-tools--commands)
* [Recon-ng Framework](#recon-ng-framework)
* [Subdomain, DNS & Username Enumeration](#subdomain-dns--username-enumeration)
* [Additional & Breach Intelligence Tools](#additional--breach-intelligence-tools)
* [Google Dorking](#google-dorking)
* [Beginner Practice Checklist](#beginner-practice-checklist)

---

## Most Used Tools & Commands

### Search Engines & Threat Intelligence
* **[Google Hacking Database (GHDB)](https://exploit-db.com):** A searchable database of specialized Google search queries ("dorks") used to locate exposed files, login portals, webcams, PDFs, or misconfigured directories.
* **Shodan (`shodan`):** A search engine for internet-connected devices (servers, routers, webcams, IoT) and open ports—unlike Google, which indexes websites, Shodan indexes the servers behind them.
* **Hunter (`hunter.io`):** An OSINT tool used to find and verify professional email addresses and email naming formats (e.g., `first.last@company.com`) associated with a domain.

### Email & Host Harvesting (`theHarvester`)
Gathers emails, subdomains, hosts, and employee names from public search engines and certificate logs:
```bash
theHarvester -d example.com -b bing,crtsh,duckduckgo -l 300
```
> **💡 Command Breakdown:**
> * `-d` (**Domain**): The target domain you want to investigate.
> * `-b` (**Source / Backend**): Which search engines or databases to query.
> * `-l` (**Limit**): Maximum number of search results to process.

Queries a comprehensive list of data sources simultaneously for maximum coverage:
```bash
theHarvester -d example.com -l 200 -b anubis,baidu,bevigil,binaryedge,bing,bingapi,bufferoverun,brave,censys,certspotter,criminalip,crtsh,dnsdumpster,duckduckgo,fullhunt,github-code,hackertarget,hunter,hunterhow,intelx,netlas,onyphe,otx,pentesttools,projectdiscovery,rapiddns,rocketreach,securityTrails,sitedossier,subdomaincenter,subdomainfinderc99,threatminer,tomba,urlscan,virustotal,yahoo,zoomeye
```

### DNS Enumeration & Reverse Lookups (`dnsrecon` & `dig`)
> **💡 Beginner Concept:** Standard DNS turns a name (`example.com`) into an IP (`93.184.216.34`). A **Reverse Lookup** does the exact opposite—it takes an IP range and discovers which domain names live on those servers.

Performs a reverse DNS lookup across an IP address range to discover associated hostnames/URLs:
```bash
dnsrecon -r 190.1.1.1-190.255.255.255
```

Performs standard DNS enumeration on a target domain (NS records, MX mail servers, zone transfers, etc.):
```bash
dnsrecon -d example.com
```

Queries DNS records and returns the IP address of the server hosting the target domain:
```bash
dig example.com
```

Queries specifically for the Name Servers (`NS` — the servers that manage a domain's DNS records):
```bash
dig ns example.com
```

### Web-Based Recon & Infrastructure Analysis
* **[DNSDumpster](https://dnsdumpster.com):** Free domain research tool to visually map an organization's external attack surface, DNS records, and public IPs *(search using `example.com` without `www.`)*.
* **[Netcraft Research Tools](https://netcraft.com):** Commercial platform for deep infrastructure, hosting, and subdomain discovery.
* **[Netcraft Search DNS](https://netcraft.com):** Identifies the underlying operating system, web server technology, and hosting history of a domain.
* **[IP2Location](https://ip2location.com):** Identifies geographical location, ISP, ASN, and proxy/VPN details for a given IP address.
* **MHA (Mail Header Analyzer):** Analyzes raw email headers to trace the sender's path, mail servers, and timestamps (useful for phishing analysis).

### Network Path & Domain Registration
Traces the network route (every router/hop) to a target using TCP packets instead of ICMP (useful when firewalls block standard `ping` or `traceroute`):
```bash
sudo tcptraceroute example.com
```
*(Note: Depending on your Kali package setup, the binary is typically spelled `tcptraceroute`).*

Discovers subdomains passively (e.g., `https://example.com`, `https://example.com`) without needing `www.`:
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

> **💡 How Recon-ng Works (4-Step Workflow):**
> 1. **Create a Workspace** (keeps each project's data separate) $\rightarrow$ `workspaces create <name>`
> 2. **Load a Module** (pick a specific recon tool) $\rightarrow$ `modules load <module>`
> 3. **Set Options** (tell it your target) $\rightarrow$ `options set SOURCE <target>`
> 4. **Run** (execute and save to the database) $\rightarrow$ `run`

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
Create and verify an isolated workspace, then insert your target domain into the internal database:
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

Export the gathered intelligence to a clean HTML report:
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

* **Official Repository:** [guelfoweb/knockpy](https://github.com/guelfoweb/knockpy) *(GPL-3.0 License)*

Clones the repository, installs dependencies, and runs a subdomain scan (using passive recon and/or bruteforce):
```bash
git clone https://github.com
cd knockpy
pip3 install -r requirements.txt
knockpy -d example.com --recon --bruteforce
```
*(Note: Depending on your installation method, you can also run it via `python3 knockpy.py -d example.com --recon` or install it inside a virtual environment using `pip install .`)*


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
* * **[Have I Been Pwned](https://haveibeenpwned.com):** Checks if an email address or domain has been compromised in public data breaches.
* **[DeHashed](https://dehashed.com):** Search engine for leaked credentials and breach records.
* **[Have I Been Sold](https://haveibeensold.app):** Checks whether an email address has been exposed or traded on data-broker lists.

### Dark Web Search (Tor)
*(Requires Tor Browser or a Brave Private Window with Tor enabled)*
* **[OnionLand Search](https://onionland.io):** Search engine for indexing `.onion` hidden services on the Tor network.

---

## Google Dorking

**Google Dorking** uses advanced search operators to uncover sensitive files, exposed directories, or misconfigured servers indexed by search engines.

| Operator | What It Does | Example |
| :--- | :--- | :--- |
| **`site:`** | Restricts results to a specific website or domain | `site:example.com` |
| **`filetype:`** | Searches for specific file extensions (`pdf`, `xls`, `sql`, `env`) | `site:example.com filetype:pdf` |
| **`intitle:`** | Finds pages with specific words in the HTML page title | `intitle:"index of" scada` |
| **`inurl:`** | Finds pages with specific words inside the URL | `inurl:admin/login.php` |

Searches for exposed directory listings containing SCADA-related files:
```text
intitle:"index of" scada
```

---

## Beginner Practice Checklist

<details>
<summary><b>Click to expand: Hands-On Recon Workflow (Test Yourself on an Authorized Domain like <code>example.com</code>)</b></summary>
<br>

- [ ] **Step 1 (Registration Info):** Run `whois example.com` to find the domain's registrar and creation date.
- [ ] **Step 2 (DNS Servers):** Run `dig ns example.com` to identify its authoritative Name Servers.
- [ ] **Step 3 (Subdomains):** Run `subfinder -d example.com` or check **DNSDumpster** to map subdomains.
- [ ] **Step 4 (Emails & Hosts):** Run `theHarvester -d example.com -b bing,crtsh -l 100` to collect public hosts.
- [ ] **Step 5 (Google Dorking):** Test `site:example.com filetype:pdf` in a browser to see what public documents are indexed.

</details>


