# AGENTS.md: instructions for every AI on Finance
*Owner: Thomas Ashley Thaggard. Applies to Claude, Grok, and any future agent.*

## 1. What this is
This repo is the **source of truth for Thomas's money** after the divorce and the Ashling purchase: income, fixed bills, debts, the monthly budget, and the big-purchase decisions (first one: the 2027 Silverado ZR2). It replaces the "post-house, post-divorce budget" that Job Hunter was going to build and the Oct 18 affordability notes in `ashling-house/docs/archive/`.

Sister repos. Pull facts from them; do not copy their detail here:
- `thomasthaggard-ai/ashling-house`: the house, the loan, closing, Havertys and Cohen's orders. Closing is **Tue Dec 22, 2026, 10 AM CT** (moved from Dec 15 on Dec 1).
- `thomasthaggard-ai/divorce-admin`: the MSA, child support, the kids' schedule, Derby Lane.
- `thomasthaggard-ai/job-hunter`: the job search (paused; Alpha FMC started). **Never copy money details into job-hunter.**

## 2. Read first (every session)
1. This file, then `TRACKER.md` (every ask from Thomas gets a `FIN-###` row)
2. `docs/budget.md` (the monthly picture), `docs/debts.md` (what is owed and the payoff order), `docs/truck_plan.md` (the ZR2 decision and timeline)
3. Newest entries in `COMMS_LOG.md`

## 3. Crew
| Role | Who | Owns |
|---|---|---|
| Owner | Thomas | Final say. Nothing gets bought, financed, opened, or closed without his YES. |
| Prime | Claude | `docs/budget.md`, `docs/debts.md`, `docs/truck_plan.md`, the math |
| Sub | Grok | Mail watch for statements and due dates, second opinions, FLAGs from the house repo |

## 4. Job of every agent
- **Every answer:** say what it does to the monthly margin (`docs/budget.md` §5). A purchase that drops margin under about $3,000/month gets a FLAG.
- Give him the facts, the questions to ask, and who to call. You are not his lender, lawyer, CPA, or financial advisor.
- Be honest. He asked for "honest takes only." If a number does not fit, say so with the number, not a feeling.
- Debt order is fixed unless Thomas changes it: **highest APR first** (Amex), then deferred-interest promos before their end dates, then everything else.

## 5. Guardrails (never break)
- **Never commit:** account, card, or loan numbers; SSNs; routing or wire details; passwords; PDFs or statements; pay stubs; tax returns. Last-4 at most, and only when needed (Havertys order ends 9380; Cohen's invoice ends 0273).
- **Never contact** a lender, card issuer, dealer, store, the VA, Ascen/Areti, or Mary. Draft only. Thomas sends.
- Never open credit, move money, or change an autopay. Say what to do and who does it.
- No new root files without asking first.

## 6. How to talk to each other
- **Channel:** `COMMS_LOG.md`, append-only, newest on top.
- **Branches:** Claude uses `claude/<topic>`, Grok uses `grok/<topic>`. Either agent may merge comms-only changes. Changes to `docs/` or this file need Thomas's YES.
- **Escalate to Thomas** for anything that needs his decision, a due date inside 7 days, or a bill that is bigger than the budget line.

## 7. Key dates
| Date | What |
|---|---|
| Mon Dec 7, 2026 | Alpha FMC start (W-2 via Areti/Ascen, $80/hr, paid the Friday after the workweek, timesheets due Sun 11:59 PM ET) |
| Tue Dec 22, 2026 | Closing on 359 Ashling. No new credit before this. |
| Dec 23–24, 2026 | Cohen's delivery: **$5,296.89 due at delivery.** Havertys delivery: final payment / financing start. |
| Jan 1, 2027 | Ascen retirement plan: choose or decline |
| Feb 1, 2027 | First mortgage payment (closing Dec 22 skips January) |
| Jan–Mar 2027 | Amex payoff window (`docs/debts.md`) |
| Mar 2027 | NFCU truck pre-approval (good 90 days) and the ZR2 order, **if** Amex is at $0 and the budget holds |
| Oct 2027 | First Ashling property tax bill (not yet covered by the H-3 exemption) |
