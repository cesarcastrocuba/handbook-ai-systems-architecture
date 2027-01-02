← [Introduction](introduction.md) · [Contents](../../README.md) · [1. AI Systems Architecture Foundations](../chapters/ch01-ai-systems-architecture-foundations.md) →

<a id="sec_the_ai_systems_architect_role"></a>

# The AI Systems Architect Role

The AI systems architect is accountable for the design of an AI system as a whole. The model should receive the right information, and its results should pass the right checks. Its actions should stay within limits, and people should be able to understand, correct and stop it. Each of these parts usually has a specialist. The spaces between them have none. The role exists for these spaces.

The role is a specialization of solutions architecture and not a replacement for it. Interfaces, integration, availability and cost remain the daily work. Three things are added. One component gives results that are only right most of the time. Its behaviour can change without a change in the code. And its language is so convincing that errors are easily overlooked. This section describes how the role works. The rest of the handbook describes the knowledge that it applies.

<a id="B_sec_responsibilities_and_ac_7b5a5563b0"></a>

## Responsibilities and Accountabilities

<div class="rc2-list-group">

1.  **Framing.** Turn an approved use into a goal, non-goals, error costs and thresholds that can be tested (Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a> and <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a>).
2.  **Choice.** Select pattern and model by comparison, beginning with the simplest, and record what was rejected (Chapters <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">3</a> and <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a>).
3.  **Knowledge and context.** Decide which sources are authoritative, how they are found and what the model sees in each step (Chapters <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a> to 7).
4.  **Connections.** Design tools with a narrow scope, clear effects and identity through all layers (<a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">Chapter 8</a>). Place predictions where they change a decision (<a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">Chapter 9</a>).
5.  **Authority.** Define what the system may do alone, with which limits and with which people beside it (Chapters <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a> to 13).
6.  **Proof of quality.** Own the evaluation concept and the quality gates, and see that people continue to read cases (Chapters <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> and <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">21</a>).
7.  **Protection.** Lead the threat model and the analysis of harm. Place controls outside the model (Chapters <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> and <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a>).
8.  **Operation.** Set budgets for time, money and errors. Design release, rollback, records, model changes and the end of the system (Chapters <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">17</a> to 23).

</div>

The architect is accountable for the quality of the design and of the information on which decisions rest. The architect does not decide alone what an acceptable error is. That belongs to the business owner, who carries the consequence. Nor does the architect accept a risk for others. The task is to make the consequence of a choice so clear that the right person can take it.

<a id="B_sec_working_with_the_busine_a9fdb4f2d8"></a>

## Working with the Business, Risk and Users

**Product and business owners.** They set the goal and sign the thresholds. The architect helps them to express quality in the unit of the business. “Two wrong refunds in a thousand” starts a discussion, and “an F1 of 0.93” ends it. A good sign is that a business owner reads ten cases every month and has an opinion on them.

**Knowledge owners.** The quality of an assistant is decided in the documents. The architect treats their owners as members of the team and plans their time. Where nobody owns a source, the design has a hole, whatever the model can do.

**Security, privacy and risk.** These functions are asked before the first diagram is finished. Two hours at that time replace two weeks later. The architect brings a list of channels, a list of effects and a proposal for limits.

**Users and employees.** Those who will work with the system know the exceptions, the language and the bad days. The architect spends time where the system will be used. At the reference retailer, several failures could have been found by standing in a store for one afternoon.

<a id="B_sec_working_with_engineers__17ab4e0d90"></a>

## Working with Engineers, Data Teams and the Platform

An AI system crosses the boundaries between professions. The following table shows a typical allocation (R responsible, A accountable, C consulted, I informed).

<a id="tbl-0-7"></a>



Table 0.7: Typical allocation of activities in an AI system

| Activity | AI systems architect | Product or business owner | Engineering and data team | Platform and operations |
|:---|:---|:---|:---|:---|
| Goal, non-goals and thresholds | R | A | C | I |
| Choice of pattern and model | A | C | R | C |
| Sources and their owners | R | A | C | I |
| Evaluation cases and gates | A | C | R | C |
| Tools, rights and limits | A | C | R | C |
| Prompts, code and tests | C | I | A/R | I |
| Threat model and harm analysis | A | C | R | C |
| Release to production | C | A | R | R |
| Service levels and traces | C | C | R | A |
| Evidence file and system card | R | A | C | I |



The enterprise AI architect, described in the *Enterprise AI Governance Handbook*, supplies the tier, the standards and the shared platform. The security architect owns the protection concept of the enterprise. The software engineers decide how the design becomes code. The *AI Software Engineering Handbook* describes their work.

In small teams, one person has several of these roles. Then it helps to say aloud in which role one is speaking. A developer who also decides on the release will find reasons for it.

<a id="B_sec_the_role_in_the_life_of_ce47b698e2"></a>

## The Role in the Life of a System

Influence depends on being present at the right moments. There are not many of them.

- **Before the first prototype.** Goal, non-goals and 20 to 50 real cases (Chapters <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a> and <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>).
- **After the feasibility test.** Pattern, model and the decision to continue or stop (Chapters <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a> to 4).
- **First diagram.** Channels, effects, sources and owners on one wall (Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a> and <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a>).
- **Before the first real user.** Gates, limits, stop switch, record and way back (Chapters <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> to 16 and 20).
- **Every two weeks in operation.** Reading cases, one improvement, one look at cost (Chapters <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a>, 21 and 23).
- **At every new effect.** A new tool, a new group of users or more authority needs a design decision (Chapters <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>, <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> and <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a>).
- **At every end date.** A model, a contract or the system itself (<a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">Chapter 23</a>).

A typical week holds a design discussion, an hour with failed cases and a conversation with a knowledge owner. It also holds a review of a limit and some time at a place where the system is used. If a week holds only meetings about models, something is missing.

<a id="B_sec_competencies_and_career_af185b456e"></a>

## Competencies and Career Paths

- **Thinking in distributions.** Asking how often, for whom and with what range, and distrusting every single example, including the impressive ones.
- **Decomposition.** Seeing which part of a task needs a model and which part is a rule, a query or a form.
- **Reading.** Working through 50 cases without a hypothesis and naming what is there.
- **Economy.** Removing a component and being pleased about it.
- **Suspicion of language.** Knowing that a fluent text is no evidence, whether a model or a supplier has written it.
- **Technical breadth.** Enough of data, integration, security and statistics to ask the uncomfortable question.
- **Courage at the gate.** Saying that a system with a fixed date is not ready, with numbers and with a way forward.

People come to the role on different paths. Each one brings a strength and a gap.

<a id="tbl-0-8"></a>



Table 0.8: Paths into the role

| Origin | Brings | Usually needs to develop |
|:---|:---|:---|
| Solutions architecture | Whole systems, integration, operation | Evaluation, probability, behaviour of models |
| Data science | Models, experiments, statistics | Interfaces, operation, protection |
| Software engineering | Code, tests, delivery | Requirements with thresholds, work with business owners |
| Data engineering | Sources, pipelines, lineage | Interaction with people, agents |
| Security | Threats, limits, suspicion | Usefulness as an equal goal |



The first system should be small and real. An internal assistant with one topic, one owner and 50 cases teaches more than a course. The second should have a tool with an effect. After the first model change and the first incident, the profession has been learned. From there, the way leads to enterprise AI architecture, to the platform or to the leadership of a product.

<a id="B_sec_anti_patterns_manuscrip_2ed5328546"></a>

## Anti-Patterns

- **The prompt whisperer.** Solves everything with another sentence. After a year, the system consists of sentences.
- **The model collector.** Knows each release of the week and has no cases with which to compare them.
- **The box painter.** Delivers a diagram with a brain in the middle and leaves before the first user arrives.
- **The agent enthusiast.** Builds seven agents for a task that a query would have solved.
- **The delegator of responsibility.** Writes “a human checks” beside each open question and never counts the minutes.
- **The perfectionist.** Improves from 94 to 95% while three departments wait for their first version.
- **The absent architect.** Has not read a real conversation since the release and hears of failures in the review.

The role is successful when the system does something useful on an ordinary day and something harmless on a bad one. Users then speak about their work and not about AI. This is the result for which the following chapters were written.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. AI Systems Architecture Foundations](../chapters/ch01-ai-systems-architecture-foundations.md) →
