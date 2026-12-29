# 🗂️ Enumeration

[⬅️ Back to Main Portfolio](../../README.md)

> **Prerequisites:** Basic familiarity with the Linux terminal, TCP/UDP ports, the TCP 3-way handshake, and common network services recognition (SMB, NFS, SSH, FTP, TELNET, LDAP, Kerberos & HTTP(WEB)).

> **⚠️ Disclaimer:** All tools, commands, and techniques documented in this repository are strictly for **educational purposes** and authorized security assessments. Scanning or enumerating systems without explicit written permission is illegal.

### What is Enumeration?
**Enumeration** is the phase where you move from simply knowing *which* ports are open to extracting *specific details* from those services—such as exact software versions, operating systems, SMB shares, NFS mounts, web server configurations, and Active Directory roles.

### Quick Navigation
* [Nmap Core Flags & Scan Types](#nmap-core-flags--scan-types)
* [Fast Port Discovery & Service Auditing Workflows](#fast-port-discovery--service-auditing-workflows)
* [Firewall Evasion & Advanced TCP Scans](#firewall-evasion--advanced-tcp-scans)
* [Nmap Scripting Engine (NSE) & Automation (`SuperEnum`)](#nmap-scripting-engine-nse--automation-superenum)
* [Service-Specific Enumeration (SMB, NFS, SSH, FTP, Telnet, LDAP, Kerberos & HTTP(Web))](#service-specific-enumeration-smb-nfs-ssh-ftp-telnet-ldap-kerberos--httpweb)
* [Beginner Practice Checklist](#beginner-practice-checklist)

---

## Nmap Core Flags & Scan Types

> **💡 Beginner Concept:** Think of Nmap flags like building blocks. You combine a **Scan Type** (how packets are sent), **Target/Port Scope** (what to scan), and **Detection Level** (how deeply to inspect open ports).

| Flag | Category | What It Does |
| :--- | :--- | :--- |
| **`-sn`** | Host Discovery | **Ping Sweep:** Detects live IPs on a subnet without scanning any ports |
| **`-Pn`** | Host Discovery | **No Ping:** Skips host discovery and treats the target as online (essential when ICMP/ping is blocked) |
| **`-p-`** | Port Scope | Scans **all 65,535 TCP ports** instead of only the default top 1,000 |
| **`-sS`** | Scan Type | **TCP SYN (Stealth) Scan:** Sends `SYN` and stops before completing the 3-way handshake (fast, requires `sudo`) |
| **`-sT`** | Scan Type | **TCP Connect Scan:** Completes the full 3-way handshake (used when running without `sudo`) |
| **`-sU`** | Scan Type | **UDP Scan:** Scans UDP ports (slower, but critical for DNS, SNMP, and NFS) |
| **`-sV`** | Detection | **Service/Version Detection:** Probes open ports to identify the exact software and version running |
| **`-sC`** | Detection | **Default Scripts:** Runs Nmap's safe, standard NSE scripts (`--script=default`) |
| **`-O`** | Detection | **OS Detection:** Attempts to fingerprint the target's operating system (`--osscan-guess` forces a best guess) |
| **`-A`** | Detection | **Aggressive Scan:** Shortcut that enables `-O`, `-sV`, `-sC`, and `--traceroute` all at once |
| **`-v` / `-vvv`** | Output | **Verbosity:** Prints real-time progress and extra details as Nmap runs |
| **`-T4`** | Timing | Sets timing template to **Aggressive** (`T0` paranoid $\rightarrow$ `T5` insane; `T4` is standard for labs) |

> **💡 Tip:** You can change -sC and -sV for -sVC, or you can start with -sV just to take notes first of the version of the ports you already found open.


### Essential Starter Commands

Resolves a domain's IP address and checks if it responds to host discovery without scanning ports:
```bash
nmap -sn example.com
```

Performs a ping sweep across an entire `/24` subnet to list all active hosts:
```bash
nmap -sn 198.51.100.0/24
```

Scans **all 65,535 TCP ports** instead of only the default top 1,000
```bash
nmap -p- 198.51.100.0/24
```

Attempts to fingerprint the target's operating system
```bash
nmap -O 198.51.100.0/24
```

Scans a target even if ICMP ping is blocked by a firewall:
```bash
nmap -Pn 198.51.100.0
```

Runs a thorough enumeration scan (OS, versions, default scripts, traceroute):
```bash
sudo nmap -A -sC -sV 198.51.100.0
```

> **💡 Tip:** It is recommended to start the enumeration with **-p-** and **-O** parameters or that is how I started, allows me to take a look over the all ports and the OS, after this you can keep diging into the enviroment you are working on.

> **💡 Note:** Remember **this is just an random IP (198.51.100.0)** and you can change a IP for a complete pool of IPs or vice versa.

> **💡 Note:** Remember there are some parameters that required **SUDO** permissions such as **-O || -A**.

---

## Fast Port Discovery & Service Auditing Workflows

> **💡 Pro Tip (Two-Step Workflow):** Running `-sV -sC` across all 65,535 ports at once takes a long time. Instead, run a **fast sweep** to find open ports first, then run a **deep version/script scan** only on the ports that are actually open.

### Step 1: Fast Full-Port Sweep
Scans all 65,535 TCP ports quickly and saves the output in XML format (`-oX`), saving the file is optional:
```bash
sudo nmap -sS -p- -vvv --min-rate 6000 192.0.2.10 -oX open_ports.xml
```

*(Bonus One-Liner)* Extracts open port numbers automatically into a clean comma-separated list (e.g., `21,22,80,445`):
```bash
sudo nmap -p- --min-rate=1000 192.0.2.10 | grep '^[0-9]' | cut -d '/' -f 1 | tr '\n' ',' | sed s/,$//
```

### Step 2: Targeted Version & Vulnerability Scan
Once you know which ports are open, inspect their exact versions and save the report:
```bash
sudo nmap -sV -p 22,80,443 -vv -T4 192.0.2.10 -oX service_versions.xml
```

Runs deep detection (`-sV`, `-sC`, `-A`, `-O`) on specific discovered ports:
```bash
sudo nmap -sV -sC -p 21,22,80 --min-rate 6000 -vvv -A -O 192.0.2.10 -oX detailed_scan.xml
```

Runs Nmap's **`vuln` script category** against specific ports (such as SMB/RPC ports) to check for known CVEs and misconfigurations:
```bash
sudo nmap -sV --script vuln -p 135,139,445,49152-49158 --min-rate 6000 -vvv -A -O 192.0.2.10 -oX vuln_scan.xml
```

---

## Firewall Evasion & Advanced TCP Scans

When a firewall or Intrusion Detection System (IDS) filters standard probes, specialized TCP flag combinations help map how rules behave:

| Scan Type | Command | How It Works |
| :--- | :--- | :--- |
| **ACK Scan** | `sudo nmap -sA 192.0.2.10` | Maps firewall rulesets by distinguishing **filtered** vs. **unfiltered** ports (does not determine open/closed) |
| **Fragmented Packets** | `sudo nmap -sS -T4 -A -f -v 192.0.2.10` | Splits TCP headers across tiny IP fragments (`-f`) to evade basic stateless packet filters |
| **Decoy Scan** | `sudo nmap -D RND:10 192.0.2.10` | Generates 10 random decoy source IPs (`RND:10`) alongside your real IP to obscure scan origin in logs |
| **FIN Scan** | `sudo nmap -sF 192.0.2.10` | Sends packets with only the `FIN` flag set; RFC-compliant UNIX systems drop packets on open ports and send `RST` on closed ports |
| **Xmas Scan** | `sudo nmap -sX 192.0.2.10` | Sets `FIN`, `PSH`, and `URG` flags ("lit up like a Christmas tree"); works on RFC 793-compliant UNIX stacks |
| **IDLE / Zombie Scan** | `sudo nmap -sI 192.0.2.80 192.0.2.10` | Bounces the scan off an idle "zombie" host (`192.0.2.80`) by observing IP ID sequence increments |
| **List Scan** | `nmap -sL 198.51.100.0/24` | Lists every IP in the range and performs reverse-DNS lookups without sending packets to the targets |

*(Tip: Add `--disable-arp-ping` when scanning targets outside your local ARP broadcast domain or when ARP responses distort host discovery).*

---

## Nmap Scripting Engine (NSE) & Automation (`SuperEnum`)

### Understanding NSE Scripts
Nmap includes hundreds of built-in scripts written in **Lua** (`.nse` extension) stored locally on Kali Linux:
```bash
ls /usr/share/nmap/scripts/
```
> **💡 `-sC` vs. `--script`:**
> * `-sC` runs only the built-in **default** category of safe scripts.
> * `--script <name|category>` lets you run specific scripts (e.g., `--script=smb-os-discovery`) or entire categories (e.g., `--script=vuln`, `--script=safe`).

### SuperEnum (Automated Port Enumeration Wrapper)
* **Official Repository:** [p4pentest/SuperEnum](https://github.com/p4pentest/SuperEnum) *(GPL-3.0 License)*

**SuperEnum** is a Bash wrapper that reads a list of target IPs from a text file and automatically runs port-specific Nmap NSE scripts (configured via `commands.config`) along with service screenshots:
```bash
git clone https://github.com/p4pentest/SuperEnum.git
cd SuperEnum
chmod +x superenum
# Create a file containing target IP(s), e.g., echo "192.0.2.10" > targets.txt
sudo ./superenum
```

---

## Service-Specific Enumeration (SMB, NFS, SSH, FTP, Telnet, LDAP, Kerberos & HTTP(Web))

### SMB & NetBIOS Enumeration (Ports `137–139`, `445`)
Discovers shared folders, OS details, `NetBIOS_Domain_Name`, and `DNS_Tree_Name`:
```bash
nmap -p 445 --script=smb-enum-shares,smb-os-discovery 192.0.2.10
```

### NFS Share Enumeration (Ports `111`, `2049`)
1. **Confirm RPC & NFS exports:**
   ```bash
   nmap -sU -sT -p 111,2049 192.0.2.10 --script=rpcinfo,nfs-showmount
   showmount -e 192.0.2.10
   ```
2. **Mount an exposed share locally in your lab to audit permissions:**
   ```bash
   sudo mkdir -p /mnt/nfs
   sudo mount -t nfs 192.0.2.10:/share /mnt/nfs
   ls -la /mnt/nfs
   ```

### SSH & FTP Auditing (Ports `21`, `22`)
Checks supported SSH algorithms, host keys, and authentication methods:
```bash
sudo nmap --script ssh2-enum-algos,ssh-hostkey,ssh-auth-methods -p 22 192.0.2.10
```

Checks if FTP allows anonymous login (`ftp-anon`):
```bash
nmap -p 21 --script=ftp-anon 192.0.2.10
```

### Web Server Vulnerability Scanning (`Nikto`)
Scans a web server for outdated software, dangerous default files, and insecure HTTP headers:
```bash
nikto -h http://example.com
```

## Beginner Practice Checklist

> **🎯 Goal:** Use this checklist on your next lab machine or CTF target to build a repeatable enumeration habit from scratch.

### Phase 1: Host & Port Discovery
- [ ] **Verify target reachability:** Run a ping sweep (`nmap -sn`) or skip ping (`-Pn`) if ICMP is blocked.
- [ ] **Find all open TCP ports:** Run a fast full-port scan (`sudo nmap -sS -p- --min-rate 5000 <TARGET_IP>`) so you don't miss high-numbered ports.
- [ ] **Check key UDP services:** Run a targeted UDP scan (`sudo nmap -sU --top-ports 20 <TARGET_IP>`) to catch DNS (`53`), SNMP (`161`), or NFS (`2049`).

### Phase 2: Service & Version Fingerprinting
- [ ] **Identify exact software versions:** Run `-sV -sC -O` *only* on the open ports you discovered in Phase 1.
- [ ] **Save your scan outputs:** Export results (`-oN` or `-oX`) into a dedicated lab folder so you never have to re-scan the same host twice.
- [ ] **Note the Operating System & Architecture:** Confirm whether you are dealing with Linux or Windows (and whether Active Directory ports like `88`, `389`, or `445` are open).

### Phase 3: Deep Service-Specific Enumeration
- [ ] **If HTTP/HTTPS (`80`, `443`, `8080`) is open:** Check web technologies, inspect page source/robots.txt, and run a web scanner (`nikto`) or directory brute-forcer.
- [ ] **If SMB (`139`, `445`) is open:** Enumerate shares and OS/domain details using `smb-enum-shares` and `smb-os-discovery`.
- [ ] **If NFS (`111`, `2049`) is open:** Check available exports with `showmount -e <TARGET_IP>` and inspect mount permissions.
- [ ] **If FTP (`21`) or SSH (`22`) is open:** Test for anonymous FTP login (`ftp-anon`) and check SSH authentication methods.

### Phase 4: Documentation & Next Steps
- [ ] **Highlight unusual ports or outdated versions:** Write down 2–3 promising entry points to research in the **Vulnerability Analysis** phase.
- [ ] **Capture clean screenshots:** Save terminal outputs of key findings for your lab notes or report.

