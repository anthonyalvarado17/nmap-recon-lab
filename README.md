# Network Reconnaissance with Nmap

Authorized port scanning and attack surface mapping against a deliberately vulnerable target in an isolated lab environment.

---

## Lab Environment

| Component | Details |
|---|---|
| Attacker | macOS (Apple Silicon) — Nmap 7.99 via Homebrew |
| Target | Metasploitable 2 — intentionally vulnerable Linux VM running in UTM |
| Network | Host-only internal network — completely isolated, no internet access |
| Target IP | 192.168.128.2 |

---

## Objective

An organization suspects an internal server may be running unnecessary or outdated services. Before an adversary discovers them, the security team conducts an authorized port scan to map the full attack surface — exactly as a penetration tester would during a reconnaissance engagement.

---

## Commands Run

**Step 1 — Verify connectivity**
```bash
ping -c 4 192.168.128.2
```
Confirmed 4/4 packets received, 0% packet loss.

**Step 2 — Initial port scan**
```bash
nmap 192.168.128.2
```
Discovered 23 open TCP ports out of 1,000 scanned (977 closed) in 198 seconds.

**Step 3 — Service version and OS detection**
```bash
sudo nmap -sV -O 192.168.128.2
```
The `-sV` flag probes each open port to identify the exact software version. The `-O` flag fingerprints the operating system by analyzing TCP/IP stack behavior.

---

## Key Findings

### Critical
| Port | Service | Risk |
|---|---|---|
| 1524/tcp | Metasploitable root shell | Anyone connecting gets immediate root access — no authentication, no password |
| 21/tcp | vsftpd 2.3.4 | CVE-2011-2523: known backdoor opens a root shell on port 6200 when triggered by a specific username pattern |

### High
| Port | Service | Risk |
|---|---|---|
| 23/tcp | Telnet | Transmits all data including credentials in cleartext — capturable with Wireshark |
| 5900/tcp | VNC | Remote desktop exposed to the network |
| 6667/tcp | UnrealIRCd | Known remote code execution exploits |

### Medium
| Port | Service | Risk |
|---|---|---|
| 139/445/tcp | Samba 3.X | Known exploits for lateral movement |
| 80/tcp | Apache httpd 2.2.8 | End-of-life, unpatched vulnerabilities |
| 3306/tcp | MySQL 5.0.51a | Database exposed to the network with potential default/weak credentials |
| 2049/tcp | NFS | Potentially allows unauthorized file access |

### OS
- **Linux 2.6.9 – 2.6.33** — end-of-life kernel with hundreds of known privilege escalation and remote code execution vulnerabilities

---

## What Nmap Revealed Without Launching a Single Exploit

- Complete list of open ports and running services
- Exact software and version numbers (enabling CVE lookups)
- Operating system and kernel version
- Network topology and distance
- Service banners and protocol details

---

## Defensive Countermeasures

1. **Disable unused services** — Telnet replaced with SSH, FTP replaced with SFTP
2. **Firewall — principle of least privilege** — MySQL (3306) should never be reachable from outside localhost
3. **Patch everything** — vsftpd 2.3.4 has had a public CVE since 2011. No production system should be running it.
4. **Run authorized Nmap scans on your own systems regularly** — if you don't know what's open, an attacker will find out before you do

---

## Concepts Demonstrated

- **CIA Triad** — Telnet and FTP threaten confidentiality; the root shell on 1524 destroys integrity and availability
- **TCP/IP Model** — Nmap operates at Layer 3 (Network) and Layer 4 (Transport), sending SYN packets and interpreting SYN-ACK/RST responses
- **Defense in Depth** — the target had no firewall, no updated software, and no access controls — illustrating why layered security controls matter
- **Reconnaissance as both offense and defense** — the same scan an attacker runs first is the scan a defender should run proactively
