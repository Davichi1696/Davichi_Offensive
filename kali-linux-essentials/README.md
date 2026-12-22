🐉 Kali Linux Essentials & Basic Commands

⬅️ Back to Main Portfolio
Prerequisites: Basic familiarity with how an operating system works. (Worst case there is a brief explanation about linux arcchitecture.
Goal: Build confidence in the Linux terminal by learning essential navigation, file management, permission, and networking commands—explained from a first-timer's perspective.

📑 Table of Contents

• 1. Terminal Navigation & File System
• 2. File Manipulation, Searching & Permissions
• 3. Networking & Connectivity Basics
• 4. Process, Service & Package Management
• 5. My Custom Command Cheatsheet
• 6. Visual Walkthrough & Additional Resources

1. Terminal Navigation & File System Architecture

First-timer tip: Unlike Windows (C:\), Linux starts everything at the root directory (/). Your personal workspace is always /home/kali (represented by ~).
📌 Click to expand Navigation Commands
bash
# Show the exact folder path you are currently standing in
pwd

# List all files (including hidden files starting with '.') and their permissions
ls -la

# Move into a specific directory, or go back one folder level
cd /var/www/html
cd ..
Usa el código con precaución.
• Why this matters: Knowing where you are in the file system prevents running scripts in the wrong directory or losing track of saved scan outputs.

2. File Manipulation, Searching & Permissions

📌 Click to expand File & Permission Commands
bash
# Create a folder and an empty file
mkdir lab-notes
touch targets.txt

# Copy, move/rename, or delete files
cp targets.txt backup-targets.txt
mv backup-targets.txt old-targets.txt
rm old-targets.txt

# Read a file quickly or filter specific words inside it
cat targets.txt
grep "10.10." targets.txt

# Give execute permissions to a downloaded or custom script
chmod +x script.sh
Usa el código con precaución.
• First-timer tip: If you download a .py or .sh tool and get a Permission denied error when running ./script.sh, running chmod +x script.sh fixes it.

3. Networking & Connectivity Basics

📌 Click to expand Networking Commands
bash
# Check your IP addresses and network interfaces (look for eth0 or tun0 for VPNs)
ip a

# Test network connectivity to a target machine (sends 4 packets)
ping -c 4 10.10.10.1

# View active network connections and open local ports
ss -tulnp

# Start a quick Python HTTP server to transfer files to a target machine
python3 -m http.server 8000
Usa el código con precaución.

4. Process, Service & Package Management

📌 Click to expand System & Service Commands
bash
# Update package lists and upgrade installed tools in Kali
sudo apt update && sudo apt upgrade -y

# Check running background processes or find a specific program
ps aux | grep apache2

# Start, stop, or check the status of a system service (e.g., SSH or Apache)
sudo systemctl status ssh
sudo systemctl start apache2
Usa el código con precaución.

5. My Custom Command Cheatsheet

(Paste your own favorite Kali Linux terminal shortcuts, aliases, and one-liners below)
📌 Click to expand Personal Command Notes
bash
# Paste your custom commands here
Usa el código con precaución.

6. Visual Walkthrough & Additional Resources

(Upload screenshots to assets/images/ and link them using ../assets/images/filename.png)

Figure 1: Basic terminal navigation and permission verification in Kali Linux.
