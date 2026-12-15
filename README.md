# hub-registry

**What exists** on this account. One file: `REPOS.md`.

This is a static index, not a work tracker. A row is created when a repo appears
and archived when it goes. Anything that changes daily belongs in
`hub-ledger`.

## The three hub repos and their one job each

| repo | question it answers |
|---|---|
| `hub-conventions` | what are the rules? |
| `hub-registry` | what exists? |
| `hub-ledger` | who did what, and who is in there now? |
| `hub-chassis` | how is any project dissected and remembered? |

## The governing rule

If `REPOS.md` and GitHub disagree, **GitHub wins and the file is a bug.** Fix it
in the same commit that found it. An index that is politely wrong is worse than no
index, because an index is read precisely when someone does not want to check.

## Why this repo is separate

`hub-conventions` holds rules, which change when Sire decides something.
`hub-registry` holds facts, which change when a repo is created. Different reasons
to change means different places, by the chassis layer test. They were briefly
merged into one file and that merge is what produced the 2026-12-14 confusion over
what `hub-conventions` was even for.
