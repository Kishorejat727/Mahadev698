# Mahadev698 — Project context

Last reviewed: 2026-12-19. This is a concise brief, not a substitute for inspecting the relevant source before editing.

## Purpose and source of truth
- Gold-loan / pawn-loan management web application.
- Main application source: `index.html` (large single-file app).
- Firebase project: `auragold-88899`.
- Known hosting URLs: GitHub Pages `https://kishorejat727.github.io/Mahadev698/`; Firebase Hosting `https://auragold-88899.web.app`. Do not assume either is currently the active or secure production host without checking.
- Repository: `https://github.com/kishorejat727/Mahadev698`. Repository visibility and live-site access are separate security controls.

## Confirmed business and access requirements
- Firebase Authentication login is used.
- Intended users: Owner plus explicitly authorised Viewer accounts; not anonymous/public users.
- Previously configured user document convention: `users/{uid}` with `enabled: true` and `role: "viewer"` for a Viewer. Verify current source/rules before relying on this.
- Owner may create/delete; Viewer is read-only (verify current deployed rules and UI before changing anything).
- Interest calculation is manual. Never introduce automatic interest calculation.
- Customer names, phone numbers, loan/pledge details and financial data are sensitive PII. Never include real records in docs, test fixtures, prompts, screenshots, logs or commits.

## Change boundaries
Do not change loan create/release/delete flows, financial calculations, customer records, data schema, Firebase Auth, role semantics, Firestore rules, hosting, or deployment unless the user explicitly authorises that specific change. Preserve existing data. Prefer additive, reversible changes.

## Known UI / audit context (historical; verify current source)
- Main UI is mobile-accessed, including an iPhone Home Screen bookmark shortcut.
- Audit navigation was previously adjusted to show Audit in mobile bottom navigation.
- Audit search requirement: filter by Loan ID / receipt number as the user types; entering `83` should match IDs containing `83`.
- Audit metal filters: All, Gold, Silver. Silver should show silver items only. Historical code assumed `receiptId` and lowercase `metal` values; verify actual schema/normalisation before modifying.
- Customer detail navigation/back behavior has been a recurring iPhone issue. Test visible in-app Back as well as browser history behavior; do not assume Safari history works identically in standalone Home Screen mode.
- Historical commits mentioned in chat: `97dd4043ef8848a6059824a8b6c8958f920f0011b` (audit/mobile navigation) and `03746768303ba8896b8524f70ff978b95cb1c8d3` (customer header/back visibility). Verify current branch history before treating either as current HEAD.

## Security architecture reminder
Private GitHub source does not make a deployed website private. GitHub Pages may remain publicly reachable, and client-side Firebase configuration is not a security boundary. Enforce access in Firebase Security Rules and use authenticated hosting / access controls appropriate to the selected host. Do not migrate hosting or change rules without explicit approval and a data-preserving plan.

## Unknowns to verify when relevant
Current active hosting; repository visibility; deployed Firestore rules; exact loan/customer document schema; current role enforcement; current function names and screen routing; backup/restore status. Never invent these facts.
