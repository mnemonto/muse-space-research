# Building the Muse Growth Room — a Space creation record

- Date: 2026-12-29
- Product context: Mnemonto (built on Muse; not affiliated with Meta)
- What this is: a complete record of how one Muse Space was conceived, decided, built, automated and first run — published so anyone can rebuild an equivalent Space with their own Muse and adapt the pattern.
- Companion file: `rebuild-prompt.md` in this folder — paste it to your own Muse to recreate this Space.

## 1. The problem it solves

A personal AI agent gets more capable every week: new features, new skills, new connectors, new workflows published by other users. Almost none of it reaches a busy owner in a usable form. The owner does not need more links — they need a filter:

- survey what is new, on a schedule, without being asked;
- score every candidate against the owner's actual goals;
- keep only what clears a strict bar, as decision-ready cards;
- stay silent when there is nothing worth attention.

The Space is the durable surface for that filter. The pattern around it — a written policy, a scheduled survey, a scoring rubric, a weekly joint review — is what makes it work.

## 2. Decisions before building (policy first, Space second)

The Space was not built first and figured out later. Four decisions were made with the owner first, using one-tap decision cards, and written down as a versioned policy document (`policy v1.0`, 2026-12-29):

1. **Goals define fit.** A written list of the owner's real goals (business lines, operations, family care, learning). Every candidate is scored first on whether it serves those goals.
2. **Existing mechanisms are excluded.** Anything the setup already does as well or better is not a candidate; the reason is recorded instead.
3. **A strict 100-point rubric.**
   - Fit with goals: 30
   - Time saved: 20
   - Quality gained: 20
   - Ease of adoption: 15
   - Frequency of use: 15
   - Caps: no concrete steps → max 59; cannot confirm it currently works → max 69; needs extra cost or new permissions → adoption score max 5.
   - Score ≤ 59 → no card. Maximum 5 cards per day; overflow is counted, not carded.
   - Exceptions: feature removals, price changes, outages and security notices bypass the cap and are reported immediately as urgent notices.
4. **Decisions stay one-at-a-time.** Adopted items are only marked "reflected" after the change (a memory note, a skill, a schedule, a rule) has actually run once and been verified.

## 3. The Space itself

Name: **Muse Growth Room** （更新管理室）. A records-based Space with three data groups:

- **Candidate cards** — one per surviving candidate: title, source, what it does, the five rubric scores and total, and a status lifecycle: `Unconfirmed → Consulting → Adopted / Kept / Skipped → Reflected`.
- **Survey settings** — daily survey time, the search-term list, the daily card limit. Editable in the Space, read by the scheduled survey.
- **Survey log** — one entry per run: time window, candidate count, cards created, urgent-notice count, and notes on what was excluded and why.

Published actions the automation uses: `addcard`, `addsurveylog`, `getstate`, `setcardstatus`, `updatecard`, `updatesettings`, `deletecard`.

## 4. The automation around it

- **Daily survey, 08:00 local.** Window = from the end of the last successful survey to now; maximum look-back 72 hours; a failed run does not advance the window. Candidates must be opened and read in full before scoring; duplicates are removed by source ID; anything equal to an existing mechanism is excluded with the reason logged.
- **Notification discipline.** No new cards and no urgent notices → no message at all, only the log entry. New cards → one short message in the main chat (counts, top recommendation, link to the Space), never the full text. Urgent notices and blocked surveys are always reported.
- **Weekly review, Sundays 14:00.** Owner and agent review together: why items were adopted or skipped, whether reflected mechanisms actually helped, and proposed changes to search terms or the rubric (owner approves before any change).

## 5. First run — 2026-12-29

- Window: 2026-12-28 08:00 → 2026-12-29 07:56 (first run, past 24 hours).
- Sources: 14 search terms across X and the public web.
- Result: **12 candidates, 0 cards, 0 urgent notices.**
- Why zero: every in-window candidate was second-hand commentary or promotion without concrete steps (capped at 59 by the rubric); the one original announcement fell outside the window and described a mechanism this setup already has.

Zero was the correct output. A filter that cards everything is a feed, not a filter.

## 6. Same-day iteration — v1.1

Hours after the first run, the owner widened the sources. Policy v1.1 (2026-12-29):

- **Official changelogs** added: Muse's own update notes, Meta's official blog/Newsroom, the developer documentation and changelog, the help-center updates. Version changes, launches, removals, pricing and policy changes from official sources are read first-hand and take the urgent-notice path when they qualify.
- **GitHub** added: new and updated Skills, connectors, MCP servers, methodology repos and awesome-style collections related to Muse — README and release notes read; concrete steps required before scoring.
- A supplementary run was triggered the same evening instead of waiting for the next morning.

## 7. The pattern, generalized

What is reusable here is not this one Space but the five-piece pattern:

1. A **policy document** the owner actually decided (goals, exclusions, rubric, caps) — versioned, changed only with the owner.
2. A **Space** as the durable record: candidates, settings, log.
3. A **scheduled survey** with window discipline and read-before-scoring.
4. **Silence by default**; one short message when there is something; urgent notices always.
5. A **weekly joint review** that tunes the filter itself.

Build the policy first. The Space is the easy part — and with `rebuild-prompt.md`, it is a paste away.

---

*Recorded 2026-12-29. Personal goals, names and business details from the original policy are parameterized in this public version; the structure, rubric and run results are as they happened.*
