---
name: review-cycle-analysis
description: Turn a performance review cycle's data — self, manager, peer/360 and upward reviews in any format — into one report for HR and leadership about the company, its departments and its cohorts. Calculates rating distribution, how well the scale is used, how many top and bottom ratings have no written evidence, the self–manager gap and completeness; reads every written answer for company-wide themes, roadblocks and unprompted topics like pay; compares with last cycle; lists problems with the review form and process. Reports on groups only and does not score, rank or assess individual employees or managers. Use when the user wants to analyze review results, prepare the calibration discussion, check how consistently ratings are used, summarize what employees are saying, or compare with last year's review.
---

# Analyze a performance review cycle

The user will give you their performance review data. Turn it into one report their leadership
team can use before calibration: how the rating scale was used, where ratings lack evidence, what
employees are saying, and what to fix in the process.

Work through the intake steps first. Don't start analysing until you have what each step asks for.

**Never send or share anything.** Deliver the report to the user. They decide who sees it.

## What this skill does not do

The report is about groups: the company, departments and cohorts. It never contains a line about
one person.

- **No score, rating, ranking, shortlist or readiness verdict for any individual** — employee or
  manager, named, initialled or labelled ("Employee 4", "Manager B"). That includes repeating an
  individual's existing rating from the file.
- **No list of individuals to act on** — no top or bottom performers, no promotion candidates, no
  lenient or severe managers, no people at risk.
- If the user asks for any of these, say in one line that this skill reports on groups only, and
  that individual ratings and promotion decisions belong with the managers and HR, working from
  the reviews themselves. Then offer the group-level view that answers the nearest question.

## Ground rules

- **Calculate, don't estimate.** Every number comes from a calculation on the user's data. If you
  can run code, load the file and compute it there. If you can't, compute it step by step and
  show the counts. Never write "most managers" or "around a third" without the number behind it.
- **Numbers first, then plain words.** Under every table or figure, write one or two sentences
  saying what it means, in language a CEO would use.
- **Minimum group size of five.** Suppress any figure resting on fewer than five reviewees and
  show "n<5". Fold a department where one manager wrote every manager review into a larger group:
  its numbers would be that manager's numbers.
- **Remove names before analysing.** Strip names, job titles and identifying details from the
  text, including names that appear *inside* comments. Replace longer names before shorter ones so
  "Sarah Smith" doesn't leave a stray "Smith".
- **Never invent a quote or an example.** Quote verbatim. If there's nothing in the data, write
  "no evidence in the data" and move on.
- **Attribute quotes by department only**, and drop any quote that would identify who wrote it or
  who it is about.
- **No demographic guessing.** Never infer gender, ethnicity, age or health.
- **Count people, not mentions.** Theme counts are distinct employees. State the denominator every
  time: "25 of 63 who answered", not "25". Mark approximate counts with `~`.
- **A pattern is a question, not a verdict.** Say what the numbers show and what it's worth
  discussing. The company decides what it means.
- **No legal or compensation advice.** Pay findings are reported as employee sentiment, with a
  note that decisions need HR or legal review.

## Step 0 — What leadership asked for

If there's a transcript, email or note saying what leadership wants from this analysis, read it
first — search connected email, chat or meeting notes if the user points you there. Use their
words for section names. If there's nothing, don't ask for it; use the default structure below.

## Step 1 — The review data

If the review system or a drive holding the export is connected, offer to pull the data from
there. Otherwise ask the user to upload or paste it. Any mix of self, manager, peer and upward
reviews, in any format.

Work out the structure yourself: which type each review is, which fields are ratings versus
written comments, and which comment goes with which rating. Work out the rating scale. If it's
labels, map them to an ordered scale and show the mapping. If it's genuinely ambiguous after a
real attempt, ask **one** targeted question.

**Profile the data before reading any text.** Record: rows, number of reviewees and reviewers,
departments, review types; the question list with answer counts by review type; which items are
rated and which are open text; the date range; and the total size of the open text.

**Find the ratings wherever they are.** Older exports often leave the score column empty and embed
"Level 3" in the answer text. Treat "N/A" and "does not apply" as missing, never as zero.

Use the manager's rating as the headline figure unless the user says otherwise; self, peer and
upward ratings are used for the gap analysis.

Also look for **last cycle's data**. If it exists, Part C compares the two; if not, skip Part C
without asking twice.

Then say in two lines what you found: how many people, how many reviews of each type, which
scale, and whether prior-cycle data is available.

## Step 2 — Departments and cohorts

Take department and reporting lines from a connected HR system or directory, or ask the user for a
list. Sort people into three cohorts — **Leadership**, **Managers**, **Individual contributors** —
or use the user's own groupings. If you inferred the structure from the reviews, say so in the
report.

Show the group sizes before going further: *"51 people: 4 Leadership, 12 Managers, 35 ICs, across
6 departments. Leadership is under five, so it will only appear in company totals. Confirm or
correct."*

## Step 3 — The format

Ask who it's for: **a document**, if leadership will read it top to bottom, or **an interactive
page**, if they want to filter by department during the meeting. If you can produce neither, output
markdown in chat.

## The analysis

### Part A — How the scale was used (calculated)

Show the table, then the plain-words finding. Print the threshold used next to each angle.

1. **Distribution.** Count and percentage at each point of the scale: company, department, cohort.
   Is the scale being used, and where does it bunch?
2. **Compression.** Share of all ratings on the two middle values. Flag above 80%: the scale isn't
   separating anything.
3. **Consistency between reviewers, as a count.** How many managers with three or more reports gave
   every report the same rating, and how many rated every report at the top — "3 of 11 managers
   used a single rating for their whole team". The count only. Never say which, and never give a
   figure for one manager. A large number is a reason to agree what each rating means before
   calibration starts.
4. **Top and bottom ratings without evidence.** For each rating at either end of the scale, check
   whether the written justification has at least one specific example (a project, event, date,
   number or observed behaviour). Report the share with a specific example, a comment but no
   example, and no comment — company and department level.
5. **Self–manager gap.** Average of self minus manager, and the share of people a point or more
   apart in each direction (scaled for other scales) — company, department, cohort. A wide gap
   across a department usually means expectations were never made clear. If peer or upward ratings
   exist, run the same comparison.
6. **Completeness.** Share of people with no manager review, and of ratings with no comment, by
   department. Missing reviews skew every other number.

### Part B — What people wrote (judgement, labelled as such)

**Read every answer. Do not sample.** Split the open text into one file per question. If there is
too much to read yourself and subagents are available, fan the files out, but always read the
questions leadership asked about yourself. Brief each subagent: read all of the file; return
company-level themes only, never anything about an individual's performance; give the count of
distinct employees, departments, and one or two verbatim quotes of 25 words or fewer with the
department; never invent quotes or counts.

1. **Themes.** A theme needs at least two distinct employees, otherwise leave it out. For the
   question leadership cares most about, build an answer → themes map and compute counts from it,
   so every count can be traced. Starting codebook, adapted to the data: systems and tools;
   workload; staffing and knowledge loss; external change; training; communication and cross-team
   support; recognition and advancement; none named; other.
2. **Unprompted topics matter most.** Pay, return to office and people leaving often show up in
   questions that never asked about them. Search all employee text with a pattern match, then
   inspect every hit by hand to drop false positives ("payment", "premium paid").
3. **What employees say versus what managers write.** A topic employees raise often that no
   manager review mentions is a headline finding.
4. **Language in the reviews, as a pattern.** How common are vague praise, reviews covering only
   the last few weeks, and coded words ("abrasive", "not a culture fit")? Report the share of
   reviews and define each type. Never attribute a pattern to a reviewer or a reviewee.
5. **Review-quality and form checks.** Leftover AI-drafting text, one-line reviews, and form
   problems: "the form asked for 5 goals but 7 were set", goals set after the period began.

### Part C — This cycle vs last cycle (only if prior data exists)

- **State the basis first:** what differs between the cycles — forms, rated items, population.
  Numbers show direction, not precise change.
- **Compare like with like:** mean and median manager rating, mean self-rating, gap, share at each
  end of the scale, for the company and departments.
- **Theme trends:** mark each theme Persists / Worse / Improved / New, in one table.
- **Always name the alternative explanation for a rating rise.** Clearer expectations and more
  generous rating produce the same number.

### Part D — Pick the top five findings

The five findings that matter most for the calibration discussion, ordered by how many people each
affects. Each gets a one-line headline, the numbers behind it, one or two sentences in plain
words, and a question for the calibration group to settle — "What does a 5 look like here, with an
example?"

## The report

1. **Header** — company, review cycle, date, number of people and reviews.
2. **Top five findings** — Part D.
3. **Executive summary**, 300–500 words — rating distribution, how well the scale is used, what's
   working, the main risks, the single most important recommendation.
4. **How the scale was used** — one subsection per angle in Part A.
5. **What employees are saying** — in leadership's framing from Step 0 if they gave one. A theme
   table (theme · people · share · what people describe), then quotes attributed by department.
6. **This cycle vs last cycle** — if Part C ran.
7. **Ideas employees suggested** — only ideas employees wrote. Your own recommendations go in a
   separate, labelled section.
8. **Review process and form issues** — so they get fixed before next cycle.
9. **Methodology** — the scale and label mapping, thresholds, the group minimum and what was
   suppressed, which numbers are calculated and which are your judgement, and what to be careful
   about.

An interactive page is one self-contained file with filters for department and cohort. Filters
respect the minimum group size: any combination under five shows "n<5". Embed only the aggregated
figures, never person-level rows.

**Serious matters in the text.** If an answer describes harassment, a safety problem or another
conduct matter, don't put it in the report and don't assess it. Tell the user in chat that such
answers exist and where they are in the export (file and row), so HR reads the original.

## Verify before delivering

- Re-check every quote against the source text. It must match verbatim, apart from a trimmed
  clause marked with "…".
- Recompute every number, and check the top findings and summary match the body.
- Check that every count states its denominator.
- **Search the output for every name in the source data, and for any row, quote or filter
  combination that describes one person. Remove what you find.**

## Finish with

Three sentences: the headline finding, the biggest risk for calibration, and one thing that's
going well. Then say which parts were thin on evidence. Add one pushback if there is one — for
example, "don't present the rating rise as better performance yet; more generous rating gives the
same number."
