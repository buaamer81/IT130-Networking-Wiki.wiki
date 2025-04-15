# OSI vs TCP/IP Comparison Table

---

## 📘 Overview

This page compares the **OSI Model** and the **TCP/IP Model** side-by-side — showing how they relate, how their layers map, and their key differences.

> Think of it as:  
> *“How does the theoretical model (OSI) compare to the practical model (TCP/IP) used in real networking?”*

---

## 🔁 Layer Mapping Table

| OSI Layer | Function | TCP/IP Layer |
|-----------|----------|--------------|
| **7 - Application** | User interface, services | **Application** |
| **6 - Presentation** | Data formatting, encryption | **Application** |
| **5 - Session** | Session control | **Application** |
| **4 - Transport** | Reliable delivery (TCP/UDP) | **Transport** |
| **3 - Network** | IP addressing & routing | **Internet** |
| **2 - Data Link** | MAC addressing, frame delivery | **Network Interface** |
| **1 - Physical** | Transmission of bits | **Network Interface** |

---

## 🧠 Key Differences

| OSI Model | TCP/IP Model |
|-----------|---------------|
| 7 Layers | 4 Layers |
| Conceptual/Reference Model | Practical/Implemented Model |
| Developed by ISO | Developed by DARPA (U.S. DoD) |
| Standardizes protocols and layers | Describes actual Internet architecture |
| Defined layers with specific functions | Layers are broader and less strictly defined |
| Rarely implemented exactly | Used in real-world networking |
| Used for teaching and troubleshooting | Used for implementation and design |

---

## 🎯 Use Cases

| Scenario | Use |
|----------|-----|
| Learning networking concepts | OSI Model |
| Designing or configuring real networks | TCP/IP Model |
| Explaining encapsulation flow | Both (mapped together) |
| Protocol analysis in tools like Wireshark | TCP/IP Model view |

---

## 📊 Visual Aid

- [[TCP-IP vs OSI Layer Mapping Diagram]]

---

## 🔁 Related Pages

- [[OSI Model Overview]]
- [[TCP/IP Model Overview]]
- [[Encapsulation Explained]]
- [[PDU at Each Layer]]

---

Return to: [[Chapter 2]]
