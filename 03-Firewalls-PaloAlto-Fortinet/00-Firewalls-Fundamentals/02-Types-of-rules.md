# 🔥 Types of Firewall Rules

Firewall rules define which network traffic should be allowed, denied, or rejected based on predefined security policies.

There are two main types of firewall rules:

1. **Implicit Rules**
2. **Explicit Rules**

---

## 1. 🔒 Implicit Rules

**Definition:**

Implicit rules are system-defined rules built into the firewall. They generally cannot be modified directly by administrators.

Implicit rules apply automatically when no explicit rule matches the traffic. They usually don't appear in the regular firewall rule list.

The main implicit rule is **Implicit Deny (Default Deny)**.

- If traffic does not match any explicit allow rule, it is dropped by default.
- This ensures that unauthorized traffic is not automatically permitted.

**Example – AWS Security Groups:**

In AWS, Security Groups deny all inbound traffic by default until you add an explicit allow rule.

---

## 2. 🛡️ Explicit Rules

**Definition:**

Explicit rules are rules that an administrator deliberately creates and configures.

- They appear in the firewall's rule list.
- They can be edited, modified, or removed by administrators.
- They define exactly which network traffic an organization wants to permit or block.

**Examples:**

- Allow TCP port 443 (HTTPS) from anywhere to the web server.
- Deny SSH access from the internet.
- Allow traffic only from a specific IP address.

**Best Practice:**

I prefer adding an explicit **Deny-All rule with logging** at the end of the firewall rule list.

This helps ensure that unmatched traffic is blocked and logged, making it easier for security teams to monitor blocked traffic and troubleshoot network issues rather than silently dropping it.

---

## 3. 📌 Other Characteristics of Firewall Rules

Apart from implicit and explicit rules, firewall rules can also be classified based on the following characteristics.

### A. Based on Action

| Action | Description |
|---|---|
| Allow | Permits the traffic. |
| Deny | Blocks the traffic, usually without notifying the sender. |
| Reject | Blocks the traffic and sends a response to the sender. |

### B. Based on Direction

| Direction | Description |
|---|---|
| Inbound | Traffic coming into a network or system. |
| Outbound | Traffic going out of a network or system. |

### C. Based on Inspection Method

| Type | Description |
|---|---|
| Stateless Packet Filtering | Checks individual packets based on source IP, destination IP, protocol, and port. |
| Stateful Inspection | Tracks active connections and checks whether packets belong to an established or permitted session. |
| Application-Layer Inspection | Inspects application-level traffic to identify applications and understand the type of communication. Used by NGFWs and WAFs. |

---

### ⭐ Key Takeaway

Implicit rules provide default security behavior, while explicit rules allow administrators to define specific traffic policies. Together, they help control network communication and protect organizational resources.
