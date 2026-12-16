# Employee journey map: every stage and edge case

*By Abhishek · 16 December 2026*

## How to read this map

An employee's career inside one company runs through 9 stages, from the offer to life after exit and onto the next offer. Each stage is a set of conversations where the employee either has evidence and a clear ask, or doesn't. CorpWingman, the AI wingman this map is built for, makes sure they always do.

Every stage below is described through the same five questions, so CorpWingman can treat them the same way:

| Lens | What it answers |
| --- | --- |
| Conversations | Which meetings or calls happen in this stage |
| Who's in the room | Manager, skip-level, HR, recruiter, peers, cross-functional partners, leadership |
| What's at stake | Money, scope, title, reputation, workload, job security |
| Prepare before | Documents, numbers, evidence, answers to likely pushback, your walk-away point |
| Record after | What must be written down and confirmed by email or in a tool, so it can't be rewritten later |

Edge cases are listed under each stage. Situations that can happen at any time, such as a manager change or a layoff, have their own section.

## The journey at a glance

```mermaid
flowchart LR
    S0["0. Offer and compensation"] --> S1["1. Onboarding, first 90 days"]
    S1 --> S2["2. Goal setting: KRAs and KPIs"]
    S2 --> S3["3. Day-to-day work"]
    S3 --> S4["4. Mid-year check-in"]
    S4 --> S5["5. Appraisal, rating and pay"]
    S5 -->|next cycle| S2
    S5 --> S6["6. Promotion case"]
    S6 -->|new level, new goals| S2
    S5 --> S7["7. Role change or re-org"]
    S7 -->|goal reset| S2
    S5 --> S8["8. Resignation, retention and exit"]
    S8 -->|counter-offer accepted| S2
    S8 -->|next job| S0
    style S2 fill:#fde68a,stroke:#b45309
```

Stages 2 to 5 repeat every review cycle, so goal setting (highlighted) shapes everything after it. Promotion and role changes lead back into a new goal-setting round, and a counter-offer you accept puts you back in the cycle with new terms.

## The 9 stages in detail

### Stage 0. Offer and compensation

- **Conversations:** recruiter screen, salary expectation call, offer discussion, counter-offer, joining date.
- **Who's in the room:** recruiter, hiring manager, HR or compensation team, sometimes the skip-level.
- **What's at stake:** base pay sets every future hike, so this is the cheapest moment to negotiate. Also title, level, joining bonus, notice buyout, remote terms, start date.
- **Prepare before:** market range for the role and city, your current CTC split (fixed, variable, ESOPs, benefits), competing offers, your walk-away number, the exact scope of the role, the level and band.
- **Record after:** the written offer with the CTC breakdown, level, reporting line, location and work mode. Any verbal promise ("we'll revise after 6 months") goes into an email reply asking them to confirm it.
- **Edge cases:**
  - Asked for current salary or payslips and pressed to match it instead of the role's band.
  - Variable pay shown inside CTC, but tied to company or team targets you don't control.
  - Joining bonus with a clawback if you leave within 12 months; service bond or training bond.
  - Title or level lower than discussed, or "we'll fix the level after joining".
  - Offer revoked or joining date pushed after you've resigned elsewhere.
  - Notice period buyout promised verbally but not in the offer.
  - Role described in interviews differs from the job description in the offer.
  - ESOPs with unclear vesting, cliff, or exercise terms.
  - Background verification finds a gap or mismatch you must explain.

### Stage 1. Onboarding and the first 90 days

- **Conversations:** first 1:1 with manager, HR induction, meetings with key peers and cross-functional partners, first skip-level meet.
- **Who's in the room:** manager, HR, buddy, peers, skip-level.
- **What's at stake:** first impressions, the unwritten definition of your role, which work lands on you by default.
- **Prepare before:** questions on what success looks like at 30, 60 and 90 days, who your key stakeholders are, how performance is measured here, the review calendar.
- **Record after:** joining documents (offer, appointment letter, policies signed), the 30-60-90 expectations in a follow-up email, a first stakeholder map, the start of your work log.
- **Edge cases:**
  - Probation period with no written criteria for confirmation.
  - Manager who hired you leaves in the first month.
  - Role on paper differs from the work you're actually given.
  - Previous person's backlog or failed project handed to you.
  - No laptop, access or onboarding for weeks, which later shows as "slow start".
  - Pressure to sign policies (IP, non-compete, moonlighting) without time to read them.
  - Probation extended without a clear reason.

### Stage 2. Goal setting: KRAs and KPIs

- **Conversations:** goal-setting meeting with manager, calibration with team goals, sometimes a review by the skip-level or HR.
- **Who's in the room:** manager, skip-level, HR business partner, partners whose work your goals depend on.
- **What's at stake:** this sheet decides your rating, bonus and promotion a year from now. Vague goals let anyone move the goalposts.
- **Prepare before:** the company's goal format (KRA/KPI, OKR, balanced scorecard), team and org goals, last year's sheet, a draft of your own goals with clear metrics, targets and weights, the dependencies you don't control.
- **Record after:** the final signed-off goal sheet in the company system, plus an email summary of anything agreed verbally: weights, what counts as "meets" vs "exceeds", dependencies and assumptions.
- **Edge cases:**
  - Goals copied from a team template that don't match your real work.
  - Targets set too high ("stretch") with no extra resources.
  - Metrics that depend on another team's delivery.
  - Goals given late in the cycle, or never formally set.
  - Joining mid-cycle, so goals cover only part of the year.
  - Goals that are only activities ("support the team") with no measurable outcome.
  - Manager refuses to put a verbal promise ("lead this project") on the sheet.
  - Two managers (matrix role) with conflicting goals.

### Stage 3. Day-to-day work and alignment

- **Conversations:** weekly 1:1s, stand-ups, project kick-offs, requests from other teams, escalations.
- **Who's in the room:** manager, peers, cross-functional partners, stakeholders from other teams.
- **What's at stake:** scope, workload, visibility, who gets credit, whether your goals stay achievable.
- **Prepare before:** your current priorities against your goals, the cost of each new ask (what drops if you take it), status of work and blockers.
- **Record after:** weekly work log entries (what you did, the impact, who saw it), decisions and changes of priority confirmed by email or in the tracker, praise and thank-you messages saved.
- **Edge cases:**
  - Scope creep: new work added without dropping anything or updating goals.
  - A peer or manager presenting your work as theirs.
  - Being kept out of meetings or email threads where decisions about your work are made.
  - Being asked to cover for a colleague long-term without recognition.
  - Conflicting requests from two senior people.
  - Verbal instructions later denied ("I never asked for that").
  - Working hours and weekend work becoming the norm.

### Stage 4. Mid-year or quarterly check-in

- **Conversations:** formal mid-year review, quarterly goal check, self-assessment.
- **Who's in the room:** manager, sometimes HR.
- **What's at stake:** the chance to correct course and reset goals before the final rating is formed.
- **Prepare before:** progress against each goal with evidence, changes since goals were set, what you need to finish the year well, feedback you want.
- **Record after:** updated goals if scope changed, feedback received, agreed actions, all in the system and in an email.
- **Edge cases:**
  - Mid-year review skipped, then negative feedback appears only at year end.
  - Goals changed but the sheet in the system never updated.
  - Vague feedback with no examples ("needs more ownership").
  - First signs of a performance plan.

### Stage 5. Annual appraisal, rating and pay revision

- **Conversations:** self-appraisal, manager assessment, calibration (which you don't attend), rating discussion, increment letter.
- **Who's in the room:** manager, skip-level and HR in calibration, then manager and sometimes HR with you.
- **What's at stake:** rating, hike, bonus, promotion eligibility, how you're seen for the next year.
- **Prepare before:** self-appraisal written from the work log against each goal, numbers and outcomes, peer and stakeholder feedback, your view of the rating you earned, market pay data.
- **Record after:** the final rating, the reasons given, the hike and bonus letter, any commitments for next year ("you'll be considered for promotion in the next cycle") confirmed in email.
- **Edge cases:**
  - Forced distribution or bell curve: a rating cut because of quota, not performance.
  - Rating changed after calibration with no explanation.
  - Feedback in the review that was never raised during the year.
  - Manager changed during the year and the new one doesn't know your work.
  - Hike below inflation or below the band, or a pay freeze.
  - Bonus cut because of company results despite a strong rating.
  - Disagreeing with the rating: whether and how to escalate or appeal.
  - Long leave (parental, medical) during the year affecting the rating.

### Stage 6. Promotion case

- **Conversations:** career discussion with manager, nomination, promotion panel or committee, skip-level sponsor talks.
- **Who's in the room:** manager, skip-level, promotion committee, HR, sponsors from other teams.
- **What's at stake:** title, level, pay band, scope, and whether you need to leave to grow.
- **Prepare before:** the company's level criteria, evidence that you already work at the next level, a sponsor, a timeline with your manager, a list of gaps and how you'll close them.
- **Record after:** the promotion criteria agreed with your manager, the timeline, the gaps and the plan, all in writing. Revisit this every quarter.
- **Edge cases:**
  - "Not this cycle" every cycle, with the goalposts moving each time.
  - Promotion with a new title but no pay rise.
  - Doing the next-level job for over a year without the title.
  - Promotion budget frozen or quota full.
  - Someone with less impact promoted ahead of you.
  - Promotion tied to moving teams or locations.

### Stage 7. Role change: transfer, new manager, re-org

- **Conversations:** internal job posting, talks with the new manager, handover, goal reset.
- **Who's in the room:** current manager, new manager, HR, both skip-levels.
- **What's at stake:** your track record carrying over, your rating for a split year, your pay band in the new role.
- **Prepare before:** a handover document, your work log summary, the new role's level and band, how the year's rating will be split.
- **Record after:** the handover, the new goals, the agreement on how the split year will be rated.
- **Edge cases:**
  - Current manager blocking an internal move.
  - Moved to a new team without your input.
  - Rating for the split year falling between two managers, owned by neither.
  - Lateral move that resets your promotion clock.

### Stage 8. Resignation, retention and exit

- **Conversations:** resignation conversation, counter-offer or retention talk, skip-level or HR retention call, exit interview, handover, full and final settlement.
- **Who's in the room:** manager, skip-level, HR, sometimes leadership.
- **What's at stake:** a counter-offer you may want, a clean exit, your relieving letter, references, unpaid dues, relationships for later.
- **Prepare before:** your reasons, your decision on whether you'd stay and for what, the notice period and buyout terms, leave balance, bonus and ESOP timing, a handover plan, what to say and not say in the exit interview.
- **Record after:** resignation email and acceptance, last working day, the counter-offer in writing if you take it, handover sign-off, relieving and experience letters, full and final settlement, PF transfer, gratuity where due.
- **Edge cases:**
  - Counter-offer that's verbal only, or that is never delivered after you stay.
  - Pressure to serve the full notice period, or a buyout refused.
  - Relieving letter or full and final settlement delayed or withheld.
  - Leave balance not paid or adjusted against notice.
  - Bonus or ESOP vesting date falling just after your last day.
  - Being told to resign instead of being let go.
  - Exit interview used against you, or feedback ignored.
  - Background verification by the next employer and how your exit is described.
  - Asked to return later (boomerang hire) and what to keep on file for it.

## Situations that can happen at any stage

These break the normal flow. Each needs its own prep and a stronger written record than usual.

| Situation | Who you speak with | Prepare | Record |
| --- | --- | --- | --- |
| New manager | New manager, skip-level | One-page summary of your goals, progress, and promises made by the old manager | Email confirming the new manager has your goals and agreements |
| Re-org or team merge | Manager, skip-level, HR | Where your goals and role land; what changes in scope and level | Your new reporting line, goals and level in writing |
| Performance improvement plan (PIP) | Manager, HR | Your work log, your side of each concern, whether the targets are realistic | Every PIP target, the deadline, the support promised, and your written responses |
| Layoff or role elimination | HR, manager | Severance terms, notice pay, leave encashment, ESOPs, insurance, references | The separation letter and settlement terms before you sign anything |
| Work pushed onto you by peers or your boss ("can you just help with this") | The person asking first, then your manager to set priorities | Whether it's in your goals; the hours it takes; what drops if you say yes; a polite way to say no or "yes, if" | Every request logged with who asked, when, and the time spent; a short email confirming you're doing it and for whom; repeated asks raised with your manager to be added to your goals or handed back |
| Favours that turn into stolen credit | Your manager in 1:1, then the person who took credit | Dated proof that the work was yours: messages, files, commits, the original request | Your name on the deliverable; a recap email to the stakeholders when you hand it over; an entry in your work log |
| Credit taken or work misrepresented | Manager first, then skip-level if needed | Dated evidence from your work log, emails and commits | A calm, factual follow-up email after the talk |
| Conflict with a peer or manager | The person, then manager or skip-level, then HR | Specific incidents with dates, their impact on the work, what you want to change | Meeting notes and agreed actions sent by email |
| Harassment, discrimination or retaliation | HR, the internal committee (in India, the POSH internal committee), or an ethics line | Dates, witnesses, messages; your company's policy | Your written complaint and every response. This needs legal or professional advice, not just a prep brief |
| Burnout or health leave | Manager, HR | Your leave rights under policy, what to hand over, what you need on return | Leave approval, handover and return plan |
| Pay gap or equity concern | Manager, HR | Market data, internal band if known, your impact evidence | The request and the response |
| Pressure to resign | HR, manager | Your rights, the difference between resigning and termination for dues and references | Nothing signed without reading; all pressure documented with dates |
| Toxic or political team | Skip-level, mentor, HR | Facts, not feelings; which outcomes are at risk | A private dated log of incidents |

## Saying no, or "yes, if", to out-of-scope work

Every out-of-scope request gets one of three answers, and every answer leaves a written trace. The goal is to protect your goals and your credit without making the requester feel refused.

**Step 1. Check the request against your goals.** Is it in your KRAs? Who asked, and do they have the authority to assign you work? How many hours will it take, and what will slip?

**Step 2. Pick the answer.**

| Answer | When to use it | What to say |
| --- | --- | --- |
| Yes | It's in your goals or clearly part of your role | "Sure, I'll have it by Thursday." |
| Yes, if | Off scope, but worth doing for growth, the team or the relationship | "Happy to help. It's outside my current goals, so let me check with \[manager\] what moves to make room, and I'll confirm by tomorrow." |
| Not now | Useful, but it clashes with priorities | "I can't take it this week without missing \[deliverable\]. I can look at it from the 20th, or \[name\] may be able to help sooner." |
| No, redirect | Not your role, or someone is offloading their own work | "This sits with \[team or role\]. I'd suggest checking with them. I'm glad to share the context I have." |

When the request comes from your boss, don't say no. Ask them to choose: "Sure. That means \[X\] moves to next week. Is that the right trade-off?" That turns the request into a priority decision they own.

**Step 3. Get clearance before you start.** For any off-scope "yes", get your manager's agreement in writing that it's OK to spend time on it, and agree how it will count: added to your goals, noted for your review, or a one-off favour.

**Step 4. Confirm it in writing.** A short, friendly email or chat message, so it reads as being organised, not defensive:

```markdown
Hi [name], happy to take this on. Just confirming so we're aligned:
- Task: [one line]
- Requested by: [name], approved by: [manager]
- Deadline: [date]
- This moves [other work] to [new date]
I'll share it with you and [stakeholders] when it's done.
```

**Step 5. Close the loop and claim the credit.** When you deliver, send it with your name on it to the requester and copy your manager. Add it to your work log with the hours spent, and tag it as off-scope so it shows up at review time.

CorpWingman does this for you. It checks a request against your goal sheet, suggests which answer fits, drafts the reply and the confirmation email in your tone, and logs the task in your career file.

## Reality check: when a win isn't possible yet

CorpWingman helps employees win conversations, but it doesn't pretend every conversation can be won today. When an ask can't succeed, it says so kindly and turns the ask into a plan, so the next attempt is a win.

**Signs the skill looks for:**

- The ask goes beyond what the other side can decide (a pay rise above the band, a promotion outside the cycle, a budget that's frozen).
- The evidence doesn't yet support the ask (strong effort, but no measurable result against the goals).
- The timing is wrong (just after calibration, during a re-org or layoffs, while a new manager is settling in).
- The other side holds the stronger hand (policy, a peer with a sponsor, a decision already made higher up).
- The ask could hurt the employee (an ultimatum without another offer, an escalation that burns a key relationship).

**How CorpWingman responds, in three steps:**

1. **Flag it.** Say clearly, early in the reply, that this conversation is unlikely to go the way they hope right now.
2. **Explain why, with empathy.** Acknowledge the frustration first. Then give the specific reasons: what the other side controls, what's missing from the evidence, or why the timing works against them. Never blame the employee.
3. **Give a roadmap to the win.** Ask what timeframe they have. If they don't know, suggest a realistic one. Then lay out what to do, by when, and when to come back to the same conversation:
   - What to build: the results, evidence or skills that close the gap.
   - Who to win over: a sponsor, the skip-level, a key peer.
   - What to get in writing now: for example, "What would I need to show by June to be considered?"
   - The circle-back date, with a prep brief scheduled ahead of it.
   - A smaller win to ask for today, if one exists (a title review date, a project with visibility, a one-time bonus).

**Example.** An employee wants a promotion 3 months after the last cycle closed, and the company only promotes once a year.

> I can see why you want this now. You've been doing work above your level for a while. Right now, though, the promotion window has closed and your manager can't promote outside it, so pushing today is likely to get a polite no. Here's a plan for the next cycle in 9 months: agree the next-level criteria with your manager in writing this month, take the lead on one project that shows those criteria, review progress with your manager every quarter, and ask your skip-level to sponsor you before nominations open. Then we'll prepare that conversation together. Is 9 months your timeframe, or are you weighing other options too?

The roadmap goes into the career file, so the skill can check in on it and bring it back before the circle-back date.

## Ongoing documentation: what CorpWingman keeps

CorpWingman is only as good as the record behind it. It keeps one private "career file" per employee per company, grown a little at a time, so every prep brief can pull evidence from it.

| File | What goes in | When it's updated | Used for |
| --- | --- | --- | --- |
| Org profile | Review cycle dates, goal format (KRA/KPI, OKR), rating scale, levels and criteria, policies | Once at joining, then when the company changes it | Writing everything in the company's own format |
| People map | Manager, skip-level, HR partner, key peers; what each cares about; how they like to communicate | At joining, and on any change | Tailoring each conversation to the person |
| Agreements log | Every offer term, goal, promise and decision, with date, who said it, and where it's confirmed | After every important conversation | Proving what was agreed when someone forgets or changes it |
| Goal sheet | The current KRAs and KPIs, weights, targets, and every change to them | At goal setting and each check-in | Keeping goals in step with the real work |
| Work log (brag doc) | Weekly: what you did, the result, which goal it serves, who saw it, praise received | Weekly, in 5 minutes | Self-appraisals, promotion cases, credit disputes |
| Feedback log | Feedback given to you, with date and source; what you did about it | When received | Showing growth; countering surprise feedback at review time |
| Incident log | Private, dated, factual notes on conflicts, pressure or unfair treatment | When something happens | Escalations, PIPs, exits |
| Conversation briefs | The prep brief before each meeting and the summary after | Before and after each meeting | Consistency across meetings; the follow-up email |

**The loop for every conversation:**

1. **Before:** the skill reads the career file and writes a prep brief: goal of the meeting, your ask, your evidence, likely pushback and answers, your fallback, the walk-away point.
2. **After:** you tell the skill what happened in a few lines. It updates the files and drafts the follow-up email that records what was agreed.
3. **Weekly:** a 5-minute work log check-in, linked to your goals, so the evidence is ready long before review time.

Privacy rule: the career file stays with the employee. It should hold your own notes, not confidential company documents.

## How companies differ

The stages are the same everywhere, but the details change. The skill asks for these once and fills the org profile.

| What varies | Common versions |
| --- | --- |
| Goal format | KRA/KPI sheet, OKRs, balanced scorecard, free-text goals |
| Review cycle | Annual, half-yearly, quarterly, continuous feedback |
| Rating scale | 3, 4 or 5 points; labels such as "meets" or "exceeds"; no ratings at all |
| Calibration | Forced distribution (bell curve), soft guidance, none |
| Promotion route | Manager decides, committee or panel, annual window only |
| Pay | Fixed plus variable, bonus pool, ESOPs or RSUs |
| Notice period | 30 to 90 days is common in India, often shorter elsewhere; buyout allowed or not |
| Tools | Workday, SuccessFactors, Darwinbox, Keka, Zoho People, Lattice, spreadsheets |
| Company type | Startup (informal, fast), mid-size, MNC or large Indian IT services (formal, process-heavy), government or PSU |

Laws on notice, gratuity, non-competes and workplace complaints differ by country, so the skill should point to local rules or advice rather than give legal answers.
