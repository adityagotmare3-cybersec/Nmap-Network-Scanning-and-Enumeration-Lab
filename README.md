# Nmap-and-Zenmap-Network-Scanning-and-Enumeration-Lab
## Introduction
Nmap (Network Mapper) is a powerful open-source tool used for network discovery and security auditing. It helps identify active hosts, open ports, running services, service versions, and operating systems on a target system. In this project, different Nmap scanning and enumeration techniques are performed in an authorized lab environment to understand how network information can be discovered and analyzed.
## Overview:-
In this project, Nmap is used to perform host discovery, full TCP port scanning, service and version detection, OS detection, Aggressive scanning, and zenmap scanning against a Metasploitable 2 virtual machine. The scan results are documented using command outputs and screenshots.
## Objectives
- To understand the basics of Nmap and network scanning.
- To identify active hosts on a network.
- To scan and identify open and closed ports.
- To detect running services and their versions.
- To identify the operating system of a target system.
- To perform basic network enumeration using Nmap.
- To analyze and document the scan results.
## Requirements
- Kali Linux – Used for network scanning.
- Nmap – Used to scan hosts, ports, and services.
- Terminal – Used to run Nmap commands.
- Target Machine (Metasploitable 2) – Used as the authorized scanning target.
- VMware – Used to create the lab environment.
- Networking Basics – Required to understand IPs, ports, and services.
## Step 1: Lab Setup & Target Identification
In this step, Kali Linux and Metasploitable 2 are started in the virtual lab environment. The IP address of the Metasploitable 2 machine is identified before performing Nmap scanning.
## Command
ifconfig or ip addr
## Target IP Address
192.168.28.130

## Purpose
To identify the IP address of the Metasploitable 2 target machine for further Nmap scanning.
## Target
Metasploitable 2 – Authorized Lab Target

<img width="700" height="400" alt="Screenshot 2026-12-17 183116" src="https://github.com/user-attachments/assets/49a874f7-78a5-438e-8078-7e010536e0d0" />

## Step 2: Host Discovery
In this step, Nmap is used to check whether the target machine is active and reachable on the network.
## Command
nmap -sn 192.168.28.130
## Purpose
To discover whether the Metasploitable 2 machine is active on the network.
## Target IP
192.168.28.130
## Expected Result
If the target is active, Nmap will show:

Host is up.

This confirms that the target machine is reachable and ready for further scanning.

<img width="1280" height="163" alt="step 1 host discovery" src="https://github.com/user-attachments/assets/6d10645c-d625-4a2c-82c2-e187b36d165f" />

## Step 3: Port Scanning
In this step, Nmap is used to scan the target machine and identify open TCP ports.
## Command
nmap -p- 192.168.28.130
## Purpose
To identify open ports and the services running on the Metasploitable 2 target.
## Target IP
192.168.28.130
## Expected Result
Nmap will display the open ports, port numbers, protocols, and associated services.

<img width="700" height="400" alt="step 2 basic port scan" src="https://github.com/user-attachments/assets/10fbc543-2ffa-4343-a920-e95920786581" />

## Step 4: Service and Version Detection
In this step, Nmap is used to identify the services running on the open ports and detect their version information.
## Command
nmap -sV 192.168.28.130
## Purpose
To identify the running services and their versions on the Metasploitable 2 target.
## Target IP
192.168.28.130

<img width="700" height="400" alt="step 3 service version" src="https://github.com/user-attachments/assets/a8ef5933-d25c-4210-aa1f-5506913fe1cd" />

## Step 5: OS Detection
In this step, Nmap is used to identify the operating system of the target machine.
## Command
nmap -O 192.168.28.130
## Purpose
To detect the operating system running on the Metasploitable 2 target machine.
## Target IP
192.168.28.130
## Result
The Nmap scan attempts to identify the operating system and provides information about the target's OS.

Note: OS detection may not always be accurate and can depend on the target configuration and network conditions.

<img width="1280" height="800" alt="step 4 os detection" src="https://github.com/user-attachments/assets/7d906be4-c224-4c35-8889-4a09bd12b8cc" />

## Step 7: Aggressive Scan
In this step, Nmap is used to perform an aggressive scan to gather detailed information about the target system.
## Command
nmap -A 192.168.28.130
## Purpose
To collect detailed information about the target, including open ports, services, service versions, operating system, and network information.
## Target IP
192.168.28.130 
## Information Gathered
- Open ports
- Running services
- Service versions
- Operating system details
- Network information
- Additional script-based information

## Result
The aggressive scan provides detailed information about the Metasploitable 2 system and its running services.
## Note
This scan is performed only on the authorized Metasploitable 2 lab environment

<img width="1280" height="800" alt="step 5 aggressive scan" src="https://github.com/user-attachments/assets/abc8c1c4-3be4-469b-b0ba-10ae9b4ca9e5" />
<img width="1280" height="800" alt="step 5" src="https://github.com/user-attachments/assets/b9b7b6b9-b427-4632-9b3b-8b3f84f67df6" />
<img width="1280" height="753" alt="step 5 (3)" src="https://github.com/user-attachments/assets/e6cc555d-b82e-4413-8041-ffcf8d9fac55" />
<img width="1280" height="800" alt="step 5 (2)" src="https://github.com/user-attachments/assets/cf569951-0296-494e-adb4-174c32ebbfab" />

## Step 8: Scan Summary & Analysis
In this step, the results obtained from the different Nmap scans are reviewed and analyzed to understand the network exposure of the Metasploitable 2 target.
## Target IP
192.168.28.130
## Summary

| Scan Type | Nmap Command | Purpose |
|---|---|---|
| Host Discovery | `nmap -sn 192.168.28.130` | Check whether the host is active |
| Port Scanning | `nmap 192.168.28.130` | Identify open ports |
| Service Detection | `nmap -sV 192.168.28.130` | Identify services and versions |
| OS Detection | `nmap -O 192.168.28.130` | Identify the operating system |
| Vulnerability Scan | `nmap --script vuln 192.168.28.130` | Check for potential vulnerabilities |
| Aggressive Scan | `nmap -A 192.168.28.130` | Collect detailed target information |

## Key Findings
- The target host is up and reachable.
- Multiple TCP ports are open.
- Several network services are running on the target.
- The operating system was detected as Linux 2.6.X.
- NSE scanning can be used to identify potential security weaknesses.
- The target provides a good environment for practicing network scanning and enumeration

## Step 9 : Agressive scan with verbos mode

## Description:
The Nmap Aggressive Scan is used to gather detailed information about a target host. It enables multiple scanning features, including:
- OS Detection: Identifies the target operating system.
- Version Detection: Detects versions of running services.
- Script Scanning: Runs default NSE scripts to gather additional information.
- Traceroute: Identifies the network path to the target.
- Verbose Mode (-v): Displays detailed scan progress and output.

## Purpose:
To perform detailed network reconnaissance and identify open ports, running services, OS information, and potential security weaknesses.

## Command:
sudo nmap -A -v 192.168.28.130
<img width="1280" height="800" alt="step 6 aggressive scan with verbose mode" src="https://github.com/user-attachments/assets/39093d55-7e8a-4737-8719-ba6887c2c1a2" />
<img width="1280" height="800" alt="step 6" src="https://github.com/user-attachments/assets/59f6b9af-8ce7-4d46-b720-e49705593761" />
<img width="1280" height="739" alt="step 6 (5)" src="https://github.com/user-attachments/assets/3d9f9496-1789-4330-a891-13a76bd3a179" />
<img width="1280" height="800" alt="step 6 (4)" src="https://github.com/user-attachments/assets/274d42d0-0b7c-4688-8f54-7398b41bff39" />
<img width="1280" height="800" alt="step 6 (3)" src="https://github.com/user-attachments/assets/d8b50a78-e903-41e8-abbc-135eda0fe97e" />
<img width="1280" height="800" alt="step 6 (2)" src="https://github.com/user-attachments/assets/f02ceae4-fc74-4966-8b02-a23f5a068907" />

## Step:-10 ZENMAP
Use ZENMAP SCAN to target ip Address collect all data (host name, ip, port, OS) Target ip address (192.168.28.130)

## Open Ports & hosts
Displays all detected open ports on the target host along with their associated services. It helps identify accessible network services and potential entry points.

<img width="1280" height="800" alt="open ports" src="https://github.com/user-attachments/assets/8d641787-0575-43c5-aa38-816b5faf74a5" />

## Topology
Provides a graphical representation of the scanned host and its network connections. It helps visualize the network structure and understand host relationships.

<img width="1280" height="800" alt="topology" src="https://github.com/user-attachments/assets/b3ae994c-55d6-46bd-85f7-1e472f4c8bcf" />

## Host Details
Displays detailed information about the scanned host, including IP address, host status, operating system detection, and port information.

<img width="1280" height="800" alt="host details" src="https://github.com/user-attachments/assets/dc3bc27c-c42a-4f70-ad54-3cbb9aed5f85" />

## NMAP Output
Displays the complete scan output generated by Nmap, including host discovery, open ports, service detection, scan details, and execution results.

<img width="1280" height="800" alt="no8" src="https://github.com/user-attachments/assets/a71c1d07-1478-4b60-b6c6-f2c3a9f1c91d" />
<img width="1280" height="800" alt="no7" src="https://github.com/user-attachments/assets/749e107d-1da5-4815-8248-4acf7e757a2d" />
<img width="1280" height="800" alt="no6" src="https://github.com/user-attachments/assets/e05b4310-d21d-443f-a5b1-08636242fd26" />
<img width="1280" height="800" alt="no5" src="https://github.com/user-attachments/assets/71c945c9-6a8f-45b2-98a5-506a435ae612" />
<img width="1280" height="800" alt="no3" src="https://github.com/user-attachments/assets/4d7c29af-72de-49b2-bc63-7dda4802c75e" />
<img width="1280" height="800" alt="no2" src="https://github.com/user-attachments/assets/e1992450-820d-49cc-bd31-d19bee00dcd6" />
<img width="1280" height="800" alt="no 4" src="https://github.com/user-attachments/assets/d4c68a9d-3ed7-4c28-a97a-431df7c2a8e5" />
<img width="1280" height="800" alt="no 1" src="https://github.com/user-attachments/assets/2ab69103-319f-4bbb-a5ba-386a0938492b" />
<img width="1280" height="800" alt="nmap output" src="https://github.com/user-attachments/assets/c941bd9e-c452-4558-918a-625bd48b7fe6" />

## Result
The Nmap scans successfully collected information about the Metasploitable 2 target, including its open ports, services, and operating system details.

## Conclusion
This project provided practical knowledge of Nmap network scanning and enumeration techniques. The scans were successfully performed on the authorized Metasploitable 2 lab machine using different Nmap commands.

The project helped in understanding host discovery, port scanning, service and version detection, OS detection, NSE vulnerability scanning, and aggressive scanning.

Overall, Nmap is a useful tool for identifying network information and analyzing the security posture of systems in an authorized environment.

## Final Result
The Nmap Network Scanning and Enumeration Lab was successfully completed on the authorized Metasploitable 2 target.

- Target IP: 192.168.28.130
- Host was successfully discovered.
- Open ports were identified.
- Running services and their versions were detected.
- Agressive scanning with verbos mode were used to perform to scan all the detailed information about a target host. It enables multiple scanning features, including:
- Aggressive scanning was performed to collect detailed information.
- Zenmap provides a user-friendly graphical interface for Nmap, making network scanning and enumeration easier to perform and analyze. It helps identify active hosts, open ports, running services, and network topology. Through this practical, I gained hands-on experience in network reconnaissance, host discovery, and analyzing scan results using Zenmap.

## Final Outcome
The project successfully demonstrated the practical use of Nmap for network discovery, port scanning, service enumeration, OS detection, and security analysis in an authorized lab environment.

Regards  Aditya Gotmare Cyber Security Student







