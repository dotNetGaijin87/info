# Writing a blueprint when you don't know the answer yet

How to apply the pyramid to blueprints, approach docs, design docs, RFCs and project plans that must be written before key facts are verified. This builds on Minto's Appendix B ("Proposing steps to solve problems"), Chapter 8 (R2 may not be specifiable yet), Chapter 9 (diagnostic frameworks and logic trees) and Appendix A (hypotheses and experiments). The status markers, the open-point format and the rule that every open point the plan proceeds on carries a hypothesis are this skill's practical additions, in the same spirit.

## Contents

1. The core move: answer the question you *can* answer
2. Separate what is decided, assumed and open
3. Where open points come from (so the list is complete)
4. How to write an open point
5. Where open points go in the document
6. Variants and decision gates
7. The blueprint skeleton
8. Updating the blueprint later
9. Anti-patterns

---

## 1. The core move: answer the question you *can* answer

A blueprint writer usually feels: "I can't write the answer, because I don't know yet which integration, which ignore mechanism, which tool." So they write a topic-ordered list of considerations: Background, Current state, Options, Open questions, Next steps. The reader finishes it without knowing what is being proposed.

Minto's point (Appendix B) is that some documents exist to tell the reader **the steps the writer will go through to reach the solution**. Their question is not "What is the solution?" but **"How will you get us from R1 to R2, and what are you committing to now?"** That question *does* have a firm answer, even under uncertainty.

So the governing thought of a blueprint has this shape:

> **We will reach R2 by [approach in one line]. [What is already decided]. The remaining choices, [the 1–3 big ones], will be settled by [how/when], and the design is built so that either answer works.**

Example: "We will let an agent open fix PRs for Snyk findings, starting with dependency upgrades in the 40 repos already imported via the GitHub integration. Triage rules and ownership are decided. Two things are still open (where ignore decisions should live, and whether agent runs belong in CI or as a scheduled job), and a two-week spike settles both before we build the full pipeline."

That is a real answer. The reader can approve it, challenge it, or ask for changes.

## 2. Separate what is decided, assumed and open

Before building the pyramid, sort every point the user gave you:

| Status | Meaning | How to write it |
|---|---|---|
| **Decided** | Agreed, or a given constraint (e.g. "Snyk is our scanner") | State it as fact. No hedging. |
| **Assumption** | Believed true, not yet checked; the plan proceeds as if it were true | State it, mark it, and say how and when it gets checked and what happens if it's wrong |
| **Open** | Genuinely unknown, and the design differs depending on the answer | Write it as a decidable question (§4) |
| **Out of scope** | Deliberately not addressed now | One line, with the reason |

Unknowns that don't change any decision are not open points. They're trivia, so drop them. A good test: "If the answer came back X vs. Y, would we build something different?" If not, it doesn't belong in the blueprint.

## 3. Where open points come from (so the list is complete)

Minto is sharp on this (Chapter 9, "The Misconceptions"): issues and open questions **cannot be derived from the client's question**. They must come from **the structure of the situation that produces R1**. Brainstorming open questions gives an arbitrary list. Mapping the system gives a MECE one.

So: draw the structure or process of the opening scene (a diagnostic framework), then walk it element by element and ask "what don't we know here that changes the design?". Useful frameworks for technical blueprints:

- **The process (time order):** e.g. *detect → deduplicate → triage/prioritise → assign → fix → verify → merge/release → close/ignore*. Walk each stage.
- **The physical/system structure:** e.g. *where findings originate (SCM import, CLI in CI, IDE, container/registry scans) × where config lives (project settings, policy files in repo, org-level policies) × who acts (developer, AppSec, agent)*.
- **Cause and effect:** what produces R1 today? (e.g. findings pile up because nobody owns triage, fixes break builds, ignores are scattered).

Each element of the framework that has an unknown becomes an open point. Because the framework is MECE, the set of open points is too, and the reader can see that you have covered the ground.

## 4. How to write an open point

Each one is a **decidable question**, not a topic. "Snyk ignores" is a topic. "Should ignore decisions live in a `.snyk` policy file in each repo, or centrally in the Snyk org?" is a question.

Use this form (a table works well in the register; prose in the body):

```text
OP-2  Where should ignore decisions live: per-repo .snyk file or central Snyk org policy?
      Gates:        Step 3 (agent triage rules) and the ownership model
      Hypothesis:   Central policy, because per-repo files can't be audited across 300 repos
      Verify by:    Set one ignore through the CLI/.snyk in a repo of each integration type and
                    check whether it shows up in Snyk reporting and the API.
                    Owner: <name>. By: <date or spike week>
      If central:   Agent reads/writes ignores through the API; repos stay clean
      If per-repo:  Agent proposes .snyk changes in PRs; needs CODEOWNERS for AppSec review
```

Why each part matters:

- **Gates** puts the point in the pyramid. It tells the reader what is blocked and what isn't.
- **Hypothesis** is the working answer the plan proceeds on. It lets work continue before the answer is in and makes the verification concrete; not stating one is how teams stall. This is the skill's planning rule, not Minto's. In her discussion of issue analysis she calls a separate hypothesis step unnecessary, since for a yes-or-no issue it makes no difference to the analysis which answer you guess (Ch. 9, pp.166–167). The reason here is different: the design is built *as if* the hypothesis were true, so the reader needs to know which way you are betting. If nothing proceeds on the answer, leave the hypothesis out. When the open point is about *why* something happens, use Minto's abduction (Appendix A): "A may be so because B is the case; if B were the case, C would follow; let me check whether C does in fact follow."
- **Verify by** is the check that settles it, worded as an end product, with an owner. Design it to give a clear answer: "The trick in structuring an experiment is to make sure that it will yield a clear-cut, yes-or-no answer. It is not enough to 'see what happens'" (Appendix A, p.214). "Look into how ignores behave" is not a check. "Set one ignore through the CLI in a repo of each integration type, and see whether it appears in the API" is.
- **Consequences** are the branches. Two or three at most. If every answer leads to the same design, delete the open point.

## 5. Where open points go in the document

**Open points are evidence about the steps, not a separate kind of idea.** Put each one inside the section of the step it gates, so the reader meets it exactly when it matters. A blueprint whose key line is "1. Goal, 2. Approach, 3. Open points, 4. Next steps" breaks rule 2 (the sections are not the same kind of idea) and hides how the unknowns affect the plan.

Also keep a single **open-points register** (table: ID, question, gates, hypothesis, verification, owner, due, status) as an appendix or final section. It sits outside the logical structure, like timing and staffing, and it's what people use day-to-day for tracking.

Often the cleanest blueprint key line simply builds verification into the steps:

1. **Settle the 2–3 design-shaping questions** in a short time-boxed spike (open points live here, with hypotheses).
2. **Build the minimal path** for the case that is already certain (decided scope).
3. **Extend** to the variants, depending on what step 1 found.
4. **Measure against R2** and decide on rollout.

This is time order. Each step is an end product, and the uncertainty has a home.

## 6. Variants and decision gates

When an open point leads to genuinely different designs, show it as a **decision gate**, not as a list of options with pros and cons:

```text
Gate A (end of spike, owner X): Where do agent runs execute?
  → If the CI integration exposes findings per PR:  agent runs as a CI step on each PR   (Design A)
  → Otherwise:                                        agent runs nightly against the API  (Design B)
  Both designs share: triage rules, fix-PR format, ownership model (sections 3–4)
```

- Say what is **common to all branches**. That part is decided and can start now.
- Compare each branch to **R2**, not to the other branches. (Minto: if you find yourself comparing options against each other, R2 is too vague. Sharpen it first.)
- If no option delivers all of R2, structure around alternative objectives: "Choose A if you value coverage now; B if you value low noise."

## 7. The blueprint skeleton

```text
Title: <the governing thought, compressed: as few words as carry the point>

Introduction (S-C-Q-A, no heading: generally two or three short paragraphs + key-line preview)
  S  what exists today, in terms the reader accepts
  C  what changed / hurts (R1) and what we want (R2, quantified if possible)
  Q  (implied) How do we get there, given what we don't know yet?
  A  governing thought: approach + what's decided + what will settle the rest
  Key-line preview: the 3–5 steps, each a short full sentence

1..n  One section per step.
      Heading: the core of the step in a few words, in the same form for every step
               ("Spike: settle where ignores live")
      Opening: the step's point in full, then how it moves us toward R2
      What we will do / build (decided parts stated plainly)
      Assumptions this step relies on (marked)
      Open points this step must settle or depends on (OP-x, short form; full form in the register)
      Gate / variants, if this step branches

What we need from you   decisions, approvals, reviewers, by when
Appendix: Open-points register   (full table)
Appendix: Plan, owners, effort   (outside the logic)
Appendix: Detail                 (integration matrix, current-state inventory, etc.)
```

`assets/blueprint-template.md` contains a fill-in version.

## 8. Updating the blueprint later

Use the **progress review** introduction (see `problem-and-question.md`):

- S = In v1 we said we'd verify OP-2 (where ignores should live).
- C = We tested all three integration types.
- Q = (What did you find, and what changes?)
- A = Ignores must be central. Per-repo `.snyk` ignores aren't visible in org reporting. Design B is dropped, and step 3 is simplified.

Then: mark the OP as **Resolved** with a one-line outcome, promote the result to **Decided** in the step section, delete the branch that no longer applies, and add a dated change-log line. Keep the governing thought current. If it has changed, the title changes too.

## 9. Anti-patterns

- **The topic-list blueprint**: Background / Current state / Options / Open questions / Next steps. No governing thought, and the sections are different kinds of idea.
- **The open-questions dump**: 25 questions at the end, unprioritised, half of which don't change anything. Keep the few that gate decisions, and put each one where it gates.
- **Hedging everything**: "we may possibly consider potentially…". Decided things should read as decided. Uncertainty belongs in marked assumptions and open points, not in every sentence.
- **Options without R2**: pros/cons tables of three tools with no stated target. Define R2, then judge each option against it.
- **"Investigate X" steps**: not an end product. Write "Matrix of the 3 integration types × whether each surfaces ignores in the API, with one test repo each."
- **"See what happens" checks**: a verification with no yes-or-no outcome settles nothing. Say what result would keep the hypothesis and what would drop it.
- **Intellectually blank headings**: "Considerations", "Challenges", "Open points". Say what the challenges *are* or what they *mean*.
