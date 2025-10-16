Of course! Here is a professional `README.md` file for your GitHub repository based on your project documentation. This will effectively showcase your work to potential employers and collaborators.

---

# 🌐 Multi-Site Enterprise Network Simulation

A comprehensive Cisco Packet Tracer project demonstrating the design, implementation, and troubleshooting of a routed network connecting three distinct geographical sites. This project simulates real-world enterprise networking scenarios, including WAN connectivity, dynamic routing, and critical network services.

## 📋 Project Overview

This project involved building a fully functional network topology interconnecting three sites. The design incorporates WAN links, dynamic routing for path redundancy, Layer 2 and Layer 3 switching, and the deployment of essential network services like DHCP and DNS to support end-user devices and servers.

## 🛠️ Skills Demonstrated

### **Networking Concepts**
*   TCP/IP Stack
*   Subnetting & IP Address Management
*   VLANs
*   WAN Technologies (Serial Links)
*   DHCP & DNS Service Operation
*   HTTP

### **Routing & Switching**
*   **Dynamic Routing:** EIGRP Configuration
*   **Switching:** Spanning Tree Protocol (STP) Management & Root Bridge Election
*   Inter-VLAN Routing
*   Router-on-a-Stick Configuration

### **Cisco Technologies**
*   Cisco IOS CLI Configuration
*   Router Interface Management (Serial & FastEthernet)
*   Multilayer & Access Switch Configuration

### **Tools & Methodologies**
*   **Cisco Packet Tracer**
*   Network Simulation & Modeling
*   Protocol Analysis
*   End-to-End Connectivity Testing (Ping, Traceroute)
*   Logical and Physical Topology Validation

## 📁 Topology & Device Inventory

### **Site 1 (Headquarters)**
*   **1x Router**
*   **2x Multilayer Switches**
*   **4x Access Switches**
*   **16x PCs**
*   **1x Server** (DHCP-1)

### **Site 2 (Data Center)**
*   **1x Router**
*   **1x Multilayer Switch**
*   **2x Servers** (Google.com HTTP Server, DNS Server)

### **Site 3 (Branch Office)**
*   **1x Router**
*   **1x Multilayer Switch**
*   **2x Access Switches**
*   **4x PCs**
*   **1x Server** (SITE3DHCP)

## 🚀 Implementation Steps

1.  **Topology Construction:** Built the physical layout in Cisco Packet Tracer, adding WIC-1T serial modules to routers for WAN connectivity.
2.  **IP Addressing Scheme:** Designed and applied a logical IP addressing plan for all router interfaces, LAN segments, and servers.
3.  **Router Configuration:**
    *   Configured serial and GigabitEthernet interfaces with IP addresses.
    *   Implemented EIGRP as the dynamic routing protocol for automatic route advertisement between all sites.
4.  **Network Services Deployment:**
    *   **DHCP:** Configured servers on Site 1 and Site 3 to provide dynamic IP addresses to client PCs.
    *   **DNS:** Set up a DNS server to resolve `Google.com` and `Bing.com` to the respective web server's IP address.
    *   **HTTP:** Configured a web server hosting a `Google.com` page.
5.  **Validation & Testing:**
    *   Successfully tested end-to-end connectivity using `ping` between sites and to servers.
    *   Used Packet Tracer's simulation mode to verify packet flow and protocol operation.

## ⚠️ Challenges & Solutions

**Challenge:** The root bridge for the Spanning Tree Protocol was elected on a secondary switch instead of the intended primary core switch, leading to a suboptimal Layer 2 path.

**Solution:** Manually configured the primary multilayer switch as the root bridge and set the secondary switch as the backup root bridge. This ensured an optimal and redundant network path, with a clear failover hierarchy.

## ✅ Verification

The network was successfully validated, confirming:
*   Full IP reachability between all three sites.
*   Successful DHCP assignment to all client PCs.
*   Correct DNS resolution for domain names.
*   HTTP access to the web server via its domain name.
*   A logically managed and redundant Layer 2 topology.

---
**Tools:** Cisco Packet Tracer  
**Concept:** Enterprise Networking, CCNA Lab

---
