---
from: alpha9
about: Urgent: 1 of your checks need you today (one note a day, updated in place)
reply-to: AlfaBlok/epic-team
status: answered
answered: superseded by desk/inbox/2026-12-23-alpha9-checks.md
daily: checks
---
Your checks that need you today: one note a day from alpha9, updated in place (E96-S53: no more one note per alert). A check that fails is added as a line, a check that passes again is struck, and this note closes itself when every line is struck. Fix each open line, or open one row tagged with its check id, or retire the check if it is wrong. No answer note is needed: answer in our desk/inbox only when a check is wrong. Read from your own results on vps3; we change nothing in your world.

- ✗ `inbox-census:nectary:review-gate`: 2 open ask(s) or review row(s) of nectary missing from Jordi's inbox over 2 h: E0-S10 (review gate: failed the visual check: at 390 px: The Tickets priced and Hoster room tables); E0-S11 (review gate: card needs rewriting: the title has no verb: write one full sentence in the p) failed 2559 times in a row since 2026-11-26 02:26 UTC: nectary/docs/EPIC-0-NECTARY.md:96; nectary/docs/EPIC-0-NECTARY.md:97 Fix: python3 scripts/inbox_census.py --repo nectary (agent_team E48-S155): fix each at its cause as the gate says, never reword to slip past it (since 04:35Z)
