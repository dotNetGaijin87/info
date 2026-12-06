# The pyramid rules and how to present them

Condensed from Barbara Minto, *The Pyramid Principle: Logic in Writing, Thinking and Problem Solving* (Parts 1, 2 and 4, Appendix C). Page numbers refer to that edition.

## Contents

1. Why a pyramid
2. The three rules
3. Vertical relationship: question and answer
4. Horizontal relationship: deduction vs. induction
5. Logical order within a group
6. Summarising a group (and blank assertions)
7. Action ideas vs. situation ideas
8. Presenting the pyramid on the page
9. Writing the prose
10. Review checklist

---

## 1. Why a pyramid

- The mind can hold about seven items in short-term memory, and three is a convenient number. Once a list grows past four or five items, readers start grouping it themselves, often not the way you meant.
- If the writer doesn't give the reader the pattern, the reader has to invent one. So give the summary **first**, then the supporting ideas: **top-down**.
- Every document should therefore form a pyramid under a single thought, the *governing thought*. The key to clear writing is to slot ideas into this form and test it against the rules **before** writing.
- The test of the result (p.29): with the introduction, the governing thought and the key-line points up front, the reader gets your entire thinking in about 30 seconds, and can scan the rest knowing nothing important will jump out later. "If your entire thinking is not clear to the reader in the first 30 seconds of reading, you should rewrite."

## 2. The three rules

1. **Ideas at any level must be summaries of the ideas grouped below them.**
2. **Ideas in each grouping must always be the same kind of idea**, so they can be named with one plural noun: reasons, steps, parts, problems, changes, risks.
3. **Ideas in each grouping must always be logically ordered**: in time, structural, or degree order (see §5).

## 3. Vertical relationship: question and answer

- An *idea* is a statement that raises a question in the reader's mind ("Why?", "How?", "How do you know?", "Which?").
- Each point is answered by the group beneath it, horizontally, until the reader has no more questions. This is a question-and-answer dialogue with the reader.
- **Never answer a question before the reader has it**, and never raise one you don't answer.
- The top point answers the question the reader already has (or that the introduction plants), and the introduction (S-C-Q) leads to that question.
- **The body holds only ideas** (Ch. 3, caveat 4). "What happened" is not an idea, because it isn't the product of thinking. Put the chronology the reader needs into the introduction, and any detailed timeline into an appendix. Events belong in the body only as cause and effect you worked out.
- **Don't put in the body what the reader already knows** (Ch. 3, caveat 5). If a lower-level point rests on something the reader knows, that knowledge belongs in the introduction, and leaving it out has probably distorted the question.

## 4. Horizontal relationship: deduction vs. induction

A group answers its parent's question in one of two ways, never both at once.

**Deductive**: a chain of reasoning:

1. A statement about the world (premise or rule).
2. A statement about the subject of the first (case).
3. The implication (therefore…).

Summarised by taking the last point and adding "because…": "We should do C, because A and B."

**Inductive**: a set of like ideas (the same kind of thing) from which you infer a conclusion. "Kafka, Postgres and Redis all lack automated failover → our stateful tier has no HA story."

- **Prefer induction on the key line.** Deduction forces the reader to hold steps 1 and 2 in mind before getting the point, and long chains wear them out. Keep deduction for lower levels, and to at most 4 steps. An inductive group has at most 5 points.
- Problem analysis is naturally deductive ("Here is the problem → here is the cause → so do this"). Restate it inductively for the reader ("Do these 3 things, which together remove the cause").
- The inductive inference must not go beyond the grouping: claim no more than the grouped ideas support.

## 5. Logical order within a group

The order of a group reflects how it was produced:

- **Time order** (steps, cause → effect, first → second → third) if you got the ideas by visualising a **process**.
- **Structural order** if you got them by **dividing a structure** into parts. Division must be MECE: Mutually Exclusive, Collectively Exhaustive. Then order the parts (Ch. 6, pp.82–86):
  - **as they function**, when the parts work together. Minto describes a radar set as modulator → oscillator → antenna → receiver → indicator, the order in which they act. For a software system, follow one request, event or record through it;
  - **as they appear on the diagram** (top → bottom, left → right) when they don't act in sequence;
  - for simultaneous changes to a structure, **in the order you would draw them** on a blank sheet of paper.
- **Degree order** (most → least important or severe) if you got them by **classifying** things that share a characteristic.

If none of these orders fits, either the ideas don't belong together, or your thinking about them is incomplete. That is a diagnosis, not a formatting problem. Imposing an order also exposes items that are news rather than ideas, and ideas that are missing.

To test a list: cut each point to its essence, group the ones that say the same thing, impose the proper order, and check that nothing is missing.

## 6. Summarising a group

- **Avoid intellectually blank assertions**: "There are three problems with X", "Several factors must be considered", "This page describes the pipeline." They name the category without saying anything. The writer stopped thinking too early, and the reader learns nothing.
- You cannot summarise a group unless it is MECE.
- Ask: what do these ideas have in common? Do they all discuss the same subject? Involve the same activity? Act on the same object? Imply the same insight? State that **insight** as the summary.
- A good summary point inspires further thinking, so the reader asks "why?" or "how?".

## 7. Action ideas vs. situation ideas

**Action ideas** (steps, recommendations, tasks):

- Always go in **time order** (an action either has to precede another, or is done in order to achieve another).
- **Word each action as an end product you can hold in your hand**: "Inventory of all repos with Snyk SCM import, with owner" and not "Look into Snyk coverage." Vague verbs (*improve, review, ensure, address, consider, align*) hide incomplete thinking.
- Distinguish levels: if action B is done *in order to* achieve A, B goes *below* A, not beside it. Mixed levels in one list are the most common structural error. Don't overdo it, though: separate the levels where that shows the structure, not everywhere.
- Keep groups to 5 or fewer. More than that usually means mixed levels.
- **Summarise actions by stating the direct effect of carrying them out** (the result), not by restating them. "Developers get fix PRs within a day for 80% of fixable criticals" and not "Implement the automation."

**Situation ideas** (findings, conclusions, facts):

- Group by structural similarity: same subject, same predicate, or same kind of judgement.
- State the narrow category that these, and only these, ideas fall into, then state the inference that the similarity implies.

## 8. Presenting the pyramid on the page

The reader's eye sees the logic before the mind takes it in, so the layout should show the hierarchy of ideas, and nothing else (Part 4).

### 8.1 Choose the devices by size (pp.171–176)

- **Short document**, fewer than about two paragraphs supporting each key-line point: no headings. State each point in bold at the start of its paragraph (Minto underlined them), so the points jump out.
- **Longer document**: headings for the key-line points. Below that, numbered paragraphs or bullets, but only where they help.
- **List the key-line points in the introduction** once the document runs past about seven paragraphs, and do the same at the start of any long section.
- The table of contents should read as a précis of the argument. "Introduction / Background / Findings / Conclusions / Recommendations" says nothing.

### 8.2 Headings (pp.174–176)

1. **Never one of anything.** A single subsection, numbered paragraph or bullet at a level is not a group. A heading signals that its idea is one of several that together support the point above.
2. **Parallel form.** All headings in one group take the same grammatical form: if the first starts with a verb, they all do. The parallelism holds within a group, not across groups.
3. **Only the essence.** Headings "are meant to remind, not to dominate". Minto's example: "Appoint a Full-Time Chief Executive" is a heading; "Appoint a Full-Time Chief Executive to Provide Clear Central Authority" is "way too many words for the purpose". The pyramid's points are full sentences; a heading is that point cut to its core, usually 3–7 words (a practical range; the book gives examples, not a number). In documentation, short headings also keep the sidebar, table of contents and anchor links usable.
4. **Headings stand outside the text.** Readers skim them, so the text can't depend on them: the whole document should read smoothly with the headings deleted. Under "Appoint a Full-Time Chief Executive", don't open with "This action will go far toward clarifying …". Let the first words show that you are turning to a new point, and state the section's point in full in its first paragraph.
5. **Introduce every group of headings.** Never put a section heading directly under the title, or a subsection heading directly under a section heading. First say what the group will show.
6. **Don't overdo it.** Minto calls this the most important rule. Use headings only where they help the reader keep the divisions of thought in mind. Often nothing below section level is needed.
- No "Introduction" or "Background" headings: they overlap, and the first paragraphs are obviously the introduction.

### 8.3 Points stated in full (p.177)

Wherever points are stated in full (bold lead sentences, the key-line preview, slide titles):

- each answers exactly the question raised by the point above, and no more;
- each is as sparse as it can be: "If you find yourself with more than a dozen words, or more than one subject and predicate, think again."

### 8.4 Transitions (pp.182–188)

- Give each key-line section a short introduction: a brief S-C-Q story scaled to where the reader now stands, or a sentence picking up the previous section's main idea.
- **Relate what sections say, not what they do.** Not "This chapter has looked at the need for priorities. The next chapter looks at how these priorities should be set," but a sentence that carries the previous idea into the next one.
- **Reference backward** by picking up a key word or phrase from the preceding point: "The problems stemming from lack of full-time leadership are compounded by overlapping responsibility assignments."
- **Summarise** a long or complicated section before moving on, restating its main idea and tone, not listing what it covered.
- A conclusion is optional if the introduction and body do their job. If you write one, don't restate what the document did ("This report has outlined …"); leave the reader with what they can now do, and the next steps.

### 8.5 Slides (Ch. 11)

- One message per slide, stated across the top as a full sentence. Full-sentence titles belong on slides, not as page headings.
- Keep text slides short: about six lines or 30 words.
- Storyboard from the pyramid: introduction → key line → next level.

## 9. Writing the prose

From Chapter 12. Once the pyramid is right, you know the points and their order; what's left is putting them into words. Readers understand a passage by building a mental picture of it as they go, and if they can't "see" what is being said, they haven't understood it. Most bad business and technical prose skips the picture: it strings abstract nouns together instead of describing relationships the reader can see.

The technique:

1. **Create the image.** Before writing a point, picture what it describes: usually a few boxes, lines and arrows (a flow, a before and after, parts acting on each other).
2. **Copy the image in words.** Describe what the picture shows, in the order the eye would take it in.
3. **Repair foggy sentences the same way.** Pick out the concrete nouns, sketch how they relate, and rewrite the sentence to say what the sketch shows.

Minto's example: "A primary area of potential improvement is improving cost-effectiveness of field sales-force deployment (and organization) to reflect the need for redefined selling missions at store and indirect levels dictated by changes in the trade environment." The concrete nouns are the sales force, the stores and the changed trade environment, and the sketch shows salesmen and stores inside a new environment. Rewritten: "We must redeploy the sales force to match the new trading environment."

A technical example: "Enhanced observability of authentication flows is achievable via correlation of IdP event data with application-level session telemetry." The nouns are the IdP's login events and the apps' session logs, and the sketch is two streams joined on one ID. Rewritten: "If the IdP's login events and the apps' session logs carry the same session ID, we can follow each login from the IdP into the app."

Technical language is fine when the reader is a specialist. But "overloading it with jargon and employing a tortuous and cramped style is largely a matter of fashion, not of necessity."

## 10. Review checklist

Check, in this order:

1. **30-second test.** Does the reader have the governing thought and the key-line points within the first 30 seconds of reading? Could a reader who stops after the introduction act on it?
2. **Introduction.** Does the situation open with a statement the reader will accept as true? Does the complication create tension? Does it lead to exactly the question the governing thought answers (reminded for a known reader, planted for a wide one)? Is it as short as the reader allows, with no "Background" or "Overview" section and no history the question doesn't need?
3. **Key line.** Can its points be named with one plural noun? Are there 2–5 of them? Are they MECE against the governing thought? Are they ordered (time / structure / degree)? For documentation: is it the pattern the reader's question calls for (parts in the order they function, steps, changes, causes)?
4. **Each group.** Does the parent summarise it, with no blank assertion? Is it one kind of idea, in logical order, free of mixed levels of abstraction? Is anything in it news or chronology rather than an idea?
5. **Deduction.** Is it used only below the key line, with no more than 4 steps?
6. **Actions.** Is each worded as an end product? Is each group summarised by its effect?
7. **Problems.** Does every problem come with a solution? Minto: "you never want to present problems without also offering solutions."
8. **Uncertainty** (if the doc has any): is each open point a decidable question, placed under the step or decision it gates, with a verification that will give a clear yes or no, and the consequence of each answer? (See `planning-under-uncertainty.md`.)
9. **Headings and layout.** Does the table of contents read as a summary of the argument? Are headings short, parallel within each group, never single, never back to back? Does each section state its point in its first paragraph, readable without the heading?
10. **Transitions and prose.** Do section openings carry ideas forward instead of announcing what the section does? Can you picture what each sentence describes?
11. **Close.** Does it say what the reader must decide or do, and what happens next? Are registers, timelines and reference tables outside the argument?
12. **Japanese** (if applicable): is the register the same throughout, and does each group of headings use one form? (See `japanese.md`.)
