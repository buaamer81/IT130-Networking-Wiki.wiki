# 🌐 Ethernet Topologies

---

## 📘 Overview

A **topology** defines the layout of a network — both its physical connections and logical data flow. Ethernet originally used a **bus topology** with coaxial cable but has since evolved into modern **star topologies** using twisted pair or fiber-optic cabling.

Ethernet’s **logical topology** is always a **bus**, even if the **physical layout** is a star. This means frames are broadcast to all devices on the LAN, and it's the job of each device to decide whether to process the frame or ignore it.

---

## 🧱 Types of Ethernet Topologies

### 1. **Bus Topology** (Original Ethernet)
- All devices share a single coaxial cable.
- Uses BNC connectors and T-connectors.
- Terminators required at both ends of the cable.
- One device sends at a time — prone to collisions.

📌 Example: **10Base2** and **10Base5**

---

### 2. **Star Topology** (Modern Ethernet)
- Each device connects to a central hub or switch via its own cable.
- If one cable/device fails, others remain connected.
- More scalable and easier to troubleshoot than bus.

📌 Example: **10BaseT**, **100BaseT**, **1000BaseT**

---

### 3. **Hybrid Topology**
- Combines multiple topologies (e.g., star of stars).
- Common in enterprise or campus networks.
- May include wireless access points or fiber backbone links.

---

## 🔍 Physical vs. Logical Topology

| Topology Type | Description |
|---------------|-------------|
| **Physical Topology** | Actual physical layout of cables and devices. |
| **Logical Topology** | How data flows through the network (always bus for Ethernet). |

---

## 🎓 Did You Know?

- Early Ethernet required **terminators** to prevent signal reflection on coax cables.
- Modern Ethernet uses switches to intelligently forward frames — not broadcast blindly like older hubs.
- Even in star topology, Ethernet still behaves like a bus at the data link layer.

---

## 🌿 Related Terms

- [[Bus Topology]]
- [[Star Topology]]
- [[Hub]]
- [[Switch]]
- [[Logical Topology]]
- [[Physical Topology]]
