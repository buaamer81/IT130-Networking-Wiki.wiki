# Encapsulation Explained

---

## 📘 What is Encapsulation?

**Encapsulation** is the process of **wrapping data with protocol-specific headers (and sometimes trailers)** as it moves **down the OSI or TCP/IP layers** before being sent across the network.

Each layer adds its own control information to the data — forming what’s called a **Protocol Data Unit (PDU)**.

> Think of it as:  
> *“Packing a message in multiple labeled envelopes — one inside the other — each with special instructions.”*

---

## 📦 The Encapsulation Flow (OSI to Physical)

| OSI Layer | PDU | What’s Added |
|-----------|-----|---------------|
| 7–5 (App/Pres/Session) | Data | Original content (email, webpage, etc.) |
| 4 – Transport | Segment | TCP/UDP headers (source/dest ports, reliability) |
| 3 – Network | Packet | IP header (source/dest IPs) |
| 2 – Data Link | Frame | MAC addresses, FCS |
| 1 – Physical | Bits | Transmission as 1s and 0s (electrical/light/radio) |

---

## 🔁 Decapsulation (Receiving Side)

At the receiving end, **decapsulation** occurs — each layer reads and removes the corresponding header (or trailer), eventually delivering raw data to the application.

---

## 📊 Encapsulation Visual Flow
[Application Data] ↓ [Transport Header + Data] → Segment ↓ [IP Header + Segment] → Packet ↓ [MAC Header + Packet + FCS] → Frame ↓ [Electrical/Radio/Optical Signal] → Bits on the wire

lua
Copy
Edit

Each layer **encapsulates** the data it receives from the layer above.

---

## 📚 Why Encapsulation Matters

- Enables **layer independence** (each layer doesn’t need to understand all others)
- Helps **protocol modularity and extensibility**
- Simplifies **troubleshooting** (Wireshark shows headers from each layer)
- Enables secure transmission with **encryption layers**

---

## 🔧 Tools to See Encapsulation in Action

- [[Wireshark]] → Captures and visualizes packet headers at each layer
- `ping`, `tracert`, `nslookup` → Show Layer 3-4 data exchange
- Router/switch logs → Show encapsulated frame forwarding

---

## 🔁 Related Pages

- [[OSI Model Overview]]
- [[TCP/IP Model Overview]]
- [[PDU at Each Layer]]
- [[Ethernet Frame Structure]]
- [[IP Packet Structure]]
- [[MAC Address]]
- [[Segment vs Packet vs Frame]]

---

Return to: [[Chapter 2]]

