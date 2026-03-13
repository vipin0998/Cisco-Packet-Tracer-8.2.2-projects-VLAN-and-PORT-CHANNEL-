Project Description: Two MLS Routers with VLANs and Port Channels
Overview
Configuration of two Cisco Multilayer Switches (SW1 and SW2) connected via redundant Port Channels with VLAN segmentation for network isolation and high availability.

Objectives
Create two VLANs (VLAN 10 and VLAN 20) for network segmentation
Implement Port Channels for link aggregation and redundancy
Enable inter-VLAN routing via SVIs
Network Topology
Devices: SW1, SW2 (Cisco Catalyst 2960)
IOS Version: 12.2(37)SE1
VLANs: VLAN 10 (10.1.1.0/24), VLAN 20 (20.1.1.0/24)
Inter-Switch Links: Port-Channel 1 & 2 using LACP
Configuration Summary
SW1
Item	Configuration
Port-Channel 1	Fa0/1-2 → VLAN 10 (LACP Active)
Port-Channel 2	Fa0/3-4 → VLAN 20 (LACP Active)
VLAN 10 Gateway	10.1.1.1/24
VLAN 20 Gateway	20.1.1.1/24
SW2
Item	Configuration
Port-Channel 1	Fa0/1-2 → VLAN 10 (LACP Passive)
Port-Channel 2	Fa0/3-4 → VLAN 20 (LACP Active)
VLAN 10 Gateway	10.1.1.1/24
VLAN 20 Gateway	20.1.1.1/24
Key Features
✅ VLAN Segmentation - Isolates broadcast domains
✅ Link Redundancy - Port Channels provide fault tolerance
✅ LACP Aggregation - Dynamic link management
✅ Spanning Tree (PVST) - Loop prevention
✅ Layer 3 Switching - Inter-VLAN routing enabled

Use Cases
Enterprise network segmentation with redundancy
High availability inter-switch connectivity
VLAN isolation and traffic management
Educational lab for switching concepts


