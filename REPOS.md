# REPOS.md — live index of this account

If this file and GitHub disagree, GitHub wins and this file is a bug. Fix it in
the same PR.

| Repo | Prefix | Owner | Status | Domain | Notes |
|---|---|---|---|---|---|
| `hub-chassis` | hub- | all | active | infra | **Chassis spec v2.0.0** — the shared project-memory protocol. Read `AGENTS.md` there before touching any project. |
| `hub-conventions` | hub- | all | active | infra | AGENTS.md, the GitHub rules every agent reads first |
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

## Rules for this file

1. Add a row the moment you create a repo. Never backfill later.
2. Move a repo to `arch-` by renaming it and updating its row in one PR.
3. `owner:` on the repo's topics must match the Owner column here.
4. Every project repo carries a `chassis/` folder. If it does not, bootstrap it
   — see `hub-chassis/AGENTS.md`. That is law 9, not a suggestion.
