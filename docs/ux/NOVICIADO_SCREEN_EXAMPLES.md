# Noviciado Screen Examples

## A. Staff scanner — valid member

Goal: allow fast, confident entry.

Screen structure:

1. Large status banner:
   - “ENTRY APPROVED”
   - Green success state
   - Short explanation: “Active member. QR valid.”

2. Member identity card:
   - Photo
   - Full name
   - Member number or ID
   - Membership type
   - Expiry date

3. Operational details:
   - Last entry time
   - Guest passes remaining
   - Notes / warnings if any

4. Primary action:
   - “Scan next”

5. Secondary actions:
   - “View member”
   - “Log note”
   - “Report issue”

Do not hide the approval state inside a table or modal.

---

## B. Staff scanner — expired member

Goal: prevent accidental entry while allowing fast renewal.

Screen structure:

1. Large status banner:
   - “MEMBERSHIP EXPIRED”
   - Red or amber state depending on policy
   - Explanation: “Membership expired on [date].”

2. Member identity card:
   - Photo
   - Name
   - Expiry date
   - Previous membership type

3. Primary actions:
   - “Renew membership”
   - “Deny entry”

4. Secondary actions:
   - “View payment history”
   - “Call manager”

5. Required confirmation:
   - If staff renews, require payment method and staff attribution.

---

## C. Staff scanner — payment required

Goal: prevent accidental entry without payment while making the payment path obvious.

Screen structure:

1. Large status banner:
   - “PAYMENT REQUIRED”
   - Amber or red state
   - Explanation: “Membership is eligible, but payment must be logged before entry.”

2. Identity card:
   - Member photo
   - Name
   - Membership type
   - Amount due if available

3. Primary actions:
   - “Log payment”
   - “Deny entry”

4. Payment logging should capture:
   - Payment method
   - Staff identity
   - Timestamp
   - Reason/context

---

## D. Staff scanner — guest pass valid

Goal: quickly admit an authorized guest while preserving provenance.

Screen structure:

1. Large status banner:
   - “GUEST PASS VALID”
   - Green success state
   - Explanation: “Guest pass issued by active member.”

2. Guest context:
   - Guest name if available
   - Issuing member
   - Pass expiry
   - Usage status

3. Primary action:
   - “Admit guest”

4. Secondary actions:
   - “View issuing member”
   - “Scan next”

---

## E. Staff scanner — guest pass already used

Goal: prevent pass reuse.

Screen structure:

1. Large status banner:
   - “GUEST PASS ALREADY USED”
   - Red state
   - Explanation: “This pass was scanned at [time].”

2. Context:
   - Guest name if available
   - Issuing member
   - Previous scan time
   - Staff member who scanned it if available

3. Primary action:
   - “Deny entry”

4. Secondary action:
   - “Call manager”

---

## F. Staff scanner — event ticket valid

Goal: admit ticket holder quickly during event rush.

Screen structure:

1. Large status banner:
   - “EVENT TICKET VALID”
   - Green state
   - Explanation: “Ticket is valid for this event.”

2. Ticket context:
   - Event name
   - Ticket holder name if available
   - Ticket type
   - Payment status

3. Primary action:
   - “Admit ticket holder”

4. Secondary action:
   - “Scan next”

---

## G. Staff scanner — event ticket already used

Goal: prevent duplicate entry while showing enough evidence to resolve disputes.

Screen structure:

1. Large status banner:
   - “TICKET ALREADY USED”
   - Red state
   - Explanation: “This ticket was scanned at [time].”

2. Ticket context:
   - Event name
   - Ticket holder
   - First scan time
   - First scan staff identity if available

3. Primary action:
   - “Deny entry”

4. Secondary actions:
   - “View scan history”
   - “Call manager”

---

## H. Staff scanner — unknown or invalid QR

Goal: tell staff what happened without exposing technical details.

Screen structure:

1. Large status banner:
   - “INVALID QR”
   - Red state
   - Explanation: “This code is not recognized or has expired.”

2. Possible causes:
   - Expired QR
   - Screenshot of an old QR
   - Wrong domain
   - Tampered or unknown code

3. Primary action:
   - “Ask member to refresh QR”

4. Secondary actions:
   - “Search member manually”
   - “Call manager”
   - “Scan next”

---

## I. Staff scanner — needs manager review

Goal: avoid staff guessing when policy is unclear.

Screen structure:

1. Large status banner:
   - “MANAGER REVIEW REQUIRED”
   - Amber state
   - Explanation: “This case needs approval before entry.”

2. Context:
   - Member/guest identity if available
   - Reason for review
   - Related warnings
   - Previous notes

3. Primary action:
   - “Call manager”

4. Secondary actions:
   - “Add staff note”
   - “Deny entry”
   - “Scan next”

---

## J. Member portal home

Goal: feel like a digital membership card.

Screen structure:

1. Membership card:
   - Name
   - Status
   - Expiry date
   - QR button

2. Main CTA:
   - “Show entry QR”

3. Secondary cards:
   - Guest passes
   - Events
   - Renewal
   - Invites
   - Privacy & documents

4. Trust note:
   - “Your identity documents are only visible to authorized staff.”

---

## K. Owner dashboard

Goal: show money, movement, and risk.

Top cards:
- Today’s entries
- Revenue today
- Pending approvals
- Expiring this week
- Failed scans
- Staff on shift

Sections:
- Recent payments
- Entry activity
- Risk alerts
- Backup / system health
- Open tasks

Avoid making the owner dig through raw tables for operational status.

---

## L. Staff operations guide

Goal: support staff during a real shift.

Sections:
- How to scan a member
- What each scanner result means
- How to handle expired memberships
- How to log a renewal payment
- How to handle guest passes
- How to handle event tickets
- When to call a manager
- Privacy rules for member documents
- What to do if the system is down

The guide should be short, searchable or easy to navigate, mobile usable, and linked from relevant workflows.
