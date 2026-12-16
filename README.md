# CorpWingman

**Your wingman for every high-stakes work conversation, from the offer call to the exit interview.**

CorpWingman is an open-source [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that helps employees anywhere in the world:

- **Prepare** for conversations with managers, HR, recruiters and peers, with a one-page prep brief: your ask, your evidence, likely pushback and answers, a fallback and a walk-away point.
- **Adapt** to your company's own format: KRA/KPI sheets, OKRs, competency ratings, rating-scale reviews, balanced scorecards, or no formal goals at all. It includes 20 real formats from 10 countries.
- **Say no, or "yes, if",** to out-of-scope work without hurting relationships, and get credit for the extra work you do take on.
- **Keep a career file:** a private, running record of your goals, agreements, wins and feedback, so you always have evidence when it counts.
- **Stay realistic:** when an ask can't be won right now, it tells you kindly, explains who holds the upper hand, and gives you a roadmap and a date to come back to the conversation.

## The journey it covers

| # | Stage | Examples |
|---|---|---|
| 0 | Offer and compensation | Salary negotiation, joining bonus, notice buyout |
| 1 | Onboarding, first 90 days | 30-60-90 expectations, probation |
| 2 | Goal setting | KRA/KPI or OKR sign-off |
| 3 | Day-to-day work | Scope creep, stolen credit, conflicting asks |
| 4 | Mid-year check-in | Resetting goals |
| 5 | Annual appraisal and pay | Self-appraisal, rating, hike, bell curve |
| 6 | Promotion case | Level criteria, sponsors, moving goalposts |
| 7 | Role change, re-org | New manager, split-year rating |
| 8 | Resignation and exit | Counter-offers, notice, settlement |

Plus situations that can happen any time: PIPs, layoffs, conflict, harassment, burnout, pay gaps, pressure to resign.

See the full [employee journey map](docs/employee-journey-map.md) for every stage's conversations, prep, records and edge cases.

## Install

The skill is the [`corp-wingman/`](corp-wingman/) folder.

**Claude apps (claude.ai, desktop, mobile)**
1. Download [`corp-wingman.zip`](corp-wingman.zip) from this repo.
2. In Claude, open **Settings → Capabilities**, make sure Skills are on, and upload the zip.
3. Start a chat: *"I have my appraisal next week, help me prepare."*

**Claude Code**
```bash
git clone https://github.com/AbhishekBalaji0308/corp-wingman.git
cp -r corp-wingman/corp-wingman ~/.claude/skills/
```

## How to use it

1. **Start a career file.** Say *"Set up my career file."* Keep the result somewhere private (a notes app, a private doc, or a Claude Project).
2. **Before a conversation,** paste your career file and describe the meeting. You'll get a prep brief.
3. **After it,** tell CorpWingman what happened in a few lines. You'll get a follow-up email that records what was agreed, plus updates for your career file.
4. **Weekly,** spend 5 minutes on your work log, so the evidence is ready long before review time.

## Repository layout

```
corp-wingman/                 the skill
  SKILL.md                    core instructions and rules
  references/
    stages.md                 9 stages + anytime situations, edge cases, scripts
    formats.md                the org-format adapter
    format-library.md         20 public formats from 10 countries
    yes-if.md                 out-of-scope and pushed work
    reality-check.md          unwinnable asks and roadmaps
  templates/
    prep-brief.md
    career-file.md
    follow-up-emails.md
tests/scenarios.md            test prompts and pass criteria
corp-wingman.zip              ready-to-upload skill
```

## Privacy and limits

- CorpWingman doesn't connect to any company system. Your career file stays with you.
- Don't paste confidential company documents, customer data or colleagues' personal details. Your own notes are enough.
- It's conversation coaching, **not legal, financial or medical advice.** For contracts, terminations, harassment, settlements or anything involving employment law, talk to a qualified professional or your local labour authority.
- It coaches honest, documented conversations. It won't help fabricate evidence or manipulate colleagues.

## Status

Version 0.1, in testing. If you try it, we'd love to hear how it went: open an issue with the scenario (anonymised), what CorpWingman suggested, and whether the outcome was worse, the same or better than you expected.

## Contributing

New company or country formats, edge cases and translations are very welcome. Please:
- describe formats in your own words and link the source; don't copy templates that aren't openly licensed;
- never include real employee or company confidential data;
- add a test prompt to `tests/scenarios.md` for new behaviour.

## Licence

[MIT](LICENSE)
