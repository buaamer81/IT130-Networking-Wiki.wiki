# Chapter 2: Network Models

---

## 📘 Summary

This chapter introduces the OSI and TCP/IP models, the layered approach to communication, and how data moves through a network using encapsulation. Understanding these models is critical for troubleshooting and system design.

---

## 🧠 Key Concepts

### 🧱 OSI Model (7 Layers)
| Layer | Name | Function |
|-------|------|----------|
| 7 | [[Application Layer]] | Interface for user apps (e.g., HTTP, FTP) |
| 6 | [[Presentation Layer]] | Data formatting, encryption |
| 5 | [[Session Layer]] | Manages sessions between applications |
| 4 | [[Transport Layer]] | Ensures complete data transfer (TCP/UDP) |
| 3 | [[Network Layer]] | Logical addressing & routing (IP) |
| 2 | [[Data Link Layer]] | MAC addressing & framing |
| 1 | [[Physical Layer]] | Transmission of bits (cables, signals) |

---

### 🌐 TCP/IP Model (4 Layers)
| Layer | Equivalent OSI Layers | Protocol Examples |
|-------|------------------------|-------------------|
| Application | OSI 5–7 | [[HTTP]], [[DNS]], [[FTP]] |
| Transport | OSI 4 | [[TCP]], [[UDP]] |
| Internet | OSI 3 | [[IP]], [[ICMP]] |
| Link | OSI 1–2 | [[Ethernet]], [[MAC Address]] |

---

### 📦 Encapsulation

Encapsulation is the process of wrapping data with protocol-specific headers as it moves down the stack.

Example:
```text
Data → Transport Segment → Network Packet → Link Frame → Bits
