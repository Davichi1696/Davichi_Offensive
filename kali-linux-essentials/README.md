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
* [4. Networking & Connectivity Basics](#4-networking--connectivity-basics)
* [5. Process, Service & Package Management](#5-process-service--package-management)
* [6. Visual Walkthrough & Additional Resources](#6-visual-walkthrough--additional-resources)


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

<img width="564" height="752" alt="image" src="https://github.com/user-attachments/assets/e2d166f9-a08f-4bb8-9972-d6eb2f8263a7" />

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

