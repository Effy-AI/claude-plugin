# Effy AI

HR skills & performance tools.

Effy AI brings practical HR skills and performance management tools into Claude. Use
specialized workflows to build career frameworks, create growth plans, prepare and analyze
performance reviews, improve review forms, prepare for 1-on-1s, document onboarding processes,
create employee handbooks, and build people analytics dashboards.

Connect your Effy workspace to work with your people data and performance management
workflows. Get structured, evidence-based insights and turn HR work into practical next steps.

The plugin has fifteen skills for people leaders and managers at companies of roughly 30 to
1,000 people. Each skill works from your company's own records — the email, calendar,
documents, meeting notes and HR tools you have connected to Claude — and asks you for what it
can't find. Nothing is invented: facts come from your data or your answers, and gaps are marked
as gaps.

## Effy AI connection

The plugin includes the [Effy AI](https://effy.ai) connector (`https://go.effy.ai/mcp`).
You sign in with your Effy account the first time a skill uses it. With Effy connected, the
skills read your employee directory, 1-on-1s, growth plans, career tracks and review reports,
and can save results back to Effy after you approve them. The connector's full set of tools,
including those that delete, share or send, is listed [below](#what-the-effy-ai-connectors-tools-can-do).

Effy is optional. If you don't sign in, every skill still runs on your other connected tools
and delivers its result as a document, spreadsheet or page.

Built by [Effy AI](https://effy.ai).

## Skills

### Onboarding and policies

| Skill | What it does |
| --- | --- |
| `onboarding-process` | Works out how onboarding actually runs from email, calendar, task tools and a short interview, then writes it up as a checklist per owner: HR, hiring manager, buddy, IT, new hire. |
| `onboarding-plan` | Applies your documented onboarding process to one new hire: a task list with one owner and a date each, welcome email, first-week schedule, draft 30/60/90. Pushes it to your tools after you approve. If no process document exists, it offers to run `onboarding-process` first. |
| `employee-handbook` | Researches the company and interviews you, then writes a first usable handbook — every fact sourced, every gap marked, legal sections flagged per country. |
| `hr-ai-usage-policy` | Writes a one-page AI usage policy for the HR team, aligned with your existing policies and with where your employees and candidates are based. |
| `hr-context` | Sets up the company context future AI sessions run on: org basics, HR calendar, decision log, policies index, one file per HR process. |

### 1-on-1s

| Skill | What it does |
| --- | --- |
| `one-on-one-prep` | Prepares a manager for one 1-on-1: where things stand, open items, what to discuss, 4–6 questions, feedback in situation–behaviour–impact form. |
| `one-on-one-debrief` | Turns a recording, transcript or rough notes into structured notes: what was discussed, decided, and who owes what by when. |
| `one-on-one-analysis` | Reads months of 1-on-1s across a team and surfaces recurring topics, broken commitments, questions people raised that still need an answer, and coverage gaps. |

### Performance and growth

| Skill | What it does |
| --- | --- |
| `review-draft` | Drafts a self, manager, upward or peer review from your own meetings and tools, every claim cited. Leaves ratings for you to choose. |
| `review-cycle-analysis` | Turns a review cycle's data into one report on the company and its departments: how the rating scale was used, ratings without written evidence, themes, comparison with last cycle. No individual results. |
| `review-form-audit` | Audits your review forms against last cycle's answers and rewrites the questions. Calculates answer statistics from a CSV export. |
| `career-framework` | Builds or changes career tracks, levels and the competency matrix, and records the level assignments you decide. Every change is shown as a diff before anything is written. |
| `growth-plan` | Drafts a growth plan for one person from their career level, reviews, 1-on-1s and goals. |
| `goal-system-audit` | Audits how goals are set, scored and updated from your own trackers and review comments, and proposes what to change first. |
| `people-analytics-dashboard` | Builds a dashboard — headcount, attrition, engagement, performance, pay equity and more, for groups only — with the formula under every chart. Builds a labelled sample if you have no data yet. |

Skills trigger from what you ask ("prep my 1:1 with Maria", "build a growth plan for Tom"), or
run one by name, for example `/effy-ai:onboarding-plan`.

## What the plugin reads and writes

This section lists everything the skills do outside the conversation.

**Reads.** Only through tools you have connected to Claude yourself: email, calendar, documents
and drives, meeting notes and transcripts, chat, task trackers, HR and review tools, and Effy AI
(through the `https://go.effy.ai/mcp` connector this plugin adds). The skills don't read Claude's
memory or your past chats. They say what they're about to search before searching. Several use web
search for public information about your company (its website, careers page, public profiles).

**Writes — only after you approve the exact content:**

- **Effy AI**, if connected:
  - knowledge documents — the onboarding process, employee handbook, AI usage policy and HR
    context files;
  - growth plans — from `growth-plan`, and a new hire's 30/60/90 from
    `onboarding-plan`, always created as **Draft**, which Effy keeps hidden from the employee;
  - 1-on-1 notes — from `one-on-one-debrief`. Effy shares these with both participants, and the
    skill tells you so before saving;
  - career tracks, levels and competencies, and the level assignments you have decided — from
    `career-framework`. This skill can also delete a track, level or competency you ask it to
    remove. It names what will be lost and asks a second time, because there is no undo.
- **Your other tools**, if you ask: a document or page in your wiki or drive; tasks, calendar
  invites and document copies from `onboarding-plan`. Calendar tools usually email the people
  invited, so the skill shows you the invites and attendees first.

Apart from those calendar invites, the skills don't send email or messages. They don't submit
reviews, or change a growth plan's status or access unless you ask for that specifically.

## What the Effy AI connector's tools can do

The connector is a remote server run by Effy AI. It offers Claude more tools than the skills use,
so Claude can also use them when you ask for something directly. They work only in your own Effy
workspace and within your own permissions there. Which ones you see depends on your workspace.

| Area | Read | Create or edit | Delete |
| --- | --- | --- | --- |
| Employees | Directory records, career level | Add a person; edit their details, manager and career assignment | Remove a person from the directory |
| 1-on-1s, meetings, notes, updates | Yes, those you may see | Yes | Yes, permanently, for everyone who can see it |
| Growth plans | Yes | Yes, including status | Yes, permanently |
| Career tracks, levels, competencies | Yes | Yes | Yes. Also clears the assignments of people on them |
| Performance review reports | Reports and answers from your own review cycles, including the scores reviewers gave and their averages | Edit summaries, share or stop sharing, hide answers, change how a score table is set up | Yes, permanently |
| Knowledge documents and skills | Yes | Yes, including archiving a document | Yes |
| Contacts, companies and their activities (CRM) | Yes | Yes | Yes |
| Your Effy agents | Yes | Pause, resume, rename, change settings | No |
| Update automations (regular check-in questions) | People asked and past rounds | Set up and change automations, add people, move the next question | Remove a person |
| Workspace users | Yes | Edit profiles, change roles | Remove a user from the workspace |
| Slack members | Names, emails and titles | No | No |

**Tools that send something to other people**

- Creating or changing who can see a knowledge document, skill, career track or growth plan can
  email the people given access, if you ask for a notification.
- Adding someone to an Update automation sends them a welcome message in Slack and starts regular
  questions. If they had no Effy account, it creates one. Removing them sends a removal notice.

**Tools that change who has access**

- Sharing settings: who can read or edit a knowledge document, skill, career track, growth plan,
  1-on-1, or review report, and who can see which reviewer wrote an answer.
- Workspace users: make someone an admin or remove that role, deactivate or reactivate an account,
  or remove a user. Deactivating or removing someone signs them out. Changing a role
  or account status is for workspace admins only.

**Not available:** the connector has no tools that make payments or publish anything publicly.

Deletions can't be undone from Claude. Check what Claude is about to delete, send or share before
you approve it. You can turn off any of these tools in the connector's settings in Claude.

## No scoring or ranking of people

The skills don't score, rate or rank employees, name top or low performers, predict who will
leave, or decide who is promoted or which level someone sits on.

- `review-cycle-analysis` and `people-analytics-dashboard` report on groups of five or more.
- `review-draft` leaves any rating on the form blank for you to choose.
- `career-framework` records level assignments you have made. It doesn't suggest them.

If your review cycle in Effy collected scores, the connector can show you the report that contains
them, with the averages Effy calculated. The skills don't calculate new ones.

## Example prompts

- "Prep my 1:1 with Maria tomorrow."
- "Draft a growth plan for Tom for the first half of next year."
- "Here's our review form and last cycle's answers. What should we change?"
- "We have a new designer starting on 12 March. Build the onboarding plan."
- "Analyze our review cycle by department before calibration."

## Troubleshooting

- **A skill can't find your Effy data.** Check that the Effy AI connector is connected in Claude
  and that you signed in with the account that belongs to your workspace.
- **A record is missing.** The connector shows only what your Effy role lets you see. Ask your
  workspace admin for access.
- **`review-form-audit` can't calculate the statistics.** It needs code execution turned on in
  Claude. Without it, ask for a review of the wording only.

- **Anything else:** write to support@effy.ai or see the
  [help center](https://intercom.help/effy/en/collections/19809657-effy-ai-2-0).

## Requirements

- Claude with skills enabled (claude.ai, Claude Desktop, or Claude Code).
- Connected tools are optional but make the output specific to your company. Effy AI is
  optional; without it, every skill still runs and delivers its result as a document,
  spreadsheet or page.
- `review-form-audit` works best with code execution turned on in Claude, to calculate answer
  statistics from your CSV.

## Limits

These skills are not legal, tax or compensation advice. Sections that depend on employment or
data-protection law are marked for review by a qualified person, and no skill recommends pay
amounts. Patterns the skills report are questions for a person to look into, not conclusions.

## Privacy

The Effy AI connector is covered by the [Effy AI privacy policy](https://www.effy.ai/privacy).

## License

MIT — see [LICENSE](LICENSE).
