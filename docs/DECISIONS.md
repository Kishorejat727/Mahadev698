# Mahadev698 — durable decisions and known constraints

Only record durable decisions here. This is not a transcript or a list of every code change.

## Business rules
- Interest is calculated manually; no automatic interest calculation.
- Preserve existing loan create, release and delete behavior unless the user explicitly approves a change.
- Preserve existing customer and loan records; no destructive migrations or cleanup without explicit approval.
- Customer / Viewer access must be authenticated. Intended access is the Owner and specifically authorised Viewer users, not anonymous visitors.
- Owner has create/delete capability; Viewer is read-only, subject to verification against current deployed rules.

## Privacy and security
- Customer and financial information is confidential PII.
- Do not put real customer data, phone numbers, loan details, credentials, API secrets or service-account keys in repository documentation or source examples.
- A private repository does not make GitHub Pages or Firebase Hosting private.
- Firebase client configuration is not a secret and must never be treated as access control; enforce authorization server-side through Firebase Security Rules.
- Any hosting migration or Firestore rule change requires explicit user approval, backups and a rollback plan.

## Engineering approach
- `index.html` is the known main application file and is large; inspect narrowly by default.
- Prefer small, targeted, reversible changes over broad refactors.
- Do not claim iPhone, live Firebase or production verification unless performed.
- Mobile usage includes an iPhone Home Screen shortcut; verify standalone-mode navigation where relevant.

## Historical fixes (verify against current HEAD before relying on them)
- Audit/mobile navigation and Loan ID + Gold/Silver filters: commit `97dd4043ef8848a6059824a8b6c8958f920f0011b` as recorded in prior project context.
- Customer detail Back-button visibility styling: commit `03746768303ba8896b8524f70ff978b95cb1c8d3` as recorded in prior project context.
- These commit references are historical notes, not proof that the code is currently deployed or functioning.

## Decision update format
When adding a decision, include date, decision, reason and affected areas. Remove stale entries when the user explicitly changes a requirement.
