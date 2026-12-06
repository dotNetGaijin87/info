# The pyramid rules and thinking techniques

Condensed from Barbara Minto, *The Pyramid Principle: Logic in Writing, Thinking and Problem Solving* (Parts 1–2, Appendix C).

## Contents
1. Why a pyramid
2. The three rules
3. Vertical relationship: question and answer
4. Horizontal relationship: deduction vs. induction
5. Logical order within a group
6. Summarising a group (and blank assertions)
7. Action ideas vs. situation ideas
8. Presenting the pyramid on the page
9. Review checklist

---

## 1. Why a pyramid

- The mind can hold about 7 items, and comfortably 3–5. It understands by grouping and summarising: it imposes a pattern on whatever it reads.
- If the writer doesn't give the reader the pattern, the reader has to invent one, often the wrong one. So give the summary **first**, then the supporting ideas: **top-down**.
- Every document should therefore form a pyramid under a single thought, the *governing thought*. The key to clear writing is to slot ideas into this form and test it against the rules **before** writing.

## 2. The three rules

1. **Ideas at any level must be summaries of the ideas grouped below them.**
2. **Ideas in each grouping must always be the same kind of idea**, so they can be named with one plural noun: reasons, steps, problems, changes, risks.
3. **Ideas in each grouping must always be logically ordered**: in time, structural, or degree order (see §5).

## 3. Vertical relationship: question and answer

- An *idea* is a statement that raises a question in the reader's mind ("Why?", "How?", "How do you know?", "Which?").
- Each point is answered by the group beneath it, horizontally, until the reader has no more questions. This is a question-and-answer dialogue with the reader.
- **Never answer a question before the reader has it**, and never raise one you don't answer.
- The top point answers the question the reader already has, and the introduction (S-C-Q) reminds them of that question.

## 4. Horizontal relationship: deduction vs. induction

A group answers its parent's question in one of two ways, never both at once.

**Deductive**: a chain of reasoning:
1. A statement about the world (premise or rule).
2. A statement about the subject of the first (case).
3. The implication (therefore…).
Summarised by taking the last point and adding "because…": "We should do C, because A and B."

**Inductive**: a set of like ideas (the same kind of thing) from which you infer a conclusion. "Kafka, Postgres and Redis all lack automated failover → our stateful tier has no HA story."

- **Prefer induction on the key line.** Deduction forces the reader to hold steps 1 and 2 in mind before getting the point, and long chains wear them out. Keep deduction for lower levels, and keep it to at most 4 steps.
- Problem analysis is naturally deductive ("Here is the problem → here is the cause → so do this"). Restate it inductively for the reader ("Do these 3 things, which together remove the cause").
- The inductive inference must not go beyond the grouping: claim no more than the grouped ideas support.

## 5. Logical order within a group

The order of a group reflects how it was produced:
- **Time order** (steps, cause → effect, first → second → third) if you got the ideas by visualising a **process**.
- **Structural order** (top → bottom, north → south, component by component) if you got them by **dividing a structure** into parts. Division must be MECE: Mutually Exclusive, Collectively Exhaustive.
- **Degree order** (most → least important or severe) if you got them by **classifying** things that share a characteristic.

If none of these orders fits, either the ideas don't belong together, or your thinking about them is incomplete. That is a diagnosis, not a formatting problem.

To test a list: cut each point to its essence, group the ones that say the same thing, impose the proper order, and check that nothing is missing.

## 6. Summarising a group

- **Avoid intellectually blank assertions**: "There are three problems with X", "Several factors must be considered", "The company has four objectives." They name the category without saying anything. The writer stopped thinking too early, and the reader learns nothing.
- You cannot summarise a group unless it is MECE.
- Ask: what do these ideas have in common? Do they all discuss the same subject? Involve the same activity? Act on the same object? Imply the same insight? State that **insight** as the summary.
- A good summary point inspires further thinking, so the reader asks "why?" or "how?".

## 7. Action ideas vs. situation ideas

**Action ideas** (steps, recommendations, tasks):
- Always go in **time order** (an action either has to precede another, or is done in order to achieve another).
- **Word each action as an end product you can hold in your hand**: "Inventory of all repos with Snyk SCM import, with owner" and not "Look into Snyk coverage." Vague verbs (*improve, review, ensure, address, consider, align*) hide incomplete thinking.
- Distinguish levels: if action B is done *in order to* achieve A, B goes *below* A, not beside it. Mixed levels in one list are the most common structural error.
- Keep groups to 5 or fewer. More than that usually means mixed levels.
- **Summarise actions by stating the direct effect of carrying them out** (the result), not by restating them. "Developers get fix PRs within a day for 80% of fixable criticals" and not "Implement the automation."

**Situation ideas** (findings, conclusions, facts):
- Group by structural similarity: same subject, same predicate, or same kind of judgement.
- State the narrow category that these, and only these, ideas fall into, then state the inference that the similarity implies.

## 8. Presenting the pyramid on the page

- Headings reflect the divisions of thought in the pyramid. Every heading at one level is the same kind of idea. Phrase headings as short **points**, not topic labels, so the table of contents reads as a summary.
- Don't use a heading for a single item at its level (one subsection is no subsection).
- Set out the key-line points in the introduction, and give each key-line section a short mini-introduction.
- Show the transitions: reference back ("Having established that the ignores can't be centralised, …"), summarise sections, and state the next steps at the end.
- Decimal numbering, indentation and bullets are fine, but they must match the hierarchy of ideas.
- Slides: one point per slide, with the message as the slide title. Storyboard from the pyramid: intro → key line → next level.

## 9. Review checklist

Check, in this order:
1. **Governing thought.** Is there one, and is it stated in the first few lines? Could a reader who stops after the intro act on it?
2. **Introduction.** Does Situation contain only what the reader already accepts? Does Complication create tension? Does it lead to exactly the Question the governing thought answers? Is the intro short, with no separate "Background" dump?
3. **Key line.** Can its points be named with one plural noun? Are there 2–5 of them? Are they MECE against the governing thought? Are they ordered (time / structure / degree)?
4. **Each group.** Does the parent summarise it, with no blank assertion? Is it one kind of idea? Is it in logical order? Is it free of mixed levels of abstraction?
5. **Deduction.** Is it used only below the key line, with no more than 4 steps?
6. **Actions.** Is each worded as an end product? Is each group summarised by its effect?
7. **Uncertainty** (if the doc has any): is each open point a decidable question, placed under the step or decision it gates, with a hypothesis, a verification method, and the consequence of each answer? (See `planning-under-uncertainty.md`.)
8. **Headings and ToC.** Do they read top-to-bottom as a summary of the argument?
9. **Close.** Does it say what the reader must decide or do, and what happens next?
