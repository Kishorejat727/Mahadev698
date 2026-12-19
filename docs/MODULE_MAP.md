# Mahadev698 — source module map

Last reviewed: 2026-12-19. This map deliberately avoids guessed line numbers or function names. The app is primarily in `index.html`; use targeted search to discover current identifiers and line ranges before editing.

| Area | Search starting points | Inspect together |
|---|---|---|
| Screen navigation | `switchScreen`, `nav-`, screen IDs, `sub-bar`, `history.pushState`, `popstate` | Screen markup, nav click handlers, history/back handlers, mobile CSS |
| Customer list/details | Customer screen title/text, customer card IDs, customer detail renderer | Customer selection handler, detail markup, Back control, history state |
| Loan create/release/delete | Form labels, receipt/loan IDs, create/release/delete button text | Submit handlers, Firestore writes, validation, dependent balance/receipt logic |
| Audit | `audit-search`, `renderAuditList`, `auditMetalFilter`, `receiptId` | Search input, filters, loan query, verification state, next-unverified behavior |
| Gold/Silver classification | `metal`, Gold/Silver labels and selectors | Loan creation/storage format and audit filter normalization |
| Firebase/Auth | `firebase`, `getAuth`, `onAuthStateChanged`, `getFirestore`, `users` | Initialization, login/logout, role lookup, enabled flag, data listeners |
| Firestore access | `collection(`, `doc(`, `getDocs`, `onSnapshot`, `setDoc`, `updateDoc`, `deleteDoc` | Query paths, data shape, rules; do not change rules without approval |
| Mobile/iPhone layout | `@media`, `safe-area`, `env(safe-area-inset`, nav class names | Viewport CSS, fixed/sticky headers, bottom nav, scrolling and standalone mode |
| Modal/receipt/bill views | Visible UI labels and modal IDs | Open/close handlers, keyboard handling, parent-screen return path |

## Source lookup procedure
1. Search the default branch for one or two distinctive terms from the table.
2. Confirm the exact current function / element identifiers from returned source.
3. Fetch only the relevant line range and direct dependencies.
4. If a search returns no results, try a literal UI label or inspect a narrow source section; do not assume the feature is absent.
5. Update this map with exact identifiers and line ranges only after verifying them in the current source. Line numbers are expected to move.

## Important caution
This is a navigation guide, not an authoritative inventory of current functions. Search results may be incomplete, and the app may have changed since this document was written. Always verify current source before editing.
