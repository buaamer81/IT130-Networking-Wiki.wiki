# Layer 4: Transport Layer (OSI Model)

---

## 📘 Overview

The **Transport Layer** is **Layer 4** of the OSI Model.  
It manages the **end-to-end communication** between devices and ensures that data is delivered **completely, correctly, and in order**.

> Think of it as:  
> *“How do two computers talk to each other reliably over a network?”*

---

## 🔧 Key Responsibilities

- **Segmentation & Reassembly**: Splits large data into smaller segments for transmission.
- **Error Checking**: Ensures integrity of transmitted data.
- **Flow Control**: Prevents overwhelming the receiver.
- **Reliable or Unreliable Delivery**: Depending on the protocol used.
- **Port Numbers**: Identifies specific processes or services.

---

## 📦 Data Unit: **Segment**

Layer 4 works with **Segments** (TCP) or **Datagrams** (UDP).  
Segments include:
- Source Port Number
- Destination Port Number
- Sequence Numbers (TCP)
- Acknowledgments (TCP)
- Data Payload

---

## 🔁 Protocols at Layer 4

| Protocol | Type | Characteristics |
|----------|------|-----------------|
| [[TCP (Transmission Control Protocol)]] | Reliable | Connection-oriented, Error checking, Flow control |
| [[UDP (User Datagram Protocol)]] | Unreliable | Connectionless, Faster, No guarantees |

---

## 🔢 Port Numbers

Used to differentiate multiple conversations happening simultaneously on the same device.

| Port Number | Service Example |
|-------------|-----------------|
| 80 | HTTP (Web Traffic) |
| 443 | HTTPS (Secure Web Traffic) |
| 25 | SMTP (Email Sending) |
| 53 | DNS (Domain Name Resolution) |

---

## 🧪 Troubleshooting at Layer 4

- Use `netstat` to view active connections
- Check firewall settings (port blocking)
- Use `telnet IP PORT` or `nc` (Netcat) to test open ports
- Verify TCP or UDP configuration in applications

---

## 🧠 Real-Life Scenario

> Streaming a video from YouTube:
- TCP ensures a reliable connection for login and video metadata.
- UDP streams video packets quickly (sometimes used in real-time streaming) without worrying about perfect delivery.

---

## 📊 Visual Aids
- [[TCP vs UDP Comparison Chart]]
- [[Transport Layer Segment Diagram]]

---

## 🔁 Related Pages

- [[TCP]]
- [[UDP]]
- [[Ports and Port Numbers]]
- [[Layer 3: Network Layer]]
- [[Layer 5: Session Layer]]

---

Return to: [[OSI Model Overview]]
