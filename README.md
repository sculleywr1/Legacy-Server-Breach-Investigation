\# Capstone Incident Response: Legacy Server Breach Investigation



\## Overview

This repository documents an ongoing incident response and forensic investigation

into a compromised legacy Ubuntu server at Tech Solutions Inc. (fictional).

Following detection of anomalous traffic spikes by the Network Operations Center

(NOC), this project applies the \*\*PICERL framework\*\* (Prepare, Identify, Contain,

Eradicate, Recover, Lessons Learned) to conduct a methodical security analysis

within a secure, isolated sandbox environment.



\*\*Project Status: In Progress — Phase 2 (Detect and Analyze)\*\*



\---



\## Completed Milestones



\### Phase 1: Preparation

\- Designed and deployed a segregated VirtualBox forensic environment using

&#x20; \*\*Internal Network\*\* architecture, eliminating host-routing risks identified

&#x20; during initial NAT Network testing.

\- Configured Security Station (Kali Linux, 10.10.10.10) and Target Station

&#x20; (Legacy Ubuntu, 10.10.10.20) with static IP addressing.

\- Verified bidirectional inter-VM communication and full isolation from the host

&#x20; machine (192.168.1.0/24) and external networks.

\- Established a structured evidence collection directory and created pre-analysis

&#x20; snapshots for rollback capability.

\- Verified toolchain availability: Nmap, Wireshark, Netstat, Curl.



\### Phase 2: Detect and Analyze

\- Performed comprehensive vulnerability scanning using \*\*Nmap scripted scanning\*\*,

&#x20; \*\*manual CLI verification\*\*, and \*\*Zenmap GUI analysis\*\* (Intense Scan, all TCP

&#x20; ports).

\- Leveraged AI-assisted triage (Gemini) to cross-reference scan output against

&#x20; observed network traffic and prioritize findings.

\- Identified and confirmed a \*\*root-level backdoor\*\* via direct connection to

&#x20; port 1524 — root shell access successfully obtained.



\---



\## Key Findings



| Severity | Finding | Port(s) | Impact |

|----------|---------|---------|--------|

| Critical | Pre-installed bindshell backdoor (root shell) | 1524 | Unauthorized root access confirmed |

| Critical | Remote Code Execution via Java RMI Registry | 1099 | Full system compromise potential |

| High | SQL Injection vectors | 80, 8180 | Data exfiltration and authentication bypass |

| High | Cryptographic failures (Logjam/DHE\_EXPORT, CCS Injection) | 25, 5432 | Traffic interception and decryption |

| Medium | Slowloris DoS vulnerability | 80, 8180 | Correlates with observed NOC traffic spikes |

| Medium | POODLE vulnerability | 25, 5432 | SSL downgrade attack surface |

| Low | Cleartext remote access services (Telnet, rexec, rlogin) | 23, 512-514 | Credential exposure |

| Low | Outdated FTP services (vsftpd 2.0.8, ProFTPD 1.3.1) | 21, 2121 | Known RCE and DoS CVEs |

| Low | Outdated VNC (v3.3) | 5900 | Unencrypted remote desktop exposure |



\---



\## Next Steps

\- \[ ] Confirm SQL injection vectors using \*\*sqlmap\*\* on ports 80 and 8180.

\- \[ ] Analyze captured Wireshark traffic to correlate anomalous NOC spikes with

&#x20;     Slowloris and RMI activity.

\- \[ ] Document remediation strategies for all identified vulnerabilities with

&#x20;     CVE references.

\- \[ ] Proceed to \*\*Phase 3: Containment\*\* — isolate affected services and

&#x20;     implement firewall rules.

\- \[ ] Proceed to \*\*Phase 4: Eradication\*\* — remove backdoor, patch or decommission

&#x20;     vulnerable services.

\- \[ ] Proceed to \*\*Phase 5: Recovery\*\* and \*\*Phase 6: Lessons Learned\*\* —

&#x20;     restore to known-good state and document post-incident recommendations.



\---



\## Methodology

This investigation follows strict forensic protocol to ensure reproducibility

and evidentiary integrity:



\- \*\*Isolation:\*\* Hypervisor-level network segregation (VirtualBox Internal Network)

&#x20; with no external routing.

\- \*\*Snapshotting:\*\* Pre-analysis VM snapshots created for rollback at each phase.

\- \*\*Documentation:\*\* All configurations, scan outputs, and exploitation attempts

&#x20; logged as forensic evidence.

\- \*\*Tool Verification:\*\* Toolchain confirmed operational before investigation began.



\---



\## Investigator

\*\*William Sculley\*\*, Junior SOC Analyst

Tech Solutions Inc. (fictional) | Per Scholas Cybersecurity Program, 2026



