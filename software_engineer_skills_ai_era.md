# Skills That Make Software Engineers Valuable in the AI Era

Based on an interview with a Netflix engineering leader, the central
message is that **the most valuable software engineers in the AI era
will be those who can think beyond individual tasks and understand,
design, and improve entire systems.**

The interview describes a shift from hiring people who are excellent at
implementing specific features toward hiring people who can build
capabilities, platforms, and systems that allow entire organizations to
move faster.

## 1. Systems thinking

This is arguably the most important skill emphasized in the interview.

A traditional engineer might receive a task:

> Implement a new authentication feature.

A systems-thinking engineer asks additional questions:

-   Why do we need this feature?
-   What broader problem are we solving?
-   Could this capability be reused by other teams?
-   How will it behave when the number of users or tenants increases?
-   Are we solving the problem in a way that fits the organization's
    broader architecture?
-   Could we turn this implementation into a reusable platform
    capability?

The interview gives a particularly useful technique:

**Whenever you receive a task, zoom out one level.**

  -----------------------------------------------------------------------
  Immediate task                      Systems-thinking perspective
  ----------------------------------- -----------------------------------
  Implement an API                    Is this API part of a reusable
                                      capability?

  Fix a vulnerability                 How can we prevent this class of
                                      vulnerability across projects?

  Automate a process                  Can we create a platform that
                                      eliminates this manual work for
                                      multiple teams?

  Add authentication                  Can we improve the organization's
                                      overall identity and access
                                      management capabilities?

  Optimize a database query           Does the underlying data model
                                      scale with future requirements?
  -----------------------------------------------------------------------

You don't need to solve the organization's entire strategy. You just
need to understand the broader context of your own work.

**How to develop it:** - Learn system design and distributed systems. -
Study architectural patterns and trade-offs. - Understand how your
team's systems interact with other systems. - When receiving a task,
identify opportunities to make the solution reusable. - Think about how
your work affects other teams and future development.

## 2. Platform engineering and infrastructure thinking

The interview repeatedly emphasizes the importance of platforms and
common building blocks.

AI increases development velocity. More people can build more things,
and agents can contribute to development across different systems. But
this creates problems:

-   Inconsistent architectures.
-   Duplicated implementations.
-   Security vulnerabilities.
-   Poor-quality code.
-   Different interpretations of business data.
-   Inconsistent user experiences.

The solution is to provide standardized infrastructure and reusable
capabilities.

The interview calls these **paved paths**.

A paved path is a recommended, supported way of accomplishing something,
with good practices and guardrails already built in.

  -----------------------------------------------------------------------
  Area                                Paved path
  ----------------------------------- -----------------------------------
  Authentication                      Standardized OAuth2/OIDC
                                      integration

  Authorization                       Common RBAC/ABAC implementation

  Logging                             Standardized structured logging

  Security                            Standardized security scanning and
                                      vulnerability management

  Infrastructure                      Reusable Terraform modules

  Backend                             Standardized service templates

  CI/CD                               Common deployment pipelines

  AI agents                           Standardized agent instructions,
                                      tools, permissions and validation
  -----------------------------------------------------------------------

Instead of every developer independently solving the same problems,
build something that allows everyone to solve those problems
consistently.

**How to develop it:** - Learn cloud architecture (AWS/Azure). -
Understand infrastructure as code. - Learn CI/CD and developer
platforms. - Practice building reusable libraries, services and
frameworks. - Understand identity, security, observability and
deployment infrastructure.

## 3. Adaptability and generalist engineering skills

One interesting statement from the interview is:

> The days of very narrow, deep specialization feel more limited.

The speaker isn't saying that specialization is worthless. Rather,
organizations increasingly need engineers who can move across different
areas.

For example: - Backend engineers who understand frontend systems. -
Application engineers who understand infrastructure. - Security
engineers who understand application architecture. - Engineers who can
learn new technologies quickly. - Engineers who can work with AI agents
and integrate their output.

The important distinction is between knowing one particular technology
and understanding the underlying concepts.

  Narrow specialization   More adaptable capability
  ----------------------- --------------------------------
  Java developer          Backend engineering
  React developer         Frontend architecture
  AWS specialist          Cloud infrastructure
  Keycloak specialist     Identity and access management
  Jenkins specialist      CI/CD and delivery automation
  Snyk specialist         Software supply-chain security

Technology changes. Fundamental engineering concepts are more
transferable.

**How to develop it:**

Try to become T-shaped: - Deep expertise in one or two areas. - Broad
knowledge across the software development lifecycle. - Ability and
willingness to learn unfamiliar technologies.

You don't need to become equally proficient in everything.

## 4. AI and agent orchestration

The interview makes an important observation: in the future, software
development will involve both humans and agents.

Humans will increasingly be responsible for: - Defining the problems
worth solving. - Providing context. - Establishing constraints and
guardrails. - Evaluating whether the output is correct. - Ensuring the
result is valuable to the organization.

Agents will perform an increasing amount of implementation and
analytical work.

This means engineers need to understand how to design systems in which
agents can operate safely and effectively.

Important capabilities include:

1.  Agent architecture and orchestration.
2.  Context engineering.
3.  Tool integration and MCP.
4.  Agent permissions and identity.
5.  Human-in-the-loop workflows.
6.  Automated validation and evaluation.
7.  Observability and auditability.
8.  Security of agentic systems.

Agents need the same things that human developers need: documentation,
standardized processes, reliable infrastructure and clear rules.

**Good engineering infrastructure becomes even more valuable when agents
are involved.**

## 5. Security and quality engineering

The interview specifically highlights security, access and identity as
increasingly important challenges.

When more people and agents can build and deploy software, the potential
consequences of mistakes increase.

Organizations cannot rely on individual developers remembering every
security requirement. They need security to be incorporated into their
platforms and development processes.

Skills worth developing: - Secure software development lifecycle
(SSDLC). - Threat modeling (STRIDE). - Application security (OWASP). -
Identity and access management (IAM). - Software supply-chain
security. - SBOM and VEX. - Automated security testing. - Security
guardrails for AI agents.

I would particularly emphasize security automation.

For example, rather than manually checking vulnerabilities in every
project, build a standardized vulnerability-management capability that
automatically:

1.  Identifies vulnerable components.
2.  Determines whether vulnerabilities are actually applicable.
3.  Assesses their risk.
4.  Recommends remediation.
5.  Tracks remediation status.
6.  Verifies that the vulnerability has been resolved.

This combines systems thinking, platform engineering, security and AI.

## 6. Business understanding and problem identification

Another important message is that engineers should understand the actual
problem they are solving.

An engineer who simply implements requirements might produce technically
correct software that doesn't solve the most important business problem.

The interview suggests looking beyond your immediate team's
responsibilities.

For example, when implementing a feature, consider: - Who benefits from
it? - What business problem does it address? - Is this the most
important problem to solve? - How does it affect other business
domains? - Could a different solution deliver more value?

This also means understanding the perspectives of product management,
finance, operations, security and other departments.

You don't need to become a business analyst. You need enough business
understanding to make better engineering decisions.

## 7. Communication and organizational thinking

The interview contains another interesting piece of advice:

> How do I do my job in a way that helps my manager do their job?

This is particularly important when progressing from mid-level to senior
and staff-level engineering.

A senior engineer doesn't just complete assigned tasks. They help
improve the effectiveness of the broader organization.

For example: - Documenting architectural decisions. - Sharing knowledge
instead of creating dependencies on individual experts. - Identifying
problems affecting multiple teams. - Establishing common engineering
practices. - Helping colleagues make better technical decisions. -
Communicating risks and trade-offs clearly.

A particularly important skill is making knowledge accessible.

The interview explicitly says that large organizations cannot depend on
tribal knowledge or finding the one person who knows something.

This applies equally to documentation, architecture and AI agent
context.

## 8. Curiosity and comfort with ambiguity

This is more of a mindset than a technical skill.

The interview emphasizes hiring people who: - Enjoy exploring new
technologies. - Are comfortable with ambiguity. - Are willing to
experiment. - Question established practices. - Are excited about
change. - Can imagine better ways of solving existing problems.

Being adaptable doesn't mean chasing every new technology. It means
being willing to question whether the current approach is still the best
one.

------------------------------------------------------------------------

## Recommended skill priorities

Combining the interview's messages, these are the capabilities to
prioritize for a software engineer who wants to remain valuable over the
next 5--10 years.

  -----------------------------------------------------------------------
  Priority                Capability              What it includes
  ----------------------- ----------------------- -----------------------
  1                       **Systems thinking**    Architecture,
                                                  abstraction,
                                                  trade-offs,
                                                  scalability,
                                                  organizational impact

  2                       **Platform and          Cloud, distributed
                          infrastructure          systems, reusable
                          engineering**           capabilities,
                                                  automation, developer
                                                  experience

  3                       **AI and agent          Agent orchestration,
                          engineering**           context engineering,
                                                  tool integration,
                                                  evaluations, guardrails

  4                       **Adaptability across   Backend, frontend,
                          the stack**             infrastructure,
                                                  databases, APIs and
                                                  integration

  5                       **Security and quality  SSDLC, IAM, threat
                          engineering**           modeling, supply-chain
                                                  security, automated
                                                  validation

  6                       **Business              Problem identification,
                          understanding**         business impact,
                                                  prioritization and
                                                  product thinking

  7                       **Communication and     Documentation,
                          organizational          knowledge sharing,
                          leverage**              technical leadership
                                                  and cross-team
                                                  collaboration

  8                       **Curiosity and         Experimentation,
                          adaptability mindset**  continuous learning and
                                                  comfort with ambiguity
  -----------------------------------------------------------------------

## Applying this to my career

There is one particular point worth emphasizing.

You can be an excellent Java developer, C# developer, AWS engineer or
security specialist, but your value shouldn't depend exclusively on your
ability to implement something using a particular technology.

Consider these two profiles.

### Engineer A

-   Excellent Java developer.
-   Knows Spring Boot very well.
-   Implements backend features efficiently.
-   Follows architectural decisions made by others.
-   Uses AI to generate code faster.

### Engineer B

-   Understands backend architecture and distributed systems.
-   Identifies opportunities to create reusable capabilities.
-   Understands security and infrastructure.
-   Can automate processes using scripts and AI agents.
-   Can design systems that work for both humans and agents.
-   Understands the business problem behind technical requirements.
-   Uses AI to increase the effectiveness of entire teams.

Engineer B is closer to the profile described in this interview.

Engineer B doesn't necessarily need to be a better programmer than
Engineer A. Their value comes from being able to solve broader problems
and create leverage for other people.

## Suggested career direction

A promising profile combines:

**Backend + Infrastructure + Security + AI**

A systems-oriented software engineer who can design, implement and
operate secure, scalable platforms, and increasingly automate their
development and operation using AI agents.

The three areas to invest in most: 1. Distributed systems and software
architecture. 2. Platform engineering and infrastructure. 3. AI agent
engineering and security.

Don't abandon hands-on programming. Maintain strong implementation
skills while gradually shifting more effort toward architecture,
reusable systems and engineering leverage.

## The most important mindset shift

Don't just ask:

> How can I implement this task better?

Start asking: - How can I solve this problem for multiple teams? - How
can I make this capability reusable? - How can I encode good practices
into the system rather than relying on people remembering them? - How
can I leave the system in a better state than I found it?

That change in perspective is probably the most valuable lesson from the
entire interview.
