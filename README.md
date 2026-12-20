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








