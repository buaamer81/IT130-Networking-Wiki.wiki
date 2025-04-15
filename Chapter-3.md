# Chapter 3: Cabling and Topology

---

## 📘 Summary

This chapter explains how network devices are physically and logically connected using different topologies and cabling standards. It also covers the types of cables, connectors, and tools used to build networks.

---

## 🧠 Key Concepts

---

## Network Topologies (Logical & Physical Layouts)

| Topology | Description | Pros | Cons |
|----------|-------------|------|------|
| [[Bus Topology]] | Single backbone cable | Cheap | Single point of failure |
| [[Ring Topology]] | Devices in a circular loop | Easy to troubleshoot | Break = network down |
| [[Star Topology]] | Devices connect to a central [[Switch]] | Most common | Central device failure risk |
| [[Mesh Topology]] | Every device connected to every other | High redundancy | Very expensive |

---

## Types of Network Cables

### 1. Twisted Pair Cable
- [[UTP]] (Unshielded Twisted Pair)
- [[STP]] (Shielded Twisted Pair)

| Category | Speed | Max Length |
|----------|-------|------------|
| Cat 5e | 1 Gbps | 100 meters |
| Cat 6 | 1-10 Gbps | 100 meters |
| Cat 6a | 10 Gbps | 100 meters |

---

### 2. [[Coaxial Cable]]
- Used for cable internet, older networks  
- Connectors: [[BNC]], [[F-Type]]

---

### 3. [[Fiber Optic Cable]]
- Uses light signals  
- Very high speed & long distance  
- Types: [[Single-mode]], [[Multi-mode]]

---

## Connectors

| Connector | Used for |
|-----------|----------|
| [[RJ-45]] | Ethernet (Twisted Pair) |
| [[RJ-11]] | Telephone lines |
| [[BNC]] | Coaxial connections |
| [[SC]], [[ST]], [[LC]] | Fiber optic cables |

---

## Cabling Standards

| Standard | Purpose |
|----------|---------|
| [[TIA/EIA-568A]] | Ethernet wiring scheme |
| [[TIA/EIA-568B]] | Alternative wiring scheme |

- [[Straight-Through Cable]] → Different devices  
- [[Crossover Cable]] → Similar devices (PC to PC)

---

## Network Tools

- [[Cable Tester]]  
- [[Crimper]]  
- [[Punchdown Tool]]  
- [[Tone Generator & Probe]]  

---

## 🔗 Internal Links (More details)

- [[MAC Address]] (found in Ethernet cabling context)
- [[Switch]] (used in Star Topology)
- [[Ethernet Basics]] → Next Chapter
- [[Lab 2]] → Cable Building and Testing Exercise
- [[Ethernet Frame Diagram]] → See how data flows inside Ethernet cables

---

## 📊 Visual Aids

- [[Network Topology Diagram]]  
- [[Cable Standards Chart]]  

---

## 📝 Practice Questions

1. Which topology uses a single backbone cable?
   - a) Star  
   - b) Mesh  
   - c) Bus  
   - d) Ring  
   > ✅ Answer: c) Bus

2. Which connector is used for Ethernet cabling?
   - a) RJ-11  
   - b) RJ-45  
   - c) SC  
   - d) BNC  
   > ✅ Answer: b) RJ-45

---

## 🔁 Related Terms
- [[Star Topology]]
- [[UTP]]
- [[STP]]
- [[RJ-45]]
- [[TIA/EIA-568A]]
- [[Cable Tester]]
- [[MAC Address]]

---

Return to: [[Home]]
