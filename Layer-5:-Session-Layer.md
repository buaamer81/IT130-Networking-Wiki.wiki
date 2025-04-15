# Layer 5: Session Layer (OSI Model)

---

## 📘 Overview

The **Session Layer** is **Layer 5** of the OSI Model.  
It manages and controls **conversations (sessions)** between devices — ensuring communication is properly started, maintained, synchronized, and ended.

> Think of it as:  
> *“Who speaks, when, and for how long in a conversation between devices.”*

---

## 🔧 Key Responsibilities

- Establishing sessions between devices
- Maintaining sessions during communication
- Synchronizing data streams
- Re-establishing interrupted sessions
- Terminating sessions after communication ends
- Managing multiple sessions at once

---

## 📦 Data Unit: *No Unique PDU*

Layer 5 uses the segments (from Layer 4) but controls the logical sessions those segments belong to.

---

## 🕹️ Real-World Examples

| Scenario | How Session Layer Works |
|----------|------------------------|
| Logging into a website | Starts and maintains a session until logout |
| Online banking | Manages secure sessions with timeouts |
| Remote desktop sessions | Keeps connection alive, handles reconnection |
| VoIP Calls | Maintains call sessions across devices |

---

## 🧩 Protocols Associated with Layer 5

| Protocol | Purpose |
|----------|---------|
| NetBIOS | Allows applications to communicate over LAN |
| RPC (Remote Procedure Call) | Runs programs on remote systems |
| SQL Sessions | Database client/server communication |
| SMB | File sharing session control |

*Note: In TCP/IP Model → Session Layer functions are often handled by Application Layer protocols.*

---

## 🧪 Troubleshooting at Layer 5

- Sessions dropping unexpectedly → Check timeouts
- Session conflicts → Verify proper session establishment rules
- Repeated logouts → Session configuration error

---

## 🧠 Real-Life Scenario

> When you log into your online banking portal:  
- Layer 5 ensures the session stays active for a specific time.  
- If you are inactive, it terminates the session automatically for security.

---

## 📊 Visual Aids

- [[OSI Layer Diagram]]  
- [[Session Establishment Flowchart]]

---

## 🔁 Related Pages

- [[Layer 4: Transport Layer]]
- [[Layer 6: Presentation Layer]]
- [[NetBIOS]]
- [[SMB Protocol]]
- [[RPC Protocol]]

---

Return to: [[OSI Model Overview]]
