# 🐧 Linux Command Cheat Sheet  
Basics for Cybersecurity, IT Support, and System Administration.

---

## 📁 1. Navigation

`pwd` – show current directory  
`ls` – list files  
`ls -l` – detailed list  
`ls -a` – show hidden files  
`cd /path` – change directory  
`cd ~` – home directory  
`cd ..` – go up one level  

---

## 📄 2. Files & Directories

`touch file.txt` – create empty file  
`mkdir folder` – create folder  
`mkdir -p a/b/c` – nested folders  
`cp file1 file2` – copy file  
`cp -r dir1 dir2` – copy directory  
`mv old new` – rename/move  
`rm file.txt` – delete file  
`rm -r folder` – delete folder  
`rm -rf folder` – force delete (⚠️ dangerous)

---

## 📚 3. Viewing Files

`cat file` – print file  
`less file` – view page by page (`q` to quit)  
`head file` – first lines  
`tail file` – last lines  
`tail -f logfile` – follow logs live  

---

## 🔎 4. Searching

`grep "text" file` – search in file  
`grep -i "text" file` – ignore case  
`grep -r "text" /path` – recursive search  
`find /path -name "*.log"` – find specific files  

---

## 🔐 5. Permissions

`ls -l` – view permissions  
`chmod 755 file` – set permissions  
`chmod +x script.sh` – make executable  
`chown user:group file` – change owner  

---

## ⚙️ 6. Processes

`ps aux` – show processes  
`top` – live system monitor  
`kill PID` – terminate  
`kill -9 PID` – force kill  

---

## 🌐 7. Networking

`ip a` – show IP addresses  
`ping google.com` – connectivity test  
`curl http://site.com` – simple HTTP request  
`ss -tulpn` – show listening ports  

---

## 📦 8. Install/Update (Debian/Ubuntu)

`sudo apt update` – refresh packages  
`sudo apt upgrade` – update installed  
`sudo apt install package` – install  
`sudo apt remove package` – uninstall  

---

## 🖥️ 9. System Info

`whoami` – current user  
`hostname` – computer name  
`uname -a` – kernel info  
`df -h` – disk usage  
`free -h` – RAM usage  
`history` – command history  
`clear` – clear terminal  

---

## ✔️ Purpose of This Cheat Sheet
This document helps track essential Linux skills for cybersecurity, SOC work, and IT fundamentals.
