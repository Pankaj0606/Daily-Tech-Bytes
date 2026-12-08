# 💡 How HTTPS & TLS 1.3 Handshake Works

> **TL;DR:** TLS 1.3 reduces the handshake to one round‑trip, using ECDHE for forward‑secret keys and optional 0‑RTT for instant data.

---

## 👶 Explain Like I'm 5 (ELI5)

Imagine you want to give a friend a secret note without anyone else reading it. First you both agree on a special lock that only the two of you can open, then you write the note, lock it, and hand it over. In TLS 1.3 the lock is created on the spot with a quick dance (ECDHE) that nobody can copy later, so even if someone sees the dance they can’t open the note later. If you’ve met before, you can skip the dance entirely and hand the note right away – that’s the 0‑RTT shortcut, but you have to be careful because the note could be replayed.

The club (the server) still shows a badge (its CA‑signed certificate) so you know you’re talking to the right place. The badge is checked once, then the secret lock does the heavy lifting for the rest of the conversation.

---

## 🔍 The Technical Deep-Dive

TLS 1.3 is defined in RFC 8446 and sits on top of the TCP/IP stack as a separate protocol layer (the TLS Record Layer). The handshake proceeds as follows:
1. **ClientHello** – The client sends a ClientHello containing:
   * TLS version = 1.3
   * A list of supported cipher suites (always AEAD, e.g., TLS_AES_128_GCM_SHA256)
   * A set of key_share entries for one or more elliptic curves (commonly X25519). This is the client’s ECDHE public value.
   * Optional early_data extension indicating willingness to send 0‑RTT data.
   * Server Name Indication (SNI) and supported groups/extensions.
2. **ServerHello** – The server selects a cipher suite, picks one of the client’s key_share groups, and returns its own ECDHE public value in the key_share. It also sends an EncryptedExtensions message that carries extensions such as ALPN.
3. **Certificate** – The server sends its X.509 certificate chain, signed by a trusted CA. The client validates the chain against its local trust store.
4. **CertificateVerify** – The server proves possession of the private key by signing a transcript hash with its private key (ECDSA or RSA). This binds the server’s identity to the handshake.
5. **Finished** – Both sides derive a shared secret using the ECDHE Diffie‑Hellman operation (shared = client_priv * server_pub). The raw secret is fed into HKDF‑Extract/Expand to produce a series of traffic secrets (early, handshake, application). The Finished message is an HMAC over the entire handshake transcript using the handshake traffic secret, guaranteeing integrity.
6. **0‑RTT (optional)** – If the client previously completed a full handshake with the same server and stored a session ticket, it can include early_data in the initial ClientHello. The server may accept it after verifying the ticket, allowing application data to be sent before the handshake finishes. Because the server’s ECDHE keys are fresh, 0‑RTT data is vulnerable to replay attacks; servers typically enforce anti‑replay mechanisms (e.g., nonce caches).
7. **Application Data** – After the Finished exchange, both parties switch to the application traffic keys derived from the master secret. All subsequent records are encrypted with the selected AEAD cipher and authenticated with the corresponding traffic secret.

**Key schedule details** – TLS 1.3 uses a strict HKDF‑based key schedule:
   * `early_secret = HKDF-Extract(0, (PSK))` – used only for 0‑RTT.
   * `handshake_secret = HKDF-Extract(early_secret, (ECDHE shared secret))`.
   * `master_secret = HKDF-Extract(handshake_secret, 0)`.
   * From these, client‑handshake, server‑handshake, client‑application, and server‑application traffic secrets are derived via HKDF‑Expand‑Label.

**Operating‑system interaction** – The OS provides the cryptographic primitives (ECDH, HKDF, AEAD) via libraries such as OpenSSL, BoringSSL, or platform‑native APIs (e.g., Windows CNG, Apple CryptoKit). The TLS implementation builds the handshake state machine, buffers the raw bytes, and hands encrypted records to the socket layer. Session tickets are encrypted with a server‑side key and stored by the client for later 0‑RTT or resumption.

**Security properties** – Forward secrecy is guaranteed because the ECDHE private keys are ephemeral and discarded after the handshake. The server’s certificate authenticates the server, while the handshake transcript binding prevents downgrade attacks. 0‑RTT sacrifices forward secrecy for latency, so it should be used only for idempotent or non‑critical requests.

### 📊 Comparison Matrix

| Feature | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Handshake round‑trips | 2 (full) | 1 (0‑RTT optional) |
| Cipher suites | RSA, DH, ECDHE, many | Only AEAD + (EC)DHE |
| Forward secrecy | Optional | Mandatory (ECDHE) |
| Performance | Higher latency, larger record overhead | Lower latency, smaller record overhead |
| Best for | Legacy compatibility | Modern high‑throughput services |

---

## 🗺️ Visual Architecture & Flow

```mermaid
graph TD
    A[ClientHello] --> B[ServerHello & EncryptedExtensions]
    B --> C[Certificate]
    C --> D[CertificateVerify]
    D --> E[Finished]
    E --> F[Application Data]
    subgraph 0-RTT
        A --> G[0-RTT Early Data]
    end
```

---

## 🛠️ Real-World Production Scenarios

1. **High‑frequency API gateway** – A large e‑commerce platform routes millions of short JSON requests per second through an API gateway. Enabling TLS 1.3 with 0‑RTT reduces the per‑request latency dramatically, but the gateway must implement replay‑detection (e.g., nonce cache keyed by client‑ticket) because order‑sensitive operations (payments) are not safe for 0‑RTT.
2. **Banking mobile app** – The app communicates with a core banking server that handles fund transfers. The implementation disables 0‑RTT, forces TLS 1.3 with strict certificate pinning, and requires the server to present an EV certificate. Forward secrecy via ECDHE ensures that a compromised server key cannot decrypt past sessions.
3. **Edge IoT sensor** – A battery‑powered sensor uploads telemetry to a cloud endpoint over a cellular link. The device uses TLS 1.3 with a single ECDHE curve (X25519) and stores the session ticket locally. On reconnection it resumes the session with 0‑RTT to send the first batch of data immediately, conserving both time and power.

---

## ⚠️ Common Myths & Gotchas

1. *Myth*: TLS 1.3 no longer uses X.509 certificates. *Reality*: Certificates are still required for server authentication; TLS 1.3 only removed RSA key‑exchange.
2. *Myth*: 0‑RTT provides the same security as a full handshake. *Reality*: 0‑RTT data is not forward‑secret and can be replayed, so it should be limited to idempotent requests.
3. *Trivia*: The TLS 1.3 key schedule was heavily inspired by the QUIC transport protocol, which was the first mainstream deployment of the modern HKDF‑based design.

---

## 🔗 Authoritative References & RFCs

- RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3
- IETF TLS Working Group FAQ: https://datatracker.ietf.org/doc/html/rfc8446#section-4
- Mozilla TLS Configuration Guide (TLS 1.3 recommendations): https://wiki.mozilla.org/Security/Server_Side_TLS
- OpenSSL 3.0 TLS 1.3 Documentation: https://www.openssl.org/docs/man3.0/man7/SSL_CTX_set_min_proto_version.html
