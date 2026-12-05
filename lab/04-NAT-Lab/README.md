# Packet Tracer - Examine NAT on a Wireless Router

## Overview

This lab explores Network Address Translation (NAT) on a wireless router using Cisco Packet Tracer.

The exercise demonstrates how a wireless router handles communication between an internal network and an external network through NAT.

## Objectives

- Examine NAT configuration on a wireless router.
- Set up four PCs to connect to a wireless router using DHCP.
- Examine traffic that crosses the network using NAT.

## Lab Environment

**Tool:** Cisco Packet Tracer

**Network Devices:**
- 1 Wireless Router
- 4 PCs
- 1 Cisco Learn NAT Web Server

**Network Configuration:**
- PCs obtain IP addresses automatically using DHCP.
- The wireless router provides DHCP services to the internal network.
- NAT is used to translate private IP addresses when communicating with the external network.

## Lab Exercises

### Part 1: Examine Configuration for Accessing the External Network

- Connected the first PC to the wireless router.
- Configured the PC to obtain an IP address through DHCP.
- Identified the default gateway.
- Accessed the wireless router's web configuration interface.
- Examined the Internet connection information and ISP-assigned IP address.
- Investigated whether the Internet-facing address was private or public.

### Part 2: Examine Configuration for Accessing the Internal Network

- Examined the Local Network configuration.
- Identified the internal network address.
- Inspected the DHCP server configuration and available IP address range.
- Determined whether the internal addresses were private or public.

### Part 3: Connect Three Additional PCs

- Added three additional PCs to the network.
- Connected all PCs to the wireless router using straight-through cables.
- Enabled DHCP on each PC.
- Used the `ipconfig /all` command to verify IP configurations.
- Confirmed that the connected devices received private IP addresses.

### Part 4: View NAT Translation Across the Wireless Router

- Entered Simulation Mode in Packet Tracer.
- Configured event filters for TCP and HTTP traffic.
- Created a Complex PDU using HTTP.
- Selected a PC as the source and the `ciscolearn.nat.com` server as the destination.
- Configured source port 1000.
- Set the simulation to Periodic with a 120-second interval.
- Detached the Simulation Panel to view the network topology.
- Observed traffic flow and NAT translation using the simulation controls.

### Part 5: Examine Packet Header Information

- Inspected packet events in the Simulation Panel.
- Opened packet information to examine inbound and outbound PDU details.
- Compared source and destination IP addresses.
- Observed the change in source IP address during NAT translation.
- Used the Check Results feature to evaluate the lab.

## Key Learning Outcomes

Through this exercise, I gained practical experience with:

- DHCP configuration and automatic IP addressing.
- Private and public IPv4 addresses.
- Wireless router configuration.
- Network Address Translation (NAT).
- Complex PDU creation.
- TCP and HTTP traffic inspection.
- Packet simulation and header analysis.
- Understanding how NAT allows internal devices to communicate with external networks.

## Project Files

- `NAT-Lab.pkt` - Cisco Packet Tracer project file.
- `screenshots/` - Screenshots documenting the network topology and simulation.

---

**Platform:** Cisco Packet Tracer  
**Lab:** Examine NAT on a Wireless Router
