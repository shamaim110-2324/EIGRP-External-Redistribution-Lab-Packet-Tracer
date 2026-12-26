# EIGRP External Redistribution Lab

A Cisco Packet Tracer lab demonstrating how EIGRP External Routes (D EX) work when multiple EIGRP Autonomous Systems are connected together using redistribution.

![Topology](topology.png)

## 📌 Lab Overview

In this topology, 10 routers are connected in a chain using Serial links. Each link belongs to a different EIGRP Autonomous System, from AS 100 to AS 900.

Since different AS cannot communicate directly, every border router runs two EIGRP processes and performs mutual redistribution between them. This allows a ping from the first router (192.168.1.1) to successfully reach the last router (192.168.9.2).

## 🛠️ Technologies Used
- Cisco Packet Tracer
- Cisco 2911 Routers
- EIGRP (Enhanced Interior Gateway Routing Protocol)
- Route Redistribution
- Passive Interface

## 🌐 IP Addressing

| Network | Connected Routers | EIGRP AS |
| :--- | :--- | :--- |
| 192.168.1.0/24 | Router1 - Router2(1) | 100 |
| 192.168.2.0/24 | Router2(1) - Router2(3) | 200 |
| 192.168.3.0/24 | Router2(3) - Router2 | 300 |
| 192.168.4.0/24 | Router2 - Router2(2) | 400 |
| 192.168.5.0/24 | Router2(2) - Router2(4) | 500 |
| 192.168.6.0/24 | Router2(4) - Router2(5) | 600 |
| 192.168.7.0/24 | Router2(5) - Router2(8) | 700 |
| 192.168.8.0/24 | Router2(8) - Router2(6) | 800 |
| 192.168.9.0/24 | Router2(6) - Router2(7) | 900 |

## ⚙️ Configuration Logic

### 1. First and Last Router
The edge routers are configured with a passive interface so EIGRP hellos are not sent unnecessarily.

**Router1 (First Router):**

    router eigrp 100
     network 192.168.1.0
     passive-interface GigabitEthernet0/0

**Router2(7) (Last Router):**

    router eigrp 900
     network 192.168.9.0
     passive-interface GigabitEthernet0/0

### 2. Border Routers (Redistribution)
Every middle router is a border router. It runs two EIGRP processes and redistributes routes between them with a seed metric.

**Example: Router2(1)**

    router eigrp 100
     network 192.168.1.0
     redistribute eigrp 200 metric 10000 100 255 1 1500
    !
    router eigrp 200
     network 192.168.2.0
     redistribute eigrp 100 metric 10000 100 255 1 1500

The same logic is repeated on all border routers up to AS 900.

> **Note:** Metric is mandatory for EIGRP redistribution. Without it, external routes will not be advertised and `show ip route eigrp` will remain empty.

## ✅ Verification

Successful end-to-end connectivity was verified using ICMP:

- Router1 to Router2(3) - Successful
- Router1 to Router2 - Successful
- Router1 to Router2(7) [192.168.9.2] - Successful

Verification commands used:

    show ip eigrp neighbors
    show ip route eigrp
    show ip protocols
    ping 192.168.9.2

External routes appear in the routing table as `D EX` with an Administrative Distance of 170.

## 📚 Key Concepts Learned
- Difference between Internal (D) and External (D EX) EIGRP routes
- Why passive-interface is configured on LAN interfaces, not on Serial links
- Why seed metric is required during redistribution
- Mutual redistribution between multiple Autonomous Systems

## 👩‍💻 Author
**Syeda Shamaim Fatima**
