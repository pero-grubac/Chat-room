<div align="center">

# 💬 Chat Room

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-2FA_·_httpOnly_JWT-6DB33F?logo=springsecurity&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-TLS_·_Flyway-4479A1?logo=mysql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-TLS_proxy-009639?logo=nginx&logoColor=white)
![OpenSSL](https://img.shields.io/badge/PKI-internal_CA-721412?logo=openssl&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

**A moderated discussion forum with role-based access, two-factor sign-in, a WAF, a SIEM and TLS between every component.**

<img src="images/chatroom.gif" alt="Chat Room demo: two-factor sign-in with the emailed code, publishing one comment and forbidding a spam one in the moderation queue, approving a pending registration and the SIEM security log" width="900">

🔒 **The source code is private. [Code on request](https://pero-grubac.github.io/#contact)** · 📖 [Case study](https://pero-grubac.github.io/projects/chat-room/)

</div>

---

## 🌐 Live demo

**[chat-room-web.onrender.com](https://chat-room-web.onrender.com)**

- One click signs you in as a **User**, **Moderator** or **Admin**. The sign-in code arrives in a demo inbox on the same page, so the two-factor step works without real email.
- Every visitor gets a sandbox: what you do is visible only to you and cleared every 6 hours.
- It runs on free hosting that sleeps when idle, so the first load can take up to two minutes.

---

## 📌 What it does

**Chat Room** is an internet forum where registered users discuss topics in rooms (Science, Culture, Sports and Music by default). It was built for the project assignment of the Internet Security course (Sigurnost na internetu) at ETF Banja Luka.

Nobody gets in on their own: a new account waits until an administrator approves it and decides its role, permissions and rooms, and the user is told by email either way. Every new comment waits for a moderator of its room before anyone else sees it.

Signing in always takes two steps: a password, then a one-time code sent by email. Google sign-in follows the same rule.

---

## 👥 Features by role

| Who | How they get in | What they can do |
|-----|-----------------|------------------|
| 🌍 **Guest** | Nobody signs in | Register an account and wait for approval |
| 💻 **User** | Approved by an admin, then password + emailed code | Read the latest 20 published comments of every room with author and time, post comments (each waits for moderation), edit their own profile |
| 🛠️ **Moderator** | Same | Everything a user can, plus publish, adjust, forbid or delete pending comments **in the rooms assigned to them**, as far as their permissions allow; create, rename and delete rooms |
| 🔑 **Administrator** | Same | Everything in every room, plus approve or reject registrations, block and restore accounts, set roles, permissions and rooms, delete users, read the security log |

Moderators get any combination of three permissions: **ADD** (publish or forbid), **UPDATE** (adjust the text) and **DELETE**. Administrators always hold all three, users none. Every rule is enforced on the server; the web app only hides what a role cannot use.

---

## 🏗️ Architecture

The browser only talks to Nginx. Nginx terminates TLS, serves the React app and forwards API calls to Spring Boot over HTTPS. Inside the API every request passes the same chain before it reaches the business logic, and every security-sensitive event along the way goes to the SIEM. Only the API talks to MySQL, the mail server and Google.

```mermaid
flowchart TB
    B["Browser<br/>React SPA · session in an httpOnly cookie"]
    NG["Nginx · access controller<br/>TLS · static app · security headers"]
    subgraph API["Spring Boot API"]
        RL["Rate limit<br/>sign-in and registration"] --> JF["JWT filter<br/>only the stored session"] --> WAF["WAF<br/>attack patterns · length limits"] --> PA["Role and permission checks"] --> SV["Services<br/>per-room checks"]
        SIEM["SIEM<br/>security events"]
    end
    DB[("MySQL<br/>TLS only · Flyway")]
    LOG["Security log<br/>JSON lines"]
    MAIL["Mail server<br/>one-time codes"]
    G["Google<br/>OAuth2 token check"]
    CA["Certificate Controller<br/>OpenSSL CA · CRL"]

    B -- "HTTPS" --> NG
    NG -- "HTTPS, certificate + CRL checked" --> RL
    SV -- "TLS, CA + host name checked" --> DB
    SV --> MAIL
    SV -. "OAuth2 sign-in" .-> G
    RL -. "events" .-> SIEM
    JF -. "events" .-> SIEM
    WAF -. "events" .-> SIEM
    PA -. "events" .-> SIEM
    SIEM --> LOG
    SIEM --> DB
    CA -. "certificates" .-> NG
    CA -.-> API
    CA -.-> DB
```

The whole system runs as containers with Docker Compose: the Certificate Controller (a one-off job that starts first), MySQL, the API, Nginx with the built app, and a mail catcher for local runs.

---

## 🛡️ Security design

### 🔐 Two-factor sign-in

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as React app
    participant A as Auth API
    participant DB as MySQL
    participant M as Mail server

    U->>W: username + password
    W->>A: password step
    A->>DB: BCrypt check, account approved?
    A->>DB: store a one-time code, valid 5 min
    A->>M: email the code
    M-->>U: code
    U->>W: code
    W->>A: password again + code
    A->>DB: code matches and not expired? remove it, store the new JWT
    A-->>W: user, role, permissions, rooms + session cookie
    Note over W: the app never sees the JWT
```

- Passwords are hashed with BCrypt and must have 8 to 72 characters with upper and lower case letters, a digit and a special character, checked on the server.
- A code is random, **expires after 5 minutes** and is **removed after a single attempt**, right or wrong, so it cannot be guessed twice. The second step checks the password again.
- Unapproved, rejected and blocked accounts never get a code.

### 🎫 Sessions and JWT

- After the second step the server issues an **HS256 JWT valid for 24 hours** and sets it in a cookie that is **httpOnly, Secure and SameSite=Strict**. Page scripts, including injected ones, cannot read it.
- **One active session per account.** The token is stored with the user and a request is accepted only with that exact token. Logout, blocking, a WAF hit or a newer sign-in end the session on the server at once; a replaced token that comes back is logged as a revoked session.
- Because the app cannot read the cookie, it asks the server who is signed in on every page load.
- **CSRF** is handled by `SameSite=Strict`: other sites cannot send the cookie, so no CSRF token is needed. The API serves a single origin.

### 🌐 OAuth2 with Google

- The browser gets a Google access token and hands it to the API, which **asks Google itself**: the token must have been issued to this application's client and must belong to a **verified email**. A profile sent by the browser is never trusted.
- The first Google sign-in registers a pending account that an administrator must approve. After that, Google sign-in still needs the **emailed one-time code**, so it is two-factor too.

### 🔒 TLS on every hop and an internal PKI

| Hop | Protection |
|-----|-----------|
| Browser → Nginx | HTTPS only (TLS 1.2 and 1.3), plain HTTP redirected |
| Nginx → API | HTTPS; Nginx verifies the API's certificate against the project CA, its name and the revocation list |
| API → MySQL | TLS with CA and host name verification; MySQL refuses unencrypted connections |

- A small **Certificate Controller**, an OpenSSL certificate authority, runs before the other containers. It issues, tracks and revokes the certificates of Nginx, the API and MySQL, and publishes the CA certificate and a **CRL** next to them.
- The CA's private key lives in its own volume and is never mounted anywhere else; every component sees only its own certificate and key, read-only.
- Missing certificates, and those within 30 days of expiry, are issued again on every start. A replaced certificate is revoked, so each component holds exactly one valid certificate.
- Nginx adds security headers (no sniffing, no framing, a strict referrer policy and a permissions policy) and hides its version.

### 🧱 Web application firewall

- The WAF is part of the API's input validation: every text field a user types (usernames, passwords, emails, codes, comments and room names) is checked against **attack-shape rules** and against the length of the column it is stored in.
- The rules cover SQL injection (tautologies, `UNION SELECT`, stacked queries, DDL and DML, comments after a quote, time-based probes), XSS (HTML tags, event handlers, script URLs, DOM sinks), template and expression injection, Java reflection, path traversal, embedded URLs, command injection, LDAP injection, XML entities and mail header injection.
- Rules match the *shape* of an attack rather than single words, so ordinary sentences pass. Parameter binding and React's output escaping remain the primary defences; the WAF stops probes early and feeds the SIEM.
- A hit is refused with `400`, recorded in the SIEM with the field and the rule, and **ends the sender's session**.

### 📊 SIEM

- **18 event types** in two severities. Warnings: failed sign-ins, sign-ins of unapproved accounts, wrong codes, rejected and revoked sessions, access denied, WAF blocks, rate limits, blocked and deleted users. Info: registrations, codes sent, sign-ins, logouts, approvals, rejections, unblocks and role changes.
- Each event carries the user, the client IP and the time, and goes to two places: a **JSON-lines security log** (rotated, kept for 90 days, ready for a log shipper such as Filebeat or Fluent Bit) and a **database table** that administrators browse and filter in the web app.
- Line breaks in values are neutralised so an attacker cannot forge log entries, and recording never fails the request that triggered it.

### 🚦 Rate limits

- Sign-in and registration are limited **per client IP to 10 attempts a minute**; further attempts get `429` with `Retry-After` and are logged.
- Nginx overwrites the forwarded-for header with the real client address, so a client cannot dodge the limit by sending its own.

### 📋 Errors

Every failure is an [RFC 7807](https://www.rfc-editor.org/rfc/rfc7807) problem response with a fitting status (`400`, `401`, `403`, `404`, `409`, `429`). Unexpected errors are logged in full but reach the client only as a generic message.

---

## 🛠️ Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, Redux Toolkit, React Router 7, Ant Design, built with Vite 8 |
| Backend | Java 21, Spring Boot 3.5, Spring Security, Spring Data JPA, Hibernate, Jakarta Bean Validation |
| Auth | JJWT (HS256), BCrypt, Google Identity for OAuth2 |
| Database | MySQL 8 with Flyway migrations |
| SIEM and logging | Logback (JSON lines), Spring AOP |
| PKI | OpenSSL internal CA with a revocation list |
| Edge | Nginx (TLS termination, static files, API routing, upstream certificate checks) |
| Delivery | Docker, Docker Compose, GitHub Actions |
| Tests | JUnit 5, Mockito, MockMvc, H2, Vitest, React Testing Library |

**Tests:** 801 backend tests (unit tests and full-context integration suites covering the permission matrix, sessions, 2FA, the WAF, the SIEM, and the live demo's role matrix, sandboxes, text rules and limits) and 112 frontend tests, plus an end-to-end smoke test that starts the whole stack in Docker, signs in through Nginx with the full two-factor flow and checks every TLS hop against the CA. CI lints, tests and builds every change.

---

## 🧭 Design decisions

- **The JWT lives in an httpOnly cookie**, so no page script can read it, and `SameSite=Strict` replaces CSRF tokens.
- **A server-side session list** makes JWTs revocable, at the cost of one database read per request.
- **Permissions apply per room**, checked in the service layer on every moderation call, so no endpoint can forget them.
- **Exact permission sets:** changing a role sets the permissions to exactly what the admin chose, so a demoted admin keeps nothing by accident.
- **Every hop is verified, not only encrypted:** a revoked or foreign certificate breaks the connection instead of being accepted silently.
- **The server asks Google, not the browser**, before trusting an OAuth2 sign-in.
- **Migrations, not dumps:** Flyway versions the schema and seeds it idempotently.

---

<div align="center">

🔒 **Code on request:** the source is in a private repository. [Get in touch](https://pero-grubac.github.io/#contact) · 📖 [Read the case study](https://pero-grubac.github.io/projects/chat-room/)

</div>
