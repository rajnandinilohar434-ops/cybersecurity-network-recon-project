# Network Scanning and Host Enumeration using Nmap

## Overview

Network scanning is an important cybersecurity technique used to identify active devices, open ports, running services, and operating system information within a network. This project demonstrates the use of Nmap (Network Mapper) to perform host discovery, service detection, and operating system fingerprinting on a Windows-based system.

The exercise provides practical exposure to network reconnaissance methods commonly used in security assessments and network administration.

---

## Project Objectives

- Discover active hosts within a network range
- Identify open TCP ports on a target machine
- Detect running services and service versions
- Determine operating system information
- Understand basic reconnaissance and enumeration techniques

---

## Software Requirements

- Nmap 7.99
- Windows Command Prompt
- Microsoft Windows 11

---

## Target Information

| Parameter | Value |
|------------|------------|
| Target IP Address | 10.210.45.242 |
| Gateway Address | 10.210.45.170 |
| Network Range | 10.210.45.0/24 |
| Operating System | Windows 11 |
| Scanning Tool | Nmap |

---

## Scanning Procedure

### Step 1 – Network Host Discovery

Command Used:

```bash
nmap -sn 10.210.45.0/24
```

Purpose:

- Identify reachable devices on the network
- Determine active hosts before detailed scanning

---

### Step 2 – Service Version Detection

Command Used:

```bash
nmap -sV 10.210.45.242
```

Purpose:

- Identify open ports
- Detect running network services
- Gather service-related information

---

### Step 3 – Operating System Detection

Command Used:

```bash
nmap -O 10.210.45.242
```

Purpose:

- Identify operating system details
- Determine device characteristics through fingerprinting

---

## Scan Results

### Host Discovery Results

Detected Active Hosts:

```text
10.210.45.170
10.210.45.242
```

Summary:

```text
256 IP addresses scanned
2 hosts up
```

The scan successfully identified two active devices within the target subnet.

---

### Open Ports Identified

| Port | Protocol | Service |
|--------|--------|--------|
| 135 | TCP | MSRPC |
| 139 | TCP | NetBIOS Session Service |
| 445 | TCP | Microsoft Directory Services |

---

### Service Enumeration Results

#### Port 135 – MSRPC

Microsoft Remote Procedure Call service used for communication between Windows applications and services.

#### Port 139 – NetBIOS Session Service

Supports file sharing and communication services within Windows-based networks.

#### Port 445 – Microsoft Directory Services

Associated with SMB protocol and used for file sharing and network resource access.

---

### Operating System Detection

Nmap identified the target system as:

```text
Microsoft Windows 11
Version 24H2 – 25H2
```

Additional Information:

```text
Device Type: General Purpose
Network Distance: 0 Hops
```

---

## Analysis

- Host discovery successfully located active devices within the subnet.
- Port scanning identified three open TCP ports.
- Service enumeration revealed Microsoft networking services.
- OS fingerprinting accurately detected the target operating system.
- The scan demonstrated how Nmap can be used to gather detailed information about networked systems.

---

## Learning Outcomes

- Network Reconnaissance
- Host Enumeration
- TCP/IP Networking Concepts
- Port Scanning Techniques
- Service Detection
- Operating System Fingerprinting
- Information Gathering Methodologies

---

## Conclusion

This project successfully demonstrated the use of Nmap for network scanning and information gathering. Active hosts were identified, open ports were discovered, services were enumerated, and operating system details were detected. The activity enhanced practical understanding of reconnaissance techniques and their importance in cybersecurity assessments.

---

## Screenshot References

Store the screenshots inside the screenshots folder:

1. 01_ipconfig.png
2. 02_host_discovery_scan.png
3. 03_service_detection_scan.png
4. 04_os_detection_scan.png
