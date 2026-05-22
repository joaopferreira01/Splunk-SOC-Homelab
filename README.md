# Splunk SOC Homelab - Attack Simulation & Telemetry Analysis

## Objective
The objective of this project was to build a controlled isolation environment to simulate real-world cyber attacks and analyze their telemetry. By triggering adversarial actions from a Kali Linux machine against a Windows endpoint, I successfully captured and audited security events inside Splunk SIEM. This hands-on lab focused on log analysis, understanding Windows Event Codes, and mapping attacker behaviors to defensive detection strategies.

### Skills Learned
- **SIEM Querying & Log Analysis:** Writing precise SPL (Splunk Processing Language) queries to filter security incidents.
- **Threat Hunting Concepts:** Mapping specific Event Codes (Security & Sysmon) to suspicious system behaviors.
- **Attack Vector Identification:** Analyzing authentication anomalies, malicious process executions, and registry persistence mechanisms.
- **Windows Telemetry Auditing:** Interpreting Windows Security logs and Sysmon telemetry for forensic evidence.

### Tools Used
- **Splunk Enterprise (SIEM):** Centralized log ingestion, correlation, and analysis.
- **Sysmon (System Monitor):** Advanced host monitoring for process creation and registry modifications.
- **Windows 10 / Server:** Target endpoint generating security telemetry.
- **Kali Linux:** Adversarial simulation platform.
- **NetExec & Metasploit:** Tools used to simulate Brute Force and Reverse Shell exploits.

---

## Lab Execution & Detection Steps

### Step 1: SMB Brute Force Attack
Using **NetExec (NXC)** on Kali Linux, I launched an automated password-spraying attack against the Windows target (`192.168.20.10`) via the SMB protocol (port 445) using a Metasploit password list. The attack eventually uncovered a valid credential (`windows:password`).

<img width="2521" height="1092" alt="print_kali_netexec_output" src="https://github.com/user-attachments/assets/29dbc5d2-5e2d-4912-b7ba-8834a0942d82" />


---

### Step 2: Detecting Brute Force in Splunk (Event Code 4625 & 4624)
In Splunk, investigating `WinEventLog:Security` revealed a massive spikes of **Event Code 4625 (An account failed to log on)** in a matter of seconds, all originating from the attacker IP (`192.168.20.11`) using `Logon_Type = 3` (Network Logon). This pattern is a textbook signature of a Brute Force attack, immediately followed by an **Event Code 4624 (An account was successfully logged on)** once the correct password was found.

<img width="2537" height="1136" alt="print_splunk_bruteforce_logs" src="https://github.com/user-attachments/assets/b6e21b3e-b6a1-4d33-9b18-753f7cac2f73" />


---

### Step 3: Establishing Remote Access (Reverse Shell)
After compromising the machine, a malicious executable disguised as `atualizacao.exe` was executed on the victim's host, opening a reverse TCP handler connection back to the Metasploit Framework (`multi/handler`) on the attacker's machine, granting an interactive **Meterpreter** session.

<img width="1024" height="242" alt="print_remote_access" src="https://github.com/user-attachments/assets/ae6d7fc8-e4ec-4b02-9712-ee518927bd67" />


---

### Step 4: Hunting Process Creation Telemetry (Sysmon Event Code 1)
To trace the execution of the reverse shell, I queried Sysmon logs in Splunk filtering for **Event Code 1 (Process Creation)**. The query isolated the execution of the untrusted binary `atualizacao.exe` directly running out of the user's `Downloads` directory, confirming the initial compromise vector.

<img width="2274" height="436" alt="print_splunk_query_remote_access" src="https://github.com/user-attachments/assets/1062074c-cfdc-41d6-adfd-84abfe4054ee" />


---

### Step 5: Detecting Persistence via Registry Modification (Sysmon Event Code 13)
To maintain access, the payload attempted to achieve persistence. In Splunk, I filtered for Sysmon **Event Code 13 (RegistryEvent - Value Set)** tracking modifications to the Windows startup folder (`...\CurrentVersion\Run\*`). The logs caught `reg.exe` creating a new key named `WindowsHealthCheck` pointing directly to the malicious payload, ensuring it runs every time the system boots.

<img width="2524" height="433" alt="print_splunk_query_persistence" src="https://github.com/user-attachments/assets/8c41cda7-27c9-49a9-946a-a503b338d7df" />
