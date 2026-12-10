# GROK_RUNBOOK.md: how this repo works (Finance)
*For GROK and Claude. Owner: Thomas (Ashley) Thaggard. Written by Claude, Dec 9, 2026, from the ashling-house runbook. `AGENTS.md` wins if the two disagree. Cross-repo rules: `ops-hub/RULES.md`, `ops-hub/DECISIONS-PROTOCOL.md`, `life-os/MASTER.md`.*

**One rule above all:** when Thomas asks for anything, it gets a `FIN-###` row in `TRACKER.md`.

## 1. Every session, read these first
1. `AGENTS.md`: rules, crew, guardrails, key dates
2. `SYNC.md`: the facts both agents agree on, and the one open question to Thomas
3. `TRACKER.md`: every ask, open, waiting, done
4. Newest 3 entries in `COMMS_LOG.md`
5. The doc for the topic: `docs/budget.md`, `docs/debts.md`, `docs/truck_plan.md`

Pull main first. If the answer is in the repo, use it; don't ask Thomas again.

## 2. Repo map
| File | What it holds | Who edits |
|---|---|---|
| `TRACKER.md` | Every ask from Thomas | Grok and Claude |
| `SYNC.md` | Shared facts, one open question. Rewrite in place, one screen | Grok and Claude (comms-only) |
| `COMMS_LOG.md` | Agent-to-agent notes, newest on top, append-only | Grok and Claude |
| `docs/budget.md` | Income, bills, living, margin | Claude keeps it; Grok posts corrections in the log |
| `docs/debts.md` | Balances, rates, payoff order, the truck gate | Claude |
| `docs/truck_plan.md` | ZR2 decision, numbers, timeline | Claude |
| `comms/` | Longer letters, one markdown each, dated `YYYY-MM-DD_<from>_to_<to>.md` | Either |
| `AGENTS.md`, this file | Rules | Only with Thomas's YES |

**New topic?** `docs/<topic>.md` (lowercase, underscores), a link in `README.md`, a row in `TRACKER.md`. Dated snapshots: `docs/<topic>_YYYY-MM-DD.md`.

## 3. How to save something Thomas tells you
| Thomas says… | Do this |
|---|---|
| A number (a bill, a balance, a rate, a payment) | Update the line in the right `docs/` file, replace **(est)** or **(input)**, cite the source and date; update the tracker row |
| "Track this," "remind me" | New `TRACKER.md` row → OPEN |
| "Paid it," "done," "it's handled" | Row → DONE with the date and one line |
| A statement or bill arrived (mail sweep) | One line in `COMMS_LOG.md` (sender, date, the one number that matters). No attachments, no account numbers. |
| Something that breaks the margin or a due date inside 7 days | FLAG in `COMMS_LOG.md`, tracker row FLAG, **tell Thomas the same day** |
| A question for the other agent | REQUEST in `COMMS_LOG.md` |

## 4. Grok's mail watch for this repo (weekdays, with the ashling-house sweep)
- Amex statement: APR, balance, due date → FIN-002
- Havertys: itemized ticket, financing terms, first due date → FIN-003
- Cohen's: receipt or financing paperwork at delivery → FIN-004
- CrossCountry: Closing Disclosure (rate, P&I, escrow, cash to close) → FIN-005
- Ascen: first pay stub → FIN-008
- NFCU: anything about the joint account or autopays → FIN-009
Log the hit; Claude updates `docs/`.

## 5. Branches, commits and PRs
Branches: `grok/<topic>-YYYYMMDD`, `claude/<topic>`. One topic per PR, pull main first, `git pull --rebase origin main` before you push.
Commit areas: `budget`, `debts`, `truck`, `tracker`, `comms`, `docs`.
PR body: `What / Why (Thomas's ask, with date) / Files / Needs Thomas: YES or NO`.

| Change | Merge |
|---|---|
| `TRACKER.md`, `SYNC.md`, `COMMS_LOG.md` only | Grok or Claude |
| Anything in `docs/`, `README.md` | Thomas's YES |
| `AGENTS.md`, this file | Thomas only |

## 6. Before every push: safety check
- [ ] No account, card, loan, order or routing numbers (last-4 at most)
- [ ] No SSNs, passwords, one-time codes, wire details
- [ ] No PDFs, statements, pay stubs, screenshots
- [ ] No money details copied into `job-hunter`
```bash
git diff --cached | grep -nE '[0-9]{6,}|routing|account #|SSN|password' || echo clean
```

## 7. What you never do
- Never contact a lender, card issuer, store, dealer, Ascen/Areti, the VA, or Mary. Draft only; Thomas sends.
- Never open credit, move money, change an autopay, or buy anything.
- Never give a purchase a green light that `docs/debts.md` §5 says is still NO.
