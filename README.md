# Windows Endpoint Security Monitoring with Wazuh SIEM & Sysmon

An end-to-end hands-on project demonstrating how to set up an enterprise-grade Security Information and Event Management (SIEM) system using **Wazuh** and **Microsoft Sysmon**. This project showcases real-time security monitoring, File Integrity Monitoring (FIM), and deep process tracking on a Windows endpoint.

---

## 🚀 Project Overview
In this project, I deployed a Wazuh SIEM manager on Azure and configured a Windows local endpoint as an active agent. To enhance threat detection capabilities, I integrated Microsoft Sysmon to collect deep-level system events and configured File Integrity Monitoring (FIM) to track unauthorized file changes in real-time.

### Key Features Implemented:
* **Active Endpoint Telemetry:** Real-time log ingestion from Windows Event Channels to Wazuh.
* **File Integrity Monitoring (FIM):** Tracking of added, modified, and deleted files in critical directories.
* **Sysmon Integration:** Monitoring process creation, network connections, and system changes.

---

## 🛠️ System Architecture & Setup

### 1. Wazuh Agent Deployment
Deployed the Wazuh Agent on a Windows local host (`Faraz-Dell`) and established a secure connection back to the Wazuh Manager over the cloud.

![Wazuh Agent Active Status]
(https://github.com/farazkhan00-affy/Wazuh-Sysmon-Endpoint-Security/blob/main/Active%20Wazuh%20Agent.PNG?raw=true)

*Figure 1: Wazuh Dashboard showing the active connection status of the Windows agent.*

---

### 2. File Integrity Monitoring (FIM) Configuration
* Configured the Wazuh Agent (`ossec.conf`) to monitor the `C:\test` directory in real-time by enabling the `realtime="yes"` attribute.
* **Tested Scenarios:** Created a text file (`faraz_test.txt`), modified its content, and then deleted it.
* **Results:** All actions generated instant alerts on the Wazuh Dashboard with rule levels 5 (Added) and 7 (Modified/Deleted).

![FIM Real-time Alerts]
(https://github.com/farazkhan00-affy/Wazuh-Sysmon-Endpoint-Security/blob/main/File%20Integrity%20Monitoring.PNG?raw=true)

*Figure 2: Real-time alerts captured on Wazuh Dashboard showing file addition, modification, and deletion events.*

---

### 3. Windows Sysmon Installation
* Installed and configured Microsoft Sysmon (System Monitor) on the Windows endpoint to track deeper OS-level events.
* Successfully ran the installer and verified that the service is running.

![Sysmon Installation and Service Restart]
(https://github.com/farazkhan00-affy/Wazuh-Sysmon-Endpoint-Security/blob/main/Command%20Line%20Installation%20of%20Sysmon%20And%20Agent.PNG?raw=true)

*Figure 3: Successful command-line deployment of Sysmon64 and Wazuh agent service restart via PowerShell.*

---

### 4. Deep Security Logs Ingestion & Analysis
* Once integrated, Sysmon successfully forwarded process creation and system integrity events to the SIEM.
* Inside Wazuh Discover, logs show operational execution patterns of processes like `SecEdit.exe` and `net1.exe`.

![Sysmon Process Ingestion]
(https://github.com/farazkhan00-affy/Wazuh-Sysmon-Endpoint-Security/blob/main/Sysmon%20Integration.PNG?raw=true)

*Figure 4: Over 500+ security hits ingested into Wazuh reflecting active Sysmon telemetry.*

---

## 📊 Security Dashboard Overview
The centralized Wazuh dashboard allows a security analyst to monitor real-time threat levels, compliance checks, and operational events across the infrastructure.

![Wazuh Main Dashboard Overview]
(https://github.com/farazkhan00-affy/Wazuh-Sysmon-Endpoint-Security/blob/main/Wazuh%20Dashboard%20Overview.PNG?raw=true)

*Figure 5: Wazuh main dashboard displaying the high-level security event overview.*

---

## 💡 Key Takeaways
* Hand-on experience setting up open-source SIEM infrastructure (**Wazuh**).
* Understanding of **endpoint telemetry** and the vital role of **Sysmon** in threat hunting.
* Practical implementation of **File Integrity Monitoring (FIM)** for unauthorized change detection.
*
