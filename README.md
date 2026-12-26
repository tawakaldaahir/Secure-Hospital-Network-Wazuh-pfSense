# Secure Hospital Network Architecture with Centralized Monitoring and pfSense Firewall using Wazuh

A virtual lab that segments a hospital network with **pfSense**, blocks attacks with **Suricata (inline IPS)** and monitors endpoints and logs centrally with **Wazuh**.

## Features

- Network segmentation: Medical, Admin, Server and Security networks
- Firewall policies between departments
- Intrusion detection and prevention with custom Suricata rules
- Centralized log collection (pfSense syslog to Wazuh)
- File Integrity Monitoring (FIM) and Vulnerability Detection
- Malware event monitoring through Windows Defender

## Lab environment

Built with VMware Workstation 17.6.4.

| Machine | OS / Role | IP address |
|---|---|---|
| Wazuh Manager and Dashboard (4.14.5) | Ubuntu 24.04 | 192.168.43.1 |
| pfSense | Firewall, gateway, Suricata | 192.168.43.254 |
| Doctor PC | Windows 10, Wazuh agent | 192.168.10.100 |
| Admin PC | Windows 10, Wazuh agent | 192.168.20.128 |
| Hospital Server | Ubuntu 24.04, Wazuh agent | 192.168.30.129 |
| Attacker | Kali Linux | 192.168.10.129 |

## Network design

| Segment | VMware network | Subnet |
|---|---|---|
| WAN | vmnet8 | 172.16.95.0/24 |
| VLAN 10, Medical | vmnet2 | 192.168.10.0/24 |
| VLAN 20, Admin | vmnet3 | 192.168.20.0/24 |
| VLAN 30, Servers | vmnet4 | 192.168.30.0/24 |
| VLAN 40, Security | vmnet1 | 192.168.43.0/24 |

The segments are implemented as separate virtual networks, each connected to its own pfSense interface.

### Firewall policy

| Source | Policy |
|---|---|
| Medical | Blocked from Admin; other traffic allowed |
| Admin | Full access |
| Servers | Wazuh ports allowed; blocked from Admin and Medical; other traffic allowed |
| Security | Syslog to Wazuh and other traffic allowed |
| WAN | Blocked from internal networks |

## Attack and detection tests

All tests were run in an isolated lab.

| Test | Tool | Result | Wazuh rule |
|---|---|---|---|
| Port scan | Nmap | Dropped by Suricata (SID 1000001) | 100300 |
| SSH brute force | Hydra | Dropped by Suricata (SID 1000100) | 100200 |
| HTTP enumeration | Metasploit | Dropped by Suricata (SID 1000003) | 100400 |
| Malware test file | EICAR | Handled by Windows Defender | 62124 |
| File added / deleted / modified | FIM | Alert generated | 554 / 553 / 550 |

## Screenshots

### Firewall and IPS

![pfSense interfaces](Screenshots/pfSense/01-pfSense-Interfaces.png)
![Suricata enabled](Screenshots/Suricata/01-Suricata-Enabled.png)
![Suricata dropping attacks](Screenshots/Suricata/02-Suricata-Nmap-SSH-BruteForce-Metasploit-DROP.png)

### Wazuh

![Nmap events](Screenshots/Wazuh/02-Wazuh-Nmap-Event.png)
![SSH brute force events](Screenshots/Wazuh/03-Wazuh-SSH-BruteForce-Event.png)
![Threat hunting](Screenshots/Wazuh/09-Wazuh-Threat-Hunting-Events.png)
![Vulnerability detection](Screenshots/Wazuh/10-Wazuh-Vulnerability-Detection.png)

## Repository structure

```
├── Attack-Tests/    Test notes and commands
├── Documentation/   Lab guide outline
├── Screenshots/     pfSense, Suricata and Wazuh evidence
├── VMware/          VM and network configuration
├── Wazuh/           Manager configuration
└── pfSense/         Firewall configuration and Suricata rules
```

## Disclaimer

This project is for educational purposes. Run these tests only on systems you own or have permission to test.

## Author

**Tawakal Daahir Ciise**  
B.Sc. in Network and CyberSecurity
GitHub: [@tawakaldaahir](https://github.com/tawakaldaahir)
Linkedln: www.linkedin.com/in/tawakal-dahir-isse-7b7522395
