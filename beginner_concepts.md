# Beginner's Guide to Pentesting Concepts

Key terms, concepts, and mental models for someone new to penetration
testing and offensive security.

---

## What Is a Penetration Test?

A penetration test (pentest) is an authorized, simulated cyberattack against
a system to find security vulnerabilities before real attackers do. The goal
is to think and act like an attacker — but with permission, and with the
intent to report and fix what you find.

**The fundamental difference between a pentester and a hacker:**
Permission. The techniques are identical; the authorization is not.

---

## The Hacker's Mindset

Attackers look at systems differently than defenders or developers. They ask:
- "What was NOT supposed to happen here?"
- "What happens if I send unexpected input?"
- "What happens if I access this without logging in?"
- "What assumptions did the developer make that I can violate?"
- "What's the weakest link in this chain?"

Learning to think this way is the core skill. The tools are just helpers.

---

## Key Terminology

### Attack Surface
Every point where a system can be reached from outside. Every open port,
every web page, every API endpoint, every login form is part of the attack
surface. More attack surface = more potential vulnerabilities.

### Enumeration
The process of extracting detailed information from a target. Going beyond
"what's there" to "exactly what version, what configuration, what accounts,
what shares." Enumeration turns a map into a blueprint.

### Exploit
Code or technique that takes advantage of a vulnerability to cause unintended
behavior — usually gaining access or escalating privileges.

### Vulnerability
A weakness in software, configuration, or design that can be exploited.
Not all vulnerabilities are exploitable in practice.

### CVE (Common Vulnerabilities and Exposures)
A standardized ID for publicly known vulnerabilities. Format: CVE-YEAR-NUMBER.
Example: CVE-2021-44228 (Log4Shell). Look these up on nvd.nist.gov.

### CVSS Score
A 0–10 number rating vulnerability severity. 9–10 = Critical, 7–9 = High,
4–7 = Medium, 0–4 = Low.

### Payload
The part of an exploit that does the actual damage — the code that runs after
you've taken advantage of a vulnerability.

### Shell / Reverse Shell
A "shell" is a command line on a remote system. A "reverse shell" is when
you make the target connect back to you (bypasses firewalls). Getting a shell
on a target is often the goal of exploitation.

### Privilege Escalation
Going from a low-privilege user (www-data, nobody) to a high-privilege one
(root, SYSTEM, Administrator). Initial access rarely gives you root.

### Lateral Movement
After compromising one system, using it as a stepping stone to access other
systems on the same network.

### Persistence
Maintaining access to a system across reboots or credential changes.
(Not relevant in CTF; important in real red team engagements.)

### Footprint / Fingerprint
Footprint = the overall target profile (domains, IPs, employees, technologies).
Fingerprint = identifying the specific version/type of a service.

### OSINT (Open Source Intelligence)
Information gathered from publicly available sources — Google, LinkedIn,
DNS records, WHOIS, job postings. No hacking required.

---

## Network Fundamentals for Pentesting

### IP Addresses
Every device on a network has an IP address. IPv4 looks like 192.168.1.1.
- **Private IPs** (LAN): 10.x.x.x, 172.16-31.x.x, 192.168.x.x
- **Public IPs** (internet): Everything else

### Ports
Think of a server like a building. The IP address is the building address.
Ports are the different doors — each service listens on a specific port:
- Port 22: SSH (secure shell/remote login)
- Port 80: HTTP (web, unencrypted)
- Port 443: HTTPS (web, encrypted)
- Port 445: SMB (Windows file sharing)
- Port 3306: MySQL (database)

**Total ports:** 65,535. Attackers scan them all to see which doors are unlocked.

### TCP vs UDP
- **TCP:** Connection-oriented. Like a phone call — connection established,
  data transferred, connection closed. Most services use TCP.
- **UDP:** Connectionless. Like sending a letter — just sends, no confirmation.
  DNS, DHCP, and gaming use UDP.

### DNS (Domain Name System)
The internet's phone book. Translates `google.com` → `142.250.80.46`.
DNS records are public and often reveal infrastructure layout.

### Subnets / CIDR Notation
A way to describe a range of IPs. `192.168.1.0/24` means all 256 addresses
from 192.168.1.0 to 192.168.1.255. The `/24` means 24 bits are fixed (the
first three octets), leaving 8 bits variable (256 addresses).

---

## Web Application Security Fundamentals

### How HTTP Works
1. Browser sends a **request** to a server: `GET /login HTTP/1.1`
2. Server sends a **response**: `200 OK` with HTML content
3. Status codes: 200=OK, 301=Redirect, 403=Forbidden, 404=Not Found,
   500=Server Error

### Cookies
Small pieces of data stored in your browser. Used for sessions, preferences.
If you can steal someone's session cookie, you can impersonate them.
Secure cookies have `HttpOnly` (JS can't read them) and `Secure` (HTTPS only) flags.

### SQL Injection
When a web app builds database queries using untrusted user input:
```sql
SELECT * FROM users WHERE username = 'INPUT HERE'
```
If you input `' OR '1'='1`, the query becomes:
```sql
SELECT * FROM users WHERE username = '' OR '1'='1'
```
This is always true — you get all records. SQL injection can expose entire
databases, bypass authentication, and sometimes execute OS commands.

### XSS (Cross-Site Scripting)
Injecting JavaScript into a web page that other users will see. Can steal
cookies, redirect users, or perform actions on their behalf.

### Directory Traversal
Accessing files outside the intended directory using `../../../etc/passwd`.
A path that should only serve `/var/www/files/` ends up serving system files.

### IDOR (Insecure Direct Object Reference)
Accessing objects you shouldn't by guessing IDs:
`/api/invoice/1234` → change to `/api/invoice/1235` → get someone else's invoice.

---

## Password Security Concepts

### Hashing vs Encryption
- **Encryption:** Reversible with a key. Used for data in transit.
- **Hashing:** One-way. Used for storing passwords. Can't be reversed — only cracked.

### How Password Cracking Works
You don't "decrypt" a hash. You hash thousands of candidate passwords and
compare. If `hash("password123") == stored_hash`, you found it.

**Dictionary attack:** Try real words from a wordlist (rockyou.txt has 14M real passwords).
**Brute force:** Try every possible combination (slow, but thorough for short passwords).
**Rule-based attack:** Apply transformations to wordlist (add numbers, capitalize, l33t speak).
**Rainbow tables:** Precomputed hash tables (defeated by salting).

### Salt
A random value added to a password before hashing. Means two users with the
same password have different hashes. Defeats rainbow tables and makes cracking
each hash require separate work.

---

## Understanding Nmap Output

```
PORT    STATE  SERVICE  VERSION
22/tcp  open   ssh      OpenSSH 7.4 (protocol 2.0)
80/tcp  open   http     Apache httpd 2.4.6
443/tcp open   ssl/http Apache httpd 2.4.6
445/tcp open   microsoft-ds Windows 7 SP1 (workgroup: WORKGROUP)
```

- **PORT:** Port number and protocol (tcp/udp)
- **STATE:** open (listening), closed (no service), filtered (firewall blocking)
- **SERVICE:** What nmap thinks it is based on port number
- **VERSION:** What nmap confirmed it actually is based on the banner

The **VERSION** column is what you search in exploit databases.

---

## Staying Safe and Legal

### The Golden Rule
Never test systems you don't own or don't have written permission to test.
This includes: your ISP's infrastructure, your neighbor's WiFi, company
systems you don't have a contract to test, government systems.

### What Written Permission Looks Like
A signed "Rules of Engagement" or "Penetration Testing Agreement" document
that specifies: which systems, what techniques are allowed, what times,
who to contact in an emergency, and what happens if you cause damage.

### Bug Bounty Programs
Companies offer rewards for responsibly disclosing vulnerabilities. Platforms:
- **HackerOne** (hackerone.com)
- **Bugcrowd** (bugcrowd.com)
- **Intigriti** (intigriti.com)

Always read the scope carefully — some targets are in-scope, others are
explicitly excluded. Staying in scope is mandatory.

### Responsible Disclosure
If you find a vulnerability in a real company's system (even accidentally),
the ethical thing is to report it to them privately — not post it publicly,
not exploit it. Give them time to fix it (typically 90 days) before going
public.

---

## Learning Path Recommendations

**Month 1-2: Foundations**
- TryHackMe "Pre-Security" path
- Learn basic Linux command line
- Network+ concepts (subnets, TCP/IP, DNS)

**Month 2-4: Core Skills**
- TryHackMe "Jr Penetration Tester" path
- Start HackTheBox "Starting Point" machines
- Practice nmap, gobuster, nikto by hand

**Month 4+: Intermediate**
- HackTheBox active machines (easier ones)
- OWASP Web Security Testing Guide
- TCM Security courses (affordable, practical)

**Certifications worth pursuing:**
- eJPT (eLearnSecurity) — good beginner cert, practical
- CompTIA PenTest+ — intermediate, recognized by employers
- OSCP (Offensive Security) — industry gold standard, very challenging
