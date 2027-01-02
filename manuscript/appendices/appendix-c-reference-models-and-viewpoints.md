← [Appendix B — AI System Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — AI System Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the models that the chapters use and the viewpoints through which an AI system is shown to its readers. They are starting points to adapt. A model that is adopted without one change has probably not been compared with the system at hand. Each entry names the section that explains it.

<a id="sec_c_1"></a>

## C.1 A Metamodel for an AI System

A system can be explained and changed when a few elements have identifiers and clear relations. The metamodel holds the minimum.

<a id="tbl-c-1"></a>



Table C.1: Metamodel for an AI system

| Element | Description | Key relations |
|:---|:---|:---|
| System | A solution with a purpose, an owner and a boundary | Has bundles, users and thresholds |
| Bundle | The combination of parts that was tested together | Contains versions of all parts |
| Step | A unit of work, with or without a model | Uses a context; hands a result to a next step |
| Model | A trained artefact in an exact version | Runs at a provider in a region; has an end date |
| Instruction | Versioned text that describes behaviour | Belongs to a step; is tested by cases |
| Source | Data with an owner, authority and permitted use | Is indexed as passages; has an age |
| Passage or record | The smallest unit that is found | Comes from a source; carries rights |
| Tool | A function with an effect or an answer | Acts on a system of record; has limits |
| Limit | A condition that is enforced outside the model | Applies to action, case, person and period |
| Case | A concrete task with the properties of a good result | Belongs to a segment; tests a bundle |
| Trace | The connected record of what happened | Names bundle, sources, tools and identity |
| Finding | A confirmed observation about quality or harm | Becomes a case; changes a part |



Five relations are missing in most systems and explain many of the failures in <a href="appendix-a-worked-ai-system-cases.md#sec_app_a">Appendix A</a>:

- **Passage comes from source, with a count on both sides.** Without it, 1,820 missing passages remain unnoticed (<a href="../chapters/ch21-observability-and-production-evaluation.md#sec-cause-of-wrong-answers">Section 21.6</a>).
- **Bundle contains index.** Without it, two versions share a moving part (<a href="../chapters/ch20-deployment-and-release-architecture.md#sec-releasing-assistant-version">Section 20.6</a>).
- **Statement has evidence.** Without it, a question becomes a fact on its way through four agents (<a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-one-or-four-agents">Section 11.6</a>).
- **Limit applies to case.** Without it, 57 euros become three small amounts (<a href="../chapters/ch10-agent-architecture-patterns.md#sec-returns-agent-limits">Section 10.6</a>).
- **Case belongs to segment.** Without it, an equal average hides three losses (<a href="../chapters/ch23-evolving-ai-systems.md#sec-changing-model">Section 23.6</a>).

<a id="sec_c_2"></a>

## C.2 The Reference Architecture

Five kinds of parts appear in nearly every AI system, and controls cut across all of them (Section 1.1.2).

<a id="tbl-c-2"></a>



Table C.2: Groups of parts in the reference architecture

| Group | Contents | Main design question | Chapters |
|:---|:---|:---|:---|
| Interaction | Channels, forms, conversation, display of sources | What does the user see, and what can they correct? | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a>, <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">17</a> |
| Orchestration | Steps, routing, state, control loop, budgets | Who decides on the next step? | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">3</a>, <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>, <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">11</a>, <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">12</a> |
| Knowledge | Sources, pipelines, indexes, features | Is the right information found in time? | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a>, <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a> |
| Models | Language, embedding, ranking and predictive models | Which is the smallest sufficient one? | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a>, <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a>, <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">17</a> |
| Tools | Tool servers, gateway, register, systems of record | What can be changed, by whom? | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| Controls | Identity, limits, guardrails, evaluation, traces, switches | What holds when the model is wrong? | <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>–<a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a>, <a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a>–<a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |



Three rules apply to the connections between them:

<div class="rc2-list-group">

1.  **Each output of a model passes a contract before another part uses it.** The contract checks form, permitted values and evidence (<a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_2_3">Section 1.2.3</a>).
2.  **Each effect passes a limit that no model can change.** The place is the system that owns the effect (<a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-action-guardrails">Section 15.3</a>).
3.  **Each content carries its origin.** Whoever cannot say where a text comes from treats it as foreign (<a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_2_4">Section 16.2.4</a>).

</div>

<a id="sec_c_3"></a>

## C.3 The Staircase of Patterns

The lowest sufficient stage is chosen, and each stage is measured with the same cases (Section 3.5.1). The third column names what must be shown before the next stage is entered.

<a id="tbl-c-3"></a>



Table C.3: Staircase of solution patterns

| Stage | Pattern | Evidence before going further | Chapters |
|:---|:---|:---|:---|
| 0 | No generative AI: rule, search, form, classical model | Failed cases show variety that rules and examples cannot cover | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">3</a>, <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a> |
| 1 | One model call with a good instruction | Failed cases lack internal or current knowledge | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a>, <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a> |
| 2 | One call with retrieval or a tool | Failed cases contain several different sub-tasks | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a>, <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a> |
| 3 | Fixed workflow with routing and checks | The path cannot be foreseen in a relevant share | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">3</a>, <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a> |
| 4 | Agent within limits | A measured limit of context, rights or ownership | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>, <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> |
| 5 | Several agents | None; look for the way back down | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">11</a> |



Tuning is not a stage of its own. It is a remedy for behaviour at any stage with a model, when instructions and examples no longer help (Sections <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_3_3">3.3.3</a> and <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-fine-tuning-distillation">4.5</a>).

<a id="sec_c_4"></a>

## C.4 Diagnosis of a Wrong Answer

The order follows the path of a request. The first “no” shows where to work (Sections <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_3_5">3.3.5</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_3_5">6.3.5</a> and 7.5).

<a id="tbl-c-4"></a>



Table C.4: Diagnosis of a wrong answer along the path of a request

| Question | If no, the cause lies in | Look at |
|:---|:---|:---|
| Did the right information exist in a source? | Source or its owner | 5.1, 6.5.5 |
| Was it complete in the index, in the right form? | Ingestion | 6.1, 21.6 |
| Was it among the results of the search? | Search, language, rights | 6.2, 6.3, 6.5.1 |
| Was it in the context, visible and not contradicted? | Selection, order, conflict | 7.3, 7.5 |
| Were the answers of tools correct and fresh? | Tools, systems, time of data | 8.1.4, 8.4.3 |
| Did the model use what it had? | Instruction, examples, model | 7.2, 4.3 |
| Did the checks let the right things through? | Contracts, guardrails | 1.2.3, 15.2 |
| Did the user understand the result? | Interaction | 13.2 |
| Was the expected result right? | The case itself | 14.2.3 |



<a id="sec_c_5"></a>

## C.5 Levels of Authority

Authority is given to an action and never to an agent as a whole (<a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_4_1">Section 10.4.1</a>).

<a id="tbl-c-5"></a>



Table C.5: Levels of authority per action

| Level | The system | The person | Condition for this level |
|:---|:---|:---|:---|
| 1 Informs | Shows facts | Decides and acts | Facts are correct and have a source |
| 2 Recommends | Proposes with a reason | Decides and acts | People can recognize a bad proposal |
| 3 Acts after approval | Prepares everything | Approves each case | Enough minutes per case; planted errors are found |
| 4 Acts within limits | Decides below a limit | Handles the rest, checks samples | Limits hold outside the model, also for sums |
| 5 Acts alone | Decides everything of this kind | Observes measures, intervenes | Effects are small or reversible; a stop switch exists |



An announced action with a period for objection lies between the levels 3 and 4. It suits amounts that are too large for silence and too frequent for individual approval (<a href="../chapters/ch13-human-ai-interaction-design.md#sec-approvals-returns-agent">Section 13.6</a>).

<a id="sec_c_6"></a>

## C.6 Layers of Protection

A failure of one layer must not be sufficient for harm (Sections <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_1_5">15.1.5</a> and <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-containing-injection">16.2</a>).

<a id="tbl-c-6"></a>



Table C.6: Layers of protection

| Layer | Question | Example at the reference retailer |
|:---|:---|:---|
| Purpose | Should the system do this at all? | No answers on allergens from text |
| Separation | Can whoever reads foreign content also act? | Photo model without tools |
| Rights | Whose authority is used, and for how long? | Rights of the customer, for one case |
| Limits | How much can happen at most? | 60 euros in 30 days without review; 500 refunds an hour |
| Checks | Is this input, output or action permitted? | Sum check in the payment service |
| Supervision | Who sees unusual cases in time? | Approval above 150 euros |
| Recovery | How is it noticed, stopped and undone? | Stop switch, record of each action |



<a id="sec_c_7"></a>

## C.7 Budgets of a System

Four budgets make qualities negotiable. Each has an owner and a rule for the case that it is used up.

<a id="tbl-c-7"></a>



Table C.7: Four budgets of an AI system

| Budget | Unit | Distributed over | When it is used up |
|:---|:---|:---|:---|
| Context (<a href="../chapters/ch07-context-architecture.md#sec_7_1_3">7.1.3</a>) | Tokens per call | Instruction, sources, state, history | Shorten according to the rule |
| Latency (<a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_1_3">17.1.3</a>) | Milliseconds until the first word and the result | Steps | Skip optional steps, show progress |
| Cost (<a href="../chapters/ch18-cost-architecture.md#sec-budgets-limits-alerts">18.4</a>, <a href="../chapters/ch18-cost-architecture.md#sec_18_5_2">18.5.2</a>) | Money per case and month | Steps, runs, teams | Hand over the case; examine the cause |
| Error (<a href="../chapters/ch19-reliability-and-resilience.md#sec_19_4_3">19.4.3</a>) | Bad results per period | Causes and changes | Stop changes, repair first |



<a id="sec_c_8"></a>

## C.8 Lifecycle and Gates

<a id="tbl-c-8"></a>



Table C.8: Stages and gate questions

| Stage | Result | Gate question |
|:---|:---|:---|
| Framing | Goal, thresholds, non-goals | Would we also want this without AI? |
| Exploring | Feasibility on real cases, simplest candidate | Is the critical part solvable? |
| Building | System with evaluation, limits, traces | Are all groups above their thresholds? |
| Releasing | Bundle in steps, with a way back | Is the old version unchanged beside it? |
| Operating | Samples, incidents, cost | Is it still as good as at the release? |
| Changing | New model, source or function | Which cases are lost, and who signs? |
| Retiring | Work handed over, data deleted or kept | Who will miss it on Monday? |



<a id="sec_c_9"></a>

## C.9 Viewpoints

A viewpoint answers the questions of a certain reader. One diagram per viewpoint is enough. A diagram for everybody explains nothing to anybody.

<a id="tbl-c-9"></a>



Table C.9: Viewpoints for an AI system

| Viewpoint | Readers and their question | Shows | Section |
|:---|:---|:---|:---|
| Context | Business owner: what belongs to it? | Users, systems, sources, boundary | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_5_1">1.5.1</a> |
| Path of a request | Developers, support: what happens when? | Steps, data, errors | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_5_2">1.5.2</a> |
| Knowledge flow | Source owners: where do my data go? | Source, pipeline, index, answer | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-pipelines">5.2</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-ingestion-chunking">6.1</a> |
| Authority | Risk, audit: what may it do alone? | Actions, levels, limits, people | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-autonomy-authority">10.4</a> |
| Channels and effects | Security: who can write, what can happen? | Channels, boundaries, exits | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_1_3">16.1.3</a> |
| Failure | Operations: what stops working together? | Dependencies, regions, fallbacks | <a href="../chapters/ch19-reliability-and-resilience.md#sec-failure-modes">19.1</a> |
| Versions | Release, audit: what ran on that day? | Bundle, steps, history | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-versioning">20.2</a> |
| Cost | Finance, product: what does a case cost? | Unit cost by step, distribution | <a href="../chapters/ch18-cost-architecture.md#sec-unit-economics-task">18.2</a> |



<a id="sec_c_10"></a>

## C.10 Handing Over to the Other Books

<a id="tbl-c-10"></a>



Table C.10: Seams between the books of the AI trilogy

| This book decides | The *Enterprise AI Governance Handbook* supplies | The *AI Software Engineering Handbook* continues with |
|:---|:---|:---|
| Goal and thresholds | Approved use, value case, tier | Tests derived from cases |
| Pattern and model | Model catalogue, platform, second provider | Clients, structured outputs, abstraction |
| Context and tools | Knowledge owners, standards for interfaces | Prompt code, tool implementation |
| Authority and limits | Mandate, register of agents | Enforcement in code, permission checks |
| Evaluation concept | Evaluation service, evidence requirements | Suites in the pipeline, judges as code |
| Release and observation | Incident classes, board report | Delivery pipelines, instrumentation |



The security view is deepened in [Chapter 20 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security), delivery in [Chapter 10 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development) and the response to incidents in [Chapter 21 of the *Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-detection-response-ai). General solution architecture is described in the *Solutions Architecture Handbook*, with [Chapter 19](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_ch_19) as the bridge to this book.

---

← [Appendix B — AI System Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — AI System Review Checklist](appendix-d-review-checklist.md) →
