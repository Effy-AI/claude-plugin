---
name: review-form-audit
description: "Audit and rewrite performance or 360 review forms from the current form and a CSV of last cycle's answers. Use when anyone wants to improve or redesign review questions, even if they only say 'our reviews are useless'. Audits the form, not the people; it does not score or rank anyone."
---

# Review form audit

Turns a company's current review form(s) and last cycle's answers into a short report. The report shows how useful the answers were and gives a rewritten form: **Past question | New question**, one table per distinct form. It was built from a real engagement: a 300-person company, 16,500 360 answers, compared against four other companies' review exports.

The reader is usually an HR or People lead. Write for them in plain language: short sentences, numbers instead of adjectives, no jargon ("halo effect" becomes "the five scores measure one overall impression").

**This audits the form, not the people who filled it in.** Never report, calculate or compare a score for an individual reviewer or reviewee.

## 1. Collect inputs

First check what's reachable: a connected review system or HR tool (the current form templates
and last cycle's answers export), drives and wikis (form documents, the competency framework,
last cycle's summary). Say what you found in one or two lines. Then ask once, in one message, for
whatever is still missing:

1. **The current form(s).** Any format: pasted text, doc, PDF, screenshot, or an export from the review tool. Ask for the full question text, including the descriptions under each competency and the rating scale labels. Descriptions matter: long, multi-part descriptions are a main cause of weak answers.
2. **Last cycle's answers as a CSV**, bulk export, all review types in one file or one file per type. Typical columns are Cycle, Review type, Reviewer, Reviewee, Topic, Question, Answer, Score. Anonymised reviewer names are fine.
3. **Context:** headcount, which review types they run (peer, upward, self, manager), the main language people answer in, and whether managers and individual contributors get different forms.

If no CSV arrives, say that without answers you can only review the wording, then continue: skip steps 3–4 and say so in the report. If only the CSV arrives, rebuild the form from the Question/Topic columns and the Score↔Answer label pairs, and say the descriptions may be incomplete.

Self and manager forms are often pasted as filled-in examples. Extract the questions from them, and use the answers as qualitative evidence: repetition, "see above", "as I mentioned before", topics squeezed into the wrong question. Never quote a named person's answer in the report.

## 2. Inventory the question sets

- One question set per distinct form: review type × cycle, and IC vs manager variants. If two forms have identical questions, treat them as one and say which forms it covers.
- For each set, list every question in order with its full original text, its type (rating / open / choice), and its scale labels. In a CSV, labels come from the Answer value on rows that have a Score.
- Flag template issues while you're there: an "explain your rating" box with no rating above it, the same generic text repeated under N topics, or one question appearing in two sections.
- Count questions per form. Over 15 is a finding by itself.

## 3. Analyse the answers

Calculate the statistics defined in *How to calculate the statistics* at the end of this file, for
each CSV. Do it in code if code execution is available, using what is already there. The analysis
stays in this session: send the data nowhere. If code execution isn't available, say so and review
the wording only, rather than estimating. Report totals per form, never a figure for one person.

Per review type:

| Signal | What it tells you |
| --- | --- |
| forms, reviewers per reviewee, % reviewees with fewer than 3 reviewers | coverage and anonymity risk |
| rating distribution and labels | whether the scale is used or compressed (e.g. 94% at 3+) |
| same score everywhere, % | forms giving one score to every competency: competencies aren't distinguished |
| all top scores, %, and the same split by reviewer count | blanket top scores; whether they rise when the group is small (anonymity) |
| correlation between competencies | over ~0.5 means the competencies measure one overall impression (halo) |
| spread of the average per question | a spread under ~0.3 points means the ratings barely differ |
| per open question: median words, % under 10, % 30+, non-answer %, example % | depth and evidence of each question |
| low-visibility mentions, dash-only answers | reviewers rating people they barely know; form fatigue |

Then read the answers yourself. Numbers say how long answers are, not whether they help. For each open question, read 15–20 answers at random plus the richest and weakest ones, and judge:

- **Specific:** does it name a situation, project, result or behaviour?
- **Actionable:** could the person act on it next month?
- **Fatigue:** "same as above", answers copied between boxes, quality falling in later questions.
- **Answering the wrong question:** strengths written under improvements, or a motivation concern written under "skills".

The "example %" signal is a keyword heuristic (numbers, months, "project", "for example"). Use it to compare questions, not as a precise rate.

### Reference ranges

From five companies' review exports (anonymised, about 37,000 answers, 2025–2026). Use them as a guide and say so in the report; roles, languages and company size differ.

| Signal | Weak | Typical | Strong |
| --- | --- | --- | --- |
| Peer/upward open answers, median words | ≤15 | 20–35 | 60+ (with an example-based question) |
| Peer/upward non-answers | 30–40% | 10–25% | under 5% |
| Self-review open answers, median words | ~20 | 50–100 | 130+ |
| Forms with one score for all competencies | 25–35% | 10–25% | under 10% |
| Forms with top score on everything (peer) | 7%+ | 3–6% | under 3% |
| Same, upward | 25%+ | 10–12% | under 8% |

The question wording drives most of the difference:

- "How did this person impact your own or your team's performance? Give 1–2 examples." → median 70 words, 96% substantive.
- "What's an area you'd like to see this person improve?" → median 9 words.
- "What challenges did you face, and how did you address them?" (self) → median ~150.
- "Looking back at the expectations set last review: to what extent were they delivered?" (manager) → ~175.

### Interpretation rules (learned the hard way)

- **Test the anonymity explanation before you write it.** Compare all-top rates by reviewer-count band. In the source case, upward all-top forms were twice the peer rate, which fits anonymity. But peer all-top barely moved between 2 and 10 reviewers, so there the scale label was the cause, not anonymity. Write each cause only where the data supports it.
- **Get the denominators right.** Forms each person *received* is not forms each reviewer *wrote*. Usually each reviewer writes about 1 form; fatigue then comes from boxes per form, not forms per reviewer.
- **Recompute every benchmark you quote** from the files. Do not use a remembered number, and do not average away the weakest company without saying so.
- **Language affects word counts.** Lithuanian, Finnish and other agglutinative languages use fewer words for the same content. If 30%+ of answers are in another language, mention it, and suggest showing questions in both languages.
- **A low non-answer rate with short answers** is a depth problem, not an engagement problem. Say which one it is.
- If the user says a number ("80 forms are all top performer"), check it against the data, confirm or correct it, and give the exact figure.

## 4. Show the statistics to the user

Before rewriting anything, share a compact summary in chat so they can react:

- per form: question | median words | 30+ words | non-answers;
- rating signals: scale use, same-score forms, all-top forms (and the split by group size);
- 3–5 "what this means" lines in plain words.

Ask nothing unless a choice is genuinely theirs. If they're unattended, continue.

## 5. Diagnose the wording

Check every current question against these patterns. Each one is a reason to rewrite.

| Pattern | Why it hurts | Fix |
| --- | --- | --- |
| One rating covers 4–6 behaviours in a 60–80 word description | reviewers can't tell what they're rating, so they give one score to everything | one observable behaviour per item, one sentence |
| Peers rate on performance labels (Meets / Exceeds / Top Performer) | only the manager knows the role's expectations; peers pick the middle or the top | frequency scale: Rarely · Sometimes · Consistently · Almost always · Role model · Can't assess |
| No "Can't assess" | people rate colleagues they barely know ("we rarely work together") | add it to every peer/upward rating |
| "Explain your rating" after every rating | the most boxes for the least content; "see above", dashes | one example box: "Pick the rating you feel strongest about and describe a situation that shows it" |
| "What are their strengths? / Where could they improve?" | gets general praise and "nothing" | ask for a real situation (Impact) and one change (start / stop / do differently) |
| Self form: does well / improve / skills / growth goals all overlap | people repeat themselves | merge into distinct questions: results, what went wrong, next year, direction |
| No anchor to the period's goals | ratings float free of what was agreed | "How would you rate your performance against the goals set for this period? What drove that result?" |
| No place for misses, motivation or workload | managers bury concerns in the wrong box | explicit "what went wrong"; manager-only motivation/support question |
| Engagement items in a performance review ("How well does the company value me?", fixed choice) | one click, no reason, nobody follows up | move to the engagement survey, or replace with an open blockers question |
| Overall rating defined differently on self and manager forms, or calculated by hand | inconsistent and circular | one formula written on the form (e.g. 50% competencies / 30% goals / 20% 360), set by the company; no self overall rating |
| Goal/OKR % turned into bucket ratings | cliffs (68% = 3, 70% = 4) | rate performance against goals on the expectations scale and comment on what was missed |
| One form for every role | the manager has to average strong and weak areas into one score | per-area rating ("main areas of the role"), or IC vs manager variants |
| Upward results shown with 1–2 reviewers | not anonymous, so scores inflate | minimum 3 reviewers before results show |

## 6. Rewrite

Principles:

- **Max 15 questions per form.** Aim for 8–10 per peer/upward form (about 10 minutes). If you offer a bank for self/manager, give up to 20 to choose from and say "pick 8–10".
- **Keep the competency names where you can** so results compare year over year. Say so when a change breaks the trend (e.g. replacing Interpersonal with Trust on the upward form).
- **Scales:** frequency scale + Can't assess for peer and upward. Expectations scale (Below / Meets / Exceeds expectations) for ratings that exist only in self and manager reviews. Note that a 3-point scale pushes everyone to "Meets"; offer "Far exceeds" if they need to separate strong performers.
- **Align wording across forms.** IC self-review items 1–5 use the exact peer-form wording in first person; manager self-review items 1–5 use the upward-form wording. That lets the person compare their view with how others see them. The manager review asks the same questions about the employee as the self-review, in the same order.
- **Every rating asks for one example. Every open question asks for a real situation.**
- **Put sensitive items in manager-only fields** (attrition risk, motivation concerns), so they aren't written where the employee reads them.
- Suggest platform features (AI follow-up questions, reviewer minimums) only as "if your tool supports it".

Proven question library (adapt the wording to the company's terms):

**Peer (IC):** Analytical thinking: breaks down complex problems and reaches a clear conclusion without unnecessary delay · Communication: tells me about delays and changes that affect my work before I have to ask · Working relationships: when we disagree, the conversation stays respectful and useful · Reliability: delivers what they promise on time, or warns early when that will change · Expertise: I would go to them for advice in their area · Example (one box) · Impact: describe one time this year this person made a real difference to your work or team; what did they do? · One change: the one thing they could start, stop or do differently that would help you most.

**Upward:** Decisions: makes sound decisions on complex problems and explains why · Priorities: makes priorities clear, especially when they change · Feedback: gives me feedback specific enough to act on · Planning: plans the team's work so deadlines are realistic and met · Trust: I can disagree or raise a concern without worrying about consequences · Keep (with an example) · Change: one thing that would help you do your best work · Learning (optional): what have you learned from your manager this year?

**Self/manager (IC | manager variant):** Performance against goals · Main areas of the role | People leadership · Results (2–3, what you did, what changed) | Team results and your part · What went wrong and what you'd do differently · Impact on others | Growing people · One change you expect colleagues to ask for | Change you expect your team to ask for · Feedback taken from last cycle | Keep · Ownership: a problem solved unasked | Hard conversations · Ways of working (process, tool, AI) | Hiring and onboarding · Collaboration with other teams · Next year: 1–2 skills and support needed · Direction in 1–2 years · Blockers · Manager-only: Motivation | People risks.

## 7. Output

Default to a shareable document (a Docs-type artifact if available, otherwise a well-formatted .md or .docx), exportable to PDF. Structure:

1. **Summary:** 3–4 lines on what's wrong and the 3 changes.
2. **What the last cycle's data shows:** numbered findings, each with its number and plain meaning (blanket top scores, same-score forms, answer length vs reference ranges, the question-level table), then "What this means" bullets. Skip this section if no CSV was provided.
3. **Peer and upward: new questions.** Why the scale changes (short), other changes as bullets, then one table per form.
4. **Self and manager: new questions.** What to fix (bullets with evidence), then the table(s).
5. **Next steps:** 3–4 numbered actions, including how to check next cycle (longer answers, fewer non-answers, fewer same-score forms).
6. One-line note that comparisons use anonymised data from other companies.

**The core table, one per distinct form:**

| Past question (cycle) | New question |
| --- | --- |
| **Rating scale:** the old labels | **Rating scale:** the new labels |
| **Analytical thinking (rating):** the full original description, verbatim | **Analytical thinking:** one-sentence behaviour |
| **Rating explanation (asked 5 times):** full original text | **Example (one box):** … |
| — | **New item:** … (a dash means newly added) |
| **Old item:** full text | Removed. Reason, and where its content went. |

Rules for the table: keep the past text verbatim with its descriptions, so the reader sees the contrast. Account for every past question (rewritten, merged or removed). Put the scale row first. Bold the label at the start of each new question.

For self and manager banks with IC and manager variants, a two-column **Individual contributors | People managers** table with numbered rows works better. Put the shared (peer/upward-aligned) items first, add a "Scales" row at the top, and tag manager-only items.

If forms differ by review type, IC vs manager, or cycle, produce one table per distinct question set. Don't make one for duplicates.

## 8. Before you hand it over

- Recalculate or spot-check every number in the report.
- Count questions in each new form (≤15) and check every past question is accounted for.
- No names of individual employees, reviewers or quoted people. Other companies appear only as anonymised references, never by name.
- Plain language: the summary is under 80 words and nothing needs an HR-research vocabulary to read.
- In the chat reply, list anything the user should decide or verify: trend-breaking changes, the 3-point-scale trade-off, features their tool may not have, benchmark caveats.

The weakest answers and the low-visibility ones can contain employee names. Use them to understand patterns; don't paste them into the report.

## How to calculate the statistics

Follow these definitions exactly, so results compare from one cycle to the next.

**Columns.** Match the export's headers to these fields: cycle (Cycle, Review cycle, Campaign) ·
review type (Review type, Relationship, Reviewer type, Form) · reviewer (Reviewer, Author) ·
reviewee (Reviewee, Employee, Subject) · topic (Topic, Competency, Section) · question (Question,
Prompt) · answer (Answer, Response, Text answer, Comment) · score (Score, Rating, Numeric answer).
Say which columns you matched. Without a review type column, treat everything as one type.

**Units**

- A **form** is one reviewer, one reviewee, one review type, one cycle.
- A **rating** is a row with a numeric score. An **open answer** is a row without one.
- A **question** is topic plus question text. The same "explain your rating" text under two topics
  counts as two questions.

**Coverage, per review type:** number of forms, reviewees and reviewers; median reviewers per
reviewee; % of reviewees with fewer than three reviewers.

**Ratings, per review type.** The top score is the highest score that appears.

- Distribution: % of ratings at each score, with the most common label for that score.
- Same score everywhere: of forms with three or more ratings, the % where every score is equal.
- All top scores: of the same forms, the % where every score is the top score. Repeat it by how
  many reviewers the reviewee had: 1–2, 3–4, 5 or more.
- Average score per question, for the 15 questions with the most ratings.
- Correlation between competencies: with three or more rated questions, one row per form and one
  column per question, average the correlation across every pair of questions.

**Open answers, per question and per review type:** number of answers; median and mean words; %
under 10 words; % with 30 or more; % non-answers; % with an example.

- **Non-answer:** fewer than four words, or starts with a dash, n/a, no, none, nothing, not
  really, not sure or all good, or contains "nothing to add", "no comment", "can't think", "see
  above" or "as mentioned". Include the same phrases in the language people answered in, for
  example nėra, neturiu, nieko, нічого, немає, ничего, нет.
- **Has an example:** contains a number, a month or quarter, "for example", "for instance", "such
  as", "when she / he / they / we / I", "last month / quarter / year", or words such as project,
  client, customer, meeting, launch, deadline.
- **Low-visibility mention:** "don't work closely", "rarely work together", "limited interaction",
  "haven't worked", "not enough context", "hard to say", "can't assess" and similar. Count them.
- **Dash-only answers:** count them.

**Samples to read:** three answers of 50 or more words that have an example, the ten most common
non-answers, and three low-visibility answers.
