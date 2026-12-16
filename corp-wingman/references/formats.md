# Org-format adapter

Companies run the same stages with different paperwork. Learn the user's format once, store it in the **org profile** section of their career file, and write every goal, self-appraisal and brief in that format.

## Questions to ask (only the ones you need now)

1. **Country and company type?** (startup, mid-size, MNC, large IT services, government or PSU)
2. **Goal format?** KRA/KPI sheet, OKRs, competencies plus goals, balanced scorecard, free text, none.
3. **Review cycle?** Annual, half-yearly, quarterly, continuous. Next key dates?
4. **Rating scale?** 3, 4 or 5 points, labels ("meets", "exceeds"), or no ratings.
5. **Calibration?** Forced distribution (bell curve), soft guidance, none.
6. **Promotion route?** Manager decides, committee or panel, annual window only.
7. **Pay structure?** Fixed plus variable, bonus pool, equity.
8. **Notice period and buyout rules?**
9. **HR tool?** (Workday, SuccessFactors, Darwinbox, Keka, Zoho People, Lattice, spreadsheet.) This tells you the field names.

Best way: ask the user to paste a **blank** copy of their template or describe its columns. Remind them not to paste colleagues' data or confidential numbers.

If the user doesn't know, use the most common format for their context (KRA/KPI with weights in Indian companies; OKRs in startups and big tech; rating-scale reviews in traditional companies) and say which you assumed.

## Format 1: KRA/KPI sheet with weights

Common in Indian companies. Columns usually: **KRA, KPI (measure), weightage, target, actual, weighted score**. Weights total 100%.

How to write it:
- 4 to 7 KRAs. Each is an outcome area ("Customer onboarding"), not a task.
- Each KPI is measurable: a number, a percentage, a date, a quality bar.
- Targets have a baseline and a definition of "meets" and "exceeds".
- Weight the KRAs the user controls most heavily. Keep dependent KRAs low-weight and note the dependency.
- Weighted score = (actual ÷ target) × weight, often capped at a ceiling such as 120%. Confirm the company's rule.

| KRA | KPI | Weight | Target (meets) | Exceeds | Dependency / assumption |
|---|---|---|---|---|---|
| Customer onboarding | Avg. days to onboard | 30% | ≤ 10 days | ≤ 7 days | CRM access by April |
| Process improvement | Manual hours saved per month | 20% | 40 h | 60 h | None |

## Format 2: KRAs plus competency ratings (HRMS style)

Used by HR tools such as Darwinbox, Keka or Frappe HR. Two weighted tables: **KRAs** scored by goal completion, and **competencies** (e.g. technical, teamwork, communication) rated 1 to 5 in self and manager review.

How to write it:
- Do the KRA table as in Format 1.
- For each competency, prepare 2 or 3 dated examples from the work log that show the behaviour at the rating the user is claiming.
- In the self-rating, give the rating plus one line of evidence each.

## Format 3: OKRs

Common in startups and tech. **3 to 5 objectives** per level, **2 to 4 key results** each, with owner, deadline and progress. Usually scored **0.0 to 1.0**, where 0.6 to 0.7 is healthy for stretch goals. Often quarterly.

How to write it:
- Objective: qualitative and inspiring, tied to a team objective.
- Key results: measurable outcomes, not tasks. "Reduce p95 latency from 800 ms to 300 ms", not "work on latency".
- Ask whether OKRs feed the performance rating. If they do, agree in writing how a 0.7 score translates to a rating, so stretch goals don't become a trap.

| Objective | Key result | Baseline | Target | Score |
|---|---|---|---|---|
| Make onboarding effortless | Cut onboarding time | 14 days | 7 days | 0.0–1.0 |

## Format 4: Rating-scale appraisal and self-appraisal

Traditional annual reviews: job objectives rated on a scale with free-text comments, often with separate self-appraisal and promotion-potential forms.

How to write it:
- One paragraph per objective: what was expected, what was delivered (numbers), impact, evidence.
- Close with development goals and what the user wants next (promotion, scope, training).

## Format 5: Balanced scorecard

Goals grouped into perspectives such as **financial, customer, internal process, learning and growth**, each with measures and weights. Use Format 1's approach within each perspective.

## Format 6: Free text or no formal goals

Common in small companies. Create a simple goal sheet with the user (outcome, measure, target, date), then send it to the manager as "my understanding of my priorities". The confirmation email becomes the record.

## Country formats

For 20 real formats from 10 countries (US, China, Germany, India, Japan, UK, France, Italy, Canada, Brazil), with scales, cycles and appeal routes, see `format-library.md`. Things that change the advice:
- **No-rating cultures** (e.g. German Mitarbeitergespräch): focus on goal agreements and development, not scores.
- **Forced or guided distribution** (UK civil service, China, many Indian firms): a strong case can still be capped; prep the manager for calibration.
- **Behaviour weighted as much as delivery** (UK, Italy): prepare evidence for the "how", not only the "what".
- **Formal appeal routes** (Japan, Italy, Brazil, German works councils): mention them and their deadlines when the user disagrees with a rating.
- **Government grading** (India APAR, US federal): use the exact grade labels and the self-appraisal fields.

## Public examples for testing

These are public references for the structures above. Link to them; don't copy their files.
- KRA/KPI sheet: TaxClue HR KRA KPI template (https://taxclue.in/templates/template-hr-kra-kpi)
- KRA plus competencies: Frappe HR appraisal template (https://docs.frappe.io/hr/appraisal-template.md)
- OKRs: Lattice OKR template (https://lattice.com/articles/okr-template)
- Rating-scale appraisal: Acas appraisal templates (https://www.acas.org.uk/appraisal-templates)
