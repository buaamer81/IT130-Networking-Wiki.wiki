# Chapter 4: Ethernet Basics

---

## Summary
This chapter explains the basics of Ethernet — the most widely used networking technology in the world.

It covers how Ethernet transmits data, how Ethernet frames are structured, [[unique identifier|MAC Address]], and the role of hubs and switches.

---

## Key Concepts

---

## What is Ethernet?
- A set of networking technologies for LAN (Local Area Network)
- Uses frame-based communication
- Standardized by IEEE 802.3

---

## Ethernet Frame Structure

| Field | Purpose |
|-------|---------|
| Preamble | Synchronization |
| Destination MAC | Receiver's MAC Address |
| Source MAC | Sender's MAC Address |
| Type | Identifies Protocol (IPv4, IPv6, etc.) |
| Data | Actual payload |
| FCS (CRC) | Error checking |

---

## MAC Address
- Media Access Control Address
- 48-bit (12 Hex characters)
- Example: `00:1A:2B:3C:4D:5E`
- Assigned by manufacturer
- Unique to each device

---

## CSMA/CD (Carrier Sense Multiple Access with Collision Detection)

Used to avoid collisions on a shared medium:
1. Listen if line is free.
2. Send data.
3. If collision happens → resend after random time.

*Note*: Now mostly obsolete due to full-duplex switches.

---

## Hubs vs Switches

| Device | Layer | Function |
|--------|-------|-----------|
| Hub | Layer 1 | Broadcasts data to all ports |
| Switch | Layer 2 | Sends data only to the intended port (using MAC address) |

---

## Ethernet Standards

| Standard | Speed | Cable | Max Length |
|----------|-------|-------|------------|
| 10BaseT | 10 Mbps | UTP Cat 3+ | 100 meters |
| 100BaseT (Fast Ethernet) | 100 Mbps | UTP Cat 5 | 100 meters |
| 1000BaseT (Gigabit) | 1 Gbps | UTP Cat 5e/6 | 100 meters |

---

## Broadcast Domain vs Collision Domain

| Concept | Hub | Switch |
|---------|-----|--------|
| Collision Domain | Shared by all ports | One per port |
| Broadcast Domain | All ports | All ports (unless VLAN used) |

---

## Sample Practice Questions

1. What is the maximum length for a 100BaseT Ethernet cable?
   - a) 10 meters  
   - b) 50 meters  
   - c) 100 meters  
   - d) 300 meters  
> Answer: c) 100 meters

2. What device separates collision domains in a network?
   - a) Hub  
   - b) Switch  
   - c) Repeater  
   - d) Modem  
> Answer: b) Switch

---

## Next → [[Chapter 5: Modern Ethernet]]
