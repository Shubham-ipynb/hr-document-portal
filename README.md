# Encrypted HR Document Portal

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Encryption](https://img.shields.io/badge/At%20rest-AES--256--GCM-5B21B6)
![Status](https://img.shields.io/badge/status-in%20production-16A34A)

An internal portal that stores and serves employee documents — payslips, tax forms, contracts,
identity proofs — **encrypted at rest under a rotatable master key**, with role-scoped visibility,
an approval workflow for field changes, and an audit trail over every read and write.

Built and operated end to end: schema, encryption design, ingestion, web app, access control,
deployment and incident fixes.

> **About the screenshots.** This repository is a design write-up, not the source. Every screen below is
> the real interface rendered against **invented demo data** — fictional people, fictional company,
> fictional document names. No employer data, no client data, no real person and no key appears anywhere
> in this repository, and no application source is published.

---

## The problem

Employee documents were being mailed as attachments and kept in shared drives. That meant no access
control worth the name, no record of who read what, and no way to answer "who has seen this payslip?"
Documents also arrived in bulk — hundreds of PDFs per cycle, named inconsistently, needing to be
matched to the right employee without a human opening each one.

## What it does

- **Encrypts every stored document at rest** under a master key that is itself wrapped by a
  key-derivation function, so the key on disk is never the key that decrypts.
- **Rotates the master key on demand** — re-encrypts the entire store and re-issues the key, which
  turns "the key may have leaked" from an incident into a maintenance task.
- **Ingests documents in bulk, idempotently.** Re-running an import does not duplicate: files are
  matched to employees, and anything unmatched lands in a **quarantine** queue for a human instead of
  being silently dropped or silently attached to the wrong person.
- **Serves PDFs password-protected per recipient**, so a downloaded file is still protected after it
  leaves the portal.
- **Scopes visibility by role** — six roles, with per-field control over what each may see.
- **Routes field changes through approval.** An employee proposes a change to a phone number or bank
  detail; it does not take effect until an administrator approves it, and both versions are recorded.
- **Audits everything.** Every login, download, upload, role grant and approval is written to an
  append-only log with actor, action, target and source address.

---

## Architecture

```mermaid
flowchart TB
    subgraph Clients
        E[Employee] --- A[Administrator]
    end
    Clients --> AUTH["Auth layer<br/>Google OAuth + TOTP<br/>session policy"]
    AUTH --> APP["FastAPI application<br/>role-scoped routing"]
    APP --> RBAC{"Visibility rules<br/>6 roles, per-field"}
    RBAC --> DB[("SQLite<br/>metadata + audit")]
    RBAC --> CRYPTO["Crypto layer<br/>AES-256-GCM<br/>KDF-wrapped master key"]
    CRYPTO --> STORE[("Encrypted blob store")]
    ING["Bulk ingestion<br/>idempotent matcher"] --> CRYPTO
    ING -->|unmatched| Q["Quarantine queue<br/>human review"]
    APP --> AUD["Audit log<br/>append-only"]
```

### The key hierarchy, which is the part worth explaining

A single symmetric key encrypting every document is simple but brittle: rotating it means
re-encrypting everything, and storing it means the disk holds the thing that defeats the encryption.

This design stores a **wrapped** master key. A key-derivation function turns an operator secret into
the wrapping key; the wrapping key decrypts the master key in memory; the master key decrypts
documents. The copy on disk is useless without the operator secret, and rotation re-wraps rather than
re-architects.

```mermaid
sequenceDiagram
    participant Op as Operator secret
    participant KDF as KDF
    participant WK as Wrapping key
    participant MK as Master key (on disk, wrapped)
    participant Doc as Document
    Op->>KDF: derive
    KDF->>WK: wrapping key (memory only)
    WK->>MK: unwrap
    MK->>Doc: decrypt on demand
    Note over MK,Doc: plaintext exists only in the response
```

---

## The interface

### Control centre
Counts across employees, documents, quarantine, tickets and pending approvals, each one a link into
the queue it represents.

![Control centre](docs/admin__home.png)

### Document master key
Shows the active key and performs a full rotation with re-encryption. The field renders empty here —
this demo has no key.

![Master key](docs/admin__key.png)

### Bulk upload and quarantine
Documents are matched to employees on ingestion. Anything ambiguous is held rather than guessed.

![Upload](docs/admin__upload.png)
![Quarantine](docs/admin__quarantine.png)

### Directory and approvals
Employee records with status, and the approval queue where proposed field changes wait for a decision.

![Employees](docs/admin__employees.png)
![Approvals](docs/admin__requests.png)

### Audit trail
Every action, with actor, target and source address, filterable.

![Audit](docs/admin__audit.png)

### Departments and storage
Headcount by department, and the encrypted store's usage.

![Departments](docs/admin__departments.png)

### Sign-in
Google OAuth with TOTP; roles are attached to the session, not requested by the client.

---

## Engineering decisions

| Decision | Why |
|---|---|
| **SQLite, not Postgres** | Single-writer workload with tens of users. SQLite removed a network hop, a daemon and a backup system in exchange for nothing that mattered here. |
| **Wrapped master key, not a raw key** | Makes key rotation a routine operation and makes the on-disk key worthless on its own. |
| **Quarantine instead of best-effort matching** | A payslip attached to the wrong employee is a worse outcome than a payslip that arrives a day late. The system refuses to guess. |
| **Idempotent ingestion** | Bulk imports get re-run — after a crash, after a correction, by accident. Re-running must be safe, so matching is keyed on content identity rather than filename. |
| **Append-only audit** | An audit log that can be edited answers no questions. Writes only. |
| **Approval workflow for sensitive fields** | Bank details and addresses are exactly the fields a social-engineering attempt targets. A second pair of eyes costs little. |

## Stack

**Python** · **FastAPI** · **Jinja2** · **SQLite** · **AES-256-GCM** · **PBKDF-wrapped keys** ·
**Google OAuth** · **TOTP** · **nginx** · **systemd** · **Linux**

## More of the interface

**Signup Form**

![signup_form](docs/signup_form.png)

---

*Design write-up only. No source code, credentials, employer data or client data are published here.
All screenshots are rendered from invented demo data.*
