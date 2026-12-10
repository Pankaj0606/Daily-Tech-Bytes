# 💡 Hashing Passwords: MD5 vs SHA-256 vs Bcrypt/Argon2

> **TL;DR:** MD5 is fast but insecure, SHA‑256 is stronger yet still fast, while bcrypt/Argon2 deliberately slow with salts and work factors to thwart cracking.

---

## 👶 Explain Like I'm 5 (ELI5)

Imagine you have a secret recipe you want to hide. Using MD5 is like scribbling the recipe on a cheap sticky note – anyone can copy it quickly. SHA‑256 is a sturdier note that’s harder to read, but a determined person with a fast scanner can still decode it fast. Bcrypt and Argon2 are like putting the recipe inside a locked safe that requires a combination and a heavy weight to turn each dial; the more weight (work factor) you add, the longer it takes to open, making it impractical for a thief with a fast tool.

Now picture a rainbow that stretches across the sky. If you throw a plain color (no salt) into the rainbow, anyone can match that color to a known list of colors (rainbow tables). Adding a unique splash of paint (a salt) to each recipe means the rainbow looks different every time, so the thief can’t use a pre‑made chart. Bcrypt and Argon2 also sprinkle in extra glitter that only a slow, careful hand can sift through, turning a quick swipe into a painstaking task.

---

## 🔍 The Technical Deep-Dive

At the OS level, a password hash function is invoked by an application (e.g., a login service) which passes the raw password bytes to a cryptographic library. MD5 and SHA‑256 are single‑pass hash primitives: the library pads the input, processes it in 512‑bit blocks, and produces a 128‑bit (MD5) or 256‑bit (SHA‑256) digest. Their design goals are speed and diffusion, not resistance to brute‑force; they lack built‑in salting or configurable work factors, so the caller must prepend a random salt and store it alongside the digest.

Bcrypt builds on the Blowfish block cipher. The password and a 128‑bit salt are fed into the Eksblowfish key schedule, which iteratively expands the key based on a configurable cost parameter (2^cost rounds). Each round re‑encrypts a fixed 64‑bit string, producing a 192‑bit output that is Base64‑encoded with the salt and cost. Because the cost doubles the number of Blowfish encryptions, runtime grows exponentially, throttling GPU pipelines that thrive on parallelism.

Argon2 (the winner of the PHC) offers two primary modes: Argon2d (data‑dependent memory access) and Argon2i (data‑independent). The algorithm allocates a configurable memory matrix (e.g., 64 MiB), fills it with pseudo‑random blocks derived from the password, salt, and a counter, then performs a series of passes where each block is XOR‑ed with previously computed blocks. The time cost (iterations) and memory cost are independent knobs, allowing developers to tune for CPU‑bound or memory‑hard environments. The final hash is a 256‑bit tag, typically encoded with PHC string format: $argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>. This design forces attackers to allocate large RAM per thread, dramatically reducing the advantage of ASICs or GPUs.

### 📊 Comparison Matrix

| Feature | MD5 | SHA-256 | Bcrypt | Argon2 |
|---|---|---|---|---|
| Output Size | 128 bit | 256 bit | 184 bit (incl. salt & cost) | 256 bit |
| Salt Built‑in | No (manual) | No (manual) | Yes (16 byte) | Yes (16 byte) |
| Work Factor | None | None | Cost (2^c rounds) | Time & Memory parameters |
| GPU Resistance | Low | Low | Moderate (due to cost) | High (memory‑hard) |
| Recommended Use | Legacy checksums | Integrity, not passwords | Password storage (moderate security) | Modern password storage (high security) |
| Performance (per hash) | ~0.1 µs | ~0.5 µs | ~5‑50 ms (cost 10‑12) | 100 ms‑1 s (tuned) |

---

## 🗺️ Visual Architecture & Flow

```mermaid
graph TD
    A[User enters password] --> B{Select Hashing Scheme}
    B -->|MD5| C[MD5(password+salt)]
    B -->|SHA-256| D[SHA-256(password+salt)]
    B -->|Bcrypt| E[Generate 16‑byte salt]
    E --> F[Bcrypt(password, salt, cost)]
    B -->|Argon2| G[Generate 16‑byte salt]
    G --> H[Argon2id(password, salt, time, memory, parallelism)]
    C --> I[Store hash & salt]
    D --> I
    F --> I
    H --> I
    I --> J[Verification: recompute with stored parameters]
```

---

## 🛠️ Real-World Production Scenarios

1. **Legacy Enterprise Application (2005‑2010)** – The system stores user passwords with SHA‑256 and a per‑user random salt because the original design predates modern KDF recommendations. Upgrading to bcrypt is feasible during a scheduled migration window, allowing a gradual re‑hash on next login.
2. **High‑traffic SaaS Login Service** – Millions of daily authentications require a balance between security and latency. Argon2id with modest memory (64 MiB) and time cost (2 passes) provides strong GPU resistance while staying under 200 ms per hash on the provisioned VMs.
3. **IoT Device Firmware** – Constrained microcontrollers lack the RAM for Argon2. A lightweight bcrypt implementation with a low cost (8) offers acceptable resistance against offline attacks if the device’s credential store is ever extracted.

---

## ⚠️ Common Myths & Gotchas

* "MD5 is safe for passwords if you just add a salt" – Salting prevents rainbow tables but does not mitigate MD5’s speed; attackers can still brute‑force billions of guesses per second.
* "SHA‑256 is automatically a password‑hashing function" – SHA‑256 lacks a work factor and memory hardness; using it alone is equivalent to storing a fast hash, which is discouraged by modern guidelines.
* "Bcrypt is immune to GPU attacks" – While bcrypt slows GPUs, specialized hardware can still achieve high throughput; Argon2’s memory‑hard design is purpose‑built to cripple such parallelism.

---

## 🔗 Authoritative References & RFCs

- https://datatracker.ietf.org/doc/html/rfc1321 (MD5 specification)
- https://csrc.nist.gov/publications/detail/fips/180/4/final (SHA‑256)
- https://www.openbsd.org/faq/faq12.html#Bcrypt (Bcrypt design notes)
- https://github.com/P-H-C/phc-winner-argon2/blob/master/argon2-specs.pdf (Argon2 specification)
