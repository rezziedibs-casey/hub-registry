# REPOS.md — live index of this account

If this file and GitHub disagree, GitHub wins and this file is a bug. Fix it in
the same PR.

**What exists** lives here. **Who is working on what right now** lives in
`hub-work`. Do not put live status in this file.

| Repo | Prefix | Owner | Status | Domain | Notes |
|---|---|---|---|---|---|
| `hub-chassis` | hub- | all | active | infra | **Chassis spec v2.0.0** — the shared project-memory protocol. Read `AGENTS.md` there before touching any project. |
| `hub-conventions` | hub- | all | active | infra | GitHub rules every agent reads first. `SEED.md` here is the 40-line version for standing instructions. |
| `hub-work` | hub- | all | active | infra | **Live roster.** One `agents/<name>.yaml` per agent. Claim before you start. |
| `hub-registry` | hub- | all | active | infra | this file |

## Reserved prefixes

`hub-` shared infra · `qw-` Qualliewood · `ql-` QuantLeap ·
`exp-<agent>-<topic>` disposable · `arch-` frozen reference

## Agent roster

| Agent | Kind | Repos owned |
|---|---|---|
| casey | main chat (phone) | hub-* |
| _scouts_ | background | register on first commit |
| _sessions_ | other chats | register on first commit |

For live occupancy — who holds which branch at this moment — see `hub-work/agents/`.

## Rules for this file

1. Add a row the moment you create a repo. Never backfill later.
2. Move a repo to `arch-` by renaming it and updating its row in one PR.
3. `owner:` on the repo's topics must match the Owner column here.
4. Every project repo carries a `chassis/` folder. If it does not, bootstrap it
   — see `hub-chassis/AGENTS.md`. That is law 9, not a suggestion.
5. This file records repos, not work. A row here is created once and archived
   once. Anything that changes daily belongs in `hub-work`.
