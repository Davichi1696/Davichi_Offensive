# 🛰️ Scanning & Network Discovery

[⬅️ Back to Main Portfolio](../../README.md)

> **Prerequisites:** Basic familiarity with the Linux terminal, IPv4 subnetting (CIDR notation like `/24`), MAC addresses, and TCP/UDP ports.

> **⚠️ Disclaimer:** All tools, commands, and techniques documented in this repository are strictly for **educational purposes** and authorized security assessments. Scanning networks or hosts without explicit written permission is illegal.

### What is Scanning?
**Scanning** is the second phase of an ethical hack. After gathering passive information during Footprinting, you actively probe the target network to discover live hosts, open ports, active network routes, and running services.

### Quick Navigation
* [Local Host Discovery (`arp-scan` & `netdiscover`)](#local-host-discovery-arp-scan--netdiscover)
* [Network Routing & Active Ports (`netstat` & `kill`)](#network-routing--active-ports-netstat--kill)
* [Social Engineering & Phishing Simulation (`HiddenEye`)](#social-engineering--phishing-simulation-hiddeneye)
* [Beginner Practice Checklist](#beginner-practice-checklist)

---

## Local Host Discovery (`arp-scan` & `netdiscover`)

> **💡 Beginner Concept:** Before scanning ports on a machine, you need to know which devices are actually online on your local network. ARP-based scanners send Address Resolution Protocol requests across your local subnet to map IP addresses to MAC addresses.

### ARP Scan
Sends ARP packets across the local network on a specific interface (`eth0`) to quickly list all active devices, their IP addresses, MAC addresses, and hardware vendors:
```bash
sudo arp-scan --interface=eth0 --localnet
```
> **💡 Command Breakdown:**
> * `--interface=eth0`: Specifies which network adapter to scan from (e.g., `eth0`, `wlan0`).
> * `--localnet`: Automatically calculates and scans the entire local subnet assigned to that interface.

### Netdiscover (Interactive Live Scanner)
Performs active and passive ARP reconnaissance on a specific interface and IP range, updating the terminal screen interactively in real time as devices appear:
```bash
sudo netdiscover -i vmnet8 -r 192.168.173.0/24
```
> **💡 Command Breakdown:**
> * `-i vmnet8`: Network interface to listen/scan on (such as a VMware virtual network adapter).
> * `-r 192.168.173.0/24`: Target IP range in CIDR notation (replace with your lab subnet).

<!-- Note: Remember to link or add your custom reachable-networks script from your local scripts folder here if you decide to publish it to GitHub! -->

---

## Network Routing & Active Ports (`netstat` & `kill`)

### Viewing the Routing Table
Displays the system's kernel IP routing table using numerical IP addresses instead of resolving hostnames:
```bash
netstat -nr
```
> **💡 Command Breakdown:**
> * `-n` (**Numeric**): Shows numerical IP addresses and port numbers instead of trying to resolve DNS names (much faster).
> * `-r` (**Route**): Displays the kernel routing table (gateways and network interfaces).

### Checking Listening Ports on Localhost
Lists all active TCP and UDP listening ports on your machine along with the Process ID (`PID`) and program name using each port:
```bash
netstat -tulnp
```
> **💡 Command Breakdown:**
> * `-t`: Show **TCP** connections.
> * `-u`: Show **UDP** connections.
> * `-l`: Show only **Listening** sockets (services waiting for incoming connections).
> * `-n`: Show **Numeric** addresses/ports.
> * `-p`: Show the **PID** and name of the program owning the socket *(run with `sudo` to see all system processes)*.

### Stopping a Process Occupying a Port
Terminates a running process by its Process ID (`PID`)—useful when a local web server or testing service is already occupying a port you need:
```bash
sudo kill <PID>
```
*(Tip: Use `sudo kill -9 <PID>` only if a process refuses to close normally, as `-9` forces an immediate shutdown).*

---

## Social Engineering & Phishing Simulation (`HiddenEye`)

> **💡 Beginner Concept:** Technical security controls can be bypassed if a user is tricked into handing over their credentials. In authorized engagements, security teams run **phishing simulations** to measure employee awareness and test defensive email/web filtering.

* **What is HiddenEye?** **HiddenEye** is a Python-based open-source social engineering toolkit used in controlled environments and security awareness training to simulate login pages, host local test servers, and study how credential-harvesting attacks work.
* **Reference Guide:** [HiddenEye - Modern Phishing Tool With Advanced Functionality (GeeksforGeeks)](https://www.geeksforgeeks.org/hiddeneye-modern-phishing-tool-with-advanced-functionality/)
* **Defensive Takeaway:** Always verify the exact domain name in the browser address bar, check TLS certificate details, and use phishing-resistant Multi-Factor Authentication (MFA/FIDO2) so captured passwords alone cannot compromise an account.

*(Tip: Before spinning up any local simulation server in a lab, use `sudo netstat -tulnp` to ensure port `80` or `8080` isn't already occupied by another service).*

---

## Beginner Practice Checklist

<details>
<summary><b>Click to expand: Hands-On Local Scanning Lab (Safe to run in your own VM lab)</b></summary>
<br>

- [ ] **Step 1 (Check Interfaces):** Run `ifconfig` or `ip a` to verify your VM network adapter name (`eth0`, `vmnet8`, etc.) and subnet.
- [ ] **Step 2 (Discover Live Hosts):** Run `sudo arp-scan --interface=eth0 --localnet` to find all active VMs on your virtual network.
- [ ] **Step 3 (Live Monitor):** Run `sudo netdiscover -i eth0 -r <your_subnet>/24` and observe how new devices appear dynamically.
- [ ] **Step 4 (Check Routing):** Run `netstat -nr` to verify which gateway IP routes your outbound traffic.
- [ ] **Step 5 (Audit Local Ports):** Run `sudo netstat -tulnp` to see what services are currently listening on your Kali machine.

</details>
