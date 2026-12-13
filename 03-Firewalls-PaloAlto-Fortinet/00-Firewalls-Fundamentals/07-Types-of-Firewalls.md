# 🔥 Types of Firewalls

Firewalls can be classified in different ways.

### 1️⃣ Based on Deployment
- Host-based Firewall
- Network-based Firewall

### 2️⃣ Based on Implementation
- Hardware Firewall
- Software Firewall
- Cloud Firewall (FWaaS – Firewall-as-a-Service)

### 3️⃣ Based on Traffic Inspection
- Stateless Firewall (Packet Filtering)
- Stateful Firewall
- Circuit-Level Gateway
- Proxy Firewall
- Next-Generation Firewall (NGFW)

### 4️⃣ Based on Purpose
- Web Application Firewall (WAF)
- Cloud Firewall

> **Note:** These firewall categories can overlap. For example, an NGFW can be hardware-based or software-based, and a cloud firewall may be delivered as FWaaS.

---

## 1️⃣ Based on Deployment

### 🖥️ Host-Based Firewall

- Installed on an individual computer or server.
- **Example:** Windows Defender Firewall protects a laptop by controlling incoming and outgoing connections.

### 🌐 Network-Based Firewall

- Protects traffic flowing between networks or network segments.
- **Example:** A company firewall controls traffic between the internet and the office network.

---

## 2️⃣ Based on Implementation

### 🔧 Hardware Firewall

- Runs on a dedicated physical appliance.

### 💻 Software Firewall

- Runs as software on general-purpose hardware or a virtual machine.

---

## 3️⃣ Based on Traffic Inspection

### 🔹 Stateless Firewall (Packet Filtering Firewall)

*Filters packets based on IP addresses, ports, and protocols.*

- Makes decisions on each packet individually and does not maintain a session table.
- Looks only at the source and destination IP addresses, protocol, and port numbers.
- Does not know whether a packet belongs to an existing connection.

**Example:**

A company allows traffic to its web server on port 443 (HTTPS) and blocks traffic on port 23 (Telnet). It checks each packet against its rules without remembering previous packets.

### 🔹 Stateful Firewall

*Tracks active connections.*

- Remembers every connection and checks whether packets belong to a permitted connection.

**Example:**

1. PC1 sends a SYN packet to the server.
2. The firewall records the connection.
3. The server replies.
4. The firewall checks whether the incoming packet is part of an existing connection.

   - **If yes:** Allows the packet.
   - **If no:** Drops the packet.

These firewalls track sessions and drop fake packets.

**What is a SYN Packet?**

*A SYN packet (short for Synchronize) is the first network packet sent by a client to request and start a TCP connection. It acts like a digital "door knock", telling the server that the client wants to open a communication session.*

**What is a Session Table?**

*A firewall session table is a database that tracks active network connections in a stateful firewall.*

**Real-World Example:**

We open Google on our laptop. The firewall remembers the connection and allows the website's response traffic because it belongs to our established connection.

---

### 🔹 Next-Generation Firewall (NGFW)

*Advanced traffic and application security.*

It combines traditional firewall filtering with advanced security capabilities, such as application identification, intrusion prevention, and deeper traffic inspection.

**Common Capabilities (Check Point SandBlast and NGFW Features):**

- **SandBlast: Threat Extraction** – Removes potentially dangerous content and provides a safer version.
- **SandBlast: Threat Emulation** – Tests a suspicious file to see if it behaves like malware.
- **URL Filtering**
- **Anti-Bot**
- **Antivirus**
- **Anti-Spam**
- **IPS (Intrusion Prevention System)** – Monitors and detects suspicious or malicious activity and automatically blocks and prevents threats.
- **Identity Awareness**
- **VPN**
- **Firewall**
- **Application Control**
- **DLP (Data Loss Prevention)**

**Example:**

A company configures an application-aware firewall to allow YouTube but block Facebook, depending on the firewall's capabilities and configuration.

---

### 🔹 Circuit-Level Gateway

- Checks whether a connection is established according to its rules.
- Does not inspect the full application data.

**Example:**

It checks the TCP connection before allowing the session to proceed.

---

### 🔹 Proxy Firewall

- Acts as an intermediary between a client and a destination server.
- Can inspect application-level traffic and helps control how clients access particular servers.

**Example:**

A company uses a proxy to control employee web access and block requests to restricted websites.

---

## 4️⃣ Based on Purpose

### 🔹 Web Application Firewall (WAF)

- Protects web applications by inspecting HTTP/HTTPS requests and blocking malicious web traffic.

**Example:**

An online shopping website uses a WAF to detect and block malicious requests targeting login or payment pages.

---

### 🔹 Firewall as a Service (FWaaS)

- It is a cloud-delivered firewall service.
- Instead of managing all firewall functionality through a physical appliance at each location, an organization can use a provider's cloud-based firewall service.

**Example:**

A company uses a cloud firewall service to apply security policies to employees working across different office locations or remotely.

---

### 🔹 Cloud Firewall

- Filters network traffic to protect cloud-based resources, such as virtual machines, networks, and applications.

**Example:**

An organization configures firewall rules to allow HTTPS access to a cloud-hosted website while restricting direct access to its internal servers.

---

## 🛡️ Defense in Depth

*In a production environment, we rarely rely on just one firewall.*

A strong **Defense in Depth** strategy usually combines:

- Host-based software firewalls on critical servers.
- NGFW hardware or cloud firewalls at the network perimeter.
