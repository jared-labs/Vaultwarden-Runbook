# Vaultwarden — Self-Hosted Password Manager (Retired)

> A single-container Vaultwarden server that held the lab's credentials for Bitwarden clients. Retired; the VM has been decommissioned.

![Category](https://img.shields.io/badge/category-identity_&_access-4A5568?style=flat-square) ![Vaultwarden](https://img.shields.io/badge/Vaultwarden-Docker-175DDC?style=flat-square&logo=bitwarden&logoColor=white) ![Status](https://img.shields.io/badge/status-retired-718096?style=flat-square)

> [!NOTE]
> This deployment is retired and this repository is archived. It's kept as a record of the design.

## At a Glance

| | |
|---|---|
| **Category** | Identity & Access |
| **Stack** | Vaultwarden (Rust implementation of the Bitwarden server API) · Docker · SQLite |
| **Scale** | Single VM · single container · one persistent `/data` volume |
| **Status** | Retired |

---

## 1 — Overview

Vaultwarden implements the Bitwarden server API in a single small container, so the standard Bitwarden browser extensions, mobile apps, and CLI work against it. I ran it on a dedicated VM as the lab's credential store: service accounts, API keys, certificate passwords, and web UI logins, so none of them had to live in scripts or documentation. The Bitwarden CLI let automation retrieve a specific credential at run time instead of storing it.

---

## 2 — Architecture

```mermaid
flowchart TD
  subgraph vm["Vaultwarden VM"]
    direction TB
    VW["Vaultwarden container<br/>Rocket web server"]:::focus --> DB[("SQLite<br/>/data volume")]:::store
  end
  C1["Browser extensions<br/>mobile apps"]:::node -- "HTTPS" --> VW
  C2["Bitwarden CLI<br/>automation"]:::node -- "HTTPS" --> VW
  style vm fill:#F7FAFC,stroke:#CBD5E0,color:#1A202C
  classDef node  fill:#EDF2F7,stroke:#4A5568,color:#1A202C
  classDef focus fill:#EBF4FF,stroke:#2B6CB0,color:#1A202C,stroke-width:2px
  classDef alert fill:#FFF5F5,stroke:#C53030,color:#1A202C,stroke-width:2px
  classDef store fill:#F0FFF4,stroke:#2F855A,color:#1A202C
```

---

## 3 — Design Decisions

- **Vaultwarden over the official server.** The official Bitwarden stack needs MSSQL and far more memory; Vaultwarden runs in one container with SQLite.
- **One container, one volume.** Backup is the `/data` volume, upgrade is a new image, restore is the volume plus the image.
- **HTTPS even on the LAN.** Credentials are encrypted in transit regardless of network trust.
- **Retrieve, don't store.** Automation fetched the one credential it needed at run time rather than keeping copies.

---

## 4 — Quirks & Gotchas

| Gotcha | Notes |
|--------|-------|
| Admin panel | Disabled unless `ADMIN_TOKEN` is set; enable for setup, then disable. |
| SQLite backups | Don't copy the database file while it's being written; use the built-in backup or stop the container. |
| Server URL is cached | Clients must be reconfigured if the server's address changes. |
| Live sync | WebSocket notifications need extra reverse-proxy configuration. |

---

## 5 — What This Demonstrates

- Centralized secrets management for a lab, with standard client tooling
- Keeping credentials out of scripts and documentation
- Deliberately retiring a service and archiving its documentation

---

**Related:** [Ansible-Fleet-Management](https://github.com/jared-labs/Ansible-Fleet-Management)

<sub>Part of the [jared-labs](https://github.com/jared-labs) home lab portfolio · Sanitized for public use · Last updated 2026-12-04</sub>
