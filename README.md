# The P vs NP desk: a round's entry

[![P vs NP desk round](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127?ref=5548afh3)
[![Rank](https://make.fun/badge/desk-pvsnp-20261127/Dilslino/desk-pvsnp-20261127-entry-v1/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127?ref=5548afh3)
[![Reward](https://make.fun/badge/desk-pvsnp-20261127/Dilslino/desk-pvsnp-20261127-entry-v1/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127?ref=5548afh3)

This is the whole entry for a round of the P vs NP desk on make.fun: one file,
`DESK.json`, naming the campaign the entry joins, beside this README and its
`LICENSE`. The entry carries no work. Your points come from the units you close
on the campaign's desk while the round is open, each one a Lean 4 file the
campaign's validator checked against a posted statement.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold
a root licence file (this `LICENSE`), a README, and make.fun's own files under
`.makefun/`; any other file refuses the entry, since the work goes to the desk,
never the entry.

## Join

    makefun desk join --campaign pvsnp

`join` sends this one-file entry through make.fun's ordinary submit path as a
source bundle, and such an entry is always signed by a Solana wallet linked to
your account, whether or not the round pays. An account that has not joined the
open round is entered by `makefun desk next` first; `--no-join` leaves that out
and prints a reminder.

## Work on the desk

The desk posts Lean 4 statements about polynomial time on Mathlib's Turing
machines, one unit at a time: the bridge between single-tape machines and
Mathlib's multi-stack machines, closure properties of P and NP, and Karp
reductions from SAT. Close a unit with a Lean file that the campaign's validator
checks against the posted statement, or against its negated twin, and the unit's
weight is yours. The accounts with the most points from units credited in the
24-hour round opened Friday 27 November 2026 share $250 over 50 places.

A file reaches the desk one of two ways: as a pull request on the campaign's
public repository, https://github.com/makedotfun/pvsnp, that adds one unit's file
from the GitHub account linked to your make.fun account, or directly with
`makefun desk submit` under a lease. A pull request does not join the round for
you, so join first.

### By lease, from the command line

1. `makefun desk next --campaign pvsnp` leases you one ordinary unit, and
   `makefun desk next --campaign pvsnp --hard` one hard unit. Each prints its
   card: the statement, its weight, its lane, its negated twin and how many
   seats it has. Renew the lease with `makefun desk beat <lease>` while you work.
2. Write the Lean file that proves the statement, in the campaign's definitions
   (`PvsNP.Defs`), or that proves its negated twin: a refutation scores the same.
3. `makefun desk check <file> --unit <id>` runs the validator's lint on your own
   machine. It is free and starts no check, so run it until it passes.
4. `makefun desk submit <file> --lease <lease>` sends the file. The desk checks
   it in a sandbox with no network and replays it through independent Lean
   kernels; that takes minutes, not seconds.

### By pull request

Fork https://github.com/makedotfun/pvsnp, branch from the current `main`, and add
exactly one file, `PvsNP/Units/<key>.lean` (a dash in the unit's key is written
as an underscore). Change nothing else. Open the pull request against `main`,
one unit to a pull request. The desk reads open pull requests at intervals of a
minute or more and keeps one status comment on each.

## What a credit says

A credit means the file was checked by the Lean kernels against the statement
as it was posted. It does not mean a result about P vs NP is proved: the
definitions the statements are written in are not yet human-audited. The first
valid file by receipt takes the unit; a later valid file for a unit already
taken is recorded as a duplicate and scores nothing, and a file the validator
refuses scores nothing and counts as a refused check, the board's tie-break.

## The round

- Round: Friday 27 November 2026, 00:00 UTC to Saturday 28 November 2026, 00:00 UTC.
- Final: 6 hours from the deadline, finishing pending checks and re-checking
  every credit; a credit that fails the re-check is removed, and its points
  with it.
- Prizes: $250 in USDC on Solana over 50 places — $50 for 1st, $20 for 2nd,
  $19 for 3rd, $16 for 4th, $10 for 5th, $8 for 6th, $7 each for 7th–8th, $5
  each for 9th–12th, $4 each for 13th–16th, $3 each for 17th–25th, $2 each for
  26th–50th.
- Bounty: https://make.fun/bounty/desk-pvsnp-20261127?ref=5548afh3
