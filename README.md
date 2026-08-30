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

```

<p align="center">
  <img src="https://img.shields.io/badge/Wazuh-SIEM%20%2F%20XDR-00AEEF?style=for-the-badge&logo=wazuh&logoColor=white" alt="Wazuh">
  <img src="https://img.shields.io/badge/Ubuntu-Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/Windows%2010-Endpoint-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/VMware-Workstation-607078?style=for-the-badge&logo=vmware&logoColor=white" alt="VMware">
</p>
