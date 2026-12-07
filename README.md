# 🛡️ DSC Reliability Manager — Public Releases

> **Enterprise-grade Monitoring, Diagnostics, and Automated Self-Healing Utility for Indian Railways & Government eOffice & HRMS Digital Signer Services.**

[![Latest Release](https://img.shields.io/badge/latest-v1.9.4-blue.svg)](https://github.com/abhich9/dsc-releases/releases/tag/v1.9.4)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-brightgreen.svg)]()
[![.NET](https://img.shields.io/badge/.NET-9.0%20Self--Contained-purple.svg)]()

Official public release distribution repository for **DSC Reliability Manager**. Contains compiled Windows installers, `version.json` auto-update metadata, and release notes for Indian Railways eOffice and HRMS digital signing infrastructure.

---

## 📥 Latest Download (v1.9.4)

| Installer | Description | Direct Download |
|---|---|---|
| **Lite Installer** *(Recommended)* | Lightweight self-contained installer (~76 MB) for PCs with DSS already installed | [**Download Setup Lite (.exe)**](https://github.com/abhich9/dsc-releases/releases/download/v1.9.4/DSC_Reliability_Manager_Setup_Lite.exe) |
| **Full Offline Installer** | Complete offline bundle (~398 MB) packaging silent MSIs for DSS 4.1.8 & DSS 7.0.6 | [**Download Setup Full (.exe)**](https://github.com/abhich9/dsc-releases/releases/download/v1.9.4/DSC_Reliability_Manager_Setup_Full.exe) |

- **All Releases & Changelogs**: [View Releases](https://github.com/abhich9/dsc-releases/releases)
- **Auto-Update Feed**: [`version.json`](version.json)

---

## 📌 Overview

**DSC Reliability Manager** is a native .NET 9 WPF Fluent UI desktop application paired with an elevated background Windows Service (`DSCHelperService`). It continuously monitors, diagnoses, and auto-heals National Informatics Centre (NIC) Digital Signer Services (DSS) and eMudhra `emBridge` across Indian Railways and government workstations:

- **Digital Signer Service 4.1.8** — Port `55101` *(eOffice / NIC Net)*
- **Digital Signer Service 7.0.6** — Port `55103` *(HRMS / Indian Railways)*
- **eMudhra emBridge** — Port `26769` *(HRMS Token Signing)*

---

## ✨ Key Capabilities & Automated Fixes

### 🔑 Smart Card, Keystore & Token Discovery
- **Expired DSC Auto-Purge (v1.9.4)**: Automatically detects and purges stale expired Indian DSC certificates from `CurrentUser\My` and `CurrentUser\AddressBook` so Java 8 `SunMSCAPI` in DSS 4.1.8 binds the renewed valid certificate without expiration errors.
- **32-bit (`WOW6432Node`) CSP & `emBridge` Repair (v1.9.3)**: Audits and registers missing 32-bit and 64-bit CSP provider keys for HyperPKI (`HYP2003csp11IND_s.dll`), Watchdata ProxKey (`WDPKCS.dll`), and Feitian ePass2003 (`eps2003csp11.dll`), restarts `emBridge`, and preserves `127.0.0.1 localhost.emudhra.com` in `hosts`.
- **Root & Intermediate CA Chain Auto-Healing (v1.9.1 – v1.9.2)**: Bundles `CCA India 2014`, `CCA India 2022`, `eOfficeCA2022`, and 28 licensed Intermediate CAs for offline intranets, plus dynamic AIA (`caIssuers`) recursive downloads so DSS 7.0.6 (`certChain.length > 2`) never drops valid tokens (`DSCU-02`).
- **Silent CAPI Compatibility Repair**: Converts CNG KSP (`dwProvType = 0`) token bindings to legacy CryptoAPI (`PROV_RSA_FULL`, `dwProvType = 1`) using `CRYPT_ACQUIRE_SILENT_FLAG`—fixing `DSCSN05` without modal Windows Security popups.
- **USB PnP & Vendor Daemon Recovery**: Instant debounced `WM_DEVICECHANGE` repair on token insertion and automatic restart of `HyperPKICertD_HYP2003.exe` and `SP_CertMND.exe`.

### 🔒 SSL, Network & Environment Self-Healing
- **DSS 4.1.8 SSL Keystore Renewal**: Patches `BOOT-INF/classes/dscSSL.jks` inside `DigitalSignerService-4.1.8.jar` with the renewed NIC certificate (valid June 22, 2026 – June 21, 2028), eliminating `NET::ERR_CERT_DATE_INVALID` on port `55101`.
- **Hosts, Firewall & Trusted Root**: Ensures `127.0.0.1 eoffsigner.eoffice.gov.in` in `hosts`, configures inbound Windows Firewall rules for ports `55101` / `55103`, and installs `eOfficeCA2022` in both `LocalMachine\Root` and `CurrentUser\Root`.
- **WinINet Proxy Loopback Bypass**: Automatically adds `*.eoffice.gov.in`, `*.railnet.gov.in`, `*.indianrail.gov.in`, `*.indianrailways.gov.in`, `*.ireps.gov.in`, `eoffsigner.eoffice.gov.in`, `127.0.0.1`, `localhost`, and `<local>` to `ProxyOverride` to prevent `ERR_TUNNEL_CONNECTION_FAILED` and `502 Bad Gateway`.
- **Workstation Clock Drift & NTP Resync**: Enables `w32time` and triggers `w32tm /resync /nowait` to prevent `DSCA13` / `DSCS13` timestamp rejections.
- **`JAVA_TOOL_OPTIONS` Repair**: Audits and fixes semicolon-delimited options (e.g., `-Dfile.encoding=UTF-8;`) that cause JVM startup crashes.
- **Enterprise Browser Policies**: Configures Chrome, Microsoft Edge, and Mozilla Firefox policies (`InsecureContentAllowedForUrls`, `LoopbackNetworkAccessAllowedForUrls`, `ImportEnterpriseRoots`) for authorized departmental portals.

### ⚡ Watchdog, Native UI & Diagnostics
- **Resilient Dual-Stack Watchdog**: Recognizes IPv4/IPv6 dual-stack `dwState = 0` listening sockets, verifies `/check/isLive` before terminating hung JVMs, auto-heals dormant DSS 7.0.6 (`service.start=true`), and enforces thrash protection.
- **Native .NET 9 WPF Fluent UI**: Zero-WebView2 dashboard with real-time 20-sample latency sparklines, full Dark/Light mode support, WinRT toast notifications, and autonomous background auto-updates with PE header verification.
- **On-Demand Diagnostic Reporter**: One-click **Report Issue & Logs** packages non-sensitive service logs, proxy/clock state, and token metadata for rapid troubleshooting.

---

## 💻 System Requirements
- **OS**: Windows 10 or Windows 11 (64-bit / x64)
- **Runtime**: None required — both installers bundle a self-contained .NET 9 runtime.
- **Privileges**: Administrator rights required during installation to register `DSCHelperService`.
