# Secure IoT Smart Home Network 

An advanced, interactive 3D Cybersecurity and Network Simulation Platform designed for a Smart Home environment. This project demonstrates real-time network monitoring, IoT device management, cryptography, and core Computer Networking protocols through a visually immersive interface.

Built as an academic B.Tech Computer Networks & Cybersecurity project, it combines a modern web stack with 3D visualization and real-time data streaming.

##  Key Features

* **Interactive 3D Smart Home:** A fully navigable 3D environment built with React Three Fiber. Click on 3D IoT devices (Cameras, Door Locks, Sensors) to inspect their real-time status, toggle power, and lock/unlock doors with live visual feedback.
* **Real-Time Telemetry:** Live network traffic, packet transmission, and latency metrics streamed directly from the backend to the frontend dashboard via WebSockets (Socket.IO).
* **Network Topology & Routing:** An interactive node-based graph allowing users to visualize network links, simulate node failures, and run Dijkstra's shortest-path algorithm to find optimal routes.
* **AES-256 Cryptography Lab:** A fully functional encryption/decryption module demonstrating how IoT devices secure data before transmitting it over insecure networks.
* **Core Networking Simulators:** Dedicated modules for Data Framing (Byte/Bit stuffing), CRC-16 Error Detection, Sliding Window Flow Control, and Go-Back-N ARQ.
* **Security Monitoring Center:** A SAFE, simulated environment to view device authentication status, suspicious connection alerts, and packet integrity failures.
* **Relational Database (MySQL):** Robust, normalized MySQL database schema with 8 interconnected tables handling devices, nodes, packets, and security logs.

##Technology Stack

**Frontend:**
* **React.js + Vite + TypeScript:** For a fast, type-safe, modern user interface.
* **Three.js / React Three Fiber / Drei:** For rendering the interactive 3D Smart Home.
* **Tailwind CSS:** For the premium, futuristic glassmorphism UI.
* **Socket.IO Client:** For real-time bi-directional communication.
* **Recharts:** For live animated network traffic charts.
* **React Flow:** For the interactive Network Topology graph.

**Backend:**
* **Node.js + Express.js:** For robust REST APIs.
* **MySQL + `mysql2`:** For secure, parameterized relational database management.
* **Socket.IO:** For streaming real-time telemetry and metrics.
* **Node.js `crypto`:** For cryptographic simulations.

## Prerequisites

Before you begin, ensure you have the following installed:
* [Node.js](https://nodejs.org/) (v18 or higher)
* [MySQL Server & MySQL Workbench](https://dev.mysql.com/downloads/installer/) (v8.0 or higher)
* [Git](https://git-scm.com/)

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/secure-iot-smart-home.git
cd secure-iot-smart-home
