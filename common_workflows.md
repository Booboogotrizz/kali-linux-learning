# Common Pentesting Workflows

Step-by-step attack chains for common scenarios. These are real workflows
used by professional pentesters. Follow in order — each step informs the next.

---

## Workflow 1: Full Recon on a Domain

Use this when starting any assessment of a company or domain.

```
Step 1: whois_lookup
        target = "target.com"
        → Who owns it? When does it expire? What name servers?

Step 2: dns_lookup
        domain = "target.com", record_type = "ANY"
        → What IPs? Mail servers? TXT records?

Step 3: dns_enum
        domain = "target.com"
        → Zone transfer attempt, full DNS picture

Step 4: subdomain_scan
        domain = "target.com"
        → Find admin.target.com, dev.target.com, etc.

Step 5: osint_harvest
        domain = "target.com", sources = "google,bing"
        → Emails, additional subdomains from public indexes

Step 6: web_fingerprint
        url = "https://target.com"
        → What tech stack? What CMS? What server?

Step 7: http_request
        url = "https://target.com", show_headers = true
        → Check security headers, cookies, server info
```

**What you'll have at the end:** A complete picture of the target's public
footprint without touching their systems in any meaningful way.

---

## Workflow 2: Network Host Discovery and Port Survey

Use this when you have access to a network range (e.g., a lab, VPN, or LAN).

```
Step 1: ping_sweep
        target = "192.168.1.0/24"
        → Find which IPs are alive

Step 2: port_scan (for each live host)
        target = "192.168.1.X", ports = "top1000"
        → What ports are open?

Step 3: service_scan (on interesting hosts)
        target = "192.168.1.X", ports = "22,80,443,445"
        → What exact software versions are running?

Step 4: banner_grab (on interesting ports)
        host = "192.168.1.X", port = 22
        → Confirm/supplement version info

Step 5: search_exploits (for each version found)
        query = "OpenSSH 7.4"
        → Are there known exploits?
```

---

## Workflow 3: Web Application Assessment

Use this when targeting a specific web application.

```
Step 1: web_fingerprint
        url = "http://target.com"
        → Tech stack identification

Step 2: http_request
        url = "http://target.com", show_headers = true
        → Response headers, cookies, redirects

Step 3: dir_scan
        url = "http://target.com"
        wordlist = "/usr/share/wordlists/dirb/common.txt"
        → Find hidden directories

Step 4: dir_scan (with extensions)
        url = "http://target.com"
        extensions = "php,html,txt,bak,zip,sql"
        → Find interesting files

Step 5: web_scan
        target = "http://target.com"
        → Nikto full vulnerability check

Step 6: http_request (on discovered endpoints)
        → Manually probe interesting pages found in dir_scan

Step 7: sql_scan (if any parameters found)
        url = "http://target.com/page?id=1"
        → Test for SQL injection
```

---

## Workflow 4: Windows/SMB Network Assessment

Use this when Windows machines are present on a network.

```
Step 1: port_scan
        target = "192.168.1.X", ports = "135,139,445,3389,5985"
        → Confirm Windows ports are open

Step 2: nmap_scan
        target = "192.168.1.X", flags = "-sV -sC -p 139,445"
        → SMB version and script results

Step 3: smb_enum
        target = "192.168.1.X"
        → Users, shares, password policy, OS version

Step 4: vuln_scan
        target = "192.168.1.X", ports = "445"
        → Check for EternalBlue (MS17-010) and other SMB CVEs

Step 5: search_exploits
        query = "Windows [version found]"
        → Known exploits for this OS

Step 6: brute_force (if no creds yet)
        target = "192.168.1.X", protocol = "smb"
        username = "administrator"
        password_list = "/usr/share/wordlists/rockyou.txt"
```

---

## Workflow 5: SSH Server Assessment

Common on Linux targets and IoT devices.

```
Step 1: banner_grab
        host = "target", port = 22
        → Get exact OpenSSH version

Step 2: nmap_scan
        target = "target", flags = "-sV -sC -p 22"
        → SSH algorithms, authentication methods

Step 3: search_exploits
        query = "OpenSSH [version]"
        → Any known vulnerabilities?

Step 4: brute_force (if authorized)
        target = "target", protocol = "ssh"
        username = "root"
        password_list = "/usr/share/wordlists/rockyou.txt"
```

**Common weak SSH credentials to check first:**
root:root, root:toor, root:password, admin:admin, pi:raspberry

---

## Workflow 6: Found a Password Hash — Crack It

Use this after extracting hashes from a database, shadow file, etc.

```
Step 1: hash_identify
        hash = "[paste hash here]"
        → What format is it?

Step 2: crack_hash
        hash = "[paste hash here]"
        wordlist = "/usr/share/wordlists/rockyou.txt"
        format = "[format from step 1]"
        → Try to crack it

Step 3: If not cracked, try run_command with hashcat rules:
        "hashcat -m [hash_mode] hash.txt rockyou.txt -r /usr/share/hashcat/rules/best64.rule"
```

**Common John format names:**
md5, sha1, sha256, sha512, bcrypt, nt (Windows NTLM), md5crypt (Linux shadow)

---

## Workflow 7: CTF / HackTheBox Machine

General approach for any vulnerable machine CTF.

```
Step 1: nmap_scan
        target = "[machine IP]", flags = "-sV -sC -p-"
        → Full port scan with version detection (patient — can take time)

Step 2: Analyze results
        → Note EVERY open port and service version

Step 3: For each web port found:
        → web_fingerprint, dir_scan, web_scan

Step 4: For each service found:
        → search_exploits "[service] [version]"

Step 5: Enumerate deeply
        → smb_enum (if 445 open)
        → banner_grab on unusual ports
        → http_request with show_headers on web ports

Step 6: Find and exploit
        → Read any found exploits with read_file
        → Run via run_command or the appropriate dedicated tool

Step 7: Post-exploitation
        → run_command: "id && whoami && hostname"
        → run_command: "find / -perm -4000 2>/dev/null"  (SUID binaries)
        → run_command: "sudo -l"  (sudo privileges)
        → run_command: "cat /etc/passwd"
        → run_command: "cat /etc/shadow" (if root)
```

---

## Quick Reference: What Tool at What Stage?

| Question | Tool to use |
|----------|------------|
| Who owns this domain? | whois_lookup |
| What IPs does it resolve to? | dns_lookup (A record) |
| Are there subdomains? | subdomain_scan, dns_enum |
| What tech does the website use? | web_fingerprint |
| Which hosts are alive? | ping_sweep |
| What ports are open? | port_scan |
| What software version is on port X? | service_scan, banner_grab |
| Are there web vulnerabilities? | web_scan, dir_scan, sql_scan |
| Is there a known exploit for version X? | search_exploits |
| Can I brute-force the login? | brute_force |
| What is this hash? | hash_identify |
| Can I crack this hash? | crack_hash |
| What Windows shares are accessible? | smb_enum |
| I need to do something custom | run_command |
