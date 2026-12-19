# Mahadev698 — AI / contributor instructions

Read this file before working in this repository.

## Source of truth
- Repository: https://github.com/kishorejat727/Mahadev698
- Main application: `index.html` (large, mostly single-file application).
- Firebase project: `auragold-88899`.
- GitHub Pages app: https://kishorejat727.github.io/Mahadev698/
- Firebase Hosting: https://auragold-88899.web.app

Read `docs/PROJECT_CONTEXT.md`, `docs/WORKFLOW.md`, and `docs/DECISIONS.md` before making a project change. These documents are the compact project brief; update them when confirmed architecture or decisions change.

## Non-negotiable safety rules
1. Preserve existing business behavior, financial calculations, customer records, loan records, authentication, roles, Firestore permissions and data structures unless the user explicitly authorizes a specific change.
2. Interest is calculated manually. Do not add automatic interest calculation.
3. Do not change Firebase security rules, authentication, access roles, production data, or deployment settings without explicit authorization.
4. Do not perform broad refactors, redesigns, dependency upgrades, or unrelated cleanup during a targeted task.
5. Never claim that code was tested on a physical iPhone, against live Firebase, or in production unless that exact test was actually performed.
6. Distinguish clearly between source inspection, local/runtime tests, emulator tests, and live production verification.
7. Treat customer, phone, loan, pledge, and financial data as sensitive. Do not copy real production data into documentation, prompts, logs, or examples.
8. If a requested change is ambiguous or could affect money, loan lifecycle, permissions, or records, stop and ask one focused question before changing it.

## Token-efficient working method
1. Start with the user's exact request and these project documents.
2. Use Git history, a targeted GitHub code search, and the smallest relevant source range to locate the implementation.
3. Do not fetch or paste the full `index.html` by default. It is large. Fetch the full file only when the change truly spans multiple distant sections or targeted inspection cannot establish dependencies.
4. Inspect only the relevant function, markup, CSS selector, event handler, and directly related callers.
5. Before editing, state the intended minimal change and what will remain untouched.
6. Make the smallest possible diff. Prefer one focused commit per task.
7. Review the diff / changed lines and check for accidental unrelated changes.
8. Run only relevant checks. Report exactly what was and was not tested.
9. Update the docs only when a confirmed project fact, decision, module map, or workflow changes. Do not duplicate the entire source code in docs.

## Change authorization
- Documentation-only tasks: may create or update project documentation when requested.
- Application code: make targeted edits only when the user explicitly asks for implementation.
- Firebase rules, auth, production data, deployment configuration, and destructive operations: require explicit, specific authorization.
- Never deploy or mutate production data merely because a source change was committed.

## Response format for project work
Keep responses concise:
- Finding / root cause
- Exact files and scope changed
- Commit reference, if committed
- Tests performed and not performed
- One clear user test step, if needed

Avoid repeating the project background in every response. Link to the relevant document instead.
