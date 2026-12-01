# Lab 6: Scanning
NAME: AMIERA DHALINA BINTI HAMI FAZLI
CLASS:LO1-BO1

**Network and Port Scanning, Packet Analysis and Vulnerability Interpretation**
Vulnerability Analysis (IKB21004 & IKB21403), Week 7

---

## Introduction

Scanning is the stage of a vulnerability assessment that sits between **reconnaissance** (gathering an initial target such as a domain or IP address) and **exploitation** (actively attacking a discovered weakness). Where reconnaissance answers "what exists?", scanning answers "what is actually running, and is it exposed?" — turning a bare IP address into concrete, actionable data such as open ports, running services, software versions, and operating system clues.

This report documents a hands-on scanning exercise split into three parts:

- **Lab A** uses **Nmap** against both a local test server and a public scanning target (`scanme.nmap.org`) to compare how different scan options (`-sV`, `-v`, `-sT`, `-O`, etc.) change the amount of detail returned without changing the underlying port state.
- **Lab B** repeats part of the same scan using the **Metasploit Framework's** built-in port scanner module, to compare its behaviour and reliability against Nmap.
- **Lab C** moves from live scanning into **packet and report analysis** — recovering hidden flags from two `.pcap` captures in Wireshark/tshark, interpreting a sample Nmap output to map it to real-world exploits via `searchsploit`, identifying an operating system from TTL values, and reviewing a Nessus vulnerability scan report (the Ghostcat / Apache Tomcat AJP vulnerability).

All scanning in this lab was performed only against systems the student was authorised to test (a local lab server, the public `scanme.nmap.org` test target, and supplied capture/report files) and is documented here for coursework purposes only.

---

## Table of Contents

1. [Objective](#1-objective)
2. [Environment and Tools](#2-environment-and-tools)
3. [Lab A: Nmap](#3-lab-a-nmap)
4. [Lab B: Metasploit Port Scanning](#4-lab-b-metasploit-port-scanning)
5. [Lab C: Analysis of the Supplied Files](#5-lab-c-analysis-of-the-supplied-files)
6. [Conclusion](#6-conclusion)
7. [References](#7-references)

---

## 1. Objective

This lab introduces **scanning**, the stage between reconnaissance and exploitation. Scanning turns raw information such as an IP address into actionable data such as which ports are open and which service and version is listening. The objectives were to:

- Explain the purpose of network and port scanning in the vulnerability assessment phase.
- Use Nmap to discover open ports and running services, and compare scan options.
- Use the Metasploit port scanner and compare its result with Nmap.
- Analyse packet captures in Wireshark and tshark to recover hidden flags.
- Interpret scan output, identify an operating system from TTL values, and analyse a Nessus report.

### 1.1 Summary of Results

| Task | Result |
|---|---|
| Lab A: Nmap (localhost) | Port 8000/tcp open; `-sV` identified SimpleHTTPServer 0.6 (Python 3.13.9) |
| Lab A: Nmap (scanme.nmap.org) | Ports 22 (OpenSSH 6.6.1p1) and 80 (Apache httpd 2.4.7) open |
| Lab B: Metasploit SYN scan | Module ran on 127.0.0.1:8000; no open port was listed (see section 4) |
| Lab C, packet1.pcap | Flag: `SUCTF2023{ai_is_cool}` |
| Lab C, packet2.pcap | Flag: `SUCTF2023{EXMACHINAAVA}` |
| Nmap output interpretation | Highest risk: port 445 (MS17-010 / EternalBlue); vsftpd 2.3.4 backdoor close second |
| TTL fingerprinting | 64 = Linux/Unix; 255 = network device (Cisco); 128 = Windows |
| Nessus file | Ghostcat: port 8009, AJP13/TCP, CVSS v3 9.8, CVE-2020-1938 |

---

## 2. Environment and Tools

| Component | Details |
|---|---|
| Operating system | Kali Linux (rolling) virtual machine |
| Nmap | Version 7.95 |
| Metasploit Framework | v6.4.98-dev (msfconsole) |
| Packet analysis | Wireshark and tshark |
| Exploit lookup | searchsploit (Exploit-DB) |
| Cipher decoding | dCode Tic-Tac-Toe Cipher tool (online) |
| Targets | localhost (Python `http.server` on port 8000) and scanme.nmap.org (45.33.32.156) |

---

## 3. Lab A: Nmap

### 3.1 Preparing the Target

The tools were updated with `sudo apt update`, which fetched the package lists and reported 2423 upgradable packages.

![Updating the package lists with sudo apt update](Screenshots/ss1.png)

*Figure 1: Updating the package lists with sudo apt update*

A folder named `lab` and a sub-folder `http-server` were then created, an `index.html` page was written, and a Python web server was started on port 8000 to act as the scan target. The "File exists" messages appear because the folders had already been created earlier. The server printed `Serving HTTP on 0.0.0.0 port 8000` and was left running in its own terminal.

```bash
sudo apt update
mkdir lab && cd lab && mkdir http-server && cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

![Creating the folders, the web page, and starting the server on port 8000](Screenshots/ss2.png)

*Figure 2: Creating the folders, the web page, and starting the server on port 8000*

### 3.2 Scanning localhost

From a second terminal, the first scan was `nmap -p 8000 localhost`. It reported that the host is up and that 8000/tcp is open with the service label `http-alt`. Nmap derives this label from its port-number table, so at this point it has not yet identified the actual software. The scan was then repeated with three options.

![nmap -p 8000 localhost, followed by nmap -sV -p 8000 localhost](Screenshots/ss3.png)

*Figure 3: nmap -p 8000 localhost, followed by nmap -sV -p 8000 localhost*

![nmap -v -p 8000 localhost (verbose output)](Screenshots/ss4.png)

*Figure 4: nmap -v -p 8000 localhost (verbose output)*

![nmap -sT -p 8000 localhost (TCP connect scan)](Screenshots/ss5.png)

*Figure 5: nmap -sT -p 8000 localhost (TCP connect scan)*

| Option | What the output showed | Difference from the basic scan |
|---|---|---|
| `-p 8000` | 8000/tcp open http-alt; finished in 0.12 s | Baseline: state and a port-table label only |
| `-sV` | 8000/tcp open http SimpleHTTPServer 0.6 (Python 3.13.9); finished in 6.40 s | Adds a VERSION column. Nmap probed the service, so it reports the real software rather than a label. The scan took longer. |
| `-v` | Same open port, plus progress lines: "Initiating SYN Stealth Scan", "Discovered open port 8000/tcp", Raw packets sent: 1 (44B), Rcvd: 2 (88B) | Same result with extra detail about what Nmap is doing |
| `-sT` | 8000/tcp open http-alt; finished in 0.04 s | Same open/closed result. A connect scan completes the full TCP three-way handshake. |

There are differences in the amount of information, but not in the port state. Port 8000 is open in every scan. Only `-sV` changes the content of the result by adding service and version detection, `-v` adds progress detail, and `-sT` changes how the scan is performed (full handshake) without changing what is reported.

### 3.3 Scanning Another Site (scanme.nmap.org)

The same features were used on `scanme.nmap.org`, first on the first 100 ports and then on ports 1 to 1000.

![nmap -p 1-100 scanme.nmap.org](Screenshots/ss6.png)

*Figure 6: nmap -p 1-100 scanme.nmap.org*

![nmap -p 1-1000 scanme.nmap.org](Screenshots/ss7.png)

*Figure 7: nmap -p 1-1000 scanme.nmap.org*

![nmap -sV -p 1-1000 scanme.nmap.org](Screenshots/ss8.png)

*Figure 8: nmap -sV -p 1-1000 scanme.nmap.org*

| Scan | Time | Result |
|---|---|---|
| `-p 1-100` | 7.15 s | Ports 22 (ssh) and 80 (http) open; 90 closed ports (reset); a few filtered ports such as 5, 12, 32, 43, 51, 58, 92 and 93 |
| `-p 1-1000` | 52.49 s | 22/tcp ssh and 80/tcp http open; 604 filtered (no response) and 394 closed (reset) |
| `-sV -p 1-1000` | 116.65 s | 22/tcp OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (protocol 2.0); 80/tcp Apache httpd 2.4.7 (Ubuntu); service info: OS Linux |

Scanning 1000 ports took far longer than 100 ports, and version detection took longest because it sends extra probes to each open port. A closed port answers with a reset, while a filtered port gives no reply, which suggests a firewall is dropping the packets. The slightly different filtered and closed counts between the two scans (604 and 394 compared with 610 and 388) are explained by network conditions and rate limiting on an internet target. The detected versions are old releases, which is useful for an attacker because they can be matched to known vulnerabilities.

### 3.4 Other Nmap Features

The help screen (`nmap --help`) was reviewed to find further options.

![nmap --help](Screenshots/ss9.png)

*Figure 9: nmap --help*

Fast scan (`-F`, top 100 ports), timing (`-T4`) and OS detection (`-O`) were then tested against `scanme.nmap.org`.

The OS detection scan found ports 22 and 80 open, 89 filtered ports, and several closed ports (23, 53, 139, 445, 993, 1720, 1723, 5900 and 8080). Nmap could not find an exact OS match and guessed Oracle VirtualBox / Slirp NAT. This guess describes the virtual machine's own NAT network rather than the real target, because the VirtualBox NAT engine sits between the VM and the internet and interferes with fingerprinting. OS detection from a remote host is therefore only a best-effort estimate.

![OS detection (-O) against scanme.nmap.org](Screenshots/ss10.png)

*Figure 10: OS detection (-O) against scanme.nmap.org*

---

## 4. Lab B: Metasploit Port Scanning

Metasploit was started with `sudo msfconsole`.

![Starting msfconsole](Screenshots/ss11.png)

*Figure 11: Starting msfconsole*

The `search portscan` command listed the available scanner modules, including `ftpbounce`, `xmas`, `ack`, `tcp` and `syn`. The SYN scanner (`auxiliary/scanner/portscan/syn`) was selected and configured to match the Nmap target: `RHOSTS 127.0.0.1`, `PORTS 8000` and `THREADS 20`, then started with `run`.

```
sudo msfconsole
search portscan
use auxiliary/scanner/portscan/syn
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
run
```

![Searching for portscan modules and running the SYN scanner](Screenshots/ss12.png)

*Figure 12: Searching for portscan modules and running the SYN scanner*

### Result and Comparison with Nmap

The module reported `Scanned 1 of 1 hosts (100% complete)` and `Auxiliary module execution completed`. Unlike Nmap, it did not print a "TCP OPEN 127.0.0.1:8000" line for port 8000 in this run. The result is therefore **not the same** as the Nmap result, where port 8000 was open.

The Metasploit SYN scanner builds raw packets and relies on capturing the replies, and raw SYN scanning on the loopback interface does not always work reliably. The Ruby warning about `PCAPRUB::Pcap` shown in the output relates to this packet-capture library. A useful follow-up test would be to repeat the scan with `auxiliary/scanner/portscan/tcp`, which uses normal connections.

| Feature | Nmap | Metasploit SYN scanner |
|---|---|---|
| Output | State, service name and version (with `-sV`) | Lists open ports only |
| Method used here | SYN stealth scan (default) or full connect scan (`-sT`) | Raw SYN packets with packet capture |
| Service detection | Yes (`-sV`, `-O`, scripts) | No |
| Result on 127.0.0.1:8000 | 8000/tcp open | Completed; no open port listed |
| Best use | Detailed discovery and enumeration | Quick scanning inside a Metasploit workflow |

---

## 5. Lab C: Analysis of the Supplied Files

### 5.1 Question 1: packet1.pcap

The capture contains 41 packets, all ICMP echo (ping) traffic between `172.24.20.31` and `171.64.20.62`. Every packet is 98 bytes except frame 37, which is only 70 bytes. The display filter `icmp.type == 0 && frame.len < 70` matched nothing because frame 37 is exactly 70 bytes, so the filter was widened (for example `frame.len == 70`). In the hex view the payload of frame 37 is not the usual ping padding but readable text:

```
U1VDVEYyMDIze2FpX2lzX2Nvb2x9
```

![Frame 37 in Wireshark with the Base64 string in the data bytes](Screenshots/ss13.png)

*Figure 13: Frame 37 in Wireshark with the Base64 string in the data bytes*

The string uses only letters, digits and plus/slash characters, which is typical of Base64. It was decoded in the terminal:

```bash
echo 'U1VDVEYyMDIze2FpX2lzX2Nvb2x9' | base64 -d
```

![Decoding the Base64 string](Screenshots/ss14.png)

*Figure 14: Decoding the Base64 string*

**Flag:** `SUCTF2023{ai_is_cool}`

The flag was hidden in the data field of an ICMP packet. Attackers can use ICMP in the same way as a covert channel to move data out of a network, because many firewalls allow ping. Defenders can detect it by looking for ICMP packets with unusual payload size or content.

### 5.2 Question 2: packet2.pcap

The capture contains 794 packets. Most are ordinary ICMP pings, so the analysis focused on the TCP conversations. Applying the `ftp` filter showed a complete FTP session. The client logged in as the user `anonymous` with a blank password and received `230 Login OK`. It asked for the size of `global_thermonuclear_war.gamerules.txt` (`213 29`, meaning 29 bytes), switched to passive mode, and downloaded the file with `RETR`.

![Filtering for FTP traffic in Wireshark](Screenshots/ss15.png)

*Figure 15: Filtering for FTP traffic in Wireshark*

Following the control connection (`tcp.stream eq 1`) showed the whole conversation in plain text. The server reply `227 Entering Passive Mode (171,64,20,62,147,65)` gives the data port: 147 × 256 + 65 = **37697**.

![Follow TCP Stream for the FTP control connection (stream 1)](Screenshots/ss16.png)

*Figure 16: Follow TCP Stream for the FTP control connection (stream 1)*

Following the data connection on port 37697 (`tcp.stream eq 2`) revealed the content of the downloaded file, which is a single link.

![FTP data stream (stream 2) containing the link](Screenshots/ss17.png)

*Figure 17: FTP data stream (stream 2) containing the link*

Opening the link led to a Google Doc named **Club Tux** that contained a row of unusual symbols. Boxes with a cross or a circle and L-shaped lines match a **Tic-Tac-Toe (noughts and crosses) substitution cipher**. This fits the theme of the capture, which also contained a conversation about tic-tac-toe.

![The Club Tux Google Doc with the symbol message](Screenshots/ss18.png)

*Figure 18: The Club Tux Google Doc with the symbol message*

The symbols were entered into the dCode Tic-Tac-Toe Cipher decoder, which returned `EXMACHINAAVA`.

![Decoding the symbols with the dCode Tic-Tac-Toe Cipher tool](Screenshots/ss19.png)

*Figure 19: Decoding the symbols with the dCode Tic-Tac-Toe Cipher tool*

The result was cross-checked in the terminal. `tshark` reproduced the same follow-stream output for stream 2 and the `strings` command found the URL in the raw capture. The downloaded Club Tux text also contained a list of ASCII character codes, `char(69) char(88) char(77)` and so on. Converting them with `grep` and `awk` gave the same text, `EXMACHINAAVA`, which confirms the decoding.

```bash
tshark -r packet2.pcap -q -z follow,tcp,ascii,2
strings packet2.pcap | grep -i http
grep -o '[0-9]\+' "Club Tux.txt" | awk '{printf "%c", $1}'; echo
```

![Terminal verification with tshark, strings and a character-code conversion](Screenshots/ss20.png)

*Figure 20: Terminal verification with tshark, strings and a character-code conversion*

**Flag:** `SUCTF2023{EXMACHINAAVA}`

 FTP sends the username, password, commands and file contents in clear text, so anyone who can capture the traffic can read them, as shown here. Anonymous FTP access should be disabled, and SFTP or FTPS should be used instead.

### 5.3 Question 3: Interpreting an Nmap Output

The Nmap output to interpret lists five services:

| Port | Service | Version |
|---|---|---|
| 21/tcp | ftp | vsftpd 2.3.4 |
| 22/tcp | ssh | OpenSSH 5.3p1 |
| 80/tcp | http | Apache 2.2.8 |
| 139/tcp | netbios-ssn | (none given) |
| 445/tcp | microsoft-ds | Windows 7 Professional 7601 Service Pack 1 |

`searchsploit` was used to look up each version in the Exploit-DB database. The results show public exploits or advisories for every one of the versions.

![searchsploit results for vsftpd 2.3.4, OpenSSH 5.3 and Apache 2.2.8](Screenshots/ss21.png)

*Figure 21: searchsploit results for vsftpd 2.3.4, OpenSSH 5.3 and Apache 2.2.8*

![searchsploit results for MS17-010](Screenshots/ss22.png)

*Figure 22: searchsploit results for MS17-010*

#### 1. What can an attacker do with each port?

| Port | Attacker actions |
|---|---|
| 21 FTP | Check for anonymous login, list and download files, upload files if writable, brute-force credentials, and capture cleartext logins on the network |
| 22 SSH | Brute-force or guess passwords, enumerate valid usernames, and use stolen credentials to obtain a remote shell |
| 80 HTTP | Fingerprint the web server and application, find hidden or misconfigured pages, and attack web vulnerabilities |
| 139 NetBIOS | Enumerate host names, shares and users, and try null-session access |
| 445 SMB | Enumerate shares and users, attempt logins, and exploit SMB flaws for remote code execution |

#### 2. What vulnerabilities are likely present based on the version?

| Service | Likely vulnerabilities |
|---|---|
| vsftpd 2.3.4 | Known backdoor command execution (CVE-2011-2523). searchsploit lists `unix/remote/17491.rb` and `49757.py`. |
| OpenSSH 5.3p1 | Username enumeration (affects versions below 7.7), SFTP command execution issues (below 6.6) and privilege separation weaknesses (below 7.4). The version is old and unsupported. |
| Apache 2.2.8 | End-of-life release with many entries, including a mod_ssl exploit, a memory disclosure in OPTIONS handling (below 2.2.34) and PHP-CGI remote issues. |
| NetBIOS 139 | Information disclosure and null sessions. |
| Windows 7 SP1, port 445 | MS17-010 / EternalBlue (CVE-2017-0144) if unpatched. searchsploit lists EternalBlue, EternalRomance and an SMB denial-of-service module. Windows 7 is also out of support. |

#### 3. Which one is the highest risk and why?

**Port 445 (SMB on Windows 7) is the highest risk.** EternalBlue gives unauthenticated remote code execution with SYSTEM privileges, needs no user interaction, and can spread automatically from host to host, as the WannaCry outbreak showed. The vsftpd 2.3.4 backdoor is a very close second because it gives a shell with almost no effort, but it affects one service on one host while the SMB flaw also enables lateral movement.

#### 4. What attack path can be built from this?

- **Reconnaissance:** the Nmap scan reveals the open ports and exact versions.
- **Initial access:** exploit the vsftpd backdoor on port 21 or the SMB flaw on port 445.
- **Privilege escalation:** the SMB exploit already runs as SYSTEM; a shell from the FTP backdoor may need a further local escalation.
- **Post-exploitation:** collect credentials and sensitive files, and create persistence.
- **Lateral movement:** reuse harvested credentials against SSH and SMB on other hosts in the network.

*This path is described at a conceptual level for the assignment only.*

#### 5. What should be the remediation?

| Issue | Remediation |
|---|---|
| EternalBlue / SMB (445, 139) | Apply the MS17-010 patches, disable SMBv1, block ports 139 and 445 from untrusted networks, and upgrade from Windows 7 to a supported system |
| vsftpd 2.3.4 backdoor | Replace it with a clean, current version, disable anonymous access, or switch to SFTP |
| OpenSSH 5.3p1 | Upgrade, use key-based authentication, disable root login and add login rate limiting (for example fail2ban) |
| Apache 2.2.8 | Upgrade to a supported version, remove unused modules and hide version banners |
| General | Close unused ports, apply a firewall with a default-deny policy, patch regularly, and rescan to verify the fixes |

**Observation:** the list mixes Linux services (vsftpd, OpenSSH, Apache) with a Windows 7 SMB banner, which is unusual for a single host. It may combine results from more than one host or come from a deliberately vulnerable lab machine.

### 5.4 Question 4: OS Fingerprinting Using TTL

Different operating systems start with different default Time To Live (TTL) values in their IP packets. Each router on the path reduces the TTL by one, so the value seen is the starting value minus the number of hops. The nearest default value above the observed TTL is therefore the best guess.

| Image | TTL | Likely OS | Reasoning |
|---|---|---|---|
| Image 1 | 64 | Linux / Unix | A ping to localhost from the Linux host "ostechnix" returns TTL 64, the usual default for Linux and Unix systems. |
| Image 2 | 255 | Network device (Cisco) | Wireshark shows ICMP between 10.1.4.100 and 10.1.4.4 with Time to live 255, typical of Cisco routers and switches (and some Solaris systems). |
| Image 3 | 128 | Windows | Replies from 192.168.122.239 show TTL 128, the usual default for Windows. |

**Limitation:** TTL fingerprinting is only an indication. The value can be changed by an administrator and changes with each hop, so it should be confirmed with other methods such as `nmap -O` or banner grabbing.

### 5.5 Question 5: Nessus File Analysis (Ghostcat)

`Network_Scan.nessus` was analysed. The file contains one scanned host, `192.168.232.139`, with **9 Critical, 7 High, 30 Medium, 6 Low and 131 Info** findings. The finding named **Apache Tomcat AJP Connector Request Injection (Ghostcat)**, plugin 134862, was examined.

![Parsing Network_Scan.nessus for Ghostcat and running searchsploit](Screenshots/ss23.png)

*Figure 23: Parsing Network_Scan.nessus for Ghostcat and running searchsploit*

| Question | Answer |
|---|---|
| 1. Affected port | 8009 |
| 2. Affected protocol | AJP13 (Apache JServ Protocol) over TCP |
| 3. CVSS score | 9.8 Critical using CVSS v3.0 (vector `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`). Under CVSS v2 the score is 7.5, which Nessus labels High. |
| 4. Related exploit | Yes. Nessus marks the finding as having exploits available and it verified the issue itself by reading a file through the AJP connector. A public Metasploit module (`auxiliary/admin/http/tomcat_ghostcat`) and Exploit-DB entries are commonly referenced. These can be confirmed in a lab with `search ghostcat` in msfconsole or `searchsploit ghostcat`. |
| 5. CVE | CVE-2020-1938 (Ghostcat). The plugin also lists CVE-2020-1745, a related flaw in the Undertow web server. |

**Impact and fix:** an unauthenticated attacker who can reach port 8009 can read files from the web application, such as configuration files, and if file upload is possible this can lead to remote code execution. The fix is to require authorisation on the AJP connector, bind it to localhost or disable it if unused, and upgrade Tomcat to 7.0.100, 8.5.51, 9.0.31 or later.



---

## 6. Conclusion

This lab showed how scanning moves from basic discovery to detailed information. Nmap identified open ports and, with `-sV`, the real service and version, while different options changed the detail and speed of the scan but not the port state. The Metasploit SYN scanner did not list the open port on localhost in this run, which showed that different tools can give different results and that results should be verified with a second method. Packet analysis recovered two flags: one hidden in an ICMP payload and Base64 encoded, and one reached through an FTP transfer and a symbol cipher. The interpretation tasks showed how versions such as vsftpd 2.3.4 and an unpatched Windows 7 SMB service map directly to known exploits, and how the TTL value and a Nessus report help identify an operating system and prioritise vulnerabilities such as Ghostcat. **Scanning must only be done on systems that the tester is authorised to test.**

---

## 7. References

- Nmap Project. *Nmap Reference Guide*. https://nmap.org
- Exploit Database and searchsploit. https://www.exploit-db.com
- NIST National Vulnerability Database. https://nvd.nist.gov
- Rapid7. *Metasploit Framework documentation*. https://docs.metasploit.com
- dCode. *Tic-Tac-Toe Cipher*. https://www.dcode.fr
- Course material: Vulnerability Analysis, Chapter 4 / Week 7, Scanning.

---

