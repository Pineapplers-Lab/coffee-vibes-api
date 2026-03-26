# Coffee-Vibes API — Claude Code Rules

> Auto-read on startup. For product spec, feature details, and build state:
> read `/Users/davidedwards/Pineapple Lab Repos/coffee-vibes/coffee-vibes-vue/PROJECT.md`

## Repository

| Repo | Path | Stack |
|------|------|-------|
| **coffee-vibes-api** (backend) | `/Users/davidedwards/Pineapple Lab Repos/coffee-vibes/coffee-vibes-api` | Laravel 13 + PHP 8.5 + PostgreSQL |
| **coffee-vibes-vue** (frontend) | `/Users/davidedwards/Pineapple Lab Repos/coffee-vibes/coffee-vibes-vue` | Vue 3 + TypeScript + Vite (PWA) |
| **coffee-vibes-flutter** (mobile) | `/Users/davidedwards/Pineapple Lab Repos/coffee-vibes/coffee-vibes-flutter` | Flutter (future) |

## Session Rules

1. **Read PROJECT.md first** (in the vue repo) — it has the full product spec, data model, feature details, and build state.
2. **Plan before coding** — list files to change, what each change does, order of operations. Wait for approval.
3. **One branch = one feature = one PR.** Never work on `main` directly.
4. **Commit after each logical chunk** — small, atomic commits.
5. **Create a PR when done** — summary of what was built and how to test.

## Coding Style (Warren's Conventions)

- **Single-action invokable controllers** — one class per endpoint, `__invoke()` method
- **Eloquent over raw SQL** — `whereHas`, `with`, `updateOrCreate`
- **Form Requests** for all validation — never validate in the controller body
- **PHP Enums** for status values
- **Carbon** for all date/time manipulation
- **APP_TIMEZONE** is `Africa/Johannesburg` — all times are SAST
- **UUID primary keys** — use `HasUuids` trait on all models
- **API Resources** for JSON response shaping
- kebab-case file names, PascalCase class names, camelCase variables
- Comment the "why" not the "what"
- DRY and YAGNI

## Never

- Work directly on `main`
- Build features not in the current task scope
- Validate in controller bodies (use Form Requests)
- Raw SQL instead of Eloquent
- `php artisan migrate:fresh` or `DROP TABLE`
- Hardcode secrets or API keys
