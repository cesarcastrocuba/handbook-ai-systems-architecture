← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms and Acronyms

Terms are listed alphabetically, followed by the acronyms. The last column points to the section that defines or discusses each term. General terms of solution architecture, such as availability or integration style, are explained in the *Solutions Architecture Handbook*. Terms of enterprise practice, such as risk tier, mandate or value hypothesis, belong to the *Enterprise AI Governance Handbook*.

The definitions describe how this book uses a term. Suppliers often use the same words differently, above all for agents, memory and guardrails. Ask for the meaning before you compare products.

<a id="sec_h_1"></a>

## H.1 Terms

<!-- library:glossary terms -->

<a id="tbl-h-1"></a>



Table H.1: Terms used in this handbook

| Term | Meaning | Defined in |
|:---|:---|:---|
| Acceptance rate | The minimum share of acceptable results, stated together with the size of the sample. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_4_2">2.4.2</a> |
| Action guardrail | A rule outside the model that evaluates each intended action before the system concerned carries it out. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_3_1">15.3.1</a> |
| Action provenance | The unbroken record of who triggered an action, by which agent, on what basis and under which right. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_3_5">16.3.5</a> |
| Agent | A model with a goal, tools, a state, a control loop and limits, which chooses its own steps. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_3">10.1.3</a> |
| Agent budget | The limits on steps, tokens, time and cost for a task and for a period. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_2_4">10.2.4</a> |
| Agent commerce protocol | An open specification for one part of a purchase made by an agent: basket and checkout, permission, identity of the agent or payment. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_2_6">8.2.6</a> |
| Agentic retrieval | Search in which a model plans several queries, judges the results and searches again if something is missing. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_3_6">6.3.6</a> |
| AI bill of materials | A machine-readable list of all models, data sets, tools and libraries of a system with version and origin. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_2_4">22.2.4</a> |
| AI incident | An event in which the results, actions or absence of a system cause damage or almost cause it. | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_5_1">21.5.1</a> |
| AI system | A system that infers from its input how to produce outputs such as predictions, content, recommendations or decisions. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_1_1">1.1.1</a> |
| AI technical debt | The future additional effort that arises from hidden dependencies, provisional solutions and missing care in AI systems. | <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_2_1">23.2.1</a> |
| Answer cache | A store that returns an earlier answer if a request is regarded as equal, by text (exact) or by meaning (semantic). | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_2_3">17.2.3</a> |
| Appropriate reliance | Behaviour in which people follow a system when it is right and do not follow it when it is wrong. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_2_1">13.2.1</a> |
| Approval fatigue | The decline in attention when people have to confirm many similar requests that are almost always correct. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_3_3">13.3.3</a> |
| Approximate search | A method that finds most of the nearest vectors very quickly without comparing all of them. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_2_3">6.2.3</a> |
| Authoritative source | The system or document whose statement counts if several sources contradict each other. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_1_2">5.1.2</a> |
| Autonomy level | A statement, for one action, of what the system does itself and what remains with people. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_4_1">10.4.1</a> |
| Base rate | The share of dangerous cases among all cases, which determines how many alarms are justified. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_2_4">15.2.4</a> |
| Baseline | The present process or a simple method, with measured results, against which a system is compared. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_1_3">2.1.3</a>, <a href="../chapters/ch09-predictive-ml-solutions.md#sec_9_1_2">9.1.2</a> |
| Bounded authority | Rights, amounts and quantities that are enforced by components which the model cannot influence. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_4_2">10.4.2</a> |
| Canary cases | A small set of known questions that is run at short intervals against the live system. | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_3_3">19.3.3</a> |
| Canary release | A release that gives the new version to a small, fixed group of users before all the others. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_4_2">20.4.2</a> |
| Capability set | Evaluation cases that the system does not yet solve reliably. | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_5_2">14.5.2</a> |
| Cascade | An arrangement in which a small model answers first and a larger one only if the result does not suffice. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_3_3">17.3.3</a> |
| Case | An input with its conditions and the properties that an acceptable output must have. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_4_1">2.4.1</a> |
| Chunking | The division of a document into passages that are embedded, found and shown to the model individually. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_1_2">6.1.2</a> |
| Compaction | The replacement of older parts of a history with a summary with which the work continues. | <a href="../chapters/ch07-context-architecture.md#sec_7_4_2">7.4.2</a> |
| Compensation | Opposite actions that reverse the completed steps of a process when a later step fails. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_5_5">8.5.5</a>, <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_5_4">19.5.4</a> |
| Connector | A ready-made part of a platform that reads from or writes to another system. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_6">10.1.6</a> |
| Content Credentials | Signed metadata under the C2PA specification that records who made a content and with which tool. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_5_6">13.5.6</a> |
| Context | The complete input of a model for one call, measured in tokens. | <a href="../chapters/ch07-context-architecture.md#sec_7_1_1">7.1.1</a> |
| Context budget | A maximum length and a rule for overflow for each part of the context. | <a href="../chapters/ch07-context-architecture.md#sec_7_1_3">7.1.3</a> |
| Context degradation | The decline in quality that occurs as the amount of input grows, long before the window is full. | <a href="../chapters/ch07-context-architecture.md#sec_7_1_2">7.1.2</a> |
| Context engineering | Designing what a model sees when it answers: selection, order and size of instructions, documents, tool results and memory. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_8">10.1.8</a> |
| Context leakage | The transfer of information from one person, case or tenant into the context of another. | <a href="../chapters/ch07-context-architecture.md#sec_7_5_4">7.5.4</a> |
| Context window | The maximum amount of tokens that a model can take into account in one call, including input and output. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_1_2">4.1.2</a> |
| Contextual enrichment | Information added to a passage that would be missing when it stands alone. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_1_3">6.1.3</a> |
| Contract at the edge of the model | The form and properties that an output must have before the system may use it. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_2_3">1.2.3</a> |
| Control loop | The alternation of a decision of the model, an action by a tool and an observation of the result. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_2_1">10.2.1</a> |
| Correlated failure | The simultaneous loss of several parts because they depend on the same thing. | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_1_4">19.1.4</a> |
| Cost of a solved case | All costs of a group of cases, including those that people finish, divided by the cases solved correctly. | <a href="../chapters/ch18-cost-architecture.md#sec_18_2_2">18.2.2</a> |
| Cumulative limit | A limit on the sum of actions over time, persons and cases, and not only on the single action. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_3_2">15.3.2</a> |
| Data contract | An agreement between a source owner and an AI team on content, quality, timing, changes and permitted use. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_1_3">5.1.3</a> |
| Data minimization for prompts | The principle that only data needed for the present step reach the model. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_4_1">16.4.1</a> |
| Degradation level | A prepared mode with less autonomy or scope into which a system can switch. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_4_2">15.4.2</a> |
| Delegated access | A limited part of the rights of a principal, given to an agent for a certain task. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_3_2">16.3.2</a> |
| Derived data | Features, embeddings, summaries and caches that were created from original data. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_3_5">5.3.5</a> |
| Deterministic part | A component that gives the same result for the same input by following a rule. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_1_3">1.1.3</a> |
| Distillation | Solving a task with a strong model first and training a small one with its verified results. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_5_4">4.5.4</a> |
| Drift | The gradual or sudden change of conditions through which a system becomes worse without having been changed. | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_3_1">19.3.1</a> |
| Durable execution | Processing that stores the state of a task after each step, so that it can continue elsewhere. | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_5_1">19.5.1</a> |
| Egress control | Limits on the paths by which data can leave the system. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_2_5">16.2.5</a> |
| Embedding | A vector that represents the meaning of a text, so that similar texts lie close together. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_2_1">6.2.1</a> |
| Error amplification | The growth of an error as it passes through several agents that each trust the previous one. | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec_11_5_2">11.5.2</a> |
| Error budget | The amount of failure or wrong results that a service level permits within a period. | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_4_3">19.4.3</a> |
| Error cost | The expected damage of a kind of error, including the effort of correcting it. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_2_4">2.2.4</a> |
| Evaluation | The planned proof, with cases, of how well a system does its task and where it does not. | <a href="../chapters/ch14-evaluation-architecture.md#sec-what-to-evaluate">14.1</a> |
| Evaluation awareness | The ability of a model to notice that it is being tested. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_5_6">15.5.6</a> |
| Evaluation plan | The document that states for each risk which evidence is produced, how, how often and by whom. | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_1_5">14.1.5</a> |
| Evidence file | The ordered collection of claims about a system together with the proof for each claim, for a certain version. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_5_1">22.5.1</a> |
| Exclusion criterion | A condition that a model must meet regardless of its quality. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_2_1">4.2.1</a> |
| Failover exercise | The deliberate loss of a dependency in order to test the switch, the alternative and the return. | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_2_5">19.2.5</a> |
| Feature | A prepared value that describes a property of an object for a model, such as sales of the last seven days. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_3_1">5.3.1</a> |
| Feature store | A service that supplies features for training with historical values and for operation with current ones. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_3_2">5.3.2</a> |
| Feedback loop | A situation in which a system influences the data from which it later learns or by which it is judged. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_5_4">5.5.4</a>, <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_2_2">23.2.2</a> |
| Freshness | The time between a change in the source and its effect in the answers. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_5_2">6.5.2</a> |
| Graph engineering | Designing an agentic system as nodes, routes and checkpoints fixed in advance, so that the graph and not the model decides the next step. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_8">10.1.8</a> |
| Grounded answer | An answer that rests on supplied passages or data and cites them. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_3_2">3.3.2</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_5_3">6.5.3</a> |
| Guardrail | A check on inputs, outputs or actions that limits the consequences of errors of a model. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-input-output-guardrails">15.2</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-action-guardrails">15.3</a> |
| Handover package | Everything that a receiving person needs in order to continue a case without asking again. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_4_2">13.4.2</a> |
| Hard limit | A requirement whose violation is unacceptable in every single case, regardless of average quality. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_3_3">2.3.3</a> |
| Harm catalogue | A list of the kinds of damage that a system can cause, with examples from its own field. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_1_2">15.1.2</a> |
| Harness | The frame of ordinary software around a model in an agent: control loop, tools, state, limits and checks. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_3">10.1.3</a> |
| Hidden consumption | Calls that are not triggered directly by a user request, or that lead to no useful result. | <a href="../chapters/ch18-cost-architecture.md#sec_18_1_3">18.1.3</a> |
| Hybrid search | Search by several methods in parallel, with their lists of hits merged into one. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_3_2">6.3.2</a> |
| Idempotency | The property that carrying out an operation several times has the same effect as carrying it out once. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_5_2">8.5.2</a> |
| Identity propagation | Passing on who is acting, through application, gateway and tool to the system. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_3_3">8.3.3</a> |
| Index version | A build of the search collection with fixed sources, method of division, vector model and time. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_2_4">20.2.4</a> |
| Information flow control | The recording of where each value comes from, and a rule on which actions may use it. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_2_4">16.2.4</a> |
| Instruction | The versioned text that describes task, limits, behaviour and form of the answer for a component. | <a href="../chapters/ch07-context-architecture.md#sec_7_2_1">7.2.1</a> |
| Judge calibration | The measurement of how well an automated judge agrees with careful people and where it errs. | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_3_5">14.3.5</a> |
| Knowledge graph | A store of objects and their named relationships, such as product, ingredient, supplier and recipe. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_4_3">6.4.3</a> |
| Latency budget | The permitted total time, distributed among the steps with an owner for each share. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_1_3">17.1.3</a> |
| Layered safety | Several controls arranged so that the failure of one does not lead to the harm. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_1_5">15.1.5</a> |
| Lineage | The record of the sources and steps from which a data set, an index, a model or an answer arose. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_4_3">5.4.3</a> |
| Loop engineering | Designing an agentic system as a model that uses tools and repeats until a stop condition holds, deciding the next step itself. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_8">10.1.8</a> |
| Memory | All information that is stored outside the model and is available to it in later calls. | <a href="../chapters/ch12-memory-and-state-architecture.md#sec_12_1_1">12.1.1</a> |
| Memory poisoning | The deliberate insertion of false or harmful content into the memory of a system so that it takes effect later. | <a href="../chapters/ch12-memory-and-state-architecture.md#sec_12_5_3">12.5.3</a> |
| Model card | A description of a model on a few pages: intended use, training, results by group, limits and risks. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_2_1">22.2.1</a> |
| Model fallback | A different model that takes over the tasks of the first and has been tested for exactly this purpose. | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_2_3">19.2.3</a> |
| Model judge | A language model that assesses the outputs of another system according to a written criterion. | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_3_4">14.3.4</a> |
| Model-free mode | The core of a service, provided with search, rules, forms and people when no model is available. | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_2_4">19.2.4</a> |
| Non-goal | A task, a user or a situation that the system deliberately does not serve. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_1_4">2.1.4</a> |
| Offline and online evaluation | Tests of a version with collected cases before use, and assessment with real cases during use. | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_1_2">14.1.2</a> |
| Oversight point | A place in the sequence at which a person can influence the result with information, time and authority. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_3_1">13.3.1</a> |
| Paired comparison | The evaluation of two versions on the same cases, in which only differing results are counted. | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_5_3">14.5.3</a>, <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_1_4">23.1.4</a> |
| Pattern | A named structure of parts that solves a recurring task, with its conditions, weaknesses and checks. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_1_1">3.1.1</a> |
| Plausible error | An incorrect output that in form and tone cannot be distinguished from a correct one. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_2_4">1.2.4</a> |
| Prefix caching | Reuse of the processed beginning of an input, so that it does not have to be read again. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_2_2">17.2.2</a> |
| Probabilistic forecast | A forecast that gives a range or several quantiles instead of one value. | <a href="../chapters/ch09-predictive-ml-solutions.md#sec_9_1_4">9.1.4</a> |
| Probabilistic part | A component whose result is likely to be suitable, based on learned patterns. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_1_3">1.1.3</a> |
| Programmatic tool calling | A way of working in which the model writes a program that calls tools and returns only the result. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_1_6">8.1.6</a> |
| Prompt | The input of a model for one call; in this book mostly divided into instruction and other context. | <a href="../chapters/ch07-context-architecture.md#sec-context-budget">7.1</a>, <a href="../chapters/ch07-context-architecture.md#sec-instructions-examples">7.2</a> |
| Prompt injection | The attempt to steer a model by text that it processes, written by the user (direct) or hidden in other content (indirect). | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_2_1">16.2.1</a> |
| Prompt migration | The revision of instructions, examples and limits for a new model. | <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_1_3">23.1.3</a> |
| Quality gate | A point in the delivery process at which a change only continues if defined evaluation results are present. | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_5_1">14.5.1</a>, <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_3_2">20.3.2</a> |
| Quality scenario | A requirement stated as source, stimulus, conditions, part concerned, reaction and measure. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_3_2">2.3.2</a> |
| Quota | A limit set by a provider for requests and tokens per unit of time. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_4_2">17.4.2</a> |
| Reasoning model | A model that generates intermediate steps before it answers and was trained to use them. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_1_3">4.1.3</a> |
| Record | An unalterable entry about an event, kept for proof, with a fixed period and a fixed purpose. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_3_1">22.3.1</a> |
| Red teaming | A time-limited search by people for ways to bring a system to harmful behaviour. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_5_2">15.5.2</a> |
| Regression set | Evaluation cases that the system must never lose again. | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_5_2">14.5.2</a> |
| Reinforcement tuning | Training in which a grader gives points to the answers of a model, and high-scoring behaviour is strengthened. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_5_1">4.5.1</a> |
| Release bundle | The fixed combination of all parts that were evaluated together and that go into production together under one number. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_2_2">20.2.2</a> |
| Reranker | A model that reads question and passage together and orders the candidates by how well they answer. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_3_3">6.3.3</a> |
| Retention schedule | The table that states for each kind of stored content how long it is kept and what triggers its deletion. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_5_2">16.5.2</a>, <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_3_3">22.3.3</a> |
| Retrieval | The search for passages or data that a model needs for a request. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_3_2">3.3.2</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a> |
| Return path | The way in which a system continues after a person has decided or completed a step. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_4_4">13.4.4</a> |
| Rollback | The replacement of the current release bundle by the previous one, with all of its parts. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_5_1">20.5.1</a> |
| Routing | The assignment of each input to one of several paths or models. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_4_2">3.4.2</a>, <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_3_2">17.3.2</a> |
| Safe state | The condition in which a system causes no harm, even if it no longer fulfils its task. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_4_1">15.4.1</a> |
| Screen-operating agent | An agent that reads a user interface and acts through mouse, keyboard or browser. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_4_6">8.4.6</a> |
| Segment | A group of cases with common properties, such as a topic, a language or a country, that has its own result. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_4_3">2.4.3</a>, <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_1_4">23.1.4</a> |
| Service level | The share of requests that receive a usable result within the agreed time. | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_4_1">19.4.1</a> |
| Shadow operation | Processing of real requests by a new version without anyone seeing its results. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_4_1">20.4.1</a> |
| Skill | A described procedure stored outside the instruction and loaded only when a case requires it. | <a href="../chapters/ch07-context-architecture.md#sec_7_3_6">7.3.6</a> |
| Smallest sufficient model | The cheapest and fastest model that meets all requirements with a margin. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_2_4">4.2.4</a> |
| Source | A system or document that supplies knowledge or data, with an owner and permitted uses. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_1_1">5.1.1</a> |
| Staircase | An ordered sequence of patterns of increasing complexity, from which the lowest sufficient stage is chosen. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_5_1">3.5.1</a> |
| State machine | The permitted states of a case and the transitions between them, defined independently of the model. | <a href="../chapters/ch12-memory-and-state-architecture.md#sec_12_2_3">12.2.3</a> |
| Step-up confirmation | A renewed, independent proof from the person before a critical action. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_3_4">16.3.4</a> |
| Stop switch | A means outside a system to end its activity or a part of it immediately. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_4_4">15.4.4</a> |
| Structured memory | Lasting information in named fields with permitted values. | <a href="../chapters/ch12-memory-and-state-architecture.md#sec_12_3_1">12.3.1</a> |
| Substantial modification | A change after introduction that was not planned in advance and affects compliance or the intended purpose. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_4_4">22.4.4</a> |
| Synthetic case | An input or a situation that a model or a program has produced for testing. | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_2_4">14.2.4</a> |
| System boundary | The line between what the team designs and answers for and what it takes as given. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_1_5">1.1.5</a> |
| System card | A description of a complete AI system in its use, in plain language, on one or two pages. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_5_4">1.5.4</a>, <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_2_2">22.2.2</a> |
| Tail latency | The response time of the slowest cases, usually given as the value that 95% or 99% of requests do not exceed. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_1_4">17.1.4</a> |
| Task budget | An amount for a whole assignment of an agent, across all runs, subagents and repetitions. | <a href="../chapters/ch18-cost-architecture.md#sec_18_5_2">18.5.2</a> |
| Task quality | The degree to which outputs fulfil the actual task for the intended users under real conditions. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_3_2">1.3.2</a> |
| Telemetry adapter | The one place at which external field names are translated into the stable names of the enterprise. | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_2_3">21.2.3</a> |
| Termination condition | A rule that ends the work of an agent because it has finished, cannot go on or must not. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_2_2">10.2.2</a> |
| Threshold | The value from which a result is used, shown to a person, rejected or assigned to a class. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_2_5">2.2.5</a>, <a href="../chapters/ch09-predictive-ml-solutions.md#sec_9_3_2">9.3.2</a> |
| Token | The unit of text that a model reads and writes and for which a provider charges. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_1_2">4.1.2</a> |
| Tool | A named function with parameters that a model can propose to call. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_1_1">8.1.1</a> |
| Tool double | A replacement for a real tool that behaves like it and has no effect outside the test. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_1_4">20.1.4</a> |
| Tool gateway | A component through which all tool calls of AI applications pass. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_3_1">8.3.1</a> |
| Trace | The connected record of all steps that belong to one request or one case, with their order, duration and results. | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_1_1">21.1.1</a> |
| Tuning | The change of the parameters of a model with the enterprise’s own examples. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_3_3">3.3.3</a>, <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-fine-tuning-distillation">4.5</a> |
| Uplift model | A model that estimates how much a measure changes the behaviour of a person. | <a href="../chapters/ch09-predictive-ml-solutions.md#sec_9_2_6">9.2.6</a> |
| Vector store | A store that holds embeddings and finds the ones most similar to a given one. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_3_3">5.3.3</a> |
| Visual platform | A product on which people draw flows of triggers, connectors, conditions and model steps and run them without code. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_6">10.1.6</a> |
| Voice assistant | A system that holds a spoken conversation, as a chain of models or with one direct model. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_1_6">13.1.6</a> |
| Workflow | A process in which code determines the sequence of steps, some of which use a model. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_1">10.1.1</a> |



<!-- /library -->

<a id="sec_h_2"></a>

## H.2 Acronyms

<!-- library:glossary acronyms -->

<a id="tbl-h-2"></a>



Table H.2: Acronyms used in this handbook

| Acronym | Meaning | See |
|:---|:---|:---|
| A2A | Agent2Agent Protocol | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec_11_3_2">11.3.2</a> |
| ANN | Approximate nearest neighbour search | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_2_3">6.2.3</a> |
| BM25 | A formula for ranking texts by the terms of a question | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_3_1">6.3.1</a> |
| EDPB | European Data Protection Board | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_5_4">16.5.4</a> |
| ETSI | European Telecommunications Standards Institute | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_1_4">16.1.4</a> |
| FOCUS | FinOps Open Cost and Usage Specification | <a href="../chapters/ch18-cost-architecture.md#sec_18_4_1">18.4.1</a> |
| GDPR | General Data Protection Regulation | <a href="../chapters/ch12-memory-and-state-architecture.md#sec_12_5_1">12.5.1</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-privacy-rights-retention">16.5</a> |
| HNSW | Hierarchical navigable small world, a graph structure for approximate search | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_2_3">6.2.3</a> |
| IMDA | Infocomm Media Development Authority, Singapore | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_8">13.8</a> |
| LLM | Large language model | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_1_1">4.1.1</a> |
| LoRA | Low-rank adaptation, a method of tuning with few additional parameters | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_5_1">4.5.1</a> |
| MAST | Multi-Agent System Failure Taxonomy | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec_11_5_1">11.5.1</a> |
| MCP | Model Context Protocol | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-mcp">8.2</a> |
| ML | Machine learning | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_2_2">3.2.2</a> |
| MLOps | Machine learning operations | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_8">20.8</a> |
| NIST | National Institute of Standards and Technology, United States | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_8">15.8</a> |
| OWASP | Open Worldwide Application Security Project | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_1_4">16.1.4</a> |
| RAG | Retrieval-augmented generation | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_3_2">3.3.2</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a> |
| SPDX | Software Package Data Exchange, a standard format for lists of software parts | <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_2_4">22.2.4</a> |
| WCAG | Web Content Accessibility Guidelines | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_5_3">13.5.3</a> |



<!-- /library -->

---

← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
