# agent-library

The instructions Claude works from for Charles: who does what, how, and in whose words. Chats fetch these files through the GitHub connector as they need them. The repo is public, so nothing private goes in it.

## Layout

| Path | What it holds |
|---|---|
| `AGENT.md` | The front door. Every chat reads it first: when an expert is called, what to do when Charles decides something, which file to open |
| `references/charter.md` | How to work with Charles, in his own words. Every chat reads it second |
| `experts/` | One brief per expert, and `INDEX.md`, which says when each is called |
| `operators/` | One mandate per Operator (the Chief Engineer, the Pathfinder, the Dean, the Studio Director, the Project Manager) |
| `skills/` | Step-by-step jobs, one folder each |
| `references/` | Pages several skills share |
| `lab/` | The R&D shelf: one row per tech looked at, with its verdict |
| `outside/` | The old ChatGPT and Gemini plan, kept until the Red Team skill replaces it |
| `external/` | Short cards for parts that live in other repos, so the skills screen can show them |
| `tests/` | The fixed question set changes are tested against |
| `imports/` | Other people's material kept for reference |

Rules for adding or changing files: `CONVENTIONS.md`. Shape of a new skill: `SKILL_TEMPLATE.md`. History of the front door: `CHANGELOG.md`.
