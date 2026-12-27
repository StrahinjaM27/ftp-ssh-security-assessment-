# FTP & SSH Security Assessment (Metasploitable 2)

Security assessment of two network services — **FTP (`vsftpd 2.3.4`)** and **SSH (`OpenSSH 4.7p1 Debian 8ubuntu1`)** — performed against an intentionally vulnerable **Metasploitable 2** virtual machine inside an isolated VirtualBox Host-Only lab (`192.168.56.0/24`).

The full report (8 pages, written in Serbian without diacritics) is available in [`Milutinovic_Strahinja_RI123_22.pdf`](Milutinovic_Strahinja_RI123_22.pdf).

## Lab Environment

| Component | Details |
| --- | --- |
| Attacker / Analyst VM | Kali Linux 2026.3 (`192.168.56.101/24`) |
| Target VM | Metasploitable 2 (`192.168.56.102/24`) |
| Network | VirtualBox Host-Only Ethernet Adapter (isolated, no internet) |
| Tools | Nmap 7.99, tshark, Wireshark 4.6.6, ftp, ssh, dpkg |

## Scope & Key Findings

| Service | Port | Version | Traffic Protection | Key Vulnerability | Risk |
| --- | --- | --- | --- | --- | --- |
| **FTP** | `21/tcp` | `vsftpd 2.3.4` | None (`cleartext` credentials) | **CVE-2011-2523** (backdoor opening root shell on `6200/tcp`) | **Critical** |
| **SSH** | `22/tcp` | `OpenSSH 4.7p1 Debian 8ubuntu1` | Encrypted (SSHv2 after KEX) | **CVE-2008-0166** (predictable PRNG keys) + `PermitRootLogin yes` | **Medium–High** |

- **Network Reconnaissance:** Ping sweep (`nmap -sn`) and service version scan (`nmap -sV`) identified 23 open TCP ports on the target.
- **Traffic Analysis (Wireshark):**
  - FTP transmits usernames, passwords (`USER msfadmin`, `PASS msfadmin`), and commands in `cleartext`.
  - SSHv2 exposes only initial protocol version negotiation and `Key Exchange Init`; authentication and commands are encrypted.
- **Remediation Priority:**
  1. Immediately remove/update `vsftpd 2.3.4` (and migrate to **SFTP** or **FTPS**), disable anonymous access (`anonymous_enable=NO`), and restrict ports with a firewall.
  2. Update `openssh-server` / `openssl`, regenerate SSH keys, set `PermitRootLogin no` and `PasswordAuthentication no`, and deploy `fail2ban`.

## Repository Contents

- [`Milutinovic_Strahinja_RI123_22.pdf`](Milutinovic_Strahinja_RI123_22.pdf) — Full 8-page PDF report
- [`izvestaj.html`](izvestaj.html) — HTML source used to render the PDF report
- [`screenshots/`](screenshots/) — Evidence screenshots captured in Kali Linux, Wireshark, and Metasploitable 2

## Disclaimer

This project was conducted strictly for educational purposes in an isolated local VirtualBox Host-Only network against an intentionally vulnerable training machine (`Metasploitable 2`).
