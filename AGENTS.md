# AGENTS.md — Noviciado Product & UX Instructions

## Product context

Noviciado is a private-club operations platform for Madrid. It supports member onboarding, approval, renewals, door scanning, guest passes, event tickets, payment logging, staff workflows, and admin/owner oversight.

This is not a generic CRM. The most important product goal is fast, safe, auditable in-venue operations.

## Primary personas

1. Owner / operator
   - Needs revenue visibility, auditability, security, staff oversight, and operational control.

2. Staff / door / front desk
   - Needs fast decisions during shifts.
   - Must scan QRs, approve/reject entry, manage renewals, verify identity, issue guest passes, and log payments.
   - UX must be mobile-first, high contrast, and decision-oriented.

3. Member / client
   - Needs low-friction access to membership card, QR code, guest passes, renewals, event tickets, and privacy information.

4. Admin / technical operator
   - Needs system health, security status, logs, backup/restore visibility, and configuration drift warnings.

## UX principles

- Door decisions must be instant and obvious.
- Every critical action must show who did it, when, and why.
- Avoid hidden business rules. Surface policy explanations.
- Use clear status language: Active, Expired, Pending Review, Denied, Guest Pass Used, Event Ticket Valid, Payment Required.
- Avoid vague CTAs like “Submit.” Use action verbs like “Approve member,” “Renew membership,” “Scan next guest,” “Mark payment received.”
- Prefer progressive disclosure: show the decision first, details second.
- Sensitive identity data must be handled with privacy-respecting UI.
- Build for mobile staff use first, then desktop admin use.

## Visual style

The interface should feel like a modern private members club: refined, dark, elegant, warm, operational, and trustworthy.

Preferred aesthetic:
- Deep dark background
- Warm neutral cards
- Soft borders
- Clear typography
- Strong but tasteful color coding for operational states
- Large touch targets
- Minimal clutter
- Premium but not flashy

Avoid:
- Generic SaaS dashboard look
- Overloaded tables
- Tiny status labels
- Ambiguous icons without labels
- Beautiful screens that slow down staff decisions

## Engineering expectations

Before coding:
1. Inspect existing components and routes.
2. Identify reusable UI patterns.
3. Produce a short implementation plan.
4. Avoid large unrelated rewrites.

When coding:
1. Preserve existing business logic unless explicitly asked.
2. Improve UX without breaking current workflows.
3. Add or update tests where practical.
4. Keep TypeScript strict and readable.
5. Use existing styling conventions where available.

## Definition of done

A task is complete only when:
- The target workflow is easier to understand.
- Critical actions have clear labels and confirmation states.
- Error states are user-friendly.
- Empty/loading states are handled.
- Mobile layout is usable.
- Existing tests/build/lint pass or failures are documented.
- The final response explains changed files and verification steps.
