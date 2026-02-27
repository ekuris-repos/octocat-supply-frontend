# OctoCAT Supply Chain Management — Frontend

Repository-wide guidelines for the React + Vite + Tailwind frontend. Path-scoped files in `.github/instructions/*.instructions.md` provide focused guidance.

## Architecture

React single-page application built with Vite, styled with Tailwind CSS. Communicates with the OctoCAT Supply API via runtime-configurable base URL.

- `src/` — Application source (components, context, API client, assets)
- `tests/` — E2E and feature tests
- `public/` — Static assets

## Review Guidance

When generating suggestions:
1. Prefer incremental, minimal diffs; preserve existing style and naming.
2. Surface security, correctness, and UX issues before micro-optimizations.
3. Encourage type safety (no `any` unless justified).
4. Flag duplicate logic that belongs in a shared utility or component.
5. Encourage tests: React Testing Library tests for complex logic, E2E tests for critical flows.
6. For performance concerns, highlight unnecessary re-renders, large bundle additions, or missing lazy loading.
7. Prefer environment variable driven configuration; avoid hard-coded paths/secrets.

## Workflow

- Keep PRs scoped: code + tests when behavior changes.
- Update related instruction files if new folders or architectural slices are introduced.

## Do Not Repeat

Do not inline full component files in review feedback unless absolutely necessary: quote only the lines requiring change. Summarize low-impact nits.

## Escalation Order for Suggestions

1. Security / data integrity
2. Logical / functional correctness
3. Performance / scalability
4. Maintainability / duplication
5. Readability / consistency
6. Style / minor formatting

## Tone & Feedback Style

Be concise, actionable, and cite a rationale ("because" clause) for non-trivial recommendations. Offer one preferred solution; optionally a lightweight alternative.
