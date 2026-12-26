# Metasploitable 2 Security Assessment

Mini project for the EWB Courses AI-Powered Cybersecurity Internship (Batch 4): reconnaissance, scanning and vulnerability analysis in an isolated lab.

## Lab

- **Target:** Metasploitable 2 (intentionally vulnerable VM)
- **Assessment machine:** Kali Linux
- **Network:** VirtualBox host-only (192.168.56.0/24)

## Tools

whois, dig, crt.sh, Nmap, WhatWeb, Nikto, showmount, searchsploit, NVD

## Key findings

| Finding | Severity |
|---|---|
| vsftpd 2.3.4 backdoor (CVE-2011-2523) | Critical |
| Root bind shell on port 1524 | Critical (self-rated) |
| NFS shares the whole filesystem with any host | Critical (self-rated) |
| Telnet enabled | High (self-rated) |
| Samba 3.0.20 (CVE-2007-2447), exploitability not verified | Medium |
| Anonymous FTP login | Medium (self-rated) |
| Public phpinfo page | Medium (self-rated) |
| HTTP TRACE enabled | Low (self-rated) |

The full report, with evidence and fixes, is in `Security_Assessment_Report.pdf`.

## Scope

Scanning was limited to my own lab network. Only public records were looked up for nmap.org. Apart from the Nmap vsftpd script, which runs `id` on the lab target to confirm the flaw, no exploitation was done.
