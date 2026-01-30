# How DNS Resolution Works (with `dig`)

Have you ever wondered what *actually* happens when you type `google.com` into your browser and hit Enter?

You don’t talk directly to Google’s servers.  
Instead, there’s an entire **name resolution system** working quietly in the background — that system is **DNS**.

In this article, we’ll break DNS down **layer by layer**, using the `dig` command to *see* how name resolution really works under the hood.

No magic. No black boxes. Just real internet plumbing.

---

## What is DNS and Why Name Resolution Exists

**DNS (Domain Name System)** is often described as *the internet’s phonebook* — and that analogy works surprisingly well.

- Humans prefer names like `google.com`
- Computers communicate using IP addresses like `142.250.195.46`

DNS exists because remembering IP addresses doesn’t scale for humans, while names don’t work for machines.

So DNS solves one core problem:

> **How do we translate human-readable domain names into machine-readable IP addresses?**

DNS does this using a **distributed**, **hierarchical**, and **loosely coupled** system — which is why it scales to billions of queries every day.

---

## Core DNS Components (Before We Touch `dig`)

Before running commands, let’s understand the main building blocks of DNS.  
This will make every `dig` output instantly make sense.

---

### Root Name Servers

**Root name servers** sit at the very top of the DNS hierarchy.

Key points:
- There are **13 logical root servers** (`a.root-servers.net` to `m.root-servers.net`)
- They are globally replicated using **Anycast**
- They do **not** know IP addresses of websites

What root servers actually do:

> They know **which servers are responsible for each TLD** (`.com`, `.org`, `.net`, etc.)

They answer questions like:
> “Who should I ask about `.com`?”

This is the first level of **DNS delegation**.

---

### TLD (Top-Level Domain) Servers

**TLD servers** manage domains under a specific extension.

Examples:
- `.com`
- `.org`
- `.net`
- `.in`
- `.io`

Responsibilities:
- They don’t store IP addresses
- They don’t know website content
- They **know which authoritative servers manage a domain**

They answer:
> “Who is authoritative for `google.com`?”

This keeps DNS scalable and avoids central bottlenecks.

---

### Authoritative Name Servers

**Authoritative servers** are the final source of truth for a domain.

They:
- Store actual DNS records (A, AAAA, MX, TXT, CNAME)
- Are controlled by the domain owner
- Provide definitive answers

If an authoritative server says:
> “This is the IP for `google.com`”

That answer is final.

---

### Recursive Resolver

This is the part you usually interact with indirectly.

Recursive resolvers:
- Are provided by ISPs or public DNS services
- Do all DNS lookups on your behalf
- Cache results to improve performance

Examples:
- Google DNS → `8.8.8.8`
- Cloudflare → `1.1.1.1`

Your browser asks:
> “Give me the IP for `google.com`”

The resolver figures out *everything else*.

---

### Name Server (General Term)

A **name server** is any server that answers DNS queries.

Depending on context, it can be:
- A root server
- A TLD server
- An authoritative server

So:
- **All authoritative servers are name servers**
- **But not all name servers are authoritative**

---

## What is the `dig` Command and When It Is Used

`dig` stands for **Domain Information Groper**.

It’s a command-line tool used to:
- Inspect DNS records
- Debug DNS issues
- Understand how DNS resolution happens step by step

Unlike browsers (which hide DNS completely), `dig` shows:
- Which servers are queried
- What records are returned
- How DNS delegation works

Think of `dig` as a **DNS X-ray tool**.

---

## Understanding `dig . NS` — Root Name Servers

Let’s start from the very top of the DNS hierarchy.

```bash
dig . NS
```

Here, `.` (dot) represents the **DNS root zone**.

### What does this show?

This command returns the **root name servers**, such as:

- `a.root-servers.net`
- `b.root-servers.net`
- …
- `m.root-servers.net`

### Why root servers matter

Root servers:
- Don’t know IPs for websites
- Don’t know `google.com`
- Only know **where TLD servers are**

They form the foundation of DNS trust and delegation.

---

## Understanding `dig com NS` — TLD Name Servers

Now let’s move one level down.

```bash
dig com NS
```

This queries the **TLD servers for `.com`**.

### What does this show?

It returns authoritative name servers for the `.com` zone, usually operated by registry providers like Verisign.

### What TLD servers do (and don’t do)

TLD servers:
- Don’t know IP addresses of domains
- Don’t answer application-level questions
- **Only point to authoritative servers**

This separation keeps DNS clean and efficient.

---

## Understanding `dig google.com NS` — Authoritative Name Servers

Now we ask directly:

```bash
dig google.com NS
```

### What happens here?

This returns Google’s **authoritative name servers**, such as:

- `ns1.google.com`
- `ns2.google.com`
- `ns3.google.com`
- `ns4.google.com`

These servers are responsible for **everything under `google.com`**.

---

## Understanding `dig google.com` — The Full DNS Resolution Flow

Now let’s do the query browsers actually care about:

```bash
dig google.com
```

This returns:
- An **A record** (IPv4)
- Or an **AAAA record** (IPv6)

Even though this looks like one query, it represents **multiple DNS hops**.

---

## How DNS Resolution Really Works (Step by Step)

When you type `google.com` into your browser:

### 1️⃣ Browser → Recursive Resolver
The browser asks:
> “What is the IP for `google.com`?”

---

### 2️⃣ Resolver → Root Server
> “Who handles `.com`?”

---

### 3️⃣ Resolver → TLD Server
> “Who handles `google.com`?”

---

### 4️⃣ Resolver → Authoritative Server
> “What is the IP address of `google.com`?”

---

### 5️⃣ IP Returned and Cached
- Resolver caches the answer (TTL-based)
- Browser connects directly to the server

DNS is now complete.

---

## What NS Records Represent and Why They Matter

**NS (Name Server) records** define **delegation boundaries**.

They specify:
> “Which servers are allowed to answer for this domain?”

Without NS records:
- Domains cannot be resolved
- DNS hierarchy breaks
- Trust collapses

NS records are the backbone of DNS decentralization.

---

## How Recursive Resolvers Use This Information

Recursive resolvers:
- Walk the DNS hierarchy
- Cache responses
- Reduce latency and load

They allow browsers and apps to remain simple while DNS stays powerful.

---

## Connecting `dig google.com` to Real Browser Requests

When a browser requests:

```
https://google.com
```

Behind the scenes:
1. DNS resolution
2. TCP connection
3. TLS handshake
4. HTTP request

DNS is the **first dependency** of every web request.

---

## Diagram Ideas

1. **DNS Hierarchy**
```
Root (.)
 └── .com
      └── google.com
```

2. **Resolution Flow**
```
Browser → Resolver → Root → TLD → Authoritative → IP
```

3. **Resolver Interaction**
```
Client
  ↓
Recursive Resolver
  ↓
Root → TLD → Authoritative
```

4. **`dig` Mapping**
```
dig . NS            → Root
dig com NS          → TLD
dig google.com NS   → Authoritative
dig google.com      → Final IP
```

---
