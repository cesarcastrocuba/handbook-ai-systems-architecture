← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalogue lists the recurring decisions on AI systems from the Decision & Trade-off callouts of each chapter, with the options that the chapter compares. It is a starting point for a decision record. Find the decision and read the options and their consequences in the cited section. Then record the choice with its context, its evidence and the event that would reopen it (<a href="appendix-b-artifact-schemas.md#sec_b_3">Appendix B.3</a>).

**Using the catalogue.** Go through the chapters that concern your system before the first design is finished. Mark the decisions that you have already taken without noticing. These are the interesting ones. A default setting of a framework is a decision as well, taken by somebody who did not know your case. For each marked line, ask whether your own cases support the choice. If no evidence exists, the smallest experiment is often a matter of hours.

**Which decisions are hard to reverse.** Most choices in this catalogue can be changed within days. The condition is that interfaces, cases and sources are kept apart from models and products. A few cannot. They concern what is stored about people and which effects a system may cause. They also concern who holds the state of running tasks and what users have been told. Spend the time of the review on these.

**Which decisions expire.** A comparison of models or prices is valid for months, and a decision on limits or ownership for years. Write the expiry into the record (Sections <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_5_3">1.5.3</a> and <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_2_5">4.2.5</a>).

<a id="sec_f_1"></a>

## F.1 Chapter 1: AI Systems Architecture Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how the parts of the system are obtained. | Complete product with your configuration; Platform services with your orchestration; Self-assembled components | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of">1.1</a> |
| Choose what happens when an output violates its contract. | Repeat with a hint about the error; Simpler deterministic path; Hand over to a person | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-probabilistic-components">1.2</a> |
| Decide which quality leads when qualities conflict. | Task quality leads; Runtime leads; Control leads | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-quality-attributes-ai">1.3</a> |
| Choose along which dimension the first version is limited. | Few topics, all users; Few users, all topics; Suggestions only, no actions | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-system-lifecycle">1.4</a> |
| Decide how much is documented. | System card and path of one request; All six views and decision records; Complete technical documentation | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-views-documentation">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: Framing the Problem and Requirements

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how the goal is limited at the beginning. | One task completely; One step in many tasks; Exploration with an open goal | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-use-case-to-goal">2.1</a> |
| Decide which kind of error the system should rather make. | Rather refuse; Rather answer with a warning; Rather raise a false alarm | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-task-users-errors">2.2</a> |
| Choose how detailed the requirements are before the first experiment. | Goal, limits and 20 cases; Drivers, scenarios and 100 cases; Complete specification | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-functional-quality-requirements">2.3</a> |
| Choose the basis for acceptance. | Fixed threshold; At least as good as people; No worse than the previous version | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-acceptance-criteria">2.4</a> |
| Decide how to proceed when feasibility is uncertain. | Reduce the scope to the feasible part; Improve the conditions first; Stop and observe | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-constraints-feasibility">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Solution Patterns and Selection

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the form in which the system supports a task. | Estimate or classify in the background; Answer or draft for a person; Act within limits | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-catalogue-of-patterns">3.1</a> |
| Choose the family for a new classification task. | Rule first, model for the rest; Generative model by description; Trained small model | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-rules-classical-generative">3.2</a> |
| Choose the next step for a system with insufficient quality. | Improve context; Larger model or additional step; Tuning | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-prompting-retrieval-tuning-agents">3.3</a> |
| Decide who determines the order of the steps. | Code, always the same order; Code with routing; Model, within limits | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-composing-patterns">3.4</a> |
| Decide at which stage a team begins. | At the bottom; At a stage proven for this pattern; At the top, to explore the limit | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-simplest-sufficient-pattern">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Model Selection and Sourcing

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the type of model for a step. | Specialized small model; General model without long reasoning; Reasoning model | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-families-modalities">4.1</a> |
| Decide how the model choice is prepared for the future. | One model, change when necessary; Second model tested with each release; Second model with a share of real traffic | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-selection-criteria">4.2</a> |
| Choose who judges the outputs of a comparison. | Experts, blind; Rules; Calibrated model judge | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-comparing-models">4.3</a> |
| Choose where the model runs. | Provider or cloud platform; Self-hosted; Device or store server | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-hosted-self-hosted-edge">4.4</a> |
| Decide whether a model is adapted. | No adaptation, better context; Adapt a small model to a narrow task; Adapt a large model | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-fine-tuning-distillation">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Data Architecture for AI Systems

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how the system reaches the data of a source. | Query at the moment of need; Copy with regular updates; Stream of changes | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-sources-ownership">5.1</a> |
| Decide how often a pipeline runs. | Fixed schedule; On each change; On demand after a signal | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-pipelines">5.2</a> |
| Choose where embeddings are stored. | Extension of the existing database; Existing search engine with vectors; Specialized vector store | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-feature-embedding-stores">5.3</a> |
| Decide what happens when a data check fails. | Stop and use the last good state; Continue and mark; Exclude the affected part | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-quality-lineage-versioning">5.4</a> |
| Choose what is mainly done with confirmed feedback. | Repair sources and rules; Add evaluation cases; Use as training examples | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-feedback-data">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Retrieval and Knowledge Architecture

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the method of division. | Fixed length with overlap; Along the structure; Small passage, large context | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-ingestion-chunking">6.1</a> |
| Decide how the search by meaning is operated. | Embedding from the provider, index in the database; Self-hosted embedding model; No search by meaning | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-embeddings-indexes">6.2</a> |
| Determine the depth of the search for a use. | One method, few passages; Hybrid with reranker; Search in several rounds by the model | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-hybrid-reranking">6.3</a> |
| Choose how the system obtains structured facts. | Prepared queries; Generated queries; Knowledge graph | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-graphs-structured">6.4</a> |
| Decide where permissions are checked. | Rights as attributes in the index; Check in the source for each hit; Separate index per group | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-permissions-freshness-citations">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Context Architecture

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how generously the context is filled. | Small, strictly selected; Complete document; Several small steps | <a href="../chapters/ch07-context-architecture.md#sec-context-budget">7.1</a> |
| Choose how desired behaviour is conveyed. | Rules with reasons; Examples; Trained model | <a href="../chapters/ch07-context-architecture.md#sec-instructions-examples">7.2</a> |
| Decide who selects the context. | Code, by fixed rules; Search by the question; The model, with tools | <a href="../chapters/ch07-context-architecture.md#sec-selecting-ordering">7.3</a> |
| Choose how a long history is handled. | Cut after a number of messages; Compact with a fixed form; Notes and separate contexts | <a href="../chapters/ch07-context-architecture.md#sec-compaction-long-tasks">7.4</a> |
| Determine how long a session keeps its context. | Each question on its own; Session per case or person; Continuing over days | <a href="../chapters/ch07-context-architecture.md#sec-context-failure-modes">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Integration and Tool Architecture

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how the model obtains its tools. | Few fixed tools; Search for tools as required; Writing and running code | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-tools-interfaces">8.1</a> |
| Decide how a system is offered to AI applications. | Direct function; In-house MCP server; Server of a supplier | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-mcp">8.2</a> |
| Determine where a rule for tools is enforced. | In the system of record; In the gateway; In the application | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-gateways-registries">8.3</a> |
| Choose how current data reach the assistant. | Direct query to the system; Copy for reading; Short cache | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-systems-of-record">8.4</a> |
| Choose how an action is carried out from a conversation. | Immediately, with an answer; Order with number and notification; Through a process engine | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-events-idempotency">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Predictive ML Solutions

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how the forecast becomes a decision. | People see it as information; Proposal that can be changed; Automatic within limits | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-forecasting-architecture">9.1</a> |
| Choose the basis of a ranking. | Rules and popularity; Learned ranking with context; Language model as ranker | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-recommendation-ranking">9.2</a> |
| Decide which kind of model classifies. | Rules; Trained small model; Language model | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-classification-anomaly">9.3</a> |
| Choose the way of calculating by the time that remains for a reaction. | Batch; Online; Streaming | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-batch-online-streaming">9.4</a> |
| Choose the division of labour between the two families. | Predictive only; Generative reads, predictive calculates; Predictive calculates, generative explains | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-generative">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Agent Architecture Patterns

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the degree of freedom. | Workflow with model steps; Workflow with a free step; Agent with a frame | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-workflows-agents">10.1</a> |
| Determine how the end of a task is recognized. | Code checks a criterion; Second model evaluates; Person accepts | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-control-loop">10.2</a> |
| Decide how far ahead an agent plans. | No plan, step by step; Plan with adaptation; Fixed plan, approved | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-planning-decomposition">10.3</a> |
| Choose how an action is released to the agent. | Approval of every case; Limits with samples; Free with monitoring | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-autonomy-authority">10.4</a> |
| Decide where agents are used first in an enterprise. | Internal, reading only; Internal with approval; Towards customers with limits | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-when-not-agent">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Multi-Agent Systems and Protocols

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide whether a task is divided among several agents. | One agent; One agent with subtasks; Several independent agents | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-reasons-several-agents">11.1</a> |
| Choose who coordinates. | Code; Central agent; Agents among themselves | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-orchestration-topologies">11.2</a> |
| Determine how two agents are connected. | One as a tool of the other; Common state, managed by code; Agent protocol | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-agent-communication">11.3</a> |
| Choose how agents share knowledge about a task. | Only through assignments and results; Common record with rules; Direct messages | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-shared-state">11.4</a> |
| Determine where a group’s work is checked. | At every transition, by code; At the end, by a model with other information; At the end, by a person | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent-failures">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Memory and State Architecture

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how much a system remembers. | Only the current session; Open cases; Lasting preferences | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-kinds-memory">12.1</a> |
| Choose where the state of long tasks is kept. | Table F.12 the existing database; Process engine; Checkpoints of the agent framework | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-session-task-state">12.2</a> |
| Choose the form in which lasting information is stored. | Named fields; Short confirmed statements; Statements with time and relationships | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-long-term-stores">12.3</a> |
| Determine who decides on what is remembered. | Only on explicit request; Proposal with confirmation; Automatic for permitted fields | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-writing-recalling-forgetting">12.4</a> |
| Decide how memory is shared among several users. | Strictly personal; Shared within a team; Shared by all after release | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-privacy-poisoning">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Human-AI Interaction Design

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where users meet the system. | Within the existing application; Separate assistant; In the background with results | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-interaction-patterns">13.1</a> |
| Choose how a proposal is presented. | Result with source; Result with marked doubts; Own judgement first | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-calibrating-trust">13.2</a> |
| Choose the oversight for an action of an agent. | Approval of each case; Delay with a right to object; Limits, samples and alarms | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-oversight-approval-points">13.3</a> |
| Choose how a case reaches a person. | Directly, during the conversation; Callback at an agreed time; Case in a queue with a message | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-handover-people-systems">13.4</a> |
| Choose how the presence of AI is made visible. | Notice at the start and permanent sign; Mark on each contribution; Explanation on request | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-disclosure-accessibility">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Evaluation Architecture

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where the effort for evaluation goes first. | Complete system; Parts; Effect in operation | <a href="../chapters/ch14-evaluation-architecture.md#sec-what-to-evaluate">14.1</a> |
| Choose how the reference set is built. | Small, written by experts; Large, sampled from operation; Generated from tables and variants | <a href="../chapters/ch14-evaluation-architecture.md#sec-reference-datasets">14.2</a> |
| Choose the instrument for a criterion. | Code; Model judge; People | <a href="../chapters/ch14-evaluation-architecture.md#sec-metrics-judges">14.3</a> |
| Choose who assesses. | Specialists from the business; Trained external assessors; Users in operation | <a href="../chapters/ch14-evaluation-architecture.md#sec-human-evaluation">14.4</a> |
| Choose what happens if a gate shows a narrow result. | Block automatically; A named person decides; Release to a small share of users | <a href="../chapters/ch14-evaluation-architecture.md#sec-quality-gates-regression">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Safety and Guardrail Architecture

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how a harm is prevented. | Remove the ability; Enforce a rule before the effect; Detect and react | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-harms-safety-requirements">15.1</a> |
| Choose the instrument for a check of text. | Rules and lists; Small specialized model; Large model with a criterion | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-input-output-guardrails">15.2</a> |
| Choose where the rules for actions are enforced. | In the system that acts; In a common gateway for tools; In the frame of the agent | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-action-guardrails">15.3</a> |
| Choose what happens if a guardrail does not answer. | Stop the request; Continue with reduced abilities; Continue and check afterwards | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-degradation-kill-switches">15.4</a> |
| Choose how strictly a guardrail intervenes. | Strict, many findings; Moderate, with restriction; Lenient, with observation | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-testing-guardrails">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Security and Privacy by Design

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the depth of the threat analysis. | Short check with channels and worst case; Workshop with data flow and catalogue; Workshop plus external test | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-threats-ai-systems">16.1</a> |
| Choose how the effect of injection is contained. | Remove one of the three abilities; Separate reader and actor; Person confirms the critical step | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-containing-injection">16.2</a> |
| Choose with whose rights an agent works. | Delegated rights of the person; Own narrow rights; Both, the smaller set applies | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-agent-identity-access">16.3</a> |
| Choose how much content is stored in traces. | No content, only technical data; Content with personal data removed; Full content, few readers, short period | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-protecting-data">16.4</a> |
| Choose where knowledge about persons is stored. | Only in the system of record, read when needed; In the memory of the assistant; In the model by training | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-privacy-rights-retention">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Performance, Latency and Capacity

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose what is promised to the user. | Fast first word; Fast complete result; Reliable time later | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-latency-budgets">17.1</a> |
| Choose how repeated questions are answered. | Prepared answers; Cache with fields as the key; Semantic cache | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-streaming-caching-batching">17.2</a> |
| Choose how requests are distributed among models. | One model for the step; Routing before the call; Cascade with examination | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-routing-cascades">17.3</a> |
| Choose how capacity is obtained from a provider. | On demand; Reserved; Two providers | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-capacity-quotas">17.4</a> |
| Choose where a model runs. | Interface of a model provider; Open model operated by a service; Own hardware | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-serving-own-models">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Cost Architecture

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where the search for savings begins. | Failure cost and human work; Hidden consumption; Price per call | <a href="../chapters/ch18-cost-architecture.md#sec-what-drives-cost">18.1</a> |
| Choose the unit for the regular report. | Cost per solved case; Cost per user and month; Cost per call | <a href="../chapters/ch18-cost-architecture.md#sec-unit-economics-task">18.2</a> |
| Choose how a system that is too expensive is changed. | Revise the process; Smaller models per step; Reduce the scope | <a href="../chapters/ch18-cost-architecture.md#sec-design-levers-cost">18.3</a> |
| Choose what happens when a daily limit is reached. | Hard stop; Switch to a simpler mode; Alert and a person decides | <a href="../chapters/ch18-cost-architecture.md#sec-budgets-limits-alerts">18.4</a> |
| Choose how the cost of long agent tasks is limited. | Divide into independent runs; Summarize the history regularly; Fixed process with few free steps | <a href="../chapters/ch18-cost-architecture.md#sec-cost-of-agents">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Reliability and Resilience

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose what happens when a helpful part fails. | Continue without it and say so; Continue without it and record it; Stop | <a href="../chapters/ch19-reliability-and-resilience.md#sec-failure-modes">19.1</a> |
| Choose how a second model is kept ready. | Constantly in use with a small share; Tested monthly, otherwise unused; None, only the mode without a model | <a href="../chapters/ch19-reliability-and-resilience.md#sec-provider-failure-fallback">19.2</a> |
| Choose how a changed model version is handled. | Fixed version until its end; Regular change after a test; Name that moves along | <a href="../chapters/ch19-reliability-and-resilience.md#sec-drift-silent-degradation">19.3</a> |
| Choose what is agreed with the users of a system. | Availability and time only; Shares of useful results with samples; No agreement, only published values | <a href="../chapters/ch19-reliability-and-resilience.md#sec-service-levels-probabilistic">19.4</a> |
| Choose what happens to tasks in progress during an outage. | Wait for the first model; Continue with the second model; Hand over to people | <a href="../chapters/ch19-reliability-and-resilience.md#sec-recovery-long-tasks">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Deployment and Release Architecture

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how close the evaluation environment is to production. | Same index, same model, imitated tools; Reduced index; Production itself with marked test users | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-environments">20.1</a> |
| Choose where instructions are kept. | In the repository with the code; In a register with versions, loaded at start; In the database, changeable at any time | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-versioning">20.2</a> |
| Choose how releases are timed. | Each change alone, as soon as ready; Collected, for example every week; Fixed dates with a freeze | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-pipelines-promotion">20.3</a> |
| Choose how a new version is introduced. | Shadow, then steps; Steps only; All at once after the evaluation | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-staged-release">20.4</a> |
| Choose how long the previous version is kept ready. | Running in parallel for some days; Stored, can be started in minutes; Rebuilt from the repository | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-rollback">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Observability and Production Evaluation

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose what is recorded of the contents. | Structure and identifiers only; Contents without personal details; Complete contents, protected | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-ai-traces">21.1</a> |
| Choose the basis for telemetry. | Open conventions with an adapter; Format of a platform; Own format | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-telemetry-standards">21.2</a> |
| Choose how much of the operation is assessed. | All cases by rules, a sample by judge; All cases by judge; People only, few cases | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-online-evaluation">21.3</a> |
| Choose who is on call for the quality of an AI system. | The team that builds it; Central operation with instructions; Office hours, with automatic switching off | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-dashboards-alerts-triage">21.4</a> |
| Choose which incidents are examined in depth. | All above a level of damage; Serious ones and selected near misses; All of them | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-incidents-learning">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: System Governance and Evidence

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how documentation is produced. | Generated facts, written reasons; Written by hand with a checklist; Written by a central department | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-technical-documentation">22.1</a> |
| Choose who gets to see the system card. | Public; Internal, for all employees; For examiners and partners on request | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-model-system-cards">22.2</a> |
| Choose where records are stored. | Central store for all AI systems; With each system, common format; At the supplier | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-logs-record-keeping">22.3</a> |
| Choose how to deal with a use at the boundary of high risk. | Fulfil the requirements anyway; Change the design so that it is clearly outside; Document why it is not high-risk | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-high-risk-requirements">22.4</a> |
| Choose how much is disclosed on request. | Exactly what was asked, with context; The complete file; Summary and offer of a conversation | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-handing-over-evidence">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Evolving AI Systems

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose when a model is replaced. | As soon as a better one has been tested; Once a year at a fixed time; Only before the end date | <a href="../chapters/ch23-evolving-ai-systems.md#sec-replacing-model">23.1</a> |
| Choose how to deal with a debt that has been found. | Pay now; Pay at the next occasion; Accept | <a href="../chapters/ch23-evolving-ai-systems.md#sec-ai-technical-debt">23.2</a> |
| Choose how a system is looked after following the first year. | Own team, regular rounds; Care by a common team; Only corrections and model changes | <a href="../chapters/ch23-evolving-ai-systems.md#sec-continuous-improvement">23.3</a> |
| Choose how a system is brought to an end. | Pauses of increasing length, then the end; Fixed date with a successor; Immediately | <a href="../chapters/ch23-evolving-ai-systems.md#sec-retiring-ai-system">23.4</a> |
| Choose how to deal with a new ability of the models. | Test at once with one’s own cases; Adopt early in one harmless use; Wait until standards exist | <a href="../chapters/ch23-evolving-ai-systems.md#sec-emerging-directions-systems">23.5</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →
