# Documentation: documents that explain, instruct or report

Most of Minto's book is about documents that recommend action. Documentation looks different: often nothing is wrong and nothing has to be decided. But the reader still arrives with a question ("How does this work?", "How do I do X?", "What changes for me?", "What happened?"), so the document still answers it first and builds the support beneath. This file maps the common documentation types to the book's patterns. Where the book is silent (reference material), the rule is marked as this skill's own.

## Contents

1. What changes for documentation
2. Choosing the pattern
3. "How does it work?": system and architecture overviews
4. "How do I do X?": how-tos, runbooks, onboarding
5. "What changes for me?": migration and change guides
6. "Why did it happen, and what now?": postmortems and incident reports
7. Reference material and READMEs
8. Documents that mix types
9. Anti-patterns

---

## 1. What changes for documentation

- **The question is planted, not reminded.** A wiki page or a README has no named reader who asked you something. For wide circulation, Minto says, "the job is not so much to remind the reader of the question as to plant one" (Ch. 4). Assume a moderately well-informed reader (for engineering docs: a competent engineer from outside your team), open with something they'll accept as true, and let the complication raise the question.
- **R1 and R2 may not exist.** Skip the problem-definition framework when nothing is wrong, and keep the S-C-Q story. For "How does it work?" Minto gives the shape: S = we have an objective; C = we are installing (or run) a system to achieve it; Q = how does it work? (Ch. 8, p.134).
- **The governing thought still has to say something.** "This page describes the logging pipeline" is a blank assertion about the document. "Every log line takes the same five-stage path, and each stage keeps what it can't pass on somewhere you can check" is an answer.
- **Lookup material sits outside the argument**, the way timing and staffing do in a proposal: config values, field lists, owners and timelines go in an appendix or a reference section.
- **Draw before you write.** Explanatory documents describe structures and processes. Lay them out as a picture first, then describe what the picture shows (Ch. 6, Ch. 12, Appendix B).

## 2. Choosing the pattern

| Reader's question | Typical doc | Key line | Order | Outside the logic |
|---|---|---|---|---|
| How does it work? | architecture or system overview; design doc for a built system | **parts** (stages, components) | the order they function, or as on the diagram | config values, owners, capacity numbers |
| How do I do X? | how-to, runbook, onboarding, setup guide | **steps**, each a result the reader can check | time | full commands, option lists, contacts |
| What changes for me? | migration guide, change notice, release notes | **changes** (before → after) | time if sequential; otherwise the order you'd draw them | full before/after inventories |
| Why did it happen, and what now? | postmortem, incident report, root-cause analysis | **causes** (each with its fix) or **changes** (each with the cause it removes) | cause → effect, or degree of impact | the full timeline, raw data |
| Where is X? | config or API reference, glossary | none: **entries**, not an argument | the structure being referenced, or alphabetical | (all of it is reference) |

Then use the section for that pattern below.

## 3. "How does it work?": system and architecture overviews

**Introduction.** S = the objective the system serves, which the reader will nod along to. C = the system we run to achieve it, and why understanding it matters (it spans several teams, it fails in ways that are hard to locate, a new team is taking it over). Q (implied) = How does it work? Often: …and where do I look when it doesn't? A = the insight about how it works, then the parts.

**Key line: the parts, in structural order** (Ch. 6, pp.82–85).

- Divide the system MECE: no overlaps, nothing left out at this level.
- Order the parts **as they function**: follow one request, event or record through the system. Minto describes a radar set as modulator → oscillator → antenna → receiver → indicator, because that is the order in which they act. For software, that's the request path or the data flow.
- If the parts don't act in sequence (services side by side), describe them **as they appear on the diagram**, top to bottom and left to right, and draw the diagram so that the order makes sense.
- Keep 2–5 parts at the top level. If you have eight components, group them into stages ("getting logs off the node", "making them searchable", "turning them into alerts") and put the components under the stages.

**Each part's section** answers the reader's question about that part: usually what it does for the whole (its point), then how, then what the reader needs in order to work with it (where to look when it breaks, what not to touch). Give every part the same substructure, so the reader learns where to find things.

**Draw first.** The diagram isn't decoration: it's the image the prose copies (Ch. 12). Put it right after the key-line preview, and use one order everywhere: in the diagram, the preview and the sections.

Skeleton:

```text
Title: <searchable name>: <the point>    e.g. "Logging pipeline: five stages from log line to alert"
Introduction: S (objective) · C (the system, and why understanding it matters) · A (the insight)
              · key-line preview · diagram
1..n  One section per part, in functional or diagram order
      Heading: <part>: <what it guarantees>, in the same form for every part
      First paragraph: the part's point in full, then how it works
      The same substructure in every part (e.g. "Where to look")
Appendix: Reference    config, owners, endpoints, in the same order as the parts
```

`example-overview.md` works through a full example.

**Design docs for something not yet built** combine this pattern with `planning-under-uncertainty.md`. The question becomes "How will it work, and what is still open?" The key line is the parts, and each decision or open point goes under the part it affects, just as open points go under the step they gate in a blueprint.

## 4. "How do I do X?": how-tos, runbooks, onboarding

A "how to" document always has **steps** on its key line (Ch. 4, p.53). The introduction takes one of two shapes:

- **Something new** (setup, onboarding, a first deploy): S = you need to do X; C = you aren't set up for it yet; Q = how do I get set up?
- **Giving direction** (a runbook, a request to another team): S = we want X; C = for that, you need to do Y; Q = how do I do Y? The question is planted, not reminded.

**The answer first, even in a runbook.** The reader of a runbook is under pressure, so the governing thought is what to do, in one line: "When consumer lag on logs-prod passes 30 minutes, scale Logstash first; diagnose only after the lag is falling." Then the steps.

**Steps as end products.** Word each step so the reader can check it's done: "Logstash runs 6 pods and the lag is falling", not "Scale Logstash". A step the reader can't verify is the runbook version of "Investigate X".

**Levels of action** (Ch. 7, pp.104–107). If step B is done *so that* step A can happen, B goes under A, not beside it. Keep each level to five steps or fewer: a flat list of fourteen commands is a sign of mixed levels. Prerequisites the reader has to *do* are the first step; prerequisites they already *have* (access, tools) belong in the introduction.

**Branches.** When what to do depends on what the reader finds, write a gate, as in `planning-under-uncertainty.md` §6: "If the lag is on one partition only → 3a; otherwise → 3b." Say what is common to both branches.

Skeleton:

```text
Title: <task>: <outcome>    e.g. "Restoring a deleted Keycloak realm: back online in 20 minutes"
Introduction: S (when this applies, and what the reader already has) · C · A (the outcome and
              the shape of the procedure) · step preview
1..n  Steps in time order, each worded as a result the reader can check
      Sub-steps under the step they serve; gates where the procedure branches
Reference: full commands, option lists, contacts
```

## 5. "What changes for me?": migration and change guides

From Appendix B, "Describing changes to processes" (pp.226–234).

- Most readers know the current process. Then the introduction need only name it and what's wrong with it (or what's coming), and the key line is the **changes**: S = you do X today; C = X is changing (or doesn't work); Q = what changes for me?
- **Lay the before and after side by side first** (draw them). The differences between the two are the key line; writers who skip this almost always leave something out.
- **Describe only the steps that change**, not the whole process. Under each change, say how it works now, how it will work, and what the reader has to do.
- If the reader doesn't know that anything is wrong with the current process, say just enough in the introduction for them to *see* that a problem could exist. Don't open with a tour of the old system.
- Order the changes in the order the reader will meet them; if they all happen at once, in the order you'd draw them on a blank sheet (Ch. 6, p.86).
- Dates, deadlines and contacts go at the close, or in a short box near the top, outside the logic.

Skeleton:

```text
Title: <what changes>: <what the reader must do>
       e.g. "Snyk ignores move to the org policy: remove your .snyk ignores by 1 March"
Introduction: S (how it works today) · C (what's changing, and why) · A (what changes for the
              reader, in one line) · change preview
1..n  One section per change: now → then → what you do
What you need to do, by when
Appendix: before/after inventory, per-team detail
```

## 6. "Why did it happen, and what now?": postmortems and incident reports

Minto lists this among the four questions most documents answer (Exhibit 10, p.37): S = we took an action, or ran a system; C = it didn't work; Q = why not, and what should we do? The analysis behind it follows Appendix A's sequence: what is the problem → where does it lie → why does it exist → what could we do → what should we do.

- **Chronology goes in the introduction, the timeline in an appendix.** "The body can contain only ideas" (Ch. 3, caveat 4), and minute-by-minute events are not ideas. The introduction gives the reader the few events they need to reach the question (what failed, for how long, what it cost); the full timeline sits in an appendix for those who want it.
- **The governing thought is the cause and the fix**, in one or two sentences: "Logs from 40% of nodes were lost for 6 hours because a Fluent Bit upgrade dropped the disk buffer; the buffer is back, and a canary now catches the same failure within 10 minutes."
- **The key line is causes or changes.**
  - **Causes**, each with its fix beneath, when several independent things went wrong and the reader's question is "why?". Order them along the chain, cause → effect, or by degree of impact.
  - **Changes**, each with the cause it removes beneath (as the answer to "why this change?"), when the reader mostly wants to know what you're doing about it.
- A single causal chain is a deduction: keep it below the key line, and to four steps or fewer.
- "You never want to present problems without also offering solutions" (Appendix B). Every cause gets a change, or an explicit decision not to change anything, with the reason.

Skeleton:

```text
Title: <what failed>: <cause and fix>    e.g. "Missing logs on 12 March: a lost disk buffer, now restored"
Introduction: S (the service) · C (what happened: impact, duration, the essential events)
              · Q (why, and what are we doing?) · A (cause + fix) · preview
1..n  Causes, each with its change; or changes, each with the cause it removes
What we need from you (approvals, owners), next steps
Appendix: timeline, data, detection details
```

## 7. Reference material and READMEs

*This section is the skill's own rule; the book doesn't discuss reference documentation.*

Reference material (config keys, API endpoints, CLI options, glossaries, field lists) is for looking things up, not for reading through. It makes no argument, so it gets no governing thought and no key line:

- Put a short overview at the top: what this is, the one or two things most readers need, and how the reference is organised.
- Order the entries by the structure the reader will look them up in: the order of the config file or of the API's resources, or alphabetical when readers arrive with a name. Either way the list must be MECE: every key exactly once.
- Give every entry the same shape (what it is, the default, when to change it). That's parallel form, at entry level.
- In a larger document, reference sits outside the logic, in an appendix.

**A README** is usually three things stacked: a short overview ("What is this, and is it for me?"), a how-to ("How do I start?", as steps) and reference. Apply the pyramid to the first two, put the reference last, and don't let the reference crowd out the answer. The 30-second test still applies: a reader who stops after the first screen should know what this is, whether it's for them, and how to start.

## 8. Documents that mix types

Real documents often mix types: a design doc explains how something will work, records decisions and carries open points; a runbook needs a short "how it works". Keep **one governing question per document**, and make everything else serve it:

- Material that answers the governing question goes on the key line.
- Material that answers a lower-level question ("why this design?", "what if this fails?") goes under the point that raises it, the way open points go under the step they gate.
- Material that answers a different question for a different reader goes in a separate document or an appendix, with a link.

If you can't pick one governing question, you probably have two documents.

## 9. Anti-patterns

- **The topic-list page**: Overview / Architecture / Components / Configuration / Troubleshooting / FAQ. No governing thought, and the sections are different kinds of idea, so nothing can summarise them.
- **"This page describes …" openings**: a statement about the document, not about the subject. Open with the situation instead.
- **Components in arbitrary order**: alphabetical, or by owning team, when the reader needs to follow a request through them.
- **History in the body**: "In 2022 we used syslog; in 2024 we moved to …". Keep only the history that leads to the reader's question, and keep it in the introduction.
- **Troubleshooting and FAQ dumps**: problems and questions collected at the end, away from the parts they concern. Move each one under the part or step it belongs to, and drop the ones nobody asks.
- **Steps that aren't results**: "Configure the client", "Check the logs". Say what the reader will have when the step is done.
- **Headings as labels**: "Configuration", "Notes", "Considerations". Say what the section tells the reader.
