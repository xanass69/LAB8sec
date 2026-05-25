📋 Lab Description
This hands-on lab focuses on evaluating the security posture and exposure level of an Android mobile application using two specialized security tools: BeVigil (cloud-based static analysis engine) and Yaazhini (API interception proxy and vulnerability scanner).

Category	Details
Lab Number	08
Course	Mobile Application Security
Estimated Time	~2 hours 30 minutes
Tools	BeVigil, Yaazhini, PowerShell
Target Artifact	app-debug.apk (educational testing binary)
Student	Mohammed-Amine Hmich
🎯 Educational Goals
Build a well-organized workspace with full command traceability

Generate and document the SHA-256 hash of the APK under test

Leverage BeVigil to extract static exposure indicators (API endpoints, domains, email addresses, frameworks, third-party libraries)

Deploy Yaazhini as a network interception proxy on an Android emulator

Scan live API calls with Yaazhini and flag potential vulnerabilities

Clean and deduplicate all collected data

Map findings to OWASP Mobile Top 10 risk categories

Produce a concise security summary report

Task 1 — Workspace Setup & Activity Logging
1.1 Directory Layout
A root working directory was created with the following subfolders:

00-scope – Scope definition and approved artifacts

01-bevigil – BeVigil static analysis outputs

02-yaazhini – Yaazhini traffic captures

03-triage – Normalized and deduplicated datasets

04-report – Final deliverables and summary

1.2 Command History (commands.log)
Every PowerShell command executed during the lab was automatically timestamped and saved to commands.log, ensuring complete auditability.

Figure 1 – Workspace initialization and logging commands in PowerShell

Task 2 — Artifact Preparation (SHA-256 Hash)
Before starting any security analysis, the integrity of the educational APK was verified by computing its SHA-256 fingerprint using PowerShell's Get-FileHash cmdlet. This hash serves as a baseline to detect any accidental or intentional modification during the lab session.

Figure 2 – SHA-256 hash calculation via Get-FileHash in PowerShell

The resulting hash was recorded both in commands.log and inside the 00-scope/ folder for future reference.

Task 3 & 4 — Static Analysis Using BeVigil
4.1 About BeVigil
BeVigil is a cloud-native static security analysis platform designed specifically for Android applications. Without executing the APK, it can uncover:

Embedded secrets or credentials

REST API endpoints

Hardcoded IP addresses

Internal filesystem paths

Third-party libraries and SDKs

Tracking frameworks

4.2 BeVigil Findings Summary
Figure 3 – BeVigil dashboard showing strings, assets, permissions, and third-party libraries

Key indicators extracted from the BeVigil report:

Indicator	Value	Description
Possible Secret Detected	Yes	Potential credential leak within APK strings
Trackers	0	No advertising or analytics trackers found
Third-Party Libraries	23	External libraries increasing attack surface
Permissions (Safe/Risky/Dangerous)	0/0/0	No permissions declared in the manifest
Assets – REST API	Present	Endpoints discovered in source code
Assets – IP Address	Present	Hardcoded IPs exposed
Assets – File Paths	Present	Internal path disclosure
Task 5 & 6 — Network Interception with Yaazhini
6.1 About Yaazhini
Yaazhini functions as a mobile API security scanner and man-in-the-middle (MITM) proxy for HTTP/HTTPS traffic. When running the target application on an emulator, Yaazhini intercepts live network requests, identifies called endpoints, and detects security flaws such as cleartext data transmission or weak TLS configurations.

6.2 Proxy Configuration on Android Emulator
The Android emulator was configured to route all traffic through Yaazhini using manual proxy settings:

Proxy host: 172.29.32.1

Proxy port: 8080

To enable HTTPS decryption, the Yaazhini CA certificate was exported and installed on the emulator.

Figure 4 – Manual proxy configuration on Android emulator (172.29.32.1:8080)

6.3 Yaazhini Interface – Interception Process
Figure 5 – Yaazhini main dashboard (Mobile API Scanner) with step-by-step workflow

The complete scanning procedure followed four steps:

Step 1 – Configure the Android device/emulator proxy with Yaazhini's IP and port

Step 2 – Export and trust the Yaazhini certificate on the emulator

Step 3 – Navigate through every screen and form within the app, then right-click → Start Scan

Step 4 – Generate the final report from the project context menu

Task 8 — OWASP Mobile Top 10 Correlation
OWASP Risk	Observed Finding	Detection Tool
M1 – Improper Credential Usage	Secret-like string discovered in APK code	BeVigil
M5 – Insecure Communication	REST endpoints and IPs exposed; traffic interceptable	BeVigil + Yaazhini
M7 – Insufficient Binary Protections	23 external libraries expand attack surface	BeVigil
M8 – Security Misconfiguration	HTTP proxy accepted with no apparent TLS pinning	Yaazhini
✅ Conclusion
This lab successfully demonstrated a complete dual-methodology approach to mobile application security assessment, combining static analysis (BeVigil) with dynamic network interception (Yaazhini).

#Screenshots
<img width="740" height="351" alt="Capture d&#39;écran 2026-05-25 210210" src="https://github.com/user-attachments/assets/aa75d8ff-8a40-4396-a98c-a8a5ad43adcb" />
<img width="179" height="350" alt="Capture d&#39;écran 2026-05-25 210304" src="https://github.com/user-attachments/assets/2e6ac9c9-d263-4eb1-a375-543a6a24ff57" />
<img width="559" height="349" alt="Capture d&#39;écran 2026-05-25 210341" src="https://github.com/user-attachments/assets/752bcb1d-d2de-419a-a0ff-e515b217c81e" />



