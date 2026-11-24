# NetPractice

![42 Network](https://img.shields.io/badge/42-Network-black?style=flat-square&logo=42)
![Networking](https://img.shields.io/badge/Networking-TCP%2FIP-blue?style=flat-square)
![IPv4](https://img.shields.io/badge/Protocol-IPv4-orange?style=flat-square)
![Levels](https://img.shields.io/badge/Levels-01--10-success?style=flat-square)

## Overview

NetPractice is a networking and system administration project developed as part of the **1337 Coding School — 42 Network** curriculum.

The objective is to understand the fundamentals of computer networking by solving ten progressively challenging network configuration exercises.

Each level requires configuring IP addresses, subnet masks, routing tables, and gateways to establish communication between devices across different networks.

Unlike traditional programming projects, NetPractice focuses on understanding network architecture, logical problem-solving, and TCP/IP communication.

## Learning Objectives

- Understanding IPv4 addressing
- Configuring subnet masks
- Understanding CIDR notation
- Calculating network and broadcast addresses
- Identifying valid host addresses
- Understanding routers and switches
- Configuring default gateways
- Reading and configuring routing tables
- Understanding communication between different subnets
- Troubleshooting network connectivity

## Network Architecture

A typical network configuration involves multiple devices communicating through switches and routers.

```text
  Computer A                 Computer B
  192.168.1.2                192.168.1.3
       │                          │
       └───────── Switch ─────────┘
                    │
                    │
              192.168.1.1
              ┌──────────┐
              │  Router  │
              └──────────┘
              192.168.2.1
                    │
                    │
               Computer C
               192.168.2.2
```

Devices within the same subnet can communicate directly, while communication between different subnets requires a router.

## Levels

The project consists of ten levels with progressively increasing complexity.

| Level | Status |
|---|---|
| Level 01 | Completed |
| Level 02 | Completed |
| Level 03 | Completed |
| Level 04 | Completed |
| Level 05 | Completed |
| Level 06 | Completed |
| Level 07 | Completed |
| Level 08 | Completed |
| Level 09 | Completed |
| Level 10 | Completed |

The exercises progress from basic IP configuration to complex routing scenarios involving multiple networks, routers, and internet connectivity.

## Technical Concepts

### IPv4 Addressing

An IPv4 address is a 32-bit address used to identify a network interface.

```text
192.168.1.10

Binary representation:

11000000.10101000.00000001.00001010
```

An IP address contains a network portion and a host portion, determined by the subnet mask.

### Subnet Masks and CIDR

A subnet mask determines which portion of an IP address identifies the network and which portion identifies the host.

| CIDR | Subnet Mask | Usable Hosts* |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,214 |
| /16 | 255.255.0.0 | 65,534 |
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /29 | 255.255.255.248 | 6 |
| /30 | 255.255.255.252 | 2 |

\*For conventional IPv4 subnets, excluding network and broadcast addresses.

### Network Address Example

```text
IP Address:       192.168.1.10
Subnet Mask:      255.255.255.0
CIDR:             /24

Network Address:  192.168.1.0
First Host:       192.168.1.1
Last Host:        192.168.1.254
Broadcast:        192.168.1.255
Usable Hosts:     254
```

### Switch vs Router

| Switch | Router |
|---|---|
| Connects devices within a local network | Connects different networks |
| Typically operates at OSI Layer 2 | Operates at OSI Layer 3 |
| Uses MAC addresses | Uses IP addresses |
| Forwards Ethernet frames | Routes IP packets |

### Routing Tables

Routing tables determine where network packets should be forwarded based on their destination IP addresses.

Example:

| Destination | Next Hop |
|---|---|
| 192.168.1.0/24 | Directly connected |
| 192.168.2.0/24 | 192.168.1.1 |
| 0.0.0.0/0 | 192.168.1.1 |

The default route (`0.0.0.0/0`) is used when no more specific route matches the destination.

### Private IPv4 Addresses

| Address Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

These address ranges are reserved for private networks and are not directly routable over the public internet.

## Getting Started

### Requirements

- A modern web browser
- The NetPractice exercise files provided by the 42 Intra

### Instructions

1. Download the NetPractice exercise files from the 42 Intra.
2. Extract the provided archive.
3. Open `index.html` in your browser.
4. Select a level.
5. Configure IP addresses, subnet masks, and routing tables.
6. Validate the network configuration.
7. Export the completed configuration.
8. Repeat the process for all ten levels.

## Project Deliverables

The repository contains exported network configurations for the ten NetPractice levels.

Each configuration represents a solution to a specific networking scenario.

## Skills Acquired

- Network configuration and troubleshooting
- TCP/IP fundamentals
- IPv4 subnetting
- Network segmentation
- Binary calculations
- Routing and packet forwarding
- Gateway configuration
- Network architecture design
- Logical problem-solving

## Resources

- [Cisco Networking Academy](https://www.netacad.com/)
- [Cloudflare — What is a subnet?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
- [RFC 1918 — Private Address Allocation](https://datatracker.ietf.org/doc/html/rfc1918)
- [RFC 4632 — Classless Inter-domain Routing](https://datatracker.ietf.org/doc/html/rfc4632)
- [Subnet Calculator](https://www.calculator.net/ip-subnet-calculator.html)

## Author

**Bouhcine Amezouar — bamezoua**

Software Engineering Student at 1337 & Full-Stack Developer

[GitHub](https://github.com/BouhcineAmezouar7) · [Portfolio](https://bamezoua.vercel.app/)

---

Developed as part of the **1337 Coding School — 42 Network** curriculum.
