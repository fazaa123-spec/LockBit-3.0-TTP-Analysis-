# LockBit-3.0-TTP-Analysis-
# Threat Intelligence Report: LockBit 3.0 Ransomware Analysis
**Author:** [MuatezMhgoub]  
**Date:** October 2025  
**TLP:** WHITE - Public Distribution  
**Certifications:** CEH, SC-200  

---

## 1. Executive Summary
LockBit 3.0, also known as LockBit Black, is a Ransomware-as-a-Service (RaaS) operation that emerged in June 2022. It is one of the most active and sophisticated ransomware groups globally, responsible for over 1,800 attacks worldwide. The group targets organizations across critical infrastructure, healthcare, and finance sectors.

**Key Finding**: LockBit 3.0 leverages double extortion tactics combined with advanced anti-detection capabilities, making traditional signature-based defenses ineffective. This report maps LockBit 3.0 TTPs to the MITRE ATT&CK framework and provides actionable detection rules.

---

## 2. Adversary Profile
| Attribute | Details |
| --- | --- |
| **Name** | LockBit 3.0 / LockBit Black |
| **Type** | Ransomware-as-a-Service (RaaS) |
| **Origin** | Russian-speaking threat actors |
| **Active Since** | June 2022 |
| **Motivation** | Financial Gain |
| **Target Sectors** | Healthcare, Manufacturing, Government, Finance |
| **Leak Site** | Tor-based data leak site for double extortion |

---

## 3. MITRE ATT&CK TTPs Mapping

### 3.1 Initial Access
| ID | Technique | Procedure |
| --- | --- | --- |
| T1190 | Exploit Public-Facing Application | Exploits vulnerabilities in Fortinet, RDP, and VPN services to gain initial foothold. |
| T1078 | Valid Accounts | Uses credentials purchased from Initial Access Brokers (IABs) or stolen via infostealers. |
| T1133 | External Remote Services | Abuses exposed RDP services with weak passwords for network access. |

### 3.2 Execution
| ID | Technique | Procedure |
| --- | --- | --- |
| T1059.001 | PowerShell | Executes Base64 encoded PowerShell commands: `powershell.exe -enc [Base64]` to run payloads in memory. |
| T1053.005 | Scheduled Task | Creates scheduled tasks named "svchost" for persistence and to execute ransomware. |

### 3.3 Defense Evasion
| ID | Technique | Procedure |
| --- | --- | --- |
| T1027 | Obfuscated Files or Information | Payload is packed using UPX and other custom packers to evade static analysis. |
| T1070.001 | Clear Windows Event Logs | Executes `wevtutil cl Security` and `wevtutil cl System` to clear logs. |
| T1562.001 | Disable or Modify Tools | Terminates and disables security processes related to AV/EDR solutions. |

### 3.4 Impact
| ID | Technique | Procedure |
| --- | --- | --- |
| T1486 | Data Encrypted for Impact | Encrypts files using AES and appends `.lockbit` or `.HLJkNskOq` extensions. |
| T1490 | Inhibit System Recovery | Deletes volume shadow copies via `vssadmin.exe delete shadows /all /quiet` and disables recovery mode. |
| T1489 | Service Stop | Stops database and backup services (SQL, Veeam) to ensure files are not locked. |

---

## 4. Indicators of Compromise (IOCs)

**Note**: These IOCs are examples from public reporting. Defenders should use caution as they are rotated frequently.

### 4.1 File Hashes (SHA256)
