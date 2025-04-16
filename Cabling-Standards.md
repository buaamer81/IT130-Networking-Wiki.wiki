# 📏 Cabling Standards

---

## 📘 Overview

Cabling standards ensure consistent and reliable connections in network installations. These standards define the **wiring order**, **cable types**, **fire safety**, and **labeling practices** used across the industry.

Two of the most important standards are:

- **[[TIA/EIA-568A]] and [[TIA/EIA-568B]]**
- **[[Straight-through vs Crossover vs Rollover]]** cables

---

## 🧵 TIA/EIA Standards

The **TIA/EIA-568** family of standards defines how to properly wire and terminate twisted-pair cabling for Ethernet networks.

### ✅ TIA/EIA-568A vs TIA/EIA-568B

- Both define the color coding of the 8 wires inside an Ethernet cable.
- The only difference is the order of **green** and **orange** pairs.

📌 **Pinout Chart**

| Pin | T568A Color       | T568B Color       |
|-----|-------------------|-------------------|
| 1   | White/Green       | White/Orange      |
| 2   | Green             | Orange            |
| 3   | White/Orange      | White/Green       |
| 4   | Blue              | Blue              |
| 5   | White/Blue        | White/Blue        |
| 6   | Orange            | Green             |
| 7   | White/Brown       | White/Brown       |
| 8   | Brown             | Brown             |

🧠 Tip: Use the mnemonic **“GO”** — **Green/Orange** — to remember the swap between A and B&#8203;:contentReference[oaicite:0]{index=0}.

---

## 🔄 Cable Types

### 🔹 Straight-through Cable
- Same standard on both ends (e.g., 568B to 568B).
- Used to connect **unlike devices** (PC to switch, switch to router).

### 🔹 Crossover Cable
- One end 568A, the other 568B.
- Used to connect **like devices** (PC to PC, switch to switch).
- Reverses send/receive wires&#8203;:contentReference[oaicite:1]{index=1}.

### 🔹 Rollover Cable
- Pins are reversed 1-to-8, 2-to-7, etc.
- Used to connect a **PC’s serial port to a router or switch’s console port**.
- Not for data traffic — only for **management access**&#8203;:contentReference[oaicite:2]{index=2}.

---

## 🔥 Fire Ratings

Fire ratings determine where cables can be installed safely.

| Rating   | Use Case                     | Notes                            |
|----------|------------------------------|----------------------------------|
| **PVC**  | Standard cable jacket        | Cheap but toxic smoke when burned. |
| **Plenum** | Ceiling spaces (air ducts)  | Low smoke, required by code.     |
| **Riser**  | Between floors (vertical)   | Limited protection vs plenum.    |

🧠 **Tip:** Plenum = Best. Required for commercial buildings&#8203;:contentReference[oaicite:3]{index=3}.

---

## 🏷️ Labeling Standard (TIA/EIA-606-B)

This standard defines how to:

- Label cables, patch panels, and wall outlets
- Document network infrastructure
- Keep things neat and **troubleshootable**&#8203;:contentReference[oaicite:4]{index=4}

---

## 🧠 Exam Tip

> Learn to **identify 568A and 568B wiring diagrams**.  
> Know which cables are used in **which scenarios**: straight-through, crossover, rollover.

---

## 🔁 Related Terms

- [[Patch Cable]]
- [[RJ-45]]
- [[Wiremap]]
- [[Punchdown Tool]]
- [[Structured Cabling]]
- [[CAT Ratings]]

---

Return to: [[Chapter 3: Cabling and Topology]]
