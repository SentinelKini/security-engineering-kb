# 🔥 Firewall Generations

## 1️⃣ First Generation – Packet Filtering Firewall

*Filters based on L3/L4, with no content inspection and no stateful inspection.*

- Makes decisions on each packet individually and does not maintain a session table.
- Looks only at the source and destination IP addresses, protocol, and port numbers.
- Does not know whether a packet belongs to an existing connection.

---

## 2️⃣ Second Generation – Stateful Inspection Firewall

*Filters based on L3/L4, with no content inspection but with stateful inspection.*

- Remembers every connection and checks whether packets belong to a permitted connection.

**Example:**

1. PC1 sends a SYN packet to the server.
2. The firewall records the connection.
3. The server replies.
4. The firewall checks whether the incoming packet is part of an existing connection.

   - **If yes:** Allows the packet.
   - **If no:** Drops the packet.

These firewalls track sessions and drop fake packets.

---

## 3️⃣ Third Generation – Application Filtering Firewall / Proxy Firewall

*Filters based on L7, with content inspection.*

- Inspects application-level traffic rather than looking only at IP addresses and port numbers.

---

## 4️⃣ Fourth Generation – Next-Generation Firewall (NGFW)

Combines traditional firewall features from previous generations with advanced threat detection and prevention capabilities.

**Common capabilities include:**

- Application identification and control (App-ID)
- User identification (User-ID)
- Intrusion Prevention System (IPS)
- Antivirus and anti-malware
- URL filtering
- SSL/TLS inspection
