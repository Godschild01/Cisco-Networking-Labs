
# Lab 03: DHCP Configuration on a Wireless Router

## Overview
In this lab, I used Cisco Packet Tracer to configure DHCP on a wireless router and connect multiple PCs to the network.

## Configuration
The following changes were made:

- Changed the router's LAN IP address to `192.168.5.1`.
- Changed the DHCP starting IP address to `192.168.5.126`.
- Set the maximum number of DHCP users to `75`.

## Verification
I renewed the DHCP leases on the connected PCs and used the `ipconfig` command to verify that each PC received an IP address automatically from the router.

## What I Learned
- How DHCP automatically assigns IP addresses to devices.
- How to change a wireless router's LAN settings.
- How to configure a DHCP address pool.
- How to verify network configuration using Command Prompt.

## Tools Used
- Cisco Packet Tracer
- Wireless Router
- Three PCs

## Project Files
- `DHCP-Wireless-Router.pkt` – Packet Tracer project file.
- Screenshots – Evidence of router configuration and assigned IP addresses.
