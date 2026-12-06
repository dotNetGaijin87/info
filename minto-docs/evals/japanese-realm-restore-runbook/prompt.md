---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Our Tokyo on-call team needs a runbook, in Japanese, for when someone deletes a Keycloak realm by accident (it happened once in staging and nobody knew what to do). Readers are on-call engineers who know Kubernetes but not much about Keycloak. Write the full runbook in Japanese and save it as realm-restore-runbook.md. Don't wait for my answers, just list what you assumed.

What we have:
- Keycloak 25 on EKS, namespace iam, Postgres on RDS
- a CronJob exports every realm at 02:00 JST with kc.sh export, to s3://acme-iam-backups/realm-exports/<date>/ (includes users and credentials)
- RDS automated snapshots every 6 hours
- restoring the realm export is the fast path, about 20 minutes: import with kc.sh import from a one-off pod (the job template is in the iam-tools repo, jobs/realm-import.yaml)
- you lose whatever changed since 02:00 (new users, new clients, role changes). Users who first logged in after 02:00 just get recreated on their next login through Entra, so that's fine. New clients have to be recreated by hand from the app team's terraform
- restoring an RDS snapshot is the slow path (1-2 h, needs a DB failover and a Keycloak restart), only if the export is missing or corrupt
- client secrets come back with the export, so apps don't need new secrets
- after the import: check you can log in to the test client "smoke-test" in the realm, check the Entra identity provider still works, check the keycloak-events index shows LOGIN events again
- tell #iam-incidents at the start and when done, page the IAM team lead if the fast path fails
