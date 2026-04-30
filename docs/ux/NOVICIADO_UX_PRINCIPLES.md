# Noviciado UX Principles

## 1. The scanner is a decision machine

The scanner screen is not a normal app page. It is an operational decision surface.

Every scan should result in one dominant outcome:

- Allow entry
- Deny entry
- Needs staff review
- Payment required
- Already used
- Expired
- Unknown QR

The result must be visible from a distance and understandable in under two seconds.

## 2. Staff should never search for the next action

After every important state, the UI should present the next likely action.

Examples:

- Member expired -> “Renew membership” and “Deny entry”
- Pending member -> “Review application”
- Guest pass valid -> “Admit guest”
- Event ticket already used -> “View previous scan”
- Payment missing -> “Log payment”

## 3. Member UX should feel like a membership card

The member portal should prioritize:

- Current membership status
- QR code
- Expiry date
- Guest passes
- Events
- Renewal CTA
- Privacy reassurance

## 4. Admin UX should expose risk and money

The owner/admin dashboard should prioritize:

- Today’s entries
- Pending approvals
- Revenue collected
- Expiring memberships
- Failed scans
- Staff activity
- Security warnings
- Backup/health status

## 5. Privacy must be visible

Because the system stores sensitive identity documents, the UI should clearly show:

- What data is stored
- Why it is needed
- Who can see it
- When it expires or is deleted
- How members can request help

## 6. Beauty must serve operations

Do not optimize for decoration first. Optimize for operational clarity first, then make it beautiful.

For Noviciado, beautiful means:

- Fast
- Calm
- Premium
- Clear
- Trustworthy
- Mobile-first
- Auditable
- Hard to misuse

## 7. Use progressive disclosure

Show the decision first, then details.

For example:

1. First layer:
   - “ENTRY APPROVED”
   - “MEMBERSHIP EXPIRED”
   - “PAYMENT REQUIRED”
   - “INVALID QR”

2. Second layer:
   - Name
   - Photo
   - Membership type
   - Expiry
   - Payment status
   - Guest/event context

3. Third layer:
   - History
   - Notes
   - Audit trail
   - Advanced actions

## 8. Use direct, operational language

Avoid:
- Submit
- Confirm
- Continue
- Process
- Manage

Prefer:
- Approve member
- Deny entry
- Renew membership
- Log cash payment
- Scan next
- Admit guest
- View previous scan
- Call manager
