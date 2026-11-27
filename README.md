
# 🌐 Identification of Standard Network Hardware Components and Troubleshooting Connectivity Issues

## 📌 Project Overview

This project focuses on identifying standard network hardware components and troubleshooting common connectivity issues in a small office network.

It demonstrates how computers communicate through network devices and how common network problems can be identified and fixed using Windows networking commands.

## 🎯 Objectives

- Identify network hardware components.
- Understand Star Topology.
- Configure IP addresses and network settings.
- Learn network diagnostic commands.
- Troubleshoot common connectivity problems.

## 🖥️ Hardware Components Used

- Network Interface Card (NIC)
- Switch
- Router
- Ethernet Cables (Cat6)
- Modem
- Wireless Access Point

## 🏗️ Network Topology

The project uses **Star Topology** with:

- 5 Computers
- 1 Gigabit Switch
- 1 Router
- Cat6 Ethernet Cables

All computers are connected to a central switch, which connects to the router for internet access.

## ⚙️ Network Configuration

| Device | IP Address |
|---|---|
| Router | 192.168.1.1 |
| PC1 | 192.168.1.11 |
| PC2 | 192.168.1.12 |
| PC3 | 192.168.1.13 |
| PC4 | 192.168.1.14 |
| PC5 | 192.168.1.15 |

**Subnet Mask:** 255.255.255.0

**Default Gateway:** 192.168.1.1

**DNS:** 8.8.8.8 / 8.8.4.4

## 💻 Network Diagnostic Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Displays IP configuration |
| `ipconfig /all` | Shows detailed network information |
| `ping` | Tests network connectivity |
| `tracert` | Tracks network routes |
| `nslookup` | Checks DNS resolution |
| `netstat` | Displays network connections |
| `arp -a` | Displays IP-to-MAC address mapping |

## 🔧 Troubleshooting Performed

The following four network problems were tested:

1. **Unplugged Cable:** Reconnected the Ethernet cable.
2. **Duplicate IP Address:** Assigned a unique IP address.
3. **Wrong Default Gateway:** Corrected the gateway address.
4. **Wrong DNS Server:** Configured the correct DNS server.

## 📊 Results

- Successfully configured a small office network.
- Tested communication between five computers.
- Identified and resolved four connectivity problems.
- Verified network connectivity using diagnostic commands.

## 🚀 Technologies & Tools

- Computer Networks
- TCP/IP
- IPv4 Addressing
- Windows Command Prompt
- Ethernet Networking
- Network Troubleshooting

## 🎓 Learning Outcomes

Through this project, I gained practical knowledge of network hardware, IP configuration, network communication, diagnostic commands, and troubleshooting techniques.

## 👨‍💻 Author

**Gadugu Simhadri**

B.Tech – Computer Science and Engineering

Malla Reddy Vishwa Vidyapeeth

[LinkedIn](https://www.linkedin.com/in/gsimhadri111/)

---

⭐ If you find this project useful, feel free to explore the repository!
