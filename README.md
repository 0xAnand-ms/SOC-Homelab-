# SOC Home Lab with Wazuh

A hands-on Security Operations Center (SOC) home lab built using **Wazuh** for security monitoring and endpoint detection.

## 🛠️ Lab Environment

- **SIEM/XDR:** Wazuh
- **Server:** Ubuntu Server
- **Endpoints:** Windows 10 & Ubuntu Linux
- **Virtualization:** VMware Workstation

## 🔍 Key Activities

- Installed and configured Wazuh Server
- Deployed Wazuh agents on Windows and Linux
- Configured endpoint monitoring
- Created basic security and detection rules
- Monitored authentication and system events
- Investigated security alerts through the Wazuh dashboard

## 🏗️ Architecture

```text
        ┌──────────────────┐
        │   Wazuh Server   │
        │  Ubuntu Server   │
        └────────┬─────────┘
                 │
        ┌────────┴────────┐
        │                 │
 ┌──────▼──────┐   ┌──────▼──────┐
 │ Windows 10  │   │ Ubuntu Linux│
 │ Wazuh Agent │   │ Wazuh Agent │
 └─────────────┘   └─────────────┘
