# Defining the problem and finding the reader's question

From Minto, Chapter 4 (introductions), Chapter 8 (defining the problem) and Appendix B.

## Contents
1. The introduction is a story: S-C-Q-A
2. The problem-definition framework
3. Seven reader positions → seven questions
4. Standard introduction patterns
5. Common mistakes

---

## 1. The introduction is a story: S-C-Q-A

- **Situation**: a non-controversial statement about the subject that the reader already knows and accepts. It sets time and place.
- **Complication**: what happened in that situation that creates tension (a change, a problem, a new demand, an opportunity). The reader typically knows this too.
- **Question**: what the complication makes the reader ask. Often only implied in the text, but **always spell it out for yourself**.
- **Answer**: the governing thought at the top of the pyramid.

Rules of thumb:
- Introductions **remind**, they don't inform. Include only what the reader needs to get to the question. Length depends on the reader: two or three sentences for a colleague, more for a newcomer.
- Begin the situation at the point in time when the reader last felt comfortable with the subject.
- The last thing the reader knows is always the Complication.
- After the S-C-Q, state the answer and preview the key-line points.
- The order S-C-A is the default. Variants (A-S-C, C-S-A, Q-S-C-A) change the emphasis but contain the same elements.
- If you can't find the question, work backwards: why do the points in your body matter to this reader? Because they answer some question. Why would they ask it? Because of their situation.

## 2. The problem-definition framework

Lay these out before writing any document that addresses a problem (Chapter 8):

```
Opening scene ──► Disturbing event ──► R1 (undesired result)    R2 (desired result)
                                         └── Done so far (solution tried / chosen?) ──► Question
```

- **Opening scene / starting point**: visualise the specific area where the problem occurs. Usually a *process* (e.g. "how vulnerabilities flow from detection to fix") or a *structure* (e.g. "repos × integration points × owners"). Draw it if you can; the same picture later gives you the structure of the analysis.
- **Disturbing event**: what upset its stability. It can be external (a new regulation, a vendor change), internal (a reorg, new tooling, a new mandate from management) or newly recognised (we've just noticed that…). If there is no real event, skip it and go straight to R1; don't invent one.
- **R1, the undesired result**: what you don't like about what the area produces now. State it briefly and concretely ("Mean time to fix criticals is 47 days; 60% of findings are never triaged").
- **R2, the desired result**: what you want it to produce instead, **as specific and quantifiable as you can** ("Fix PR opened automatically within 24h for every fixable critical; triage of the rest within 5 days"). Without an end-product R2 you can't choose among solutions. If you can't state R2 yet, write the general state you want, and make "determine R2" the first step.
- **Done so far**: has the reader already decided on a solution, tried one, or rejected some? Missing this is a big source of muddled introductions.

The parts may change as you learn more, but their relationship stays the same.

## 3. Seven reader positions → seven questions

| # | Where the reader stands | Introduction | Question the document answers |
|---|---|---|---|
| 1 | Doesn't know how to get from R1 to R2 | S = situation; C = R1, and we want R2 | What should we do? / How do we get to R2? |
| 2 | Thinks they know the solution but isn't sure | S = situation, R1, R2; C = proposed solution | Is it the right solution? |
| 3 | Knows the solution but not how to implement it | S = situation, R1, R2; C = chosen solution | How do we implement it? |
| 4 | Implemented a solution that didn't work | S = situation, R1, R2, solution; C = it didn't work | What should we do now? |
| 5 | Has several candidate solutions | S = situation, R1, R2; C = alternatives A, B, C | Which is best? |
| 6 | Knows R1 but can't articulate R2 | S = situation, R1; C = need to change but unsure what to aim for | What should our objectives and strategy be? |
| 7 | Knows R2 but not whether they're at R1 | S = situation, R2; C = unsure whether we have a problem | Do we have a problem, and if so how should we respond? |

Positions 1–3 are the most common. A typical *blueprint* is position 3 ("we've decided to automate vulnerability remediation with agents; how?") or position 1. If management has asked "can we use agents for this?", it's position 2. Find the position before deciding the structure.

## 4. Standard introduction patterns

**Giving direction** (asking someone to do something). The question is planted, not reminded.
S = We want to do X. C = For that we need you to do Y. Q = (How do I do Y?) → key line = steps.

**Seeking approval to spend money or effort.** Q = (Should I approve?) → A = "Approve this." Key-line reasons, typically:
1. Resolving the problem can't wait.
2. This action will solve it (or it's the best of the available alternatives).
3. The cost is more than offset by the benefit.
4. (Optional) Other benefits we also get.

**Explaining how to.** The key line is always **steps** (new capability) or **changes** (fixing an existing process).
- New: S = Must do X. C = Not set up to do so. Q = How do we get set up?
- Existing: S = Present system is X. C = It doesn't work properly. Q = What must change?
- Trick: literally lay out the present process and the desired process side by side. The differences *are* the key-line points. Writers who skip this almost always leave something out.

**Choosing among alternatives** (only when the reader already knows the alternatives). S = We want to do X. C = We have alternative ways. Q = Which makes most sense?
- If the chosen option wins on every criterion, structure by criteria ("C is faster, cheaper, easier to run").
- Otherwise, give the main reason for choosing C, plus the main reason for dropping A and B.
- If nothing delivers the full R2, structure around **alternative objectives**: "Choose A if what you want is P; choose B if what you want is Q."
- Strictly speaking there are no alternative *solutions* to a well-defined problem: something either gets you from R1 to R2 or it doesn't. Talk of "alternatives" usually means R2 is vague, so pin R2 down first. Don't bring up options the reader never asked about just to knock them down. If someone insists on seeing them, put a criteria × options table in an appendix.

**Proposal / project plan** (documents written *before* the problem is solved, Appendix B):
- S = You have a problem (Situation, R1, R2). C = You want help to solve it, or have decided to tackle it. Q = How will you go about solving it?
- Structure the body around the **steps of the approach** (project plans are always structured around the process). Use **reasons** instead only in competitive "why us" situations.
- Avoid the standard headings (Background / Objectives & Scope / Issues / Approach / Work plan / Benefits). They breed overlapping lists. Background + Objectives + Scope are all just the *problem definition*, which belongs in the introduction. Issues + Approach + Work plan are all just the *steps*. A separate Benefits section is redundant: the benefit is getting to R2.
- Timing, staffing, cost and qualifications are included, but **outside** the logical structure (an appendix or closing section).

**Progress review** (for updating a blueprint as open points close):
- First review: S = We've been working on X. C = We said step one would establish whether Y. We've done that. Q = What did you find?
- Later reviews: S = Last time we told you X. C = You asked us to check Y; we have. Q = What did you find? → A = the finding, then what it changes.

## 5. Common mistakes

- Writing a "Background" section that teaches the reader history they don't need. Put only what leads to the question into the situation.
- A complication that's just more situation (no tension), or a question the answer doesn't actually address.
- Answering a question the reader doesn't have (often "what is Snyk?" for readers who use it daily).
- Not knowing whether the reader has already chosen a solution (position 2/3 vs. 1), so the document argues for something already decided, or skips justifying something that isn't.
