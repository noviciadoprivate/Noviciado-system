# Noviciado UX Acceptance Criteria

## Scanner flow

A scanner improvement is acceptable only if:

- A staff member can understand the scan result in under two seconds.
- The screen has one dominant status outcome.
- The next action is obvious.
- Member photo and status are visible when relevant.
- Expired, denied, used, invalid, and unknown states are visually distinct.
- The flow works on a phone-sized screen.
- It does not expose secrets in URLs.
- Errors explain what happened and what staff should do next.

## Member portal

A member portal improvement is acceptable only if:

- The member can find their QR code immediately.
- Membership status and expiry are visible on the first screen.
- Guest pass and renewal actions are easy to understand.
- Privacy language is clear and reassuring.
- Empty states explain what to do next.

## Admin dashboard

An admin dashboard improvement is acceptable only if:

- Revenue, approvals, entries, and risk alerts are visible without digging.
- Critical actions are auditable.
- Dangerous actions require confirmation and reason codes.
- Tables have filters/search where needed.
- Empty/loading/error states are designed.

## Staff operations guide

A guide improvement is acceptable only if:

- Staff can understand what to do during a live shift.
- It explains scanner outcomes in plain language.
- It provides next actions, not generic documentation.
- It is easy to navigate on mobile.
- It is linked from scanner/admin/staff areas where relevant.
- It includes system-down fallback instructions.
- It includes privacy reminders for sensitive documents.

## General UI

All UX work should include:

- Loading states.
- Empty states.
- Error states.
- Mobile responsive layout.
- Accessible labels.
- Clear button text.
- No generic “Submit” buttons.
- No ambiguous icon-only actions.
- No decorative UI that slows down operational decisions.

## Security and trust

All UX work should preserve or improve security posture:

- Do not put secrets in URLs.
- Do not expose sensitive identity documents unnecessarily.
- Do not weaken authentication or authorization.
- Do not bypass audit logging.
- Do not hide risk states.
- Do not make irreversible actions too easy.
- Add confirmation and reason codes for dangerous actions where practical.

## Verification

Before completing UX changes:

- Run available lint/build/typecheck/test commands.
- If commands fail because of pre-existing issues, document the failure.
- Manually describe how to test the changed workflow.
- List all changed files.
- Explain what was intentionally not changed.
