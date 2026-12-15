# REPOS.md — live index of this account

If this file and GitHub disagree, GitHub wins and this file is a bug. Fix it in
the same commit.

**What exists** lives here. **Who did what, and who is in there now** lives in
`hub-ledger`. Do not put live status in this file.

| Repo | Prefix | Owner | Status | Domain | Notes |
|---|---|---|---|---|---|
| `hub-chassis` | hub- | all | active | infra | **Chassis spec v2.2.0** — the shared project-memory protocol. Read `AGENTS.md` there before touching any project. |
| `hub-conventions` | hub- | all | active | infra | GitHub rules every agent reads first. `SEED.md` here is the ~45-line version for standing instructions. |
| `hub-ledger` | hub- | all | active | infra | **The account's black box.** `agents/<name>.yaml` = claim (who is in there now). `events/<date>/<agent>.log` = record (what was modified). Agents only. |
| `hub-registry` | hub- | all | active | infra | this file |

> `hub-ledger` was created as `hub-work`. The remote rename is pending — see
> `hub-ledger/chassis/strata/state.yaml` node `state:name-lag`. GitHub keeps
> redirects, so the old address still resolves.

## Reserved prefixes

`hub-` shared infra · `qw-` Qualliewood · `ql-` QuantLeap ·
`exp-<agent>-<topic>` disposable · `arch-` frozen reference

## Agent roster

| Agent | Kind | Repos owned |
|---|---|---|
| casey | main chat (phone) | hub-* |
| _scouts_ | background | claim in `hub-ledger` on first task |
| _sessions_ | other chats | claim in `hub-ledger` on first task |

For live occupancy — who holds which repo at this moment — see
`hub-ledger/agents/`. For what changed in the last 48 hours, see
`hub-ledger/RECENT.md`.

## Rules for this file

1. Add a row the moment you create a repo. Never backfill later.
2. Move a repo to `arch-` by renaming it and updating its row in one commit.
3. `owner:` on the repo's topics must match the Owner column here.
4. Every project repo carries a `chassis/` folder. If it does not, bootstrap it
   — see `hub-chassis/AGENTS.md`. That is law 9, not a suggestion.
5. This file records repos, not work. A row here is created once and archived
   once. Anything that changes daily belongs in `hub-ledger`.
6. Renaming a repo is a **destructive** action: update every reference in the
   other hub repos in the same push, and log it in `hub-ledger/events/` with the
   `!` prefix. A stale reference is worse than a broken link, because a broken
   link fails loudly and a stale one reads as fact.
