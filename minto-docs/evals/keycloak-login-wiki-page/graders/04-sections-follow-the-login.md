---
type: llm
focus: trace
weight: 1
---

The main sections of keycloak-login-flow.md follow one login in the order it happens: the app sends the user to Keycloak, Keycloak hands off to Entra, Keycloak creates or updates the user and roles, the app gets and checks tokens, and the session ends
