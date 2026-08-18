# Bangladesh Board Examination Emergency Network (BBEEN)

A Cisco Packet Tracer network design and implementation project developed for a Computer Networks course.

## Overview

The Bangladesh Board Examination Emergency Network (BBEEN) is designed to maintain reliable and fault-tolerant communication among examination authorities during emergency situations such as severe monsoon flooding.

The network connects:

- National Education Board (HQ)
- Divisional Board Office
- District Examination Center
- Secure Printing Press
- Emergency Distribution Center

## Key Features

- VLSM subnetting using 22.12.0.0/16
- VLAN-based logical segmentation
- Router-on-a-Stick inter-VLAN routing
- RIPv2 dynamic routing
- Static and recursive static routing
- Floating static route with AD 12
- Redundant HQ–Divisional communication paths
- Serial DCE/DTE connection between HQ and EDC
- Router-based DHCP for Divisional and District networks
- Dedicated DHCP server for Secure Printing Press
- Static addressing for Emergency Distribution Center
- Centralized DNS and Web services
- SMTP/POP3 email communication
- No default routes

## Network Services

### Web
`www.educationboard.gov.bd`

Displays:

**National Examination Control System LIVE**

### Email
- `mail.neb.gov.bd`
- `mail.print.gov.bd`

SMTP and POP3 are configured for bidirectional email communication.

## Addressing

Base Network:

`22.12.0.0/16`

Floating Static Route Administrative Distance:

`4 courses × 3 members = 12`

## Tools

- Cisco Packet Tracer
- Cisco 2911 Routers
- Cisco 2960 Switches

## Author

**Md. Fakhrul Abedin Shohrub**

## Course

Computer Networks
