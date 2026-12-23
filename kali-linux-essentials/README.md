# 🐉 **Kali Linux Essentials & Basic Commands**

[⬅️ Back to Main Portfolio](../README.md)

> **Prerequisites:** Basic familiarity with how an operating system works *(or start with the Linux Architecture guide below if you are brand new)*.

> **Goal:** Build confidence in the Linux terminal by learning essential navigation, file management, permission, and networking commands—explained from a first-timer's perspective.

> [!WARNING]
> **Disclaimer:** All commands, methodologies, and configurations documented here are strictly for educational purposes and authorized security assessments in controlled lab environments.



## 📑 Table of Contents
* [1. Terminal Navigation & File System Architecture](#1-terminal-navigation--file-system-architecture)
* [2. User Management & File Permissions](#2-user-management--file-permissions)
* [3. Terminal Navigation, File Manipulation & Creation](#3-terminal-navigation-file-manipulation--creation)
* [4. Apps installations](#4-Apps-installations)
* [5. Networking & Connectivity Basics](#5-networking--connectivity-basics)


## **1. Terminal Navigation & File System Architecture**

**First-timer tip:** Unlike Windows (C:\), Linux starts everything at the root directory (/). Your personal workspace is always /home/kali (represented by ~).

### 🛠️ Architecture

The main directory root (/) of the filesystem is at the top of the tree, and the following are the most important subdirectories to know:

### 📂 Linux Filesystem Architecture (`/`)

<details open>
<summary><b>🧭 Click to Expand/Collapse Core Linux Directories</b></summary>

| Directory / File | Purpose (First-Timer Explanation) | Practical Example / Security Note |
| :--- | :--- | :--- |
| **`/bin`** | Essential user application binaries (similar to `.exe` files in Windows). | Core commands like `ls`, `cp`, and `cat` live here. |
| **`/boot`** | Contains all critical files required to start up (boot) the operating system. | Linux kernel (`vmlinuz`) and bootloader configs. |
| **`/dev`** | Device files representing physical and virtual hardware components. | `sda1` (your main storage drive/partition). |
| **`/etc`** | System-wide configuration files that control how programs and services start and behave. | Network configs, user lists, and service settings. |
| **`/etc/sudoers`** | Controls which users or groups can run commands with administrator (`root`) privileges. | High-value target during privilege escalation audits. |
| **`/etc/apt/sources.list`** | Lists the software repositories where `apt` downloads and installs packages from. | Used when updating Kali or adding third-party tool repos. |
| **`/home`** | Personal workspace folders (`Desktop`, `Downloads`, etc.) for every standard user. | `/home/kali` (excludes the `root` user). |
| **`/lib`** | Shared program libraries required by essential binaries (similar to Windows `.dll` files). | Kernel modules and core C libraries. |
| **`/media`** | Automatic mount point for removable devices like USB drives and CDs. | `/media/usb-drive` |
| **`/mnt`** | Manual mount point for temporary filesystems or external partitions (e.g., a Windows drive). | Deleting files here will not break the core Linux OS. |
| **`/opt`** | Optional third-party software, add-on applications, and custom tools. | Great place to store cloned GitHub tools or external exploits. |
| **`/root`** | The personal home directory of the all-powerful `root` (administrator) user. | Located directly under `/` instead of inside `/home`. |
| **`/sbin`** | System binaries meant primarily for administrative tasks run by `root`. | Tools like `ifconfig`, `fdisk`, and `iptables`. |
| **`/srv`** | Data and files served by system services hosted on the machine. | Web server files (e.g., Apache/Nginx) or FTP directories. |
| **`/tmp`** | Temporary files created by programs and users—automatically wiped on reboot. | Commonly used to drop scripts or payloads during CTFs. |
| **`/usr`** | Secondary hierarchy containing user utilities, documentation, and non-essential programs. | `/usr/share/wordlists` (where `rockyou.txt` lives in Kali!). |
| **`/var`** | Variable data files that constantly change while the system runs. | System logs (`/var/log`), emails, and local databases. |

</details>

## **2. User Management & File Permissions**

### 👤 User & Permission Management

Shows which user you are currently logged in as:
```bash
whoami
```

Switches to the superuser (root)—requires your current user to belong to the sudo group:
```bash
sudo su
```

Switches to whichever specific user account you want:
```bash
su <username>
```
Allows changing the password of the current user:
```bash
passwd 
```

Allows changing the password of a specific user I choose:
```bash
sudo passwd <username> (kali, root)
```

 Creates a new user. You can access this account directly from root or by switching users:
```bash
sudo adduser <username>
```

Deletes the specified user along with their home directory:
```bash
sudo deluser <username_to_delete> --remove-home
```

Shows which groups my user belongs to:
```bash
id
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/e2d166f9-a08f-4bb8-9972-d6eb2f8263a7" alt="Linux User, Group, and File Permissions Breakdown" width="600">
  <br>
  <em>Figure 1: Visual breakdown of Linux user/group ownership, permission strings, and octal notation.</em>
</p>


#### Breakdown of the Output
* **`uid=1000(kali)` (User ID):** Your unique user identification number (`1000`) and username (`kali`). Linux identifies you by this number behind the scenes, not by your username. *(Note: `0` is always the `root` superuser).*
* **`gid=1000(kali)` (Primary Group ID):** The main group assigned to your user. Whenever you create a new file, it automatically belongs to this group. *(Note: Standard regular users usually start at ID 1000, while numbers 1–999 are reserved for system and background service accounts).*
* **`groups=1000(kali),27(sudo)` (All Groups):** Every group your user belongs to, including secondary groups. For example, belonging to `27(sudo)` means you are allowed to run administrative commands using `sudo`. *(Note: If you are added to a new group, you must log out and log back in—or run newgrp—for it to appear here).*


Used to check and validate the groups on the system:
```bash
getent <group>
```

Adds a user to a specific group:
```bash
sudo usermod -a -G <group> <username> 
```

Removes a user from a specific group:
```bash
sudo gpasswd --delete <user> <group>
```
### 📂To change file permissions you could use
**chmod**
<br>
In the following section is going to be explained

Displays the built-in help menu and usage reference for the chmod command directly in the terminal
```bash
chmod --help
```
**ugoa = u(ser) g(roup) o(others) a(ll)**

• u = User (The Owner): This is you (or whichever single account owns the file). Changing u only affects the person who owns the file.
<br>
• g = Group: A specific team or group of users assigned to the file (for example, sudo or developers). Changing g affects everyone who belongs to that group.
<br>
• o = Others: Everyone else on the computer who is not the owner and not in the file's group.
<br>
• a = All: A shortcut for everyone (u + g + o combined). Use this when you want to apply the exact same permission rule to all three categories at once.
<br>


Changes permissions so all users can read, write, and execute the file (note: the creator/owner is included in "all"):
```bash
chmod a+rwx <file_to_change_permissions>
```
Or with numbers instead:
```bash
chmod 777 <file_to_change_permissions>
```

Changes permissions so only the user (owner) can read, write, and execute the file (note: permissions for the group and others remain unchanged):
```bash
chmod u+rwx <file_to_change_permissions>
```
Or with numbers instead:
```bash
chmod 700 <file_to_change_permissions>
```

Removes read and write permissions from the user (owner), and removes only read permissions from others:
```bash
chmod u-rw,o-r <file_to_change_permissions>
```

## 3. Terminal Navigation, File Manipulation & Creation

> **Important Note:** When navigating between directories using paths, you must wrap directory names that contain spaces in quotes (`" "` or `' '`).

* **Color Coding in Terminal:** Blue = Directories | White = Regular Files

---

Moves up three directory levels in the filesystem hierarchy:
```bash
cd ../../..
```

Lists files and directories in long format, showing permissions, owner, group, size, and last modified date:
```bash
ls -l
```

Lists all files (including hidden files starting with `.`) in long format:
```bash
ls -a -l
```

Lists all files (including hidden ones) in long format and appends indicator symbols (`/` for directories, `*` for executables):
```bash
ls -Fla
```

Displays the last 1,000 commands used in the terminal (adding a number like `history 10` displays the last 10 commands):
```bash
history
```

Clears the terminal screen:
```bash
clear
```

Creates a new directory (wrap the name in quotes `' '` to create a folder with spaces in its name):
```bash
mkdir 'folder name'
```

Creates two separate directories (`ethernal` and `maquina`) at once:
```bash
mkdir ethernal maquina
```

Creates a parent directory (`nueva`) and two subdirectories (`nmap` and `exploit`) inside it simultaneously *(note: remove the space after `nombrecarpeta` if you want a single folder name)*:
```bash
mkdir -p nueva/{nmap,exploit}
```

Deletes an empty directory (quotes are not needed if the directory name is a single word):
```bash
rmdir 'Empty Directory'
```

Recursively deletes a directory along with all files and subdirectories inside it:
```bash
rm -r 'Full Directory'
```

Renames a directory (works for both empty and populated directories):
```bash
mv old_folder new_name
```

Renames a directory and prompts for confirmation (`-i` interactive mode) before overwriting if a folder with the target name already exists:
```bash
mv -i old_folder new_name
```

Displays the full path of your current working directory:
```bash
pwd
```

Opens the manual page for any command or application, showing its description, syntax, and available flags:
```bash
man any_application
```

Locates the binary, source, and manual page files for a specific command or tool (e.g., `aircrack-ng`):
```bash
whereis aircrack-ng
```

Searches for a specific file starting from the root directory `/` across all subdirectories *(note: searching from `/` produces a lot of output; narrow it down like `find /etc` if you know the approximate directory, or use `.*` to match any file extension)*:
```bash
find / -type f -name linuxbasicsforhackers.pdf
```

Searches for files or directories matching "flag" (`bandera`) and filters the output using `grep` *(note: standard `find` syntax uses `-name "*bandera*"`)*:
```bash
find / -name "*bandera*" 2>/dev/null | grep bandera
```
* **`*` (Wildcard):** Matches any character(s) or number(s).

Searches for files matching `bandera*.txt` (or exact filename `ftpusers`) while hiding permission errors:
```bash
find / -name "bandera*.txt" 2>/dev/null
find / -name "ftpusers" 2>/dev/null
```
* **`*` (Wildcard):** Matches any character(s) or number(s).
* **`2>/dev/null`:** Redirects standard error messages (file descriptor `2`) to `/dev/null` so "Permission denied" errors are hidden from the output.

Finds all directories where your current user has write permissions while suppressing error messages:
```bash
find / -writable -type d 2>/dev/null
```

Displays all currently running processes across the entire system (for all users, unlike the basic `ps` command):
```bash
ps aux
```

Filters running system processes to find a specific process by name using `grep`:
```bash
ps aux | grep process_name
```

Copies a file to a target directory with a new filename:
```bash
cp oldfile /root/newdirectory/newfile
```

Recursively copies a file or directory (`-r`) to a new location or filename:
```bash
cp -r source_item copied_item_name
```

Renames a file or moves it to another directory:
```bash
mv current_name new_name
```

Moves a file from its current path directly into your active working directory (represented by the dot `.`):
```bash
mv /path/to/file .
```

Moves a file cleanly from its original location to a specific destination path (best practice for moving files):
```bash
mv /path/to/file /new_path/
```

Reads and prints the entire contents of a file in the terminal (can be combined with `| grep` to filter specific text):
```bash
cat file.txt
```

Displays the first 10 lines of a file (you can change `-10` to any number, and combine with `| grep` to filter):
```bash
head -10 file.txt
```

Displays the last 20 lines of a file (note: no space between `-` and `20`; can also be combined with `| grep`):
```bash
tail -20 file.txt
```

Replaces all occurrences of `mysql` with `MYSQL` inside `~/Prueba` and saves the output to `Prueba2` (`s` = substitute/search, `g` = global replacement across every match on each line):
```bash
sed 's/mysql/MYSQL/g' ~/Prueba > Prueba2
```

Opens a file in the Nano terminal text editor so you can read and modify its contents:
```bash
nano file.txt
```

Creates a new empty file with any extension you specify:
```bash
touch file.txt
```

Creates a hidden file (any file starting with a dot `.` is hidden by default in Linux):
```bash
touch .hidden.extension
```

Writes text into a file (overwriting existing content with `>`, or appending to the bottom without overwriting using `>>`):
```bash
echo "Text to write" > filename.txt
echo "Additional line" >> filename.txt
```

Converts an `.xml` file (such as an Nmap scan report) into an `.html` file:
```bash
xsltproc Ethernal.xml -o Ethernal.html
```

Displays the hardware architecture of the machine (e.g., `x86_64`, `aarch64`):
```bash
uname -m
```

Displays detailed information about the operating system version and distribution:
```bash
lsb_release -a
```

Creates a `root.zip` archive and recursively compresses all files and subdirectories inside `/root`:
```bash
zip -r root.zip /root
```

Decompresses a `.gz` (Gzip) compressed file:
```bash
gunzip file.gz
```

Identifies the true file type by inspecting its file headers (regardless of its file extension):
```bash
file filename
```

Counts the total number of lines in a file:
```bash
wc -l file.txt
```

Sorts a file, removes duplicate lines (`-u`), and counts how many unique lines remain:
```bash
sort -u file.txt | wc -l
```
Compares two wordlists (dictionaries) and counts how many identical lines they have in common:
```bash
comm -12 <(sort kaonashiWPA100M.txt) <(sort /usr/share/john/password.lst) | wc -l
```

Finds unique lines in `archivopequeno.txt` that do not exist in `kaonashiWPA100M.txt` and appends them to the end of `kaonashiWPA100M.txt` without printing the output to the terminal:
```bash
comm -23 <(sort -u archivopequeno.txt) <(sort -u /home/kali/Wordlist/kaonashiWPA100M.txt) | sudo tee -a /home/kali/Wordlist/kaonashiWPA100M.txt > /dev/null
```

#### Quick Reference Table for `comm`

| Flag | Meaning |
| :--- | :--- |
| **`-12`** | Lines common to both files |
| **`-23`** | Lines unique to the first file |
| **`-13`** | Lines unique to the second file |

---

Connects remotely to another machine over SSH using a specific username and IP address:
```bash
ssh user@ip
```



## **4. Apps installations**

### Application Installation Commands

#### 1. APT Option
Updates the local package list so your system knows about the latest available software versions:
```bash
sudo apt update
```

Upgrades all currently installed packages on your system to their newest versions:
```bash
sudo apt upgrade
```

Installs a specific application from the official repositories:
```bash
sudo apt install app_name
```

#### 2. GitHub Option
> **Best Practice:** If you are downloading a tool from GitHub, create a dedicated directory for it inside your `Tools` folder first.

Find the repository on GitHub, copy its clone URL from the documentation, and download it locally:
```bash
git clone https://github.com
```

Install the required Python 3 dependencies listed in the repository (or follow the specific installation steps in the project's README):
```bash
pip3 install -r requirements.txt
```

#### 3. `.deb` Package Option
Installs a local Debian (`.deb`) package file directly:
```bash
sudo dpkg -i filename.deb
```

#### Installing `pip2` for Legacy Python 2 Tools
*(Use this if a legacy tool requires Python 2 and `pip` fails to install modules)*

Downloads the Python 2.7 `get-pip.py` installation script:
```bash
curl https://pypa.io --output get-pip.py
```

Runs the script with Python 2 to install `pip2`:
```bash
sudo python2 get-pip.py
```

---

### File Download Commands (Linux)

Downloads a file from a remote URL and saves it with its original filename (`-O`):
```bash
curl -O http://192.168.173
```

Downloads a file directly from a remote URL into your current directory:
```bash
wget http://192.168.173
```


## 5. Networking & Connectivity Basics

### Networking Commands & Configuration

Queries and displays all active network interfaces and their current IP configurations:
```bash
ifconfig
```

* **`lo` (Loopback Interface):** Used to test network services locally on your own machine (such as a local web server at `127.0.0.1`).
* **`wlan0` (Wireless Interface):** Represents your wireless network adapter (Wi-Fi).

Manually assigns a static IP address, netmask, and broadcast address to a network interface (shown here for `eth0`, and works the same way for `wlan0`):
```bash
ifconfig eth0 192.168.181.115 netmask 255.255.255.0 broadcast 192.168.181.255
```
> **Note:** The IP address `192.168.181.115` is just a randomly selected example—replace it with an available IP address from your target network's subnet (and remember that changes made with `ifconfig` are temporary and reset after a reboot).


#### Changing the MAC Address (Spoofing)
Brings the network interface down, assigns a new custom MAC address, and brings the interface back up:
```bash
ifconfig eth0 down
ifconfig eth0 hw ether 00:11:22:33:44:55
ifconfig eth0 up
```

Requests and assigns a dynamic IP address via DHCP to the `wlan0` wireless interface:
```bash
dhclient wlan0
```

Displays wireless network interfaces and Wi-Fi connection details (such as SSID, frequency, and signal quality):
```bash
iwconfig
```

Displays the system's IP routing table (showing gateways and network paths):
```bash
ip route show
```

Deletes a specific default gateway route associated with an interface (e.g., `vmnet1`):
```bash
ip route del default dev vmnet1
```

Adds a new default gateway route through a specific gateway IP and network interface (`wlan0`):
```bash
ip route add default via <gateway_IP> dev wlan0
```

#### DNS & Local Host Configuration
* **`/etc/resolv.conf`:** System file that defines your DNS servers. Linux queries them in the exact order listed in the file (e.g., you can list your local DNS server first, followed by a public DNS like Google's `8.8.8.8`).
* **`/etc/hosts`:** Local hostname resolution file where you can manually map custom domain names or websites to specific IP addresses on your machine.












