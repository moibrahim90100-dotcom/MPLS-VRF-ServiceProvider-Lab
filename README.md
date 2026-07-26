# Comprehensive Enterprise & Service Provider Architecture Lab

## 📌 Overview
This multi-scenario lab built in Cisco Packet Tracer demonstrates complex routing, redistribution, BGP peering across multiple Autonomous Systems, and MPLS/VRF Service Provider concepts within a single integrated environment.

---

## 🛠️ Project Modules & Topologies

### Module 1: MPLS Core & VRF L3VPN Backbone
* **Core & Edge:** MPLS label switching configured across Provider (P-CORE) and Provider Edge (PE1, PE2) routers.
* **VRF Instances:** Customer traffic segmentation using VRFs (VRF 1,2 & VRF 3,4).
* **Routing Integrations:** IS-IS, OSPF, and BGP dynamic routing across multiple areas.

### Module 2: Multi-AS BGP Peering Architecture
* **Inter-Domain Routing:** eBGP configurations across 5 distinct Autonomous Systems (AS-1 through AS-5).
* **Path Vector Routing:** Policy-based path selection and scalability across external organization boundaries.

### Module 3: Multi-Protocol Route Redistribution
* **Protocol Heterogeneity:** Interconnecting RIPv2, OSPF Area 1, and EIGRP 100 networks.
* **Redistribution Policies:** Metric translation and route propagation ensuring complete end-to-end connectivity.

---

## 📁 Repository Files
* `OSPF 1.pkt` - Cisco Packet Tracer complete project file.
* Topology Screenshots (`.png`) for all network modules.
