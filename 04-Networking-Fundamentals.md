# Networking Fundamentals

## 1. Introduction

Computer networking is the process of connecting computers and devices to communicate and share data and resources.

**Common applications:**
- Internet connectivity
- File and printer sharing
- Email communication
- Remote access
- Enterprise IT infrastructure

## 2. Types of Networks

| Network | Full Form | Coverage |
|---|---|---|
| PAN | Personal Area Network | Personal devices |
| LAN | Local Area Network | Office or building |
| MAN | Metropolitan Area Network | City |
| WAN | Wide Area Network | Large geographical areas |

## 3. OSI Model

The OSI model has seven layers that explain how network communication works.

| Layer | Name | Function |
|---|---|---|
| 7 | Application | Network services for applications |
| 6 | Presentation | Data formatting and encryption |
| 5 | Session | Manages communication sessions |
| 4 | Transport | End-to-end data delivery |
| 3 | Network | Routing and IP addressing |
| 2 | Data Link | Frames and MAC addressing |
| 1 | Physical | Physical transmission of bits |

## 4. TCP/IP Model

The TCP/IP model is commonly used for real-world internet communication.

| Layer | Examples |
|---|---|
| Application | HTTP, HTTPS, DNS, DHCP |
| Transport | TCP, UDP |
| Internet | IPv4, IPv6, ICMP |
| Network Access | Ethernet, Wi-Fi |

## 5. IP Addressing

An IP address identifies a device on an IP network.

**IPv4 example:** 192.168.1.10

**IPv6 example:** 2001:db8::1

Important terms:
- Public IP: Used for communication over the internet.
- Private IP: Used within private networks.
- Static IP: Manually configured or reserved address.
- Dynamic IP: Automatically assigned, commonly through DHCP.
- Subnet Mask: Identifies the network and host portions of an IPv4 address.

## 6. Important Networking Protocols

| Protocol | Purpose | Default Port |
|---|---|---|
| HTTP | Web communication | 80 |
| HTTPS | Secure web communication | 443 |
| FTP | File transfer | 21 |
| SSH | Secure remote access | 22 |
| DNS | Name resolution | 53 |
| DHCP | Automatic IP configuration | 67/68 |
| SMTP | Sending email | 25 |
| RDP | Remote Desktop | 3389 |

## 7. Essential Networking Devices

| Device | Function |
|---|---|
| Router | Connects different IP networks |
| Switch | Connects devices within a LAN |
| Hub | Broadcasts incoming data to connected ports |
| Modem | Connects a network to an ISP service |
| Access Point | Provides wireless network connectivity |
| Firewall | Controls network traffic based on rules |

## 8. Important Networking Concepts

- DNS: Converts domain names into IP addresses.
- DHCP: Automatically assigns IP configuration.
- MAC Address: Identifies a network interface at Layer 2.
- Default Gateway: Routes traffic to other networks.
- VLAN: Separates a network into logical broadcast domains.
- NAT: Translates IP addresses between networks.
- VPN: Provides an encrypted connection over an untrusted network.

## 9. Basic Troubleshooting Commands

```cmd
ipconfig /all
ping 8.8.8.8
ping google.com
tracert google.com
nslookup google.com
arp -a
netstat -ano
```

## 10. Interview Questions

**Q1. What is the difference between TCP and UDP?**

TCP provides reliable, connection-oriented communication. UDP is connectionless and does not guarantee delivery.

**Q2. What is DNS?**

DNS translates domain names into IP addresses.

**Q3. What is DHCP?**

DHCP automatically provides IP addresses and other network configuration to devices.

**Q4. What is the difference between a router and a switch?**

A router connects different IP networks, while a switch connects devices within a LAN.

**Q5. What is the default gateway?**

It is the device that forwards traffic from a local network to other networks.

**Q6. What is the difference between IPv4 and IPv6?**

IPv4 uses 32-bit addresses, whereas IPv6 uses 128-bit addresses.

## 11. Practical Tasks

- Check your computer's IP address using `ipconfig`.
- Identify your default gateway and DNS servers.
- Test connectivity using `ping`.
- Resolve a domain using `nslookup`.
- Trace a network route using `tracert`.
- Learn the seven OSI layers in order.

## 12. Key Takeaways

Networking fundamentals are essential for understanding connectivity, diagnosing network problems, and supporting enterprise IT environments.

**Learning focus:** TCP/IP | OSI Model | IP Addressing | DNS | DHCP | Routing | Switching | Network Troubleshooting
