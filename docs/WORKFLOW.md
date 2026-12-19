# Development workflow — token-efficient and safe

## Default workflow for every task
1. Read `AGENTS.md` first.
2. Read only the relevant section of `docs/PROJECT_CONTEXT.md`, `docs/DECISIONS.md`, or `docs/MODULE_MAP.md`. Do not automatically reread every document.
3. Search Git history and the repository for the specific screen, function, ID, CSS selector, or user-visible text.
4. Fetch the smallest relevant source range. Do not fetch the full `index.html` unless the change crosses distant sections or dependencies cannot otherwise be understood.
5. Inspect callers, state variables, event handlers and related CSS only as needed.
6. Before editing, identify the root cause, intended minimal change, and untouched areas.
7. Make a focused diff. Avoid unrelated formatting, refactors, package upgrades or redesigns.
8. Review the changed lines and check for accidental changes, secrets, PII and data-schema changes.
9. Run the narrowest meaningful checks. Clearly distinguish source inspection from runtime, emulator, live Firebase, deployed-site and physical-iPhone testing.
10. Update project docs only when verified facts or durable decisions change.

## Efficient source-inspection techniques
- Prefer GitHub code search, commit diffs, and line-range fetches.
- Search for a unique element ID, function name, event handler or text label rather than reading the entire file.
- If search is unavailable, inspect a small range around a known line or fetch the file only as a last resort.
- Ask the user for a screenshot or exact reproduction steps when visual behavior cannot be established from source alone.
- Never claim a change is deployed just because it is committed.

## Safety / approval gates
Get explicit approval before changing:
- Firestore Security Rules, authentication, Owner/Viewer role logic or account access.
- Loan lifecycle, interest/financial calculations, balances, receipts or customer data.
- Database schema, migrations, deletion, bulk updates, backups or restore operations.
- Hosting provider, domain, deployment workflow or production environment.
- Dependencies or broad architecture.

For security remediation, first explain impact, backup/rollback plan and any expected interruption. Never delete or overwrite production data as a shortcut.

## Testing checklist (select only relevant items)
- Desktop browser layout and navigation.
- Mobile viewport and touch targets.
- iPhone Safari tab and iPhone Home Screen shortcut separately where applicable.
- Authenticated Owner and Viewer permissions.
- Firestore emulator or test project before production rules changes.
- Existing record read/write compatibility when data schema is touched.
- Production smoke test only after explicit approval.

## Token budget discipline
- Do not repeat project history in every answer.
- Do not copy whole files into the conversation.
- Keep documentation short and factual.
- Prefer one issue and one focused commit per task.
- Report only: finding, files changed, commit, checks performed, checks not performed, next test.
