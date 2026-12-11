# 💡 SQL Injection vs XSS vs CSRF

> **TL;DR:** SQL Injection hijacks database calls, XSS injects malicious scripts into a user’s browser, and CSRF forces a logged‑in user to perform unwanted actions—each demands its own mitigation like parameterized queries, CSP, and SameSite cookies.

---

## 👶 Explain Like I'm 5 (ELI5)

Imagine a restaurant where the chef (the server) follows orders written on a slip. If a customer (the attacker) can scribble extra instructions on the slip, the chef might add poison to the soup – that’s SQL Injection, where extra code sneaks into the database query. 

Now picture a billboard that anyone can paint on. If a mischievous kid paints a fake advertisement that tricks passersby into doing something silly, that’s like XSS: the attacker paints malicious JavaScript onto a web page, and the browser runs it as if it were part of the page. 

Finally, think of a trusted friend who always opens the front door for you. If a stranger convinces that friend to open the door for them without you knowing, that’s CSRF: a site you trust is tricked into sending a request on your behalf because your browser automatically includes your credentials.

---

## 🔍 The Technical Deep-Dive

At the OS level, every network request is a series of bytes transmitted over TCP/IP. For a web app, the HTTP request line and headers are parsed by the web server, which then hands the payload to the application runtime. 

SQL Injection occurs when the application concatenates untrusted input into an SQL statement string. The database engine receives the raw byte stream, tokenizes it according to the SQL grammar, and executes the resulting command tree. If an attacker injects a quote and additional tokens (e.g., "OR 1=1"), the parser builds a different abstract syntax tree, causing the engine to run unintended logic. Parameterized queries avoid this by sending the SQL command and the user data as separate protocol messages (e.g., using the PostgreSQL extended query protocol), so the parser never treats the data as code. 

Cross‑Site Scripting (XSS) exploits the browser’s HTML parser and JavaScript engine. The server returns an HTTP response whose body contains HTML markup. The browser’s rendering engine tokenizes the markup, builds a DOM tree, and then hands any <script> elements or event‑handler attributes to the JavaScript engine. If attacker‑controlled bytes are placed into the DOM without proper escaping, the JavaScript engine compiles and executes them with the same origin privileges. Content Security Policy (CSP) works by adding an HTTP response header (e.g., Content‑Security‑Policy: script-src 'self') that the browser checks before executing any script, effectively narrowing the set of allowed byte sequences. 

CSRF leverages the browser’s automatic inclusion of cookies and authentication headers on same‑origin requests. When a user visits a malicious site, the attacker’s page can cause the browser to issue a forged HTTP request (via <form>, <img>, or fetch) to the target site. Because the browser attaches the stored session cookie, the server treats the request as authentic. SameSite cookie attributes (Strict or Lax) instruct the browser to omit cookies on cross‑site navigations, breaking the attack vector at the protocol level. The server can also verify anti‑CSRF tokens that are tied to the user session and must be submitted as a hidden form field, ensuring the request originated from a trusted page.

### 📊 Comparison Matrix

| Feature | SQL Injection | XSS | CSRF |
|---|---|---|---|
| Primary Target | Database engine | Browser DOM/JS engine | Server-side state-changing endpoints |
| Attack Vector | Unsanitized query strings | Injected HTML/JS payloads | Forged cross‑origin HTTP request |
| Mitigation | Parameterized queries, ORM, input validation | Output encoding, CSP, HttpOnly flags | SameSite cookies, anti‑CSRF tokens, double submit |
| Performance Impact | Negligible when using prepared statements | Minimal (CSP header parsing) | Negligible (token generation/validation) |
| Best For | Protecting data integrity | Protecting client execution context | Protecting state‑changing actions |

---

## 🗺️ Visual Architecture & Flow

```mermaid
graph TD
    A[User Input] -->|sanitized?|
    B{SQL Injection}
    A --> B
    B -->|yes| C[Parameterized Query]
    B -->|no| D[Database Compromise]
    E[HTML Output] -->|escaped?|
    F{XSS}
    E --> F
    F -->|yes| G[Safe Rendering]
    F -->|no| H[Script Execution]
    I[Authenticated Session] -->|SameSite?|
    J{CSRF}
    I --> J
    J -->|yes| K[Request Rejected]
    J -->|no| L[State Change]
```

---

## 🛠️ Real-World Production Scenarios

1. **Legacy ERP system with raw SQL strings** – The application builds queries by concatenating user‑provided IDs. Switching to prepared statements with bound parameters eliminates injection risk without changing UI performance. 
2. **User‑generated content platform (e.g., forum)** – Posts are rendered as HTML. Implementing a strict CSP that only allows scripts from the site’s own domain, combined with server‑side HTML sanitization, prevents attackers from embedding malicious JavaScript. 
3. **Banking portal that processes fund transfers via POST** – Even though the UI uses HTTPS, an attacker could embed a hidden form on a malicious site. Enforcing SameSite=Strict on the session cookie and requiring a per‑request anti‑CSRF token stops the forged transfer request.

---

## ⚠️ Common Myths & Gotchas

*Myth 1*: "Escaping input is enough for SQL Injection." In reality, escaping is language‑specific and error‑prone; only true parameterization guarantees that data never becomes executable code. 
*Myth 2*: "XSS only affects JavaScript‑heavy sites." Even static sites that reflect query parameters into the page can be exploited if they lack proper output encoding. 
*Myth 3*: "CSRF is obsolete with modern browsers." SameSite cookies are a recent addition; many legacy deployments still use default lax settings, leaving them vulnerable unless developers add explicit anti‑CSRF tokens.

---

## 🔗 Authoritative References & RFCs

- https://owasp.org/www-project-top-ten/ (OWASP Top Ten – Injection, XSS, CSRF)
- https://datatracker.ietf.org/doc/html/rfc7231 (HTTP/1.1 Semantics and Content) – cookie handling
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy (MDN CSP documentation)
- https://www.postgresql.org/docs/current/sql-prepare.html (PostgreSQL prepared statements)
