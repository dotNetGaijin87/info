---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

I need a wiki page for our security team's Confluence that explains how login works with our Keycloak setup. New people keep asking me the same questions, so the page should let someone who joined last week understand the flow and know where to look when a login breaks. Write the whole page, don't stop to ask me things, just tell me what you assumed. Save it as keycloak-login-flow.md.

My notes, in no particular order:
- realm is "corp", runs on our EKS cluster (namespace iam), 3 replicas, Postgres on RDS
- internal apps are OIDC clients in the corp realm, ~40 of them, a few legacy ones still SAML
- users don't have Keycloak passwords, Keycloak brokers to Entra ID (identity provider alias "entra"); MFA is enforced by Entra conditional access, not Keycloak
- first login of a user goes through our custom first-broker-login flow: creates the user, links the Entra account, no review profile screen
- groups come from Entra via the token's groups claim, mapped to realm roles by IdP mappers (e.g. sec-engineers -> role security-admin)
- apps get an access token (5 min) + refresh token; SSO session idle 30 min, max 10 h
- apps validate tokens against the realm JWKS endpoint, most use the shared oidc-middleware library
- logout: back-channel logout is on for apps that support it, others just wait until the token expires
- before 2023 we used ADFS directly, the migration took 8 months, some apps still have "adfs" in their config names
- common breakages: redirect URI mismatch after an app moves domains, clock skew on old VMs -> token "not yet valid", user removed from an Entra group but keeps the role until next login, Entra conditional access blocks people on unmanaged devices
- logs: Keycloak events go to OpenSearch index keycloak-events-*, Entra sign-in logs are in the Entra portal, app side depends on the app
- owners: IAM team owns Keycloak and the corp realm, each app team owns its client config
