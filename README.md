# Multi-Office Network using Static Routing and DHCP

## 📌 Project Overview

This project simulates a **multi-office enterprise network** using **Cisco Packet Tracer 9.0**. Two office LANs are connected using **Cisco 1941 routers** configured with **static routing**. Each router also acts as a **DHCP server**, automatically assigning IP addresses to client devices within its office.

The project demonstrates how multiple branch offices communicate through router-to-router connections while simplifying client network configuration using DHCP.

---

## 🎯 Objectives

- Design a multi-office network topology
- Configure router interfaces with static IP addresses
- Configure DHCP pools for automatic IP address allocation
- Configure static routing between offices
- Verify communication between different office networks
- Simulate a real-world enterprise branch office network

---

# 🖥️ Network Topology

### Logical Topology

![Logical Topology](screenshots/topology.png)

### Physical Topology

![Physical Topology](screenshots/physical.png)

---

# 📦 Devices Used

- 2 × Cisco 1941 Routers
- 2 × Cisco 2960 Switches
- 8 × PCs
- 2 × Network Printers

---

# 🌐 IP Addressing

## Office A

| Device | Interface | IP Address |
|---------|-----------|------------|
| Router0 | GigabitEthernet0/0 | 192.168.10.1 |
| Router0 | GigabitEthernet0/1 | 10.0.0.1 |
| PCs | - | DHCP |
| Printer | - | DHCP |

---

## Office B

| Device | Interface | IP Address |
|---------|-----------|------------|
| Router1 | GigabitEthernet0/0 | 192.168.20.1 |
| Router1 | GigabitEthernet0/1 | 10.0.0.2 |
| PCs | - | DHCP |
| Printer | - | DHCP |

---

# 🔗 Router-to-Router Link

A dedicated point-to-point network is used to connect the two office routers.

| Device | Interface | IP Address | Subnet Mask |
|---------|-----------|------------|-------------|
| Router0 | GigabitEthernet0/1 | 10.0.0.1 | 255.255.255.252 |
| Router1 | GigabitEthernet0/1 | 10.0.0.2 | 255.255.255.252 |

### Why use a /30 subnet?

A **/30 subnet (255.255.255.252)** provides exactly **two usable IP addresses**, making it ideal for router-to-router (point-to-point) links while conserving IP address space.

---

# 🛠️ Technologies Used

- Cisco Packet Tracer 9.0
- Cisco IOS CLI
- Static Routing
- DHCP (Dynamic Host Configuration Protocol)
- IPv4 Addressing
- Cisco 1941 Router
- Cisco 2960 Switch
- LAN Design
- Point-to-Point WAN Link
- Router-to-Router Communication
- Network Connectivity Testing

---

# ⚙️ Configuration Summary

## Router Configuration

- Configured GigabitEthernet interfaces
- Assigned static IP addresses
- Enabled router interfaces
- Configured DHCP pools
- Configured static routes
- Configured default gateways
- Configured DNS server information
- Excluded router IP addresses from DHCP allocation

---

## DHCP Configuration

### Office A

- Network: **192.168.10.0/24**
- Default Gateway: **192.168.10.1**
- DNS Server: **8.8.8.8**

### Office B

- Network: **192.168.20.0/24**
- Default Gateway: **192.168.20.1**
- DNS Server: **8.8.8.8**

---

## Static Routes

### Router0

```bash
ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

### Router1

```bash
ip route 192.168.10.0 255.255.255.0 10.0.0.1
```

---

# ✅ Connectivity Verification

The following connectivity tests were successfully completed.

- Router0 ↔ Router1
- PC ↔ Router
- PC ↔ Printer
- PC ↔ PC (Same Office)
- Office A PCs ↔ Office B PCs
- DHCP IP Address Assignment
- End-to-End Ping Tests

---

# 🔍 Verification Commands

The following Cisco IOS commands were used to verify the network configuration.

```text
show ip interface brief
show ip route
show ip dhcp pool
show ip dhcp binding
show running-config
```

---

# 💡 Skills Demonstrated

- Cisco IOS CLI
- Multi-Router Configuration
- Static Routing
- DHCP Configuration
- IPv4 Addressing
- Router-to-Router Communication
- LAN & WAN Design
- Enterprise Network Simulation
- Network Troubleshooting
- Connectivity Verification

---

# 📷 Screenshots

### Logical Topology

![Topology](screenshots/topology.png)

### Physical Topology

![Physical](screenshots/physical.png)

### Router0 Configuration

![Router0](screenshots/router0-cli.png)

### Router1 Configuration

![Router1](screenshots/router1-cli.png)

### DHCP Configuration

![DHCP](screenshots/dhcp-config.png)

### Routing Table

![Routing Table](screenshots/routing-table.png)

### DHCP Bindings

![DHCP Bindings](screenshots/dhcp-binding.png)

### Ping Test

![Ping Test](screenshots/ping-test.png)

---

# 📂 Project Structure

```text
03-multi-office-network-static-routing-dhcp/
│
├── README.md
├── Multi_Office_Network.pkt
└── screenshots/
    ├── topology.png
    ├── physical.png
    ├── router0-cli.png
    ├── router1-cli.png
    ├── dhcp-config.png
    ├── routing-table.png
    ├── dhcp-binding.png
    └── ping-test.png
```

---

# 🎓 Learning Outcomes

Through this project, I learned how to build a multi-office enterprise network using Cisco Packet Tracer. I configured router interfaces, implemented DHCP for automatic IP address allocation, established static routing between office networks, and verified end-to-end connectivity using Cisco IOS commands. This project strengthened my understanding of LAN design, WAN connectivity, routing, DHCP, and basic enterprise network deployment.

---

# 👨‍💻 Author

**P. S. Dhivakar**

B.Tech Information Technology

Aspiring Network Engineer | Data Center Enthusiast | Cloud & Infrastructure Learner

**If you found this project helpful, consider giving it a ⭐ on GitHub.**