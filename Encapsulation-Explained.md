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

