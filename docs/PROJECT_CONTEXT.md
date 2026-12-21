# Mahadev698 — Project context

Last reviewed: 2026-12-21. This is a concise brief, not a substitute for inspecting the relevant source before editing.

## Purpose and source of truth
- Gold-loan / pawn-loan management web application.
- Main application source: `index.html` (large single-file app).
- Firebase project: `auragold-88899`.
- **Active website host: GitHub Pages** — `https://kishorejat727.github.io/Mahadev698/`. The user confirmed on 2026-12-21 that this original URL is accessible again and the app/data are available.
- Repository: `https://github.com/kishorejat727/Mahadev698`. Repository visibility and live-site access are separate security controls.
- Firebase Hosting migration was attempted for site `mahadev698tpt` (`https://mahadev698tpt.web.app`) but the user has reverted to the original GitHub Pages URL. Whether the extra Firebase Hosting site or custom-domain configuration has since been deleted is **not confirmed**. Do not assume it is deleted or active; check only if cleanup is requested.
- Firebase remains the backend for Authentication and Firestore. Do not remove or recreate the Firebase project.

## Confirmed business and access requirements
- Firebase Authentication login is used.
- Intended users: Owner plus explicitly authorised Viewer accounts; not anonymous/public users.
- Previously configured user document convention: `users/{uid}` with `enabled: true` and `role: "viewer"` for a Viewer. Verify current source/rules before relying on this.
- Owner may create/delete; Viewer is read-only (verify current deployed rules and UI before changing anything).
- Interest calculation is manual. Never introduce automatic interest calculation.
- Customer names, phone numbers, loan/pledge details and financial data are sensitive PII. Never include real records in docs, test fixtures, prompts, screenshots, logs or commits.

## Change boundaries
Do not change loan create/release/delete flows, financial calculations, customer records, data schema, Firebase Auth, role semantics, Firestore rules, hosting, or deployment unless the user explicitly authorises that specific change. Preserve existing data. Prefer additive, reversible changes.

## Hosting decision and rollback status (2026-12-21)
- User explicitly chose to stop the Firebase Hosting migration and return to the original GitHub Pages URL.
- User confirmed the GitHub Pages URL works again and the app and existing records are accessible.
- Use GitHub Pages as the default/active deployment target unless the user explicitly changes this decision.
- Do not perform further hosting migrations, custom-domain/DNS setup, or Firebase Hosting deletion without explicit user request.
- Firebase Hosting cleanup is a separate optional task. If requested, remove only the extra site `mahadev698tpt` after verifying its identity. Never delete the default site `auragold-88899`, Firebase project, Firestore database, Authentication users, or Firestore rules as part of hosting rollback.
- A hosting-only change must not modify Firebase Auth, Firestore records, security rules, roles, or app configuration.
- GitHub Pages serves static website files publicly. A private repository does not by itself make the published site private. Firestore Security Rules and Firebase Authentication remain essential to protect customer data.

## Known UI / audit context (historical; verify current source)
- Main UI is mobile-accessed, including an iPhone Home Screen bookmark shortcut.
- Audit navigation was previously adjusted to show Audit in mobile bottom navigation.
- Audit search requirement: filter by Loan ID / receipt number as the user types; entering `83` should match IDs containing `83`.
- Audit metal filters: All, Gold, Silver. Silver should show silver items only. Historical code assumed `receiptId` and lowercase `metal` values; verify actual schema/normalisation before modifying.
- Customer detail navigation/back behavior has been a recurring iPhone issue. Test visible in-app Back as well as browser history behavior; do not assume Safari history works identically in standalone Home Screen mode.
- Historical commits mentioned in chat: `97dd4043ef8848a6059824a8b6c8958f920f0011b` (audit/mobile navigation) and `03746768303ba8896b8524f70ff978b95cb1c8d3` (customer header/back visibility). Verify current branch history before treating either as current HEAD.

## Security architecture reminder
Private GitHub source does not make a deployed website private. GitHub Pages is publicly reachable, and client-side Firebase configuration is not a security boundary. Enforce access in Firebase Security Rules and keep authentication required for all customer/financial data. Do not loosen rules or change access controls to solve hosting issues.

## Unknowns to verify when relevant
Current repository visibility; exact deployed Firestore rules; exact loan/customer document schema; current role enforcement; current function names and screen routing; backup/restore status; whether the unused Firebase Hosting site `mahadev698tpt` and custom domain have been deleted. Never invent these facts.
