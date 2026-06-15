# Lokk — wiki

Welcome to the Lokk project wiki. This is the central knowledge base for the project — requirements, sprint plans, build log, and content tracking all live here.

## Pages

| Page | Description |
|------|-------------|
| [Requirements](Requirements) | Full product requirements with MoSCoW prioritisation. Every issue links back to a requirement here. |
| [Conventions](Conventions) | Branch naming, commit format, issue structure, PR process. |
| [Architecture](Architecture) | System architecture diagram and data flow explanation. |
| [Sprints](Sprints) | Week-by-week sprint plans, reviews, and retrospectives. |
| [Build Log](Build-Log) | Running log of what shipped each week. |

## Traceability chain

Every piece of work in Lokk is traceable from requirement to shipped code:
```
Requirement (this wiki) → Issue (GitHub) → Branch → Commits → PR → Closed issue
```
- Branches are created directly from issues in GitHub
- Commits reference the issue number: `#3 - feat: add NextAuth config`
- PRs close issues with `Closes #NNN`
- Issues reference requirement IDs: `REQ-001`

## Project links

- Repo: https://github.com/iftyzubaer/lokk
- Deployed app: https://lokk.vercel.app
- GitHub Projects board: [Lokk board](https://github.com/users/iftyzubaer/projects/2)