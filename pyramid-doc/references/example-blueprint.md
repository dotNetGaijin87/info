# Worked example: a blueprint written under uncertainty

This shows the full path from brain-dump to finished document. The domain (SSO rollout) is deliberately different from typical security-tooling blueprints, so you can see the method rather than copy content.

## The brain-dump the user gave

> "We need to move our 14 internal apps to Keycloak SSO. Management wants it this year after the audit finding about orphaned accounts. Some apps support OIDC, some only SAML, two are legacy with their own user tables, not sure about those. Also not sure if we federate with Azure AD or make Keycloak the source of truth. HR system might be able to push leavers, haven't checked. Need a blueprint for the architecture board next month."

## Step 2: Problem definition

| Element | Content |
|---|---|
| Opening scene | 14 internal apps, each with its own login and user store; the joiner/mover/leaver process is manual per app |
| Disturbing event | Audit found 37 accounts of people who had left still active; management mandated SSO this year |
| R1 | Leavers keep access for weeks; there's no single view of who can access what |
| R2 | Every app authenticates via Keycloak; a leaver loses all access within 1 hour of HR offboarding; access is reportable from one place |
| Done so far | Keycloak chosen (decided); nothing built |
| Reader position | #3: knows the solution (Keycloak SSO), needs to know how to implement it, under unknowns |
| Question | How do we move all 14 apps to Keycloak and close the leaver gap, given what we haven't verified yet? |

## Status sort

- **Decided:** Keycloak is the IdP. Deadline is year-end. R2 as above.
- **Assumptions:** the 9 OIDC-capable apps really are configurable without code changes (A-1).
- **Open (each changes the design):**
  - OP-1: Azure AD federation, or Keycloak as the source of identities? → changes where users and groups are mastered, and the deprovisioning path.
  - OP-2: Can the HR system emit leaver events (webhook/SCIM)? → decides whether deprovisioning is event-driven or a nightly sync.
  - OP-3: Can the two legacy apps sit behind a proxy (header auth), or do they need code changes? → changes effort and timeline for wave 3.
- **Dropped as trivia:** "Which Keycloak theme?" (changes nothing structural).

These open points came from walking the **process** (joiner → authenticate → authorise → leaver) and the **structure** (app types × protocol). They did not come from brainstorming.

## Step 4: The pyramid shown to the user

```
S: 14 apps each manage their own logins; leavers are removed by hand, app by app.
C: The audit found 37 leaver accounts still active; we must be on SSO by year-end, with
   leavers cut off within an hour (R2).
Q: (How do we get there, given what we haven't verified?)
A: Migrate in three waves, easiest first. Keycloak and the 1-hour leaver target are fixed.
   The identity source and the HR integration are settled by a 2-week spike before wave 1;
   the legacy apps' approach is settled during wave 2, so it never blocks the first 9 apps.
├─ 1. A two-week spike fixes where identities come from and how leavers reach Keycloak
│     ├─ OP-1 identity source (hypothesis: federate Azure AD, since HR already feeds it)
│     ├─ OP-2 leaver events (hypothesis: HR has SCIM; fallback: nightly sync = 24h, misses R2)
│     └─ Gate: federation → design A; Keycloak-as-source → design B. Common: realm, roles model
├─ 2. Wave 1 puts the 9 OIDC apps on SSO by <date> and removes their local logins
│     └─ A-1: no code changes needed (checked on the first 2 apps)
├─ 3. Wave 2 adds the 3 SAML apps and decides the legacy-app approach
│     └─ OP-3 proxy vs. code change (hypothesis: proxy works for one, not the other)
└─ 4. Wave 3 closes the last 2 apps and proves R2 with an access report and a leaver drill
```

Check:
- Key line = **steps**, in time order. Each is an end product.
- Open points sit under the step they gate, each with a hypothesis.
- The governing thought is a real answer, even though 3 things are unknown.
- No "Background", "Considerations" or "Open questions" sections.

## Step 5: The finished document (abridged)

> # SSO for all 14 internal apps by year-end, in three waves after a two-week spike
>
> Each of our 14 internal apps manages its own logins, and leavers are removed by hand, app by app. In March's audit, that left 37 former staff with active accounts. We've committed to moving every app to Keycloak by year-end, so that a leaver loses all access within an hour of HR offboarding them, and access can be reported from one place.
>
> We propose to migrate in three waves, easiest first. Keycloak and the one-hour target are fixed. Two design questions, where identities are mastered and how leaver events reach Keycloak, are settled by a two-week spike before wave 1. The approach for the two legacy apps is settled during wave 2, so it never blocks the first nine.
>
> 1. A two-week spike fixes where identities come from and how leavers reach Keycloak
> 2. Wave 1 puts the 9 OIDC apps on SSO and removes their local logins
> 3. Wave 2 adds the 3 SAML apps and decides how to handle the legacy apps
> 4. Wave 3 closes the last two apps and proves the one-hour leaver target
>
> ## 1. A two-week spike fixes where identities come from and how leavers reach Keycloak
>
> Both questions change the architecture of every later wave, so we answer them first, in a time box.
>
> **OP-1. Should Keycloak federate Azure AD, or be the source of identities?** Hypothesis: federate, because HR already provisions Azure AD and we'd avoid a second master. Verified by a test realm federating a staging AD with 2 pilot apps (owner: J. Novak, week 1).
> **OP-2. Can HR emit leaver events Keycloak can consume?** Hypothesis: yes, via SCIM. If not, a nightly sync gives a 24-hour cut-off, which misses R2; we'd then need …
>
> **Gate:** If we federate → design A (groups mastered in AD, Keycloak maps roles). If Keycloak is the source → design B (Keycloak admin owns groups; HR feeds it directly). Either way: one realm, a role-per-app model, and a standard client template.
>
> *(sections 2–4 follow the same shape)*
>
> ## What we need from the board
> - Approval of the wave plan and the spike, by 15 Jan
> - A named owner on the HR-systems side for OP-2
>
> ## Appendix A: Open-points register
> | ID | Question | Gates | Hypothesis | Verify by | Owner | Due | Status |
> |---|---|---|---|---|---|---|---|
> | OP-1 | Federate Azure AD or Keycloak as source? | Step 1 → all waves | Federate | Test realm + 2 pilot apps | J. Novak | Wk 1 | Open |
> | … | | | | | | | |
