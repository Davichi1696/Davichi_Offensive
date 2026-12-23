🐉 **Kali Linux Essentials & Basic Commands**

Prerequisites: Basic familiarity with how an operating system works (Worst case, there is a brief explanation of Linux architecture.)
Goal: Build confidence in the Linux terminal by learning essential navigation, file management, permission, and networking commands—explained from a first-timer's perspective.

📑 **Table of Contents**

• 1. File System Architecture
• 2. User Management & File Permissions
• 2. Terminal Navigation, File Manipulation
• 3. Networking & Connectivity Basics
• 4. Process, Service & Package Management
• 6. Visual Walkthrough & Additional Resources

**1. Terminal Navigation & File System Architecture**

First-timer tip: Unlike Windows (C:\), Linux starts everything at the root directory (/). Your personal workspace is always /home/kali (represented by ~).

################################### Architecture ####################################

The main directory root (/) of the filesystem is at the top of the tree, and the following are the most important subdirectories to know:

**/bin** --> Where application binaries (the equivalent of executables in Microsoft Windows or applications in macOS) reside, for example de ls command we can use it from this directory

**/boot** --> contains the neccesary files for the startup

**/dev** --> It has essential file like sda1 (Our main storage space)

**/etc** --> Generally contains the Linux configuration files—files that control when and how programs start up, it has the files configuration for each program we use.

**/etc/sudoers** --> In this file, I can add users as superusers and grant them full permissions.

**/home** --> The user’s home directory for each user (Like desktop, downloads, music for each user) despite the root user.

**/lib** --> Where you’ll find libraries (shared programs that are similar to Windows DLLs) for the essential binaries programs.

**/media** --> Where CDs and USB devices are usually attached or mounted to the filesystem

**/mnt** --> Where other filesystems are attached or mounted to the filesystem, such as another OS like windows it will be like a partion, If the files inside this directory are deleted, this action wont affect the central functionality of our OS.

**/opt** --> This contains subdirectory for aditional programs such as google or exploit of internet.

**/root** --> The home directory of the all-powerful root user, is the only directory which has a directory inside the /

**/sbin** --> it has essential binaries that are execute by the root user.

**/srv** --> when we use services as apache of a web server probably the files will be save in this directory.

**/temp** --> they are temporary files which will be eliminated o deleted when the system is restarted.

**/usr** --> it contains the files that are execute for every user, this commands arent common but usefull

**/var** --> It has differents files such as logs, email, databases
 
**/etc/apt/sources.list** --> Is a file that contains a list of software repositories (sources) from which the apt-get (or apt) package manager can download and install software packages on your system.
 


**2. User Management & File Permissions**

## 👤 User & Permission Management

### Check Current User & Switch Accounts
Shows which user you are currently logged in as:
```bash
whoami

### Check Current User & Switch Accounts
```bash
# Shows which user I am currently logged in as
whoami

# Switches to the superuser (root) - requires your user to be in the 'sudo' group
sudo su

# Switches to whichever specific user you want
su <username>
 
################################# User ##################################################

**#whoami** --> Shows which user I am currently logged in as.

**#sudo su** --> Switches to the superuser (root). This only works because my current user belongs to the "sudo" group ("sudo" means "superuser do" / acting as a superuser).

**#su user** --> Allows switching to whichever user I want.

**#passwd** --> Allows changing the password of the current user.

**#sudo passwd USER (kali, root)** --> Allows changing the password of a specific user I choose.

**#sudo adduser username** --> Creates a new user. You can access this account directly from root or by switching users.

**#sudo deluser username_to_delete** --> Deletes the specified user along with their home directory.

**#/etc/passwd** --> System file used to check and validate users on my Kali Linux machine.

**#id** --> Shows which groups my user belongs to.


xxxxxxx      xxxxxxx        xxxxxx
user         group          others (We fall under "others" if our user/group is not listed in the file's owner or group permissions)


**With ID / Permissions Breakdown**
       -                  rwx                  rwx                    rwx					R=4  W=2  X=1
File type          User permissions     Group permissions      Others permissions

First symbol         Second set           Third set              Fourth set
- = file			        r = read			      w = write			        x = execution
d = directory


R=4  W=2  X=1

-rwxr-xr-x       -->   7   5   5

The first "-" indicates a file, and after it, the sequence is xxx xxx xxx.

**#getent group** --> Used to check and validate the groups on the system.

**#sudo usermod -a -G group username** --> Adds a user to a specific group.

**#sudo gpasswd --delete user group** --> Removes a user from a specific group.

Commands to Change File Permissions

**#chmod** --> change file permissions

**#chmod --help**

ugoa = u(ser) g(roup) o(others) a(ll)

+ --> To add a permission
- --> To remove a permission

**#chmod a+rwx file_to_change_permissions**--> Changes permissions so all users can read, write, and execute the file (note: the creator/owner is included in "all").

**#chmod u-rw,o-r file_to_change_permissions** --> Removes read and write permissions from the user (owner), and removes only read permissions from others.





 
 
 Move into a specific directory, or go back one folder level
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
