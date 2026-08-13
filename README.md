# TryHackMe - Simple CTF

My first Capture The Flag (CTF) completed on TryHackMe.

## 🧩 About the Room

Simple CTF is a beginner-friendly machine focused on enumeration, web application exploitation, credential discovery, SSH access, and privilege escalation.

## 🔎 1. Enumeration

I started by scanning the target machine to identify open ports and services.

```bash
nmap <TARGET-IP>
```

The scan revealed multiple open services, including FTP, HTTP, and SSH running on a higher port.

The SSH service was running on port `2222`.

### Directory Enumeration

Since HTTP was available, I used Dirb to look for hidden directories.

```bash
dirb http://<TARGET-IP>
```

This revealed:

```text
/simple/
```

## 🌐 2. Web Enumeration

Visiting `/simple/` revealed that the website was running **CMS Made Simple**.

The version was identified as:

**CMS Made Simple 2.2.8**

## 💥 3. Vulnerability Identification

I searched for known vulnerabilities affecting the discovered version.

```bash
searchsploit 46635
```

This identified:

**CVE-2019-9053**

The vulnerability is a **SQL Injection** vulnerability.

## 🔐 4. Credential Discovery

I used the available exploit for CVE-2019-9053 to extract information from the CMS and crack the password using a wordlist.

The recovered credentials allowed me to access the machine through SSH.

> Credentials and flags are intentionally not included in this public write-up.

## 🖥️ 5. SSH Access

The SSH service was running on port `2222`.

```bash
ssh <username>@<TARGET-IP> -p 2222
```

After logging in, I was able to locate the user flag.

## 🚀 6. Privilege Escalation

I checked the commands available through sudo:

```bash
sudo -l
```

This revealed that Vim could be executed with elevated privileges.

Vim can be leveraged to spawn a privileged shell, allowing escalation to root.

## 🏁 7. Root Access

After obtaining root access, I located the root flag.

## 🧠 What I Learned

This was my first CTF, and it gave me hands-on experience with:

* Nmap enumeration
* Directory enumeration with Dirb
* Identifying web technologies and versions
* Searching for known CVEs
* SQL Injection
* SSH
* Credential discovery
* Linux privilege escalation
* Using Vim for privilege escalation

## 🛠️ Tools Used

* Nmap
* Dirb
* SearchSploit
* SSH
* Linux
* CMS Made Simple

---

**Platform:** TryHackMe
**Room:** Simple CTF
**Difficulty:** Easy
**Status:** Completed ✅
