# Server Port Scanner & Security Auditor

**Copyright © 2026 Shawn DuRee. All rights reserved.** Proprietary software. This repository holds only the official downloads and documentation. The source code is not public. Use is governed by [LICENSE.txt](LICENSE.txt).

A Windows port scanner for testing **servers you own**. It finds open ports, identifies the software behind them, estimates the operating system, checks for common vulnerabilities and misconfigurations, and explains how to fix each problem.

## Screenshots

![Findings with severity, CVE, why it matters and how to fix](screenshots/sps-findings.png)
*Every finding explains why it matters and exactly how to fix it.*

![Open ports with detected services and versions](screenshots/sps-ports.png)
*Open ports with the software and version behind each one.*

<sub>Screenshots show a scan of a fictional server (app01.example.lan) in the 14-day trial.</sub>

## Download

Get the latest version from **[Releases](../../releases)**:

| File | What it is |
|---|---|
| `ServerPortScanner-<version>-x64.msi` | Windows installer (recommended). Installs to Program Files, adds shortcuts, appears in Installed apps. |
| `ServerPortScanner.exe` | Portable version: a single file that runs without installing. |
| `*.sha256` | SHA-256 checksums for verifying downloads. |

Check a download in PowerShell: `Get-FileHash .\ServerPortScanner.exe -Algorithm SHA256` and compare the result with the `.sha256` file.

**Requirements:** 64-bit Windows 10/11 or Windows Server. The app asks to run as Administrator. The advanced SYN/ACK/FIN/XMAS/NULL scans also need [Npcap](https://npcap.com) and the optional scapy add-on (installed from inside the app); neither is included, and each has its own license. The program is not yet code-signed, so Windows SmartScreen may warn. Choose **More info ▸ Run anyway** only if the checksum matches.

## Features

- TCP Connect and UDP scans built in; SYN, ACK, FIN, XMAS and NULL with Npcap; IPv4 and IPv6; CIDR ranges
- Service fingerprinting and banner grabbing (HTTP, TLS, RDP, SMB, SSH, FTP, SMTP, databases and more)
- OS estimation with evidence
- Vulnerability and misconfiguration checks (version-based CVEs, weak TLS, anonymous or default access, SMBv1, RDP without NLA, open resolvers...)
- Firewall and IDS/rate-limiting detection
- Reports: HTML, JSON, XML, CSV, SIEM JSON Lines, CEF and syslog

## Buy a license

Every download includes a full **14-day free trial**, with no sign-up. After the trial, scanning needs a license key.

1. **Order:** online checkout is being set up. Until it's live, [open a "License request" issue](../../issues/new?title=License%20request) saying who the license is for (a company or organization name is fine) and how many computers it will run on. **Don't post payment details or private information there:** you'll be sent a secure payment link.
2. **Receive your key:** after payment, your license key is emailed to you, normally within one business day.
3. **Activate:** in the app choose **Help ▸ Enter license key** (or click **Buy a license** / the license text at the bottom of the window), paste the key (or load the `.lic` file) and click **Activate**.

Each key is issued to one named customer and is used under the terms of [LICENSE.txt](LICENSE.txt).

## ⚠️ Important warnings

- **Only scan systems you own or have explicit written permission to test.** Unauthorized port scanning and vulnerability testing may be illegal in your jurisdiction and may breach your internet provider's or hosting provider's terms.
- Scans can **trigger intrusion-detection alerts, get your IP address blocked, and in rare cases make fragile devices** (old printers, embedded and industrial equipment) **slow down or restart**. Scan during a maintenance window when in doubt, and use a gentler timing profile.
- **Results are guidance, not a guarantee.** Version-based CVE matches must be verified (Linux distributions back-port fixes without changing version numbers), OS detection is an estimate, and a scan from inside your network does not show what attackers on the internet see. A clean report does not mean a system is secure.
- The app checks GitHub for updates once a day (it can be switched off under Help). It only installs updates whose SHA-256 checksum matches the one published here.

## Disclaimer and limitation of liability

THE SOFTWARE IS PROVIDED **"AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND**, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY AND NON-INFRINGEMENT.

TO THE MAXIMUM EXTENT PERMITTED BY LAW, **IN NO EVENT SHALL THE AUTHOR OR COPYRIGHT HOLDER BE LIABLE** FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, INCLUDING ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL OR EXEMPLARY DAMAGES (SUCH AS SERVICE OUTAGES, DEVICE FAILURE, LOSS OF DATA, BUSINESS OR PROFITS, LEGAL CLAIMS BY THIRD PARTIES, OR SECURITY INCIDENTS), HOWEVER CAUSED AND UNDER ANY THEORY OF LIABILITY, ARISING FROM OR IN CONNECTION WITH THE SOFTWARE, ITS RESULTS, OR ANY SCAN PERFORMED WITH IT, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

You use the software at your own risk and are solely responsible for obtaining authorization for every scan and for complying with applicable laws. Some jurisdictions do not allow certain exclusions, so some of the above may not apply to you. If this summary and [LICENSE.txt](LICENSE.txt) differ, LICENSE.txt governs.

## Third-party software

The program includes the Python runtime and the cryptography library under their own open-source licenses (see THIRD-PARTY-NOTICES.txt, installed with the program). scapy (GPL) and Npcap are **not** included; if you install them, their own licenses apply.
