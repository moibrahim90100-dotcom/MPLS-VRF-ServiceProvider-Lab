---

## 🏗️ Module 4: Enterprise Campus Switching & High Availability

### 📌 Overview
This module demonstrates a highly resilient Enterprise Campus Switching architecture designed for gateway redundancy, rapid loop prevention, and high-bandwidth inter-switch trunking.

### 🛠️ Key Technologies & Protocols
* **FHRP / Redundancy:** HSRP (Hot Standby Router Protocol) on Multilayer Switches (3560).
* **Link Aggregation:** LACP EtherChannel (`channel-protocol lacp`, `channel-group`).
* **Spanning Tree & VLANs:** Rapid STP (RSTP), VTP (Server & Client modes), Backup VLANs, Trunk & Access Port Configuration.
* **Network Security & Auth:** AAA Framework for access control and administration.

### 📐 Topology Architecture
* **Core/Distribution Layer:** Dual Cisco 3560 Multilayer Switches running HSRP and LACP trunks.
* **Access Layer:** Cisco 2960 Switches delivering secure access to end hosts.
