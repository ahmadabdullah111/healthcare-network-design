# 🏨 Health Care Network Design

This project represents a scalable and secure network infrastructure for a healthcare facility, simulated using Cisco Packet Tracer. The network is tailored for small to mid-sized clinics or health centers.
..............
---

## 📌 Objective

To create a network topology that:
- Supports reliable internal communication
- Uses best practices of network segmentation
- Ensures smooth operations of healthcare services
- Is easy to manage and expand

---

## 🧱 Network Architecture Overview

### 🧩 Core Elements:
- VLAN-based departmental separation
- Inter-VLAN routing with Layer 3 switch
- Server room with Web, DNS, and File servers
- Wired and wireless access for staff devices

### 💻 Departments:
- Reception & Billing
- Doctor's Chambers
- Lab & Diagnostics
- Pharmacy
- Administration

---

## 📊 IP Addressing Plan

Each department is assigned a unique subnet:
- Reception: `192.168.50.0/24`
- Lab: `192.168.60.0/24`
- Admin: `192.168.70.0/24`
- Servers: `10.10.10.0/24`

Dynamic and static IP assignment are both demonstrated.

---

## 🔐 Security Features

- VLANs to segment network traffic
- ACLs to restrict access to server segments
- Use of management VLAN for network admin control

---

## ⚙️ Tools and Technologies Used

| Tool               | Purpose                              |
|--------------------|--------------------------------------|
| Cisco Packet Tracer | Simulation of network design         |
| Cisco CLI          | Manual configuration of networking devices |

---

## 📂 File Included

- `Health Care Netork Design.pkt` – Main project file built with Cisco Packet Tracer

---

## 🔄 Possible Extensions

- Add firewall configurations (e.g., ASA)
- Use NAT for internet-facing communication
- Connect multiple branches through WAN

---

## 👨‍💻 Author

**Md Abdullah Talukdar**  
Computer Engineering Student | Passionate about Network Design
