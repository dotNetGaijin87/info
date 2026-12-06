---
name: pyramid-doc
description: Structure and write work documents with Barbara Minto's Pyramid Principle (answer first, then the supporting points, grouped and ordered logically), including documents written before the answer is fully known, such as blueprints, design docs, RFCs, proposals, project plans and approach docs that must carry open points, assumptions and decisions still to be made. Use whenever the user has to write, outline, restructure or review a document, memo, proposal, plan, recommendation, status or progress update, or decision doc and is unsure how to structure it. Use it especially when they say they "don't know how to structure" something, have many unknowns or open questions, or need a blueprint or approach for something not yet verified (for example "how should we automate X with agents", "we use tool Y but there are several integrations"). Also use it to critique or tighten an existing draft for logic and clarity.
---

# Pyramid documents

Turn messy thinking into a document that a busy reader can take in at a glance. The method comes from Barbara Minto's *The Pyramid Principle*. Its core claim is that unclear writing is almost always unclear *thinking*. So most of the work happens **before prose**: define the problem, find the reader's question, build a pyramid of ideas that answers it, and check the pyramid against the rules. Only then write.

This skill also covers the case the book calls "documents written before the problem is solved": blueprints, project plans and proposals. These are the hard ones, because the writer cannot state the final answer yet. The trick is that you *can* always state a firm answer to a *different* question: "How will we get to the answer, and what is already decided?" Uncertainty does not go in a dumping ground at the end. It is placed exactly where it gates a decision.

## Reference files (read when needed)

- `references/minto-rules.md`: the pyramid rules, deduction vs. induction, logical order, how to summarise groups, and the common errors. Read it before reviewing any draft, and whenever a grouping "feels off".
- `references/problem-and-question.md`: the problem-definition framework (Situation, Disturbing Event, R1, R2), the seven reader positions, and the standard introduction patterns (direction, approval, how-to, alternatives, proposal, progress review). Read it at Step 2.
- `references/planning-under-uncertainty.md`: how to structure a blueprint, approach doc or plan with open points, hypotheses, decision gates and variants, and how to update it later as a progress review. Read it whenever the user cannot yet state the final answer.
- `assets/blueprint-template.md`: a skeleton for a blueprint or approach doc with open points.
- `references/example-blueprint.md`: a fully worked example (SSO rollout with unverified integration options), showing the problem definition, the pyramid and the finished document.

## Workflow

### Step 1: Get the raw material out

Ask the user, or read whatever they point you to (notes, tickets, chat, an existing draft), for:
- the subject, and **who the reader is** (their manager, an architecture board, the team, a client) and what that reader already knows;
- what triggered the document (why now?);
- what they want to happen after the reader finishes (approve, decide, give feedback, start work);
- everything they *know*, everything they *assume*, and everything they *don't know yet*.

A brain-dump is fine. Minto's bottom-up method starts from exactly that: list every point, then work out the relationships. Ask only for what is missing, and batch your questions into one short message. If the user gave a lot already, skip straight to Step 2 and list your assumptions.

### Step 2: Define the problem and the reader's question

Read `references/problem-and-question.md`. Lay out:

| Element | Meaning | Ask |
|---|---|---|
| Opening scene | The area where the problem lives (a system, a process, a team) | What does the reader picture? |
| Disturbing event | What upset its stability | Why does this need attention now? |
| R1 (undesired result) | What it produces today that we don't like | What hurts? Be concrete, use numbers if possible |
| R2 (desired result) | What we want it to produce instead | How will we know we are done? |
| Done so far | Whatever the reader has already decided or tried | Has a solution been picked, tried or rejected? |

R2 matters most. "Alternatives" debates and vague blueprints usually mean R2 was never pinned down. If R2 cannot be stated precisely yet, write down the general state the user wants, and make *defining R2* the first step of the plan.

Then find where the reader stands (one of seven positions, listed in the reference). That position decides the question the document answers, and so the shape of the whole document. Most work documents answer one of: *What should we do? How should we do it? Should we do it? Why did it happen?*

### Step 3: Choose the pattern

| Reader's question | Key line is a set of… | Typical doc |
|---|---|---|
| How do we get from R1 to R2? (new capability) | **steps** (time order) | blueprint, project plan, approach doc |
| How do we fix what we have? | **changes** (before → after) | process or system change |
| Should we do / approve this? | **reasons** | funding request, go/no-go |
| Which option? (options the reader already knows) | **criteria**, or "why not A / why not B" | decision memo / ADR |
| What should we aim for? (R2 unclear) | **alternative R2s**: "Do X if you want P; Y if you want Q" | strategy / options paper |
| What did you find? | **findings** that answer the question set last time | progress review / spike report |

The plural noun ("steps", "changes", "reasons") is a strong check. Every point on the key line must be an instance of it.

If the user cannot state the final answer, read `references/planning-under-uncertainty.md` now. In short: the governing thought becomes the **committed approach plus what will decide the rest**. The key line becomes the steps of getting there. Each open point sits under the step that resolves it, written as a decidable question with a working hypothesis, how it will be verified, and what changes depending on the answer.

### Step 4: Build the pyramid, and show it before writing prose

Build top-down (subject → question → answer → check that S and C lead to Q → key line), and check it bottom-up (does each group really support the point above it?). Present the skeleton to the user as an indented outline of **full sentences**, not topic labels:

```
S: …   C: …   Q: …
A (governing thought): …
├─ 1. <key-line point as a full sentence>
│    ├─ 1.1 …
│    └─ 1.2 …
├─ 2. …
└─ 3. …
Open points: placed under the step they gate (OP-1 under 2, OP-2 under 3)
```

Then check it against the rules (see `references/minto-rules.md`):
- **Vertical:** each point raises a question in the reader's mind ("why?", "how?", "how do you know?") and the points beneath answer it. A point at each level summarises the ones below.
- **Horizontal:** each group holds one kind of idea, is MECE (no overlaps, no gaps against the parent), has 2–5 items, and is in a deliberate order (time, structure, or importance).
- **No blank assertions:** "There are three challenges" or "Several considerations apply" say nothing. Replace each with the actual insight ("All three failures come from the same missing ownership").
- **Actions as end products:** "Decide ignore-policy ownership" is fuzzy. "Single ignore policy, owned by AppSec, applied in every pipeline" is something you could hold in your hand.

Ask the user to confirm or fix the skeleton. Fixing a pyramid is cheap; rewriting prose is not. If the user explicitly wants the full document straight away, still build the skeleton yourself and run the checks, then write.

### Step 5: Write the document

- **Title** states the point, not the topic ("Automating dependency-vulnerability fixes in three gated steps", not "Vulnerability automation").
- **Introduction** = the S-C-Q story, then the answer and the key line, in a few short paragraphs. It *reminds* the reader of what they know; it doesn't teach. Situation is what the reader would nod along to, Complication is what changed or what hurts, Question is often only implied, and the Answer is stated plainly. Don't write a separate "Background" section: the book is explicit that background belongs in the situation, in proportion.
- **Section headings = key-line points**, as short full sentences that read as a summary when scanned alone. Give each section a one- or two-sentence mini-introduction that says how it connects back.
- **Within sections**, lead with the point, then support it. Mark status where it matters: **Decided**, **Assumption** (to be checked), **Open** (with ID).
- **Close** with what you need from the reader (decision, review, owners) and next steps. Put timing, staffing, effort and the full open-points register *outside* the logical structure: an appendix or final section.

Default to Markdown in the user's working folder unless they name another format. If the session has a docs, Word or slides skill and the user wants that output, structure the document with this skill and render it with that one. For a deck, the key-line points become the slide titles.

### Step 6: Review

Before handing over, check the draft against the checklist at the end of `references/minto-rules.md`. Tell the user the two or three most important judgement calls you made (for example "I assumed the reader is the AppSec lead who already knows the current setup") so they can correct them.

## Reviewing an existing draft

When the user gives you a draft to improve:
1. Reconstruct its implied pyramid: what is the governing thought? What is the key line? If you can't find one, say so. That *is* the main finding.
2. Report findings in priority order: missing or buried answer, introduction that doesn't lead to a question, groupings that aren't MECE or mix kinds of idea, blank assertions, actions that aren't end products, uncertainty dumped in a list instead of placed where it decides something.
3. Offer a restructured skeleton, then a rewrite if they want one.

## Keeping a blueprint alive

Open points get resolved. When the user comes back with answers ("we checked: the ignores live in the UI, not in .snyk files"), update the document using the **progress-review** pattern: S = "We said we would verify X", C = "We have now done so", Q = "What did we find, and what changes?" Move resolved points to **Decided**, collapse the branches that no longer apply, and note what changed in a short change log. Don't silently rewrite history: readers need to see which decisions were made, and when.
