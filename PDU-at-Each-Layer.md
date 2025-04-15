# PDU at Each Layer

---

## 📘 What is a PDU?

A **Protocol Data Unit (PDU)** is the name given to the **unit of data** used at each layer of the **OSI or TCP/IP model**.

As data is passed through the layers during encapsulation and decapsulation, it takes on different forms — each with its own structure and terminology.

> Think of it as:  
> *“Data wearing a different uniform at each layer, tailored for the task it’s about to do.”*

---

## 🧱 PDU Names in OSI Model (Top to Bottom)

| OSI Layer | PDU Name | Description |
|-----------|----------|-------------|
| 7. Application | Data | User data (email, video, file) |
| 6. Presentation | Data | Same as above |
| 5. Session | Data | Session control info |
| 4. Transport | **Segment** (TCP) / **Datagram** (UDP) | Adds port info, reliability |
| 3. Network | **Packet** | Adds IP addresses |
| 2. Data Link | **Frame** | Adds MAC addresses and FCS |
| 1. Physical | **Bits** | Raw 1s and 0s sent across media |

---

## 🌐 PDU Names in TCP/IP Model

| TCP/IP Layer | PDU |
|--------------|-----|
| Application | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Internet | Packet |
| Network Interface | Frame / Bits |

---

## 📦 Encapsulation Review (Flow from Top to Bottom)
[User Data] ↓ Segment (TCP Header + Data) ↓ Packet (IP Header + Segment) ↓ Frame (MAC Header + Packet + FCS) ↓ Bits (Transmitted on wire/wireless)

---

## 🔁 Real-Life Examples

- TCP Segment → Has port info (e.g., HTTP uses port 80)
- IP Packet → Contains source and destination IPs
- Ethernet Frame → Contains MAC addresses, used on LAN
- Bits → The actual electrical/light signals on a cable or fiber

---

## 🧠 Why PDUs Matter

- Help identify what to troubleshoot (e.g., bad IP = Layer 3 issue)
- Understand how protocols operate per layer
- Learn what tools analyze which layer (e.g., Wireshark captures Frames & Packets)

---

## 📊 Visual Aids

- [[Encapsulation Flow Diagram]]  
- [[Segment vs Packet vs Frame Chart]]

---

## 🔁 Related Pages

- [[Encapsulation Explained]]  
- [[OSI Model Overview]]  
- [[TCP/IP Model Overview]]  
- [[IP Packet Structure]]  
- [[Ethernet Frame Structure]]  
- [[Segment vs Packet vs Frame]]

---

Return to: [[Encapsulation Explained]]
