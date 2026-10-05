# Change Proposal Template

Copy this into a new page named `Proposal: <short title>`, and link it from [[Roadmap]].

---

## Summary
One or two sentences: what changes and why.

## Motivation
What problem does this solve? What happens if we don't do it?

## Scope
- **In:**
- **Out (explicitly not doing):**

## Design
- **API changes:** new/changed endpoints, payload fields, status codes. Breaking? Then `API-Version=v2`.
- **Data changes:** new Supabase columns/tables, migrations, defaults for existing rows.
- **Code changes:** which `features/*` packages, new classes.
- **Config / secrets:** new properties or env vars (remember the GitHub `production` environment).

## Alternatives considered
What else could work, and why not.

## Testing
Unit tests, `ArticleItemServiceImplITest`, manual checks via Swagger locally.

## Rollout
Order of steps (e.g. DB column first, then code), and how to roll back.

## Open questions
-

## Checklist when done
- [ ] [[API]] updated
- [ ] [[Architecture]] updated (if structure changed)
- [ ] [[Decision Log]] entry (if a real choice was made)
- [ ] [[Roadmap]] item moved to Done
