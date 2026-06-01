# Noviciado-system — v2 Greenfield Platform

**Status:** Scaffolding (design phase)  
**Owner:** Hermes (Strategist / Architect)  
**Audit Reference:** `COMPLETION_REPORT-noviciado-ecosystem-audit-2026-06-01`  

---

## Purpose

This is the **next-generation club platform** — a greenfield rebuild of the full Noviciado ecosystem, powered by **InsForge** (self-hosted backend).

It runs in **parallel** to the production `noviciado` repo (Next.js + PostgREST on `164.90.194.19`). Nothing here is deployed to production until explicitly verified and cut over.

## Scope

| Capability | Status |
|---|---|
| InsForge backend (self-hosted on v2 droplet `159.223.14.158`) | Not yet deployed |
| Member portal PWA (Next.js 15 + Tailwind) | Design phase |
| Staff panel (SwiftUI native for club iPad/macOS) | Design phase |
| Real-time entry verification (WebSocket) | Design phase |
| Staff ↔ Member messaging with push notifications | Design phase |
| FaceID hardware bridge (ZKTeco → InsForge) | Future |
| AI assistant (Gemini 2.5 Flash via OpenRouter) | Design phase |

## Architecture Intention

```
PWA (Web)          Staff App (SwiftUI)
    │                     │
    └────────┬────────────┘
             │
      InsForge Backend
      (PostgreSQL + Auth + Storage + Functions + Realtime)
             │
        Redis Cache
```

## Relationship to `noviciado` repo

| Aspect | `noviciado` (production) | `Noviciado-system` (v2) |
|---|---|---|
| Backend | PostgREST + Node QR service | InsForge (all-in-one) |
| Frontend | Next.js 14 (monolith) | Next.js 15 (components) |
| Staff UI | Web PWA | SwiftUI native |
| Database | 15 tables, migrations | InsForge-managed schema |
| Status | **Live** on 164.90.194.19 | **Dormant** — awaiting v2 droplet |

## When to build

1. v2 droplet is bootsrapped (Docker, InsForge, Redis)
2. Hermes has confirmed SSH access
3. Architecture approved via the audit backlog process

## Repo Contents

- `README.md` (this file) — scope and charter
- Everything else: TBD during v2 bootstrap