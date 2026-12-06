---
name: minto-docs
description: Plan, write, restructure or review work documents and technical documentation with Barbara Minto's Pyramid Principle (the answer first, then grouped, logically ordered support). Covers documentation that explains or instructs (architecture and system overviews, design docs, how-to guides, runbooks, onboarding pages, READMEs, migration and change guides, postmortems), decision documents (memos, proposals, recommendations, ADRs, status updates) and documents written before the answer is known (blueprints, RFCs, project plans with open points and assumptions). Use it whenever the user has to write, outline or fix a document or documentation, doesn't know how to structure it, has many unknowns, or wants a draft critiqued or tightened for logic and clarity, even if they never mention Minto or pyramids. For a document in Japanese it hands the wording to the japanese-expressions skill. Not for code comments or docstrings.
---

# Pyramid documents and documentation

Turn messy thinking into a document a busy reader can take in at a glance. The method comes from Barbara Minto's *The Pyramid Principle*. Its core claim is that unclear writing is almost always unclear *thinking*. So most of the work happens **before prose**: find the reader's question, build a pyramid of ideas that answers it, and check the pyramid against the rules. Only then write.

The method covers three families of documents:

- **Decision documents** (memos, proposals, recommendations, ADRs, status updates). The reader has a problem and wants to know what to do.
- **Documents written before the answer is known** (blueprints, design docs, RFCs, project plans). The writer can't state the final answer yet, but can always give a firm answer to a *different* question: "How will we get to the answer, and what is already decided?" Uncertainty doesn't go in a dumping ground at the end. It sits exactly where it gates a decision.
- **Documentation** (system overviews, how-tos, runbooks, change guides, postmortems, READMEs). The reader wants to understand, do or find out something. There may be no problem to solve, but there is still a question, and the document still answers it first.

## Reference files (read when needed)

- `references/problem-and-question.md`: the S-C-Q introduction, the problem-definition framework (Situation, Disturbing Event, R1, R2), the seven reader positions, and the standard introduction patterns. Read it at Step 2 for any document.
- `references/documentation-patterns.md`: patterns and skeletons for documents that explain, instruct or report: system overviews, how-tos and runbooks, change guides, postmortems, reference material and READMEs. Read it at Step 2 whenever the document isn't deciding something.
- `references/planning-under-uncertainty.md`: how to structure a blueprint, design doc or plan with open points, hypotheses, decision gates and variants, and how to update it later as a progress review. Read it whenever the user can't state the final answer yet.
- `references/minto-rules.md`: the pyramid rules, logical order, summarising, headings and layout, transitions, the prose pass, and the review checklist. Read it before the checks in Step 4, before writing in Step 5, and before reviewing any draft.
- `references/japanese.md`: writing the document in Japanese, with the wording handed to the japanese-expressions skill. Read it whenever the document, or part of it, is in Japanese.
- `references/example-blueprint.md`: a worked blueprint (SSO rollout with unverified integration options), from brain-dump to finished document.
- `references/example-overview.md`: a worked "How does it work?" overview (a log pipeline), from brain-dump to finished wiki page.
- `assets/blueprint-template.md`: a fill-in skeleton for a blueprint or approach doc with open points.

## Workflow

### Step 1: Get the raw material out

Ask the user, or read whatever they point you to (notes, tickets, chat, an existing draft; for documentation also the code, configs, diagrams and dashboards), for:

- the subject, and **who the reader is**: a named person or group (their manager, an architecture board, the team), or a wide audience (a wiki page, a README, onboarding docs), and what that reader already knows;
- what triggered the document (why now?);
- what they want to happen after the reader finishes (approve, decide, give feedback, start work, operate the system, recover from an incident);
- everything they *know*, everything they *assume*, and everything they *don't know yet*;
- the language and format of the finished document.

A brain-dump of points is fine: it is the raw material for Minto's bottom-up method (list every point, then work out how they relate). Don't draft prose from it yet. Minto's first warning to beginners is to try top-down first, because once ideas are written out as prose, writers grow attached to them, however disjointed the thinking. Ask only for what is missing, and batch your questions into one short message. If the user gave a lot already, skip straight to Step 2 and list your assumptions.

### Step 2: Find the reader's question

First decide what the document does for its reader, because that decides what to read next:

- It **decides** something (what to do, whether to do it, which option): read `references/problem-and-question.md` and lay out the problem definition below.
- It **explains, instructs or reports** (how something works, how to do something, what changes, what happened): read `references/documentation-patterns.md`, plus §1 of `references/problem-and-question.md` for the introduction. R1 and R2 often don't apply here, but the S-C-Q story still does.
- It **plans** while key facts are unknown: lay out the problem definition, then read `references/planning-under-uncertainty.md`.

For a decision or a plan, lay out:

| Element | Meaning | Ask |
|---|---|---|
| Opening scene | The area where the problem lives (a system, a process, a team) | What does the reader picture? |
| Disturbing event | What upset its stability | Why does this need attention now? |
| R1 (undesired result) | What it produces today that we don't like | What hurts? Be concrete, use numbers if possible |
| R2 (desired result) | What we want it to produce instead | How will we know we are done? |
| Done so far | Whatever the reader has already decided or tried | Has a solution been picked, tried or rejected? |

R2 matters most. "Alternatives" debates and vague blueprints usually mean R2 was never pinned down. If R2 can't be stated precisely yet, write down the general state the user wants, and make *defining R2* the first step of the plan.

Then find where the reader stands (one of seven positions, listed in the reference). That position decides the question the document answers, and so the shape of the whole document.

For documentation, the reader is often someone you can't name. Then the introduction **plants** the question instead of reminding the reader of it: assume a moderately well-informed reader, open with something they'll accept as true, and let the complication raise the question the document answers.

### Step 3: Choose the pattern

| Reader's question | Key line is a set of… | Typical doc |
|---|---|---|
| How do we get from R1 to R2? (new capability) | **steps** (time order) | blueprint, project plan, approach doc |
| How do we fix what we have? | **changes** (before → after) | process or system change |
| Should we do / approve this? | **reasons** | funding request, go/no-go |
| Which option? (options the reader already knows) | **criteria**, or "why not A / why not B" | decision memo, ADR |
| What should we aim for? (R2 unclear) | **alternative R2s**: "Do X if you want P; Y if you want Q" | strategy or options paper |
| What did you find? | **findings** that answer the question set last time | progress review, spike report |
| How does it work? | **parts**, in the order they function | system or architecture overview |
| How do I do X? | **steps**, each a result the reader can check | how-to, runbook, onboarding |
| What changes for me? | **changes** (before → after), only where something changes | migration or change guide |
| Why did it happen, and what now? | **causes**, each with its fix, or **changes**, each with the cause it removes | postmortem, incident report |
| Where is X? | no key line: **entries** in structural order, outside the argument | reference, glossary |

The plural noun ("steps", "parts", "changes", "reasons") is a strong check. Every point on the key line must be an instance of it.

If the user can't state the final answer, read `references/planning-under-uncertainty.md` now. In short: the governing thought becomes the **committed approach plus what will decide the rest**. The key line becomes the steps of getting there. Each open point sits under the step that resolves it, written as a decidable question with a working hypothesis, how it will be verified, and what changes depending on the answer.

### Step 4: Build the pyramid, and show it before writing prose

Build top-down (subject → question → answer → check that S and C lead to Q → key line), and check it bottom-up (does each group really support the point above it?). For documentation that describes a system or process, draw it first (boxes and arrows) and build the key line from the drawing.

Present the skeleton to the user as an indented outline of **full sentences**, not topic labels:

```text
S: …   C: …   Q: …
A (governing thought): …
├─ 1. <key-line point as a full sentence>
│    ├─ 1.1 …
│    └─ 1.2 …
├─ 2. …
└─ 3. …
Open points: placed under the step they gate (OP-1 under 2, OP-2 under 3)
```

State each point as sparsely as it allows: Minto's limit is about a dozen words, with one subject and one predicate. A point joined by "and" is often two points, or a point plus a detail that belongs below it. Headings come later (Step 5) and are shorter still.

Then check it against the rules (see `references/minto-rules.md`):

- **Vertical:** each point raises a question in the reader's mind ("why?", "how?", "how do you know?") and the points beneath answer it. A point at each level summarises the ones below.
- **Horizontal:** each group holds one kind of idea, is MECE (no overlaps, no gaps against the parent), has 2–5 items, and is in a deliberate order (time, structure, or importance).
- **No blank assertions:** "There are three challenges" or "This page describes the pipeline" say nothing. Replace each with the actual insight ("All three failures come from the same missing ownership").
- **Actions as end products:** "Decide ignore-policy ownership" is fuzzy. "Single ignore policy, owned by AppSec, applied in every pipeline" is something you could hold in your hand.
- **Only ideas in the body:** history goes in the introduction (only as much as leads to the question) or in an appendix timeline, never on the key line.

Ask the user to confirm or fix the skeleton. Fixing a pyramid is cheap; rewriting prose is not. If the user explicitly wants the full document straight away, still build the skeleton yourself and run the checks, then write.

### Step 5: Write the document

Read §8 and §9 of `references/minto-rules.md` first. In short:

- **Title** states the point, not the topic ("Automating dependency-vulnerability fixes in three gated steps", not "Vulnerability automation"). In a wiki or docs site where people search by name, put the name first and the point after a colon ("Logging pipeline: five stages from log line to alert").
- **Introduction** = the S-C-Q story, then the answer, then the key-line points. It *reminds* the reader of what they know (or, for a wide audience, plants the question); it doesn't teach. Generally two or three paragraphs; for a close colleague, one sentence can do. No "Introduction" or "Background" heading or section: background belongs in the situation, in proportion.
- **Headings** carry the core of each key-line point in a few words, in the same grammatical form across a group ("Spike: settle identity source and leaver feed", not the whole sentence and not "Identity"). Use headings only when a key-line point needs more than about two paragraphs; in shorter documents, state each point in bold at the start of its paragraph. Never put two headings back to back, and never give a section a single subsection.
- **Section openings:** the text under a heading must read without the heading. Open each section with a sentence that carries the previous section's idea forward (or a brief S-C-Q, if the reader needs context), and state the section's point in full in its first paragraph. Relate what sections *say*, never what they *do*: no "This section describes…".
- **Within sections**, lead with the point, then support it. Mark status where it matters: **Decided**, **Assumption** (to be checked), **Open** (with ID).
- **Sentences:** when one comes out abstract or jargon-heavy, find its concrete nouns, sketch how they relate, and write what the sketch shows (Minto, Ch. 12). Technical terms are fine for specialists; noun-stacked prose isn't.
- **Close** with what you need from the reader (decision, review, owners) and next steps. Put timing, staffing, effort, the full open-points register, timelines and reference tables *outside* the logical structure: an appendix or final section.

Default to Markdown in the user's working folder unless they name another format. If the session has a docs, Word or slides skill and the user wants that output, structure the document with this skill and render it with that one. For a deck, the key-line points become the slide titles, as full sentences.

If the document is in Japanese, read `references/japanese.md` before writing. Build and confirm the pyramid in the language you and the user are working in, then write the Japanese with the japanese-expressions skill's dictionary, in one register for the whole document, and list the dictionary expressions you used in your reply.

### Step 6: Review

Before handing over, check the draft against the checklist at the end of `references/minto-rules.md`, starting with Minto's 30-second test: a reader should have your entire thinking (the answer and the key-line points) within the first 30 seconds of reading. Tell the user the two or three most important judgement calls you made (for example "I assumed the reader is the AppSec lead who already knows the current setup") so they can correct them.

## Reviewing an existing draft

When the user gives you a draft to improve:

1. Reconstruct its implied pyramid: what is the governing thought? What is the key line? If you can't find one, say so. That *is* the main finding.
2. Report findings in priority order:
   - a missing or buried answer (the draft fails the 30-second test);
   - an introduction that doesn't lead to a question, or "Background" and "Overview" sections in place of one;
   - groupings that aren't MECE or mix kinds of idea (the topic-list page: Overview / Architecture / Configuration / Troubleshooting / FAQ);
   - blank assertions, and actions that aren't end products;
   - uncertainty, troubleshooting or FAQs dumped in a list instead of placed where they apply;
   - history in the body, and problems presented without solutions;
   - headings that are topic labels or whole sentences, and transitions that announce what a section does;
   - sentences the reader can't picture.
3. Offer a restructured skeleton, then a rewrite if they want one.

## Keeping a blueprint alive

Open points get resolved. When the user comes back with answers ("we checked: the ignores live in the UI, not in .snyk files"), update the document using the **progress-review** pattern: S = "We said we would verify X", C = "We have now done so", Q = "What did we find, and what changes?" Move resolved points to **Decided**, collapse the branches that no longer apply, and note what changed in a short change log. Don't silently rewrite history: readers need to see which decisions were made, and when.
