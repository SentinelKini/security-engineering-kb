
# 🔥 Where Do We Place a Firewall?

A firewall is generally placed **between two networks** to monitor and control traffic based on security policies.

In a typical enterprise network, it is placed between the **internet-facing router and the internal LAN**.

Firewalls can also be placed:
- Between internal network segments.
- Around a DMZ (Demilitarized Zone).
- Installed on individual computers as **Host-Based Firewalls**.

The placement depends on the organization's security requirements and network design.

---

## 🏢 Typical Enterprise Network – Firewall Placement

```mermaid
flowchart TD
    A[Internet] --> B[Router]
    B --> C[Firewall]
    C --> D[Internal LAN]
    C --> E[DMZ]
    D --> F[Employees / Internal Devices]
    E --> G[Public-Facing Servers]
```

---

## 📌 What is a DMZ (Demilitarized Zone)?

A **DMZ (Demilitarized Zone)** is a specialized subnetwork that sits between an organization's trusted internal network (LAN) and an untrusted external network, such as the internet.

It isolates public-facing services (Web, Email, DNS, FTP servers, etc.) from sensitive internal resources.

Firewalls enforce strict rules to monitor and filter traffic moving between:
- Internet and DMZ.
- DMZ and Internal Network (LAN).
- Internet and Internal Network (LAN).

### 🔐 Why Do We Need a DMZ?

Imagine an organization hosting a public website.

The web server must be accessible to users over the internet, but the organization's internal databases and employee information should remain protected.

A DMZ helps isolate public-facing services from the internal network.

**Example:**

If a hacker compromises a server inside the DMZ, the server remains within the isolated network zone. Proper network segmentation and firewall rules help prevent the attacker from easily reaching sensitive internal resources such as databases or employee directories.

---

## ⭐ Key Takeaway

A firewall can be placed at the network perimeter, between internal network segments, around a DMZ, or directly on individual computers.

**The main purpose is to monitor and control network communication and prevent unauthorized access between networks.**
