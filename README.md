# Network Traffic Analysis using Wireshark (Simulation)

## 📌 Project Overview
This project demonstrates basic network traffic capture, filtering, and analysis using **Wireshark**. Both normal traffic (ICMP Ping, HTTP) and simulated suspicious traffic (TCP Port Scan via Nmap) were captured safely on the local loopback (`lo`) interface.

## 🛠️ Tools Used
- **Wireshark** (Packet capture and inspection)
- **Nmap** (Local port scan simulation)
- **Python 3** (Local HTTP server)
- **OS:** Kali Linux (VM)

## ⚙️ Methodology
1. Started packet capture on the **Loopback (`lo`)** interface in Wireshark.
2. Generated normal traffic:
   - ICMP Ping: `ping -c 5 127.0.0.1`
   - Local Web Server: `python3 -m http.server 8000`
3. Simulated a safe port scan on localhost:
   - `nmap -p 7995-8005 127.0.0.1`
4. Stopped the capture, saved it as `captures/packet.pcapng`, and analyzed it using display filters.

## 🔍 Key Wireshark Display Filters Used
| Traffic Type | Display Filter | Observation |
| :--- | :--- | :--- |
| **ICMP (Ping)** | `icmp` | Shows Echo Request and Echo Reply packets |
| **HTTP (Web)** | `http` | Captures local GET request and 200 OK response |
| **Port Scan (SYN)** | `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Identifies connection attempts across multiple ports |
| **Open Port 8000** | `tcp.port == 8000` | Filters communication with the local Python server |

## 📊 Screenshots & Results

### 1. Wireshark Capture Window
![Main Capture](screenshots/01_main_capture.png)

### 2. ICMP Ping Traffic
![ICMP Ping](screenshots/02_icmp_ping.png)

### 3. Simulated Port Scan (SYN Packets)
![SYN Scan](screenshots/03_syn_port_scan.png)

### 4. Protocol Hierarchy Summary
![Protocol Hierarchy](screenshots/04_protocol_hierarchy.png)

## ✅ Conclusion
Using Wireshark display filters and statistical views (`Protocol Hierarchy`), normal network communication can be separated from abnormal behavior like port scanning without complex automated tools.
