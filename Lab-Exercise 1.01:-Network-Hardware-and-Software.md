# 🧪 Lab Exercise 1.01: Network Hardware and Software

---

## 📘 Lab Overview

In this foundational lab, you will explore how your computer connects to a network—both **physically** (NICs, cables, switches) and **logically** (IP/MAC addresses, protocols). You’ll inspect your system, capture network configuration data, and map components to the **OSI model**.

---

## 🎯 Learning Objectives

By completing this lab, you will be able to:

- Identify a computer’s NIC (Network Interface Card)
- Recognize different physical connectors and cables
- Find your system’s IP address, MAC address, and gateway
- Determine the manufacturer of your NIC via MAC lookup
- Understand which **OSI layers** each component operates on

---

## 🧪 Lab Instructions

### ✅ Step 1: Identify Your NIC

- Open **Device Manager** (Win + X → Device Manager)
- Expand **Network adapters** to locate your NIC
- Record its **name/type** (e.g., Intel Ethernet, Realtek Wireless)
- Note if it is built-in, PCIe, or USB

📘 **OSI Mapping**:
- Layer 1: Physical (signal transfer)
- Layer 2: Data Link (MAC address)

---

### ✅ Step 2: Check Network Cable (If Wired)

- Look at the cable connected to your NIC
- Identify cable type (e.g., Cat5e, Cat6)
- Note the connector: typically RJ-45
- Trace to a wall jack, switch, or router

📘 OSI Layer: **Layer 1 – Physical**

---

### ✅ Step 3: View Installed Protocols

- Go to `Control Panel → Network and Sharing Center → Change Adapter Settings`
- Right-click your NIC → **Properties**
- List the installed protocols (e.g., IPv4, IPv6, Client for Microsoft Networks)

📘 OSI Layer: **Layer 3+ – Protocol Operations**

---

### ✅ Step 4: Get IP & MAC Info

Open Command Prompt and type:

```bash
ipconfig /all
