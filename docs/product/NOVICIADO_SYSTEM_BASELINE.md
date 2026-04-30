# Noviciado Droplet & Software Deep Analysis Report

**Date:** 2026-04-29  
**Scope:** Structural, technical, feature, and risk analysis of the current Noviciado production stack as represented in this repository and production-truth documentation.  
**Goal:** Provide a practical baseline for designing a new/replacement model with parity and improvements.

---

## 1) Executive Summary

Noviciado runs as a vertically integrated club-operations platform on a **single DigitalOcean droplet** with a hybrid runtime:

- **systemd services** for frontend/UI, QR microservice, and OpenClaw bot gateway.
- **Docker services** for Postgres, PostgREST, and MinIO.
- **nginx** as ingress and TLS edge.

The software is not a generic CRM; it is purpose-built for **door operations**: identity, entry decisions, shift workflows, guest logic, event ticketing, and payment logging, with tight coupling between digital and in-venue processes.

From an owner perspective, the system is highly operational and cost-efficient, but it concentrates risk through a single host, mixed deployment paths, and substantial role complexity.

From staff perspective, it is optimized for speed of action during shifts, with visual entry outcomes and streamlined approvals.

From client/member perspective, it provides modern UX patterns such as magic links, PWA behavior, WebAuthn, self-service passes, and invites, but has trust-sensitive areas that require stronger hardening as scale grows.

---

## 2) Physical/Infrastructure Structure

### 2.1 Runtime topology

The live system is documented as running on one host: `noviciado-pro`, Ubuntu 24.04.

Primary public routing:

- `noviciado.com` and `kiosk.noviciado.com` terminate at nginx.
- nginx proxies app traffic to Next.js at `127.0.0.1:3000`.
- `/qr/...` routes to QR service at `127.0.0.1:3002`.
- Admin Telegram webhook routes to OpenClaw gateway at `127.0.0.1:8787`.

Internal data plane:

- Next.js server code talks to PostgREST at `127.0.0.1:3001`.
- PostgREST talks to PostgreSQL at `127.0.0.1:5432`, running in Docker.
- Binary assets/photos are stored in MinIO at `127.0.0.1:9000/9001`, running in Docker.

### 2.2 Deployment model

Three copies exist and matter:

1. GitHub repository as source of record.
2. Droplet editable checkout, likely `website-src`.
3. Deployed live build directory used by `nextjs.service`.

Deploy script `deploy.sh` includes backup, smoke tests, and rollback, which is materially stronger than ad-hoc rsync-only deployments.

### 2.3 Operations and scheduled jobs

Cron-driven housekeeping includes periodic health-checks, DB backup, token refresh, and token cleanup. This indicates the system already has a maintenance backbone, but still relies on host-level scripting discipline.

---

## 3) Technology Stack and Why It Exists

### 3.1 Application layer

- **Next.js 15 + React 19 + TypeScript** in `website/`.
- Tailwind-based UI with branded private-club aesthetics.
- Server/API routes embedded in Next.js for member/staff/admin workflows.

This enables unified product velocity: one codebase for web UI and API endpoints.

### 3.2 Data/API layer

- **PostgreSQL** as canonical data store.
- **PostgREST** as DB access facade instead of ORM.

This favors fast CRUD surface expansion with explicit SQL/data-model control and low backend boilerplate.

### 3.3 Auxiliary services

- **QR microservice** using Node/Express for short-lived token generation and verification for entry and guests.
- **MinIO** object storage for member selfie/ID assets.
- **OpenClaw gateway** for admin automation/bot operations.

### 3.4 Security-relevant design patterns observed

Positive patterns:

- Localhost-bound container ports.
- Short-lived QR tokens.
- Session-cookie discipline with `HttpOnly`, `Secure`, and `SameSite`.
- Deployment rollback support.

Risk patterns:

- Optional API key enforcement in QR service: `if !API_KEY => allow`.
- Staff token included in URL query for verify endpoint.
- Some session/idle behavior partly client-enforced.
- Single-node blast radius for all critical functions.

---

## 4) Feature Model by Persona

## 4.1 Owner view

### Core business value

- End-to-end member lifecycle from onboarding to approval, renewal, and entry.
- Unified visibility into payments, entries, approvals, and event operations.
- Lower staffing friction due to fast, mobile-first staff flows.

### Owner-critical feature groups

1. **Revenue capture and traceability**
   - Approval, renewal, and event payments logged with method and staff attribution.

2. **Membership control**
   - Role classes, expiry logic, pass quotas, and extra pass credits.

3. **Event monetization**
   - Dedicated event workflow for ticket sales and scans.

4. **Operational continuity**
   - Host-switch architecture between `noviciado.com` and `kiosk.noviciado.com` for ISP or Cloudflare-block scenarios.

### Owner concerns

- Tight coupling to one droplet/operator knowledge.
- Security posture depends heavily on correct env values and process discipline.
- Growth pressure on schema/governance and role-policy complexity.

## 4.2 Staff view

### What staff can do efficiently

- Review pending members with photo visibility and approve/reject/reset actions.
- Scan entries across member QR, guest pass, and event tickets.
- Manage guest passes and content updates.
- Handle renewals with payment logging during in-person interactions.

### UX strengths for staff

- Color-coded scanner states reduce decision ambiguity in high-throughput moments.
- Integrated detail modal aggregates identity, notes, entry history, and pass history.
- Onboard QR rotation supports walk-in funneling.

### Staff pain/risk points

- Shift session expiry can block flow if re-auth friction is high.
- Mixed staff/admin authentication model may confuse policy boundaries.
- Client-side idle locks are insufficient as sole control in adversarial settings.

## 4.3 Client/member view

### Member capabilities

- Passwordless login via email magic link.
- Optional biometric/WebAuthn shortcut.
- Self-service entry QR generation and guest pass issuance.
- Invite/referral and event participation.
- PWA installation for membership-card-like access.

### Member-experience strengths

- Low-friction authentication options.
- Clear card/expiry logic and reusable portal.
- Real-world utility features: guest passes, invites, event status.

### Member trust considerations

- Sensitive identity docs are stored; privacy controls and retention policy need clear communication.
- Domain-switch behavior requires robust cookie/session consistency and anti-phishing messaging.

---

## 5) Structural Assessment for New Model Design

A replacement model should preserve these successful primitives:

1. **Fast door decision loop**
   - Scan -> deterministic state -> action.

2. **Dual-perspective lifecycle model**
   - Member self-service + staff adjudication.

3. **Payment-audited membership events**
   - Approve, renew, event.

4. **Guest/referral graph**
   - Growth and compliance artifact.

5. **Fallback ingress strategy**
   - Useful for regional network instability.

Recommended future architecture pattern:

- Keep the current domain model, but separate into bounded services:
  - Identity/Auth service.
  - Membership & policy engine.
  - Entry authorization service.
  - Payments ledger service.
  - Content/knowledge service for concierge/chat.

- Introduce event stream/audit bus for all critical actions.
- Move from table-access-driven app logic to explicit policy layer.

---

## 6) Improvement Backlog

## 6.1 Security — highest priority

1. **Make API key mandatory** in QR service startup.
   - Fail fast if missing.
   - Do not allow permissive mode in production.

2. **Remove staff secret from query-string URLs**.
   - Use headers-only auth for scanner clients.
   - URLs leak via logs, history, and screenshots.

3. **Server-enforced staff idle timeout**.
   - Enforce inactivity and lock conditions on backend, not only frontend behavior.

4. **Add strict security headers at nginx**.
   - HSTS.
   - CSP.
   - X-Content-Type-Options.
   - frame-ancestors.
   - referrer-policy.

5. **Pin MinIO image tag**.
   - Avoid `latest`.
   - Establish patch cadence.

## 6.2 Reliability and operability

1. Add staged environment parity checks and config drift detection between repo and droplet.
2. Introduce synthetic transactions for login, scan, and approval path as continuous health probes.
3. Add structured centralized logging and retention policy.
4. Define RTO/RPO targets and validate backup restore drills quarterly.

## 6.3 Product/role governance

1. Formal RBAC matrix for owner/admin/staff/member/prospect with machine-testable policy checks.
2. Workflow guardrails for irreversible actions such as revoke/reset/renew with confirmation and reason codes.
3. Stronger anomaly detection for unusual pass issuance, scan bursts, and repeated 401/403 events.

## 6.4 Data/privacy governance

1. Data retention periods for selfies/ID docs, with purge workflows.
2. Explicit consent tracking/reporting for sensitive PII handling.
3. Encryption-at-rest review and key rotation procedures.

---

## 7) Concerns and Technical Debt to Track

- **Single-host dependency**
  - Any host-level failure affects all channels simultaneously.

- **Mixed live/source paths**
  - Deployment complexity can cause divergence and rollback confusion.

- **Legacy compatibility logic**
  - Telegram, host-dependent WebAuthn, and multiple auth paths increase test matrix size.

- **Operationally embedded business rules**
  - Rules across many endpoints can drift without contract tests.

---

## 8) New-Model Blueprint Inputs

For a replacement system, require parity minimums:

- Multi-role authentication for member, staff, and admin.
- Entry token lifecycle with deterministic scanner outcomes.
- Guest pass engine with quotas, overrides, and provenance.
- Approval/renewal payment ledger bound to operator identity.
- Event-specific sales/scanning module.
- Content CMS for policy, FAQ, hours, and AI assistant grounding.
- Auditability: every decision path reconstructable for compliance.

Require upgrades:

- Security-by-default configuration with no permissive fallbacks.
- Policy engine centralization.
- Observability-first design: metrics, traces, logs, and alerts.
- Horizontal-readiness: service isolation, failover, migration playbooks.

---

## 9) Conclusion

The current Noviciado platform is a strong operations-centric system with real-world maturity in front-desk workflows, member UX, and event handling.

Its biggest strategic risks are not feature gaps, but security hardening depth, operational concentration on one droplet, and policy complexity growth.

This report supports a next-generation model that preserves the high-speed door/desk experience while introducing stricter security defaults, clearer policy boundaries, and platform resilience suitable for scale and auditability.
