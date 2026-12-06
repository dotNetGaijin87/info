# Worked example: a "How does it work?" overview

Documentation that explains a running system, taken from brain-dump to finished wiki page. Compare it with `example-blueprint.md`: here there's no R1 or R2 and nothing to decide, but the reader still has a question, and the page answers it first.

## The brain-dump the user gave

> "Can you write the wiki page for our logging pipeline? New people keep asking how it works, and on-call never knows where to look when an alert doesn't fire. Apps log JSON to stdout. Fluent Bit on every node ships to Kafka, one topic per environment, 72h retention. Logstash parses and enriches (GeoIP, user groups from LDAP); whatever it can't parse, or OpenSearch rejects, goes to a dead-letter index. Then OpenSearch: hot 14 days, warm until day 90, then deleted (compliance wants 90). Detection rules run every 5 minutes; alerts go to #soc-alerts, sev-1 also pages through PagerDuty. Platform engineering owns Fluent Bit and Kafka, we (security engineering) own the rest. We had syslog until 2024. The current page is Overview / Architecture / Components / Config / Troubleshooting / FAQ and nobody reads it."

## Step 2: The reader and the question

| Element | Content |
|---|---|
| Reader | Engineers joining security engineering or the on-call rota. They know Kafka and OpenSearch in general, not our setup. It's a wiki page, so the question has to be *planted*. |
| Pattern | "How does it work?" (Minto Ch. 8, a variant of position 3): S = we have an objective; C = we run a system to achieve it; Q = how does it work? |
| Situation | The SOC relies on alerts built from application logs to spot attacks within minutes. |
| Complication | Between an app and the analyst, a log line passes through five stages on four systems run by two teams, so when an alert doesn't fire, nobody knows where to look. |
| Question | (How does a log line become an alert, and where do I look when one goes missing?) |
| Kept out of the body | The move off syslog in 2024: history that doesn't lead to the question. Config paths, topics and owners: reference material, so an appendix. |

## Draw the picture first

A structure is described in the order its parts function (Minto's radar example), so follow one log line through the system:

```text
app ─► Fluent Bit ─► Kafka ─────► Logstash ───────► OpenSearch ────► detection rules ─► #soc-alerts
stdout  every node    logs-<env>   parse, enrich     hot 14 d          every 5 min        PagerDuty (sev-1)
JSON                  72 h         │                 warm to day 90
                                   └─► dead-letter index (parse failures, rejected documents)
```

The picture also shows the governing thought. Every stage either passes a line on or keeps it somewhere on-call can check: what the pod wrote, Fluent Bit's disk buffer and Kafka's 72 hours, the dead-letter index, the alert history. The blank version would be "The pipeline has five components."

## Step 4: The pyramid shown to the user

```text
S: The SOC relies on alerts built from application logs to spot attacks within minutes.
C: A log line passes through five stages on four systems run by two teams; when an alert
   doesn't fire, nobody knows where to look.
Q: (How does a log line become an alert, and where do I look when one goes missing?)
A: Every log line takes the same five-stage path, and each stage keeps what it can't pass
   on somewhere on-call can check.
├─ 1. Apps write one JSON object per line to stdout
│     ├─ That format is the only contract between app teams and the pipeline
│     └─ Where to look: kubectl logs shows exactly what the app wrote
├─ 2. Fluent Bit ships every line to Kafka's 72-hour buffer
│     ├─ An outage further down delays logs instead of losing them
│     └─ Where to look: consumer lag on logs-<env>; Fluent Bit's disk buffer on the node
├─ 3. Logstash turns each line into an enriched event or a dead letter
│     ├─ The detection rules depend on the GeoIP and LDAP-group fields it adds
│     └─ Where to look: the dead-letter index, which keeps the parse error with each line
├─ 4. OpenSearch keeps every event searchable for 90 days
│     ├─ Hot for 14 days, warm until day 90, then deleted: the compliance minimum
│     └─ Where to look: rejected documents (mapping conflicts) land in the dead-letter index too
└─ 5. Detection rules turn matches into alerts within five minutes
      ├─ Every alert goes to #soc-alerts; sev-1 also pages
      └─ Where to look: the alert history, including alerts whose notification failed
```

Check:

- Key line = **parts** of the system, in the order a log line meets them, matching the diagram from left to right.
- The governing thought is an insight about how the system works, not a statement about the page.
- Every part has the same two supports: what it guarantees, and where to look. Troubleshooting lives under the part it concerns, the way open points live under the step they gate in a blueprint. The old FAQ answers moved the same way, and the questions nobody asks were dropped.
- The syslog history is gone. Config values and owners go to the appendix, in the same stage order.

## What was wrong with the old page

The old outline was Overview / Architecture / Components / Config / Troubleshooting / FAQ.

- It had no governing thought. "Overview" and "Architecture" overlap, and both are introduction material.
- The sections are different kinds of idea (a description, a list of tools, settings, problems, questions), so no plural noun covers them and nothing can summarise them.
- Components were listed by tool, not in the order a log line meets them.
- Troubleshooting and FAQ were dumps, cut off from the parts they concern.

## From points to headings

| Key-line point (full sentence) | Heading |
|---|---|
| Apps write one JSON object per line to stdout | 1. Apps: one JSON object per line |
| Fluent Bit ships every line to Kafka's 72-hour buffer | 2. Fluent Bit and Kafka: a 72-hour buffer |
| Logstash turns each line into an enriched event or a dead letter | 3. Logstash: enriched event or dead letter |
| OpenSearch keeps every event searchable for 90 days | 4. OpenSearch: 90 days of searchable events |
| Detection rules turn matches into alerts within five minutes | 5. Detection rules: alerts within five minutes |

The same form throughout: *system: what it guarantees*, as a noun phrase.

## Step 5: The finished page (abridged)

> # Logging pipeline: five stages from log line to alert
>
> The SOC relies on alerts built from application logs to spot attacks within minutes. Between an app and the analyst, though, a log line passes through four systems run by two teams, so when an alert doesn't fire, it isn't obvious where to look.
>
> Every log line takes the same five-stage path, and each stage keeps what it can't pass on somewhere you can check:
>
> 1. Apps write one JSON object per line to stdout.
> 2. Fluent Bit ships every line to Kafka's 72-hour buffer.
> 3. Logstash turns each line into an enriched event or a dead letter.
> 4. OpenSearch keeps every event searchable for 90 days.
> 5. Detection rules turn matches into alerts within five minutes.
>
> *(the diagram)*
>
> ## 1. Apps: one JSON object per line
>
> Each app writes one JSON object per line to stdout, and that format is the only contract between app teams and the pipeline. A line that isn't valid JSON can't be parsed, so it never reaches search or the rules. It isn't lost, though: Logstash files it as a dead letter (stage 3).
>
> **Where to look:** `kubectl logs <pod>` shows exactly what the app wrote.
>
> ## 2. Fluent Bit and Kafka: a 72-hour buffer
>
> Those JSON lines leave the node straight away. Fluent Bit runs on every node and ships each line to the Kafka topic for its environment, and Kafka keeps 72 hours of them. So when Logstash or OpenSearch is down, logs arrive late instead of not at all.
>
> **Where to look:** consumer lag on `logs-<env>` shows whether lines are waiting in Kafka. If Kafka itself was unreachable, Fluent Bit's disk buffer on the node holds what it couldn't send.
>
> *(sections 3–5 follow the same shape: the stage's point in full, then where to look)*
>
> ## Appendix: Reference
>
> | Stage | System | Owner | Config | Key settings |
> |---|---|---|---|---|
> | 1 | Apps | App teams | the team's logging library | JSON lines to stdout |
> | 2 | Fluent Bit, Kafka | Platform engineering | `platform/fluent-bit/`, `platform/kafka/` | topic `logs-<env>`, 72 h retention |
> | 3 | Logstash | Security engineering | `secops/logstash/pipelines/` | dead-letter index `logs-dlq-*` |
> | 4 | OpenSearch | Security engineering | `secops/opensearch/ism/` | hot 14 d, warm to day 90, then delete |
> | 5 | Detection rules | Security engineering | `secops/rules/` | every 5 min; #soc-alerts; sev-1 pages |

Check:

- The title gives the searchable name first and the point after the colon.
- No "Overview" heading: the introduction is the first two paragraphs.
- Each section's first paragraph states its point in full and reads without the heading. Section 2 opens by picking up "JSON lines" from section 1, instead of announcing "This section describes Fluent Bit."
- Owners and config live in one reference table, in stage order, outside the argument.

The same page in Japanese is worked through in `japanese.md` §7.
