
---
title: IP Addresses, Netmasks, and CIDR
author: Networking Fundamentals
date: 20-Minute Lesson
---

# IP Addresses, Netmasks, and CIDR

A Quick Introduction to Network Addressing

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Understand IPv4 address structure
- Explain how subnet masks work
- Read and write CIDR notation
- Calculate usable hosts in a subnet

---

# Part 1: IP Addresses

Understanding the Basics

---

## What is an IPv4 Address?

- A 32-bit number divided into **four octets** (8 bits each)
- Written in **dotted decimal notation**
- Each octet ranges from **0-255**

**Example:** 192.168.1.100

---

## Binary Representation

Every IP address can be expressed in binary:

**Decimal:** 192.168.1.100

**Binary:** 11000000.10101000.00000001.01100100

Each section has 8 bits (1 byte = 1 octet)

---

## IP Address Classes

| Class | Range | Default Mask | Use Case |
|-------|-------|--------------|----------|
| A | 1.0.0.0 - 126.0.0.0 | 255.0.0.0 | Large networks |
| B | 128.0.0.0 - 191.255.0.0 | 255.255.0.0 | Medium networks |
| C | 192.0.0.0 - 223.255.255.0 | 255.255.255.0 | Small networks |

---

## Quick Check ✓

**Question:** What class does 172.16.0.1 belong to?

- A) Class A
- B) Class B
- C) Class C

---

## Quick Check ✓

**Answer:** B) Class B

172 falls between 128-191

---

# Part 2: Subnet Masks

Dividing Networks

---

## What is a Subnet Mask?

A subnet mask determines:

- Which part of an IP address is the **network portion**
- Which part is the **host portion**
- Which devices are on the **same local network**

---

## Common Subnet Masks

| Mask | Binary | Host Bits |
|------|--------|-----------|
| 255.0.0.0 | 11111111.00000000.00000000.00000000 | 24 bits |
| 255.255.0.0 | 11111111.11111111.00000000.00000000 | 16 bits |
| 255.255.255.0 | 11111111.11111111.11111111.00000000 | 8 bits |

**Pattern:** Ones (1) = Network, Zeros (0) = Hosts

---

## How Subnet Masks Work

**Binary AND operation** identifies the network:

```
IP:      192.168.1.100  → 11000000.10101000.00000001.01100100
Mask:    255.255.255.0  → 11111111.11111111.11111111.00000000
                          ─────────────────────────────────────
Network: 192.168.1.0    → 11000000.10101000.00000001.00000000
```

---

## Calculating Usable Hosts

**Formula:** 2^(host bits) - 2

**Why subtract 2?**
- One address for the network address
- One address for the broadcast address

**Example:** 255.255.255.0
- 8 host bits → 2^8 - 2 = **254 usable hosts**

---

## Practice Problem

**Given:** 10.0.0.0 with mask 255.255.0.0

**Question:** How many usable host addresses?

---

## Practice Problem - Answer

**Given:** 10.0.0.0 with mask 255.255.0.0

**Answer:** 65,534 usable hosts

- 16 host bits (last two octets)
- 2^16 - 2 = 65,534

---

# Part 3: CIDR Notation

Classless Inter-Domain Routing

---

## What is CIDR?

**CIDR** is a shorthand way to write IP addresses with their subnet mask

**Format:** IP address/prefix length

**Example:** 192.168.1.0/24

More compact than writing 192.168.1.0 with mask 255.255.255.0

---

## Understanding Prefix Length

The number after the **/** indicates how many bits are "1" in the subnet mask

**/24** = 255.255.255.0
```
11111111.11111111.11111111.00000000
← 24 ones →
```

**/16** = 255.255.0.0
```
11111111.11111111.00000000.00000000
← 16 ones →
```

---

## Common CIDR Notations

| CIDR | Subnet Mask | Total IPs | Usable Hosts |
|------|-------------|-----------|--------------|
| /32 | 255.255.255.255 | 1 | 1 (single host) |
| /30 | 255.255.255.252 | 4 | 2 |
| /24 | 255.255.255.0 | 256 | 254 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |

---

## CIDR in Practice

**Home Network:** 192.168.1.0/24
- 254 devices (perfect for home use)

**Point-to-Point Link:** 10.0.0.0/30
- Just 2 usable hosts (router to router)

**Corporate Network:** 172.16.0.0/16
- 65,534 devices (medium business)

---

## Practice Problem

**Question:** What subnet mask does /28 represent? How many usable hosts?

---

## Practice Problem - Answer

**/28** = 255.255.255.240

**Binary:** 11111111.11111111.11111111.11110000
- 28 network bits
- 4 host bits

**Usable hosts:** 2^4 - 2 = **14 hosts**

---

# Quick Review

Let's Test Your Knowledge

---

## Review Question 1

How many octets are in an IPv4 address?

---

## Review Answer 1

**4 octets**

Each octet is 8 bits (192.168.1.100)

---

## Review Question 2

What does **192.168.1.0/24** mean?

---

## Review Answer 2

- **Network:** 192.168.1.0
- **Subnet mask:** 255.255.255.0
- **Usable hosts:** 254

The /24 indicates 24 network bits

---

## Review Question 3

What is the prefix length for subnet mask 255.255.255.128?

---

## Review Answer 3

**/25**

Binary: 11111111.11111111.11111111.10000000

(25 ones = /25)

---

## Key Takeaways

✓ IP addresses identify devices on networks

✓ Subnet masks separate network and host portions

✓ CIDR notation is a compact way to express IP ranges

✓ These concepts are essential for network configuration and troubleshooting

---

## Further Learning

**Tools to explore:**
- Online subnet calculators
- IP address planning tools
- Network simulator software

---

## Questions?

Thank you for your attention!

---
