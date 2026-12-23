# 🐉 **Kali Linux Essentials & Basic Commands**

**Prerequisites:** Basic familiarity with how an operating system works (Worst case, there is a brief explanation of Linux architecture.)
Goal: Build confidence in the Linux terminal by learning essential navigation, file management, permission, and networking commands—explained from a first-timer's perspective.



## 📑 Table of Contents
* [1. Terminal Navigation & File System Architecture](#1-terminal-navigation--file-system-architecture)
* [2. User Management & File Permissions](#2-user-management--file-permissions)
* [3. Terminal Navigation & File Manipulation](#3-terminal-navigation--file-manipulation)
* [4. Networking & Connectivity Basics](#4-networking--connectivity-basics)
* [5. Process, Service & Package Management](#5-process-service--package-management)
* [6. Visual Walkthrough & Additional Resources](#6-visual-walkthrough--additional-resources)


## **1. Terminal Navigation & File System Architecture**

First-timer tip: Unlike Windows (C:\), Linux starts everything at the root directory (/). Your personal workspace is always /home/kali (represented by ~).

## ################################### Architecture ####################################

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







