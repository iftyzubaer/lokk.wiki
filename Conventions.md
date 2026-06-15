# Conventions

This page defines all engineering conventions for Lokk. Follow these consistently — the goal is full traceability from requirement to deployed code.

---

## Traceability chain
```
Requirement (Wiki) → Issue (GitHub) → Branch → Commits → PR → Closed issue
````
---

## Branch naming

Branches are always created directly from the GitHub issue page using the "Create a branch" link in the issue sidebar. GitHub auto-names the branch using the issue number and title.

Format:
```
NNN-short-description
```
Examples:
```
3-oauth-setup

9-real-time-presence

14-xp-calculation
```
Never create a branch manually without an issue. No issue = no branch.

---

## Commit convention

Every commit references its issue number. Format:
```
#NNN - type: short description
````
Types:
- `feat` — new functionality
- `fix` — bug fix
- `chore` — config, setup, dependencies, tooling
- `docs` — documentation only
- `refactor` — code restructure, no behaviour change
- `style` — formatting, layout, no logic change

Rules:
- Lowercase only
- No period at the end
- Under 72 characters total
- One logical change per commit — don't bundle unrelated changes

Examples:
```
#3 - feat: add NextAuth config with GitHub provider

#3 - feat: add Prisma adapter for user creation on login

#3 - fix: redirect unauthenticated users to /login

#7 - feat: add create room API route

#7 - feat: add create room form UI
```
---

## Issue structure

Every issue uses one of the three templates in `.github/ISSUE_TEMPLATE/`:
- `feature.md` — new functionality, always links to a requirement
- `bug_report.md` — broken behaviour
- `chore.md` — setup, config, refactoring

Every feature issue must include:
- The requirement ID it implements (REQ-NNN)
- Clear acceptance criteria — specific and testable
- What is explicitly out of scope

### Issue titles
```
[Feature] User can create a study room

[Bug] XP not updating after session ends

[Chore] Set up Prisma + Supabase connection

[Docs] Add ERD to wiki
```
### Issue labels

| Label | Use for |
|-------|---------|
| `feature` | New functionality |
| `bug` | Something broken |
| `chore` | Setup, config, dependencies |
| `docs` | Documentation only |
| `week-1` … `week-10` | Sprint the issue belongs to |
| `blocked` | Cannot progress — waiting on something |
| `good first issue` | Simple, well-defined task |

---

## Vertical slicing

Each issue delivers a thin slice of working functionality end to end — not a horizontal layer.

Wrong — horizontal slice:
```
#X  Build all API routes for rooms

#Y  Build all UI for rooms
```
Right — vertical slice:
```
#10  API route: POST /api/rooms — creates room in DB        (REQ-003)

#11  UI: create room form, calls API, shows validation      (REQ-003)

#12  Redirect to room page on successful creation           (REQ-003)
```
Each issue is independently testable and delivers working behaviour.

---

## Pull request process

1. Branch must come from an issue
2. PR title matches the issue title
3. PR description uses `.github/pull_request_template.md`
4. All acceptance criteria checked off before marking ready
5. PR must close the issue with `Closes #NNN`
6. Merge into `dev` — never directly into `main`
7. `main` ← `dev` only when a sprint milestone is complete and tested

---

## Branch strategy
```
main    → production. Always deployable. Tagged on each release.

dev     → integration. All feature branches merge here first.

NNN-*   → feature/fix branches. Always branch from dev
```