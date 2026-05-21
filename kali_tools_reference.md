# Kali MCP Tools — Complete Reference

All 22 tools available through the `kali` MCP connector, with descriptions,
parameters, and real-world usage examples. Grouped by category.

---

## GENERAL TOOLS

### `run_command`
Execute any shell command inside Kali Linux. The Swiss Army knife — use this
for anything not covered by a dedicated tool, or to chain commands together.

**When to use:** Custom one-liners, piping output between tools, scripting,
anything not covered by the dedicated tools below.

**Example uses:**
- `uname -a` — confirm the container OS
- `ls /usr/share/wordlists/` — see available wordlists
- `cat /etc/hosts` — check DNS overrides
- `python3 exploit.py --target 10.0.0.1` — run a custom script

---

### `read_file`
Read any file from the Kali container filesystem.

**When to use:** View scan output saved to disk, read exploit code from
exploitdb, check config files like `/etc/passwd`.

**Example path:** `/usr/share/exploitdb/exploits/linux/remote/12345.py`

---

### `write_file`
Write content to a file inside the Kali container.

**When to use:** Save custom wordlists, write exploit scripts, create notes,
store target information across a session.

**Example path:** `/root/targets/company_recon.txt`

---

## RECONNAISSANCE & OSINT

> Passive recon = no direct contact with the target system. Safe to run
> against any public target. Active recon = makes requests to the target.

---

### `whois_lookup`
**Tool:** `whois`
**Category:** Passive recon
Look up registration data for a domain or IP. Reveals who owns it, when it
was registered, name servers, and sometimes physical addresses.

**What you learn:** Registrar, owner org, registration dates, name servers,
abuse contact.
**Use it when:** Starting recon on any target. First tool to run.

**Example:** `target = "example.com"`

---

### `dns_lookup`
**Tool:** `dig`
**Category:** Passive recon
Query specific DNS record types for a domain.

| Record | What it reveals |
|--------|----------------|
| A | IPv4 address |
| AAAA | IPv6 address |
| MX | Mail servers |
| NS | Name servers |
| TXT | SPF, DKIM, verification tokens, sometimes juicy info |
| CNAME | Alias records — reveals internal service names |
| SOA | Zone authority and admin email |

**Use it when:** Mapping a target's infrastructure. TXT records often leak
technology stacks.

---

### `dns_enum`
**Tool:** `dnsrecon`
**Category:** Active recon (light)
More thorough than dns_lookup. Tries zone transfers (which can dump an
entire DNS zone if misconfigured), checks all standard record types, and
optionally brute-forces subdomains.

**What you learn:** Full DNS picture, possible zone transfer leaks, subdomain list.
**Enable brute_force:** Only for deeper engagements — slower, more requests.

---

### `subdomain_scan`
**Tool:** `gobuster dns`
**Category:** Active recon
Brute-forces subdomains by trying words from a wordlist and checking if
they resolve. Finds hidden services like `admin.target.com`,
`dev.target.com`, `staging.target.com`, `vpn.target.com`.

**Why it matters:** Companies often secure their main domain but forget
about internal-facing subdomains exposed to the internet.

---

### `osint_harvest`
**Tool:** `theHarvester`
**Category:** Passive OSINT
Searches public sources (Google, Bing, LinkedIn) for emails, subdomains,
and hosts associated with a domain. No contact with the target at all —
purely searches public indexes.

**What you learn:** Employee email addresses (useful for phishing in a
real engagement), additional subdomains, host IPs.

---

### `web_fingerprint`
**Tool:** `whatweb`
**Category:** Active recon (light)
Identifies technologies on a web server — CMS, frameworks, server software,
JavaScript libraries. Like running Wappalyzer but from Kali.

**What you learn:** WordPress version, PHP version, jQuery version, server
software — all useful for finding CVEs.
**aggression=1:** One request, stealthy.
**aggression=3:** Multiple requests, more detail.

---

### `traceroute`
**Tool:** `traceroute`
**Category:** Active recon
Traces the network path to a target, showing each router hop. Reveals
firewalls (hops that don't respond), CDNs, load balancers, and geographic
routing.

---

## NETWORK SCANNING

> Always confirm permission before running active network scans.

---

### `ping_sweep`
**Tool:** `nmap -sn`
**Category:** Active scan
Discovers which hosts are alive in a network range without scanning ports.
Use this first to map a subnet before doing detailed port scans — no point
scanning dead IPs.

**Example target:** `192.168.1.0/24` to find all 254 possible hosts

---

### `port_scan`
**Tool:** `nmap -sT`
**Category:** Active scan
Finds open TCP ports. Start here to know what's accessible before going
deeper. Fast options:

| Ports option | What it scans |
|---|---|
| `top100` | The 100 most common ports — very fast |
| `top1000` | Top 1000 — default, good balance |
| `1-65535` | All ports — slow but thorough |
| `80,443,22` | Specific ports only |

---

### `nmap_scan`
**Tool:** `nmap -sV -sC`
**Category:** Active scan
The classic nmap combo. `-sV` detects service versions, `-sC` runs default
NSE scripts that can detect things like anonymous FTP, SSL cert info,
HTTP titles, and more. More thorough than port_scan.

**When to use:** After port_scan has identified interesting open ports and
you want full detail.

---

### `service_scan`
**Tool:** `nmap -sV`
**Category:** Active scan
Version detection only — identifies exactly what software is running on
each open port. Critical for CVE research.

**Example output:** `22/tcp open ssh OpenSSH 7.4 (protocol 2.0)`
→ Search "OpenSSH 7.4 exploit" or use search_exploits.

---

### `vuln_scan`
**Tool:** `nmap --script vuln`
**Category:** Active scan (intrusive)
Runs nmap's built-in vulnerability detection scripts. Checks for known
CVEs, default credentials, misconfigured services, and more.

**Warning:** More intrusive than a regular scan. Generates noticeable
traffic. Always confirm permission.

---

## WEB APPLICATION TESTING

---

### `web_scan`
**Tool:** `nikto`
**Category:** Active, intrusive
Comprehensive web server vulnerability scanner. Checks 6700+ issues
including outdated software, dangerous files, missing security headers,
default credentials, and known CVEs.

**What you learn:** Exactly which web vulnerabilities are present.
**Note:** Very noisy — will appear in server logs. Always have permission.

---

### `dir_scan`
**Tool:** `gobuster dir`
**Category:** Active
Brute-forces web paths to find hidden content. Tries thousands of common
directory and file names.

**Finds things like:**
- `/admin` — admin panels
- `/backup.zip` — forgotten backups with source code
- `/phpinfo.php` — server info disclosure
- `/api/v2/users` — undocumented API endpoints
- `/.git` — exposed git repository

**Tip:** Add `extensions=php,html,txt,bak` to find specific file types.

---

### `sql_scan`
**Tool:** `sqlmap`
**Category:** Active, intrusive
Automatically tests URLs for SQL injection vulnerabilities. Can detect
the database type, extract data, and in some cases get system access.

**How it works:** Sends specially crafted inputs to URL parameters and
watches how the server responds. Differences in response indicate injection.

**IMPORTANT:** Only use on systems you own or have explicit permission to
test. This tool will trigger WAFs and IDS systems.

---

### `http_request`
**Tool:** `curl`
**Category:** Active (light)
Make raw HTTP requests. Useful for manually probing endpoints, checking
response headers for security issues, testing APIs, and confirming findings.

**Security headers to look for (should be present):**
- `X-Frame-Options` — prevents clickjacking
- `Content-Security-Policy` — prevents XSS
- `Strict-Transport-Security` — enforces HTTPS
- `X-Content-Type-Options` — prevents MIME sniffing

---

## PASSWORDS & CREDENTIALS

---

### `brute_force`
**Tool:** `hydra`
**Category:** Active, intrusive
Tries username/password combinations against a live service. Supports
SSH, FTP, HTTP, RDP, SMB, Telnet, and many more protocols.

**Common wordlists in Kali:**
- `/usr/share/wordlists/rockyou.txt` — 14 million real leaked passwords
- `/usr/share/wordlists/dirb/common.txt` — common words

**WARNING:** Account lockouts. This will generate a large number of failed
login attempts. Only use on systems you own or in CTF environments.

---

### `hash_identify`
**Tool:** `hashid`
**Category:** Offline (safe)
Identifies what type a password hash is. You need to know the format
before you can crack it.

**Common hash formats:**
| Hash example | Type |
|---|---|
| `5f4dcc3b5aa765d61d8327deb882cf99` | MD5 (32 hex chars) |
| `5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8` | SHA1 (40 hex chars) |
| `$2y$10$...` | bcrypt |
| `aad3b435b51404eeaad3b435b51404ee` | NTLM (Windows) |

---

### `crack_hash`
**Tool:** `john` (John the Ripper)
**Category:** Offline (safe)
Attempts to reverse a password hash using a wordlist dictionary attack.
Completely offline — no network traffic.

**How it works:** Hashes each word in the wordlist and compares to your
target hash. If they match, the password is found.

**Faster alternative for large-scale cracking:** hashcat (GPU-based),
use via run_command.

---

## EXPLOITATION RESEARCH

---

### `search_exploits`
**Tool:** `searchsploit` (Exploit-DB offline copy)
**Category:** Offline (safe)
Searches the local copy of Exploit-DB for public exploits matching a
software name and version.

**Workflow:**
1. Find software version with `service_scan`
2. Search for exploits: `query = "vsftpd 2.3.4"`
3. Read the exploit code with `read_file`
4. Understand what it does before running anything

**Exploit types you'll see:**
- Remote Code Execution (RCE) — most critical
- Local Privilege Escalation (LPE) — useful post-exploitation
- Denial of Service (DoS) — usually not useful in a pentest
- SQL Injection, XSS — web vulnerabilities

---

## WINDOWS / SMB

---

### `smb_enum`
**Tool:** `enum4linux`
**Category:** Active, moderate
Enumerates Windows and Samba (Linux SMB) targets. Often reveals more
than you expect — Windows systems historically share a lot via SMB.

**What it finds:**
- Shared folders (and whether they're accessible without credentials)
- Local user accounts and groups
- Password policy (minimum length, lockout threshold)
- OS version
- Domain/workgroup information

**Port required:** 445 (SMB) or 139 (NetBIOS) must be open.

---

## UTILITIES

---

### `banner_grab`
**Tool:** `netcat` (nc)
**Category:** Active (very light)
Connects to a port and reads whatever the service sends back when you
connect. Many services immediately announce themselves.

**Why use instead of nmap:** Faster, simpler, and produces cleaner output
for a single port. Also less likely to trigger IDS.

**Examples:**
- Port 22: `SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5`
- Port 21: `220 Welcome to the FTP service`
- Port 25: `220 mail.example.com ESMTP Postfix`

---

## WORDLISTS AVAILABLE IN THE CONTAINER

| Path | Contents | Use for |
|------|----------|---------|
| `/usr/share/wordlists/rockyou.txt` | 14M real passwords | Password cracking |
| `/usr/share/wordlists/dirb/common.txt` | Common web paths | Dir/subdomain scanning |
| `/usr/share/wordlists/dirb/big.txt` | Larger web path list | Deeper dir scanning |
| `/usr/share/wordlists/dirb/small.txt` | Small web path list | Quick dir scanning |

To see all available wordlists: `run_command` → `find /usr/share/wordlists -type f`
