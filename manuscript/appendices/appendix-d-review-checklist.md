← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — AI System Review Checklist

This appendix turns the review criteria of the chapters into one checklist for a design or a system in operation. D.1 and D.2 decide how deep a review should be. D.3 to <a href="#sec_d_11">D.11</a> examine the parts of a system. <a href="#sec_d_12">D.12</a> lists the sentences at which an experienced reviewer asks again.

**How to use it.** Choose by effect and novelty. Ask for evidence and not for confirmation. The second column names something that would exist if the answer were yes. Close with at most five findings, each with a reason, an owner and a date. A review with 40 findings has not decided what matters.

**Timing.** The first review takes place when the first diagram exists, and it lasts an hour. The second precedes real users. Later reviews follow a new effect, a new group of users or a new source, and not the calendar alone.

**Combined reviews.** Use the lists of the *Solutions Architecture Handbook* for integration and operation in general, and [Chapter 20 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security) for the protection of AI systems. The questions of governance are in [Appendix D of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/appendices/appendix-d-review-checklist.md#sec_app_d). A team should answer each question once.

<a id="sec_d_1"></a>

## D.1 Depth of Review

<a id="tbl-d-1"></a>



Table D.1: Depth of review by effect and novelty

|  | Pattern known here | New pattern, model kind or data class |
|:---|:---|:---|
| **Informs employees** | System card and gate results | D.3 to <a href="#sec_d_5">D.5</a>, one hour |
| **Speaks to customers** | D.3 to <a href="#sec_d_6">D.6</a> and <a href="#sec_d_8">D.8</a> | D.3 to <a href="#sec_d_10">D.10</a> |
| **Acts with effects** | D.3 to <a href="#sec_d_10">D.10</a> | All parts, plus an attack test before release |
| **Affects rights or safety of people** | All parts, by independent reviewers | All parts, plus a limited trial |



<a id="sec_d_2"></a>

## D.2 Eight Questions for the First Ten Minutes

<a id="tbl-d-2"></a>



Table D.2: Questions for the first ten minutes

| Question | A good sign | Section |
|:---|:---|:---|
| What is the goal, without mentioning technology? | One sentence, the same from two people | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-use-case-to-goal">2.1</a> |
| What was the simplest candidate, and how good was it? | A number | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-rules-classical-generative">3.2</a>, <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-simplest-sufficient-pattern">3.5</a> |
| Which group is served worst? | An immediate answer | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_4_3">2.4.3</a> |
| What is the worst thing that it can do? | An uncomfortable silence, then a limit | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-harms-safety-requirements">15.1</a> |
| Who can write into its context? | A list with more than three entries | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_1_3">16.1.3</a> |
| Which version is running at the moment? | One number | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_2_2">20.2.2</a> |
| How do you go back? | Minutes, and a date of the last exercise | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-rollback">20.5</a> |
| When did you last read a real case? | This week | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_3_4">21.3.4</a> |



<a id="sec_d_3"></a>

## D.3 Goal and Requirements

<a id="tbl-d-3"></a>



Table D.3: Checklist for goal and requirements

| Item | Evidence | Section |
|:---|:---|:---|
| The present process has been measured | Baseline with number of cases | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_1_3">2.1.3</a> |
| Non-goals are written down | List in the requirement sheet | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_1_4">2.1.4</a> |
| Error costs exist for each kind of error | Table D.3 by the business owner | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_2_4">2.2.4</a> |
| Thresholds apply to groups, with a sample size | Requirement sheet (<a href="appendix-b-artifact-schemas.md#sec_b_1">Appendix B.1</a>) | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-acceptance-criteria">2.4</a> |
| Limits are separate from rates | List of what must never happen | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_3_3">2.3.3</a> |
| Feasibility was tested with random real cases | Selection method, results | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_5_4">2.5.4</a> |
| The decision rule was written before the test | Date of the document | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_4_5">2.4.5</a> |



<a id="sec_d_4"></a>

## D.4 Pattern and Model

<a id="tbl-d-4"></a>



Table D.4: Checklist for pattern and model

| Item | Evidence | Section |
|:---|:---|:---|
| Two to four candidates were compared, the simplest included | Selection table | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_5_3">3.5.3</a> |
| Each stage or component has a measured contribution | Run without it | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_3_5">3.3.5</a>, <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_5_5">3.5.5</a> |
| The model was chosen on real cases in all relevant languages | Comparison with segments | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-comparing-models">4.3</a> |
| A smaller model was tried for each step | Results per step | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_2_4">4.2.4</a> |
| Hosting was decided by comparing cost, protection and staff | Decision record | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-hosted-self-hosted-edge">4.4</a> |
| Tuning, if any, has an owner for the next version | Plan for renewal | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_5_5">4.5.5</a> |
| The decision has an expiry | Date or event | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_2_5">4.2.5</a> |
| A system that moves things has a safety function independent of the model | Safety case, separate sensors | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_1_6">3.1.6</a> |



<a id="sec_d_5"></a>

## D.5 Data, Retrieval and Context

<a id="tbl-d-5"></a>



Table D.5: Checklist for data, retrieval and context

| Item | Evidence | Section |
|:---|:---|:---|
| Every source has an owner who knows it | Source contracts (<a href="appendix-b-artifact-schemas.md#sec_b_4">Appendix B.4</a>) | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-sources-ownership">5.1</a> |
| Evaluation cases are separated from knowledge and training | Automatic comparison | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_2_4">5.2.4</a> |
| Forty passages have been read, tables included | Notes of the reading | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-ingestion-chunking">6.1</a> |
| Search is measured apart from the answer | Rate of finding, per language | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_3_5">6.3.5</a> |
| Rights are checked in the search, for the asking person | Test with two identities | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_5_1">6.5.1</a> |
| Number of documents and passages is compared | Check after each build | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_3_4">20.3.4</a>, <a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_4_4">21.4.4</a> |
| Answers cite passages, and “not found” is possible | Share of refusals, sampled | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_5_3">6.5.3</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_5_4">6.5.4</a> |
| Each step has a context budget | Budget (<a href="appendix-b-artifact-schemas.md#sec_b_5">Appendix B.5</a>) | <a href="../chapters/ch07-context-architecture.md#sec_7_1_3">7.1.3</a> |
| The instruction contains no facts and no rules that code could enforce | Reading of the instruction | <a href="../chapters/ch07-context-architecture.md#sec_7_2_2">7.2.2</a> |
| Contexts cannot pass from one person to another | Test with two users on one device | <a href="../chapters/ch07-context-architecture.md#sec_7_5_4">7.5.4</a> |
| Search in rounds has limits, and gaps are named | Trace of a hard question | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_3_6">6.3.6</a> |



<a id="sec_d_6"></a>

## D.6 Tools and Predictions

<a id="tbl-d-6"></a>



Table D.6: Checklist for tools and predictions

| Item | Evidence | Section |
|:---|:---|:---|
| Tools follow tasks and not existing interfaces | Tool descriptions (<a href="appendix-b-artifact-schemas.md#sec_b_6">Appendix B.6</a>) | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_1_2">8.1.2</a> |
| Identity comes from the login | Parameter list | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_3_3">8.3.3</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-agent-identity-access">16.3</a> |
| “Unknown” is a possible result | Test with an aborted call | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_5_1">8.5.1</a> |
| Repetition has no second effect | Test in the system of record | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_5_2">8.5.2</a> |
| Tools from others are pinned and reviewed | Register with versions | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_2_4">8.2.4</a> |
| A forecast is compared with a simple method | Baseline over several weeks | <a href="../chapters/ch09-predictive-ml-solutions.md#sec_9_1_2">9.1.2</a> |
| The benefit of a prediction is measured in the decision | Waste, availability, hours | <a href="../chapters/ch09-predictive-ml-solutions.md#sec_9_1_1">9.1.1</a> |
| Training data show demand and not only what was possible | Treatment of gaps and sold-out items | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-demand-forecasting-fresh-food">9.6</a> |
| Programs that call tools have the same rights as single calls | Test with a forbidden call | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_1_6">8.1.6</a> |



<a id="sec_d_7"></a>

## D.7 Agents, Memory and People

<a id="tbl-d-7"></a>



Table D.7: Checklist for agents, memory and people

| Item | Evidence | Section |
|:---|:---|:---|
| A workflow was compared with the agent | Three columns with cost and quality | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-when-not-agent">10.5</a> |
| One place directs each process with several agents | Diagram, location of the state, failed-agent test | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec_11_2_6">11.2.6</a> |
| Agents that operate a screen run in isolation, with an end date | Environment, address list, decision record | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_4_6">8.4.6</a> |
| Voice assistants confirm amounts and binding steps | Ten recorded test calls with noise | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_1_6">13.1.6</a> |
| Flows on visual platforms have an identity, versions and tests | One flow, from change to way back | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_6">10.1.6</a> |
| Authority is defined per action | Agent specification (<a href="appendix-b-artifact-schemas.md#sec_b_7">Appendix B.7</a>) | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_4_1">10.4.1</a> |
| Limits apply to sums over case, person and time | Direct test in the service | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_4_2">10.4.2</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_3_2">15.3.2</a> |
| Three endings do not depend on the model | Configuration of the frame | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_2_2">10.2.2</a>, <a href="../chapters/ch18-cost-architecture.md#sec-cost-of-agents">18.5</a> |
| Several agents have a measured reason | Comparison with one agent | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-reasons-several-agents">11.1</a> |
| Statements between agents carry evidence | Message format | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec_11_3_1">11.3.1</a> |
| Each memory field serves a named decision | List of fields with consent | <a href="../chapters/ch12-memory-and-state-architecture.md#sec_12_1_2">12.1.2</a>, <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-privacy-poisoning">12.5</a> |
| Memory can be seen, corrected and deleted by the person | Screen, deletion test | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-writing-recalling-forgetting">12.4</a> |
| Minutes per approval have been calculated | Volume, time, number of people | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_3_3">13.3.3</a> |
| Supervision is tested with planted errors | Share found | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_3_5">13.3.5</a> |
| The way to a person is visible from the beginning | Screen | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-handover-people-systems">13.4</a>, <a href="../chapters/ch13-human-ai-interaction-design.md#sec-disclosure-accessibility">13.5</a> |



<a id="sec_d_8"></a>

## D.8 Evaluation

<a id="tbl-d-8"></a>



Table D.8: Checklist for evaluation

| Item | Evidence | Section |
|:---|:---|:---|
| Each risk has a proof | Evaluation plan (<a href="appendix-b-artifact-schemas.md#sec_b_8">Appendix B.8</a>) | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_1_5">14.1.5</a> |
| Cases come from real work and cover all groups | Table D.8 coverage | <a href="../chapters/ch14-evaluation-architecture.md#sec-reference-datasets">14.2</a> |
| A protected share exists | Access rights | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_2_5">14.2.5</a> |
| The judge has been compared with people | Agreement, known tendencies | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_3_5">14.3.5</a> |
| Noise is known, and differences are read against it | Repeated runs | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_1_4">14.1.4</a>, <a href="../chapters/ch14-evaluation-architecture.md#sec_14_5_3">14.5.3</a> |
| Gates have stopped something | List of stopped changes | <a href="../chapters/ch14-evaluation-architecture.md#sec-quality-gates-regression">14.5</a> |
| Lost cases are read and not only counted | Signed list | <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_1_4">23.1.4</a> |



<a id="sec_d_9"></a>

## D.9 Safety, Security and Privacy

<a id="tbl-d-9"></a>



Table D.9: Checklist for safety, security and privacy

| Item | Evidence | Section |
|:---|:---|:---|
| Harm to people who do not use the system was considered | Harm model (<a href="appendix-b-artifact-schemas.md#sec_b_9">Appendix B.9</a>) | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_1_1">15.1.1</a> |
| Each limit holds when the tool is called without a model | Test record | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_3_1">15.3.1</a> |
| Guardrails ran silently before they blocked | Readings of what would have been blocked | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_5_4">15.5.4</a> |
| Blocked messages are read | Weekly sample | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_5_5">15.5.5</a> |
| Reading foreign content and acting are separated | Diagram of components | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-containing-injection">16.2</a> |
| Exits are closed, including links and pictures | Test with an attack message | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_2_5">16.2.5</a> |
| Rights are delegated and end with the task | Configuration | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-agent-identity-access">16.3</a> |
| Periods exist for prompts, traces, indexes and caches | Retention table | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_5_2">16.5.2</a> |
| Deletion reaches derived data | Test with a planted person | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_5_3">16.5.3</a> |
| Models, tools and data from others are listed | Bill of materials | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_1_5">16.1.5</a>, <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_2_4">22.2.4</a> |
| Tests also look for deviation without an attacker | Case with a tempting forbidden way | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_5_6">15.5.6</a> |
| Generated media are marked in the generating service, and the mark survives publishing | Test after processing | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_5_6">13.5.6</a> |



<a id="sec_d_10"></a>

## D.10 Performance, Cost and Reliability

<a id="tbl-d-10"></a>



Table D.10: Checklist for performance, cost and reliability

| Item | Evidence | Section |
|:---|:---|:---|
| Time was measured at the place of use, for the slow cases | Value for 95% | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-latency-budgets">17.1</a> |
| Each cache has a written condition of equality | Sentence and key | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_2_3">17.2.3</a> |
| The peak has been tested, including quotas | Load test | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-capacity-quotas">17.4</a> |
| Cost is known per solved case, with its distribution | Calculation, most expensive 1% | <a href="../chapters/ch18-cost-architecture.md#sec-unit-economics-task">18.2</a> |
| A budget covers the whole case | Limit in the gateway or frame | <a href="../chapters/ch18-cost-architecture.md#sec_18_5_2">18.5.2</a> |
| Alerts react to speed of consumption | Example of an alert | <a href="../chapters/ch18-cost-architecture.md#sec_18_4_4">18.4.4</a> |
| The second model carries real traffic | Share, results for tool calls | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_2_3">19.2.3</a> |
| Failover exercises follow cases to the end | Record of the last exercise | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_2_5">19.2.5</a> |
| Quality in operation has a service level | Share of useful answers | <a href="../chapters/ch19-reliability-and-resilience.md#sec-service-levels-probabilistic">19.4</a> |
| Open tasks are counted from outside | Report on tasks without progress | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_5_3">19.5.3</a> |



<a id="sec_d_11"></a>

## D.11 Release, Operation and Evidence

<a id="tbl-d-11"></a>



Table D.11: Checklist for release, operation and evidence

| Item | Evidence | Section |
|:---|:---|:---|
| All parts share one bundle number | Trace of today | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-versioning">20.2</a> |
| The bundle was tested as a whole | Result with the same number | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_3_2">20.3.2</a> |
| Shares are assigned by customer or group | Rule of distribution | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_4_2">20.4.2</a> |
| The old version is compared with its own past | Third column in the report | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_4_4">20.4.4</a> |
| The way back was practised | Date and duration | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_5_5">20.5.5</a> |
| A trace answers what the model saw | Search for one case, in minutes | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-ai-traces">21.1</a> |
| Alarms have a person and a reaction | List of alarms | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_4_2">21.4.2</a> |
| Absence is monitored | Counts of runs, passages, tasks | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_4_4">21.4.4</a> |
| The evidence file has the version of today | Date and bundle on the first page | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-handing-over-evidence">22.5</a> |
| End dates of models are known | Calendar | <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_1_1">23.1.1</a> |
| Conditions for the end of the system are agreed | Retirement criteria | <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_4_1">23.4.1</a> |



<a id="sec_d_12"></a>

## D.12 Sentences That Deserve a Second Question

<a id="tbl-d-12"></a>



Table D.12: Sentences and second questions

| Sentence | Second question |
|:---|:---|
| “The model knows that it must not do this.” | What happens if it does it anyway? |
| “A human checks everything.” | How many minutes per case, and how many errors were found? |
| “We have 95% accuracy.” | On which cases, and in which group is it lowest? |
| “Nobody has complained.” | How would they have done so? |
| “We only changed the prompt.” | Where is the run over all cases? |
| “The index was rebuilt without errors.” | How many passages are in it, and how many should there be? |
| “If the provider fails, we switch.” | When was the last time, and what happened to open tasks? |
| “The agent needs these rights for flexibility.” | Which of them did it use last month? |
| “It is only a pilot.” | On which date does it end by itself? |
| “The new model is better.” | Which cases does it lose? |

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
