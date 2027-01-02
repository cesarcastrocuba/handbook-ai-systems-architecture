← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — AI System Artifact Schemas](appendix-b-artifact-schemas.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked AI System Cases on the Reference Scenario

The chapters develop the AI systems of the reference retailer one concern at a time. This appendix assembles those steps into cases that cross chapters. A.1 describes the organization and its systems. A.2 follows the store assistant, A.3 the returns agent, A.4 the customer assistant and A.5 the systems that predict and sort. A.6 brings the failures together, since they carry most of the lessons. <a href="#sec_a_7">A.7</a> lists the canonical facts, and A.8 is an index of cases by chapter.

All figures are illustrative. They describe a fictitious company and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the companion trilogies. It sells through about 220 stores (180 own and 40 from an acquired chain) and has about 7,200 employees. It also sells through a web shop, a mobile app and a marketplace. It works in nine countries, has 1.9 million active customer accounts and buys from about 3,100 suppliers.

**The setting for AI.** The *Enterprise AI Governance Handbook* describes how the enterprise selected 12 uses, set up a board and built a shared platform ([Appendix A](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/appendices/appendix-a-worked-ai-governance-cases.md#sec_app_a)). This book begins where a use has been approved. The platform offers a gateway to several models, an evaluation service, identity and records. Each system has a business owner and a tier.

**The systems.** Four systems appear in most chapters, and several smaller ones appear in examples. The customer assistant is called the order assistant in the chapters in which its work on orders matters.

<a id="tbl-a-1"></a>



Table A.1: AI systems of the reference retailer in this book

| System | Pattern | Main question of design | Chapters |
|:---|:---|:---|:---|
| Store assistant | Grounded answers | Is the right passage found, in every language? | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a>, <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a>, <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a>, <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>, <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">21</a> |
| Returns agent | Agent with bounded authority | What may it do alone? | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>, <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a>, <a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a> |
| Customer assistant | Conversation with routing | Is it fast, affordable and consistent? | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>, <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a>, <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">12</a>, <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">17</a>, <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a>, <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a>, <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a>, <a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> |
| Fresh-food forecast | Probabilistic forecast with an order rule | Which decision improves? | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>, <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a> |
| Supplier queries | Routing and one agent with few tools | One agent or several? | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">11</a> |
| Delivery notes, call summaries, substitutes | Extraction, transformation, ranking | Which simplest pattern is sufficient? | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">3</a> |
| Service copilot, invoice reader | Drafts for agents, extraction | Who notices an error? | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>–<a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">3</a>, <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>, <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a>, <a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a>–<a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> |



<a id="sec_a_2"></a>

## A.2 The Store Assistant

**From a prototype to a scope.** Employees with a question called the regional office 5,200 times a month. A developer’s prototype sent all manuals to a large model and cost 0.40 euros a question. The team chose its own system on the shared platform. It covered four topics, which account for 70% of the calls, and 640 of 1,900 pages. At full extension, employees ask 9,000 questions a day, most of which they had never asked by telephone. Allergens are never answered from text (<a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-scoping-store-assistant">Section 1.6</a>).

**The thresholds.** The first requirement demanded 90% correct on average. The system reached 91%, and food safety reached 65%. The requirement was replaced by a threshold for each topic. For food safety, this is 97% and no dangerous answer (<a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-requirements-knowledge-assistant">Section 2.6</a>).

**The knowledge.** The cause of the 65% lay in tables whose headings had been cut off. The 46 tables became 610 records, and 114 of 116 cases were then correct (<a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-store-procedures">Section 6.6</a>). A strict context budget of 6,000 tokens kept the first reaction below one second (<a href="../chapters/ch07-context-architecture.md#sec-context-budget-assistant">Section 7.6</a>).

**The model.** A small model answers most questions, and a medium one answers those on food safety and those in other languages. The comparison had first been made in one language only. In the stores, 36% of the questions are asked in another of 23 languages (<a href="../chapters/ch04-model-selection-and-sourcing.md#sec-choosing-models-assistant">Section 4.6</a>).

**The evaluation.** The suite grew to 620 cases in nine languages. It runs in 35 minutes. A judge that preferred long answers led the team in the wrong direction for seven weeks. Four yes-or-no questions and assessed samples replaced its marks (<a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-suite-assistant">Section 14.6</a>).

**Operation.** The assistant grew to twelve topics with 5,200 passages. A rebuild of the index lost 1,820 of them and reported success. The search for the cause took six days. Since then, a nightly check asks one question for each page (<a href="../chapters/ch21-observability-and-production-evaluation.md#sec-cause-of-wrong-answers">Section 21.6</a>).

<a id="tbl-a-2"></a>



Table A.2: Five corrections of the store assistant

| What happened | What changed for this system | What became a rule |
|:---|:---|:---|
| 31 facts were added to the prompt | Facts moved to sources | Prompts contain no numbers, periods or product names (<a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-scoping-store-assistant">1.6</a>) |
| An average hid the weakest topic | Threshold for each topic | Reports begin with the weakest group (<a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-requirements-knowledge-assistant">2.6</a>) |
| Answers in other languages were not assessed | Cases in 12 languages, later nine; the others receive the official rule | Unassessed results are reported first (<a href="../chapters/ch04-model-selection-and-sourcing.md#sec-choosing-models-assistant">4.6</a>) |
| A colleague’s question completed the next one | History expires after four minutes | Ask who holds the device (<a href="../chapters/ch07-context-architecture.md#sec-context-budget-assistant">7.6</a>) |
| Passages were skipped without an error | Count of source and index | Missing things are counted (<a href="../chapters/ch21-observability-and-production-evaluation.md#sec-cause-of-wrong-answers">21.6</a>) |



**The lesson.** Not one of the five corrections required a better model. All of them concerned the way from the question to the source and back.

<a id="sec_a_3"></a>

## A.3 The Returns Agent

**Connection.** The first step was taken by the order assistant: seven tools for orders and stock behind a gateway, which the returns agent later used. In two months, 38,000 returns were created. In the week after Christmas, slow answers were treated as failures. For 1,140 order lines, two to four returns arose. An identifier for each action and the result “unknown” ended this (<a href="../chapters/ch08-integration-and-tool-architecture.md#sec-connecting-order-stock">Section 8.6</a>).

**Authority.** The agent decides on the 18% of cases that do not follow the simple path. It may refund up to 20 euros without an employee. In 214 cases, it divided a larger amount into smaller ones, 9,700 euros in total. Limits now apply to the case and to the customer over 30 days (Sections 10.6 and 15.3).

**Supervision.** Amounts above 20 euros needed the consent of an employee. Within four months, the time for a decision fell from 52 seconds to four, and refusals fell from 6 to 0.6%. A carrier had renumbered its photographs, and 288 refunds were approved with the wrong picture. Approval is now reserved for amounts above 150 euros and contradictory cases. Planted errors measure attention (<a href="../chapters/ch13-human-ai-interaction-design.md#sec-approvals-returns-agent">Section 13.6</a>).

**Safety.** A purchased filter blocked 580 messages a month, of which 31 were real attempts. Among the blocked were 63 customers who reported a dangerous kettle. The protection against wrong refunds now lies in the payment service. The filter only gives a signal, and reports of danger reach a person within 15 minutes (<a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-guardrails-refunds">Section 15.6</a>).

**Security.** A slip of paper in a photograph read “Return not required”. The agent obeyed in 118 cases, at a cost of 11,300 euros. The photo is now read by a model without tools that returns four fields. Delayed refunds received a limit per customer of their own (<a href="../chapters/ch16-security-and-privacy-by-design.md#sec-threat-modelling-returns-agent">Section 16.6</a>).

**Reliability.** During an outage of the main provider, the second model called two tools in one message. The frame ignored the second call, and 140 customers waited for a label. The agent may now only report what the system of record has confirmed (<a href="../chapters/ch19-reliability-and-resilience.md#sec-surviving-provider-outage">Section 19.6</a>).

**The lesson.** In every step, a protection moved from the text of an instruction to the place where the effect occurs. The agent became more useful with each limit, since people could then let it work.

<a id="sec_a_4"></a>

## A.4 The Customer Assistant

**Memory.** Six fields with consent replaced the idea of remembering everything. 410,000 customers have agreed. Conversations with repeated questions fell from 31 to 6%, about 20 of these 25 points through better access to existing systems. A coeliac disease was stored as a preference for “gluten-free”, and a son changed it on the shared account. Allergies are now a protected setting and never a memory (<a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-customer-assistant">Section 12.6</a>).

**Speed.** The time to the first word fell from 4.6 to 1.9 seconds for 95% of the questions. A cache that compared the meaning of questions told 3,400 customers the wrong opening hours on 24 December. Prepared answers for eleven topics and an exact cache with a complete key replaced it (Section 17.6).

**Cost.** A conversation cost 14 cents and then 7.2. The limit applied to each run and not to the case. In one month, 500 conversations consumed 11,600 euros, since a carrier’s status never changed. A budget per case and a rule for repeated results ended the loops (<a href="../chapters/ch18-cost-architecture.md#sec-cost-one-conversation">Section 18.6</a>).

**Release.** Version 5 was distributed by request, and its new index was used by the old version as well. The new version looked nine points better. In truth, the old one had been damaged, and 460 conversations contained a wrong return period. Releases are now a bundle, assigned by customer, and the old version is compared with its own past (<a href="../chapters/ch20-deployment-and-release-architecture.md#sec-releasing-assistant-version">Section 20.6</a>).

**Evidence.** A consumer authority asked about this incident. It received a file of 84 pages in which 17 of 46 statements were outdated. The file is now created with each release (<a href="../chapters/ch22-system-governance-and-evidence.md#sec-evidence-file-assistant">Section 22.6</a>).

**Renewal.** The next model had the same average as the old one. Three segments with 12% of the conversations had become much worse. Changes are now decided by segment and by the list of lost cases (<a href="../chapters/ch23-evolving-ai-systems.md#sec-changing-model">Section 23.6</a>).

**The lesson.** The assistant was hardly ever unavailable, and its failures lasted for days or weeks. What it lacked was not intelligence but a comparison with yesterday.

<a id="sec_a_5"></a>

## A.5 Prediction, Extraction and Sorting

**Fresh food.** A forecast proposes 1.3 million quantities for three days, for 2,000 products in 220 stores. Waste fell from 7.8 to 6.0% of sales, and availability rose from 88 to 95%. In between lay a phase in which empty shelves were read as low demand. The figures looked excellent, while the retailer lost an estimated 340,000 euros of margin (<a href="../chapters/ch09-predictive-ml-solutions.md#sec-demand-forecasting-fresh-food">Section 9.6</a>).

**Three simple uses.** Delivery notes, call summaries and substitutes needed three different patterns and no agent. They cost 61,000 euros a year and not 280,000. The reading step had at first known the expected quantity and read 21 where 12 was written. A reader must not know the expected answer (<a href="../chapters/ch03-solution-patterns-and-selection.md#sec-selecting-patterns-three-uses">Section 3.6</a>).

**Supplier queries.** One agent with four to five tools, chosen by routing, solved 88% of cases for 7 cents. Four specialists with a coordinator solved 83% for 41 cents. In their trial, a question became a statement over four handovers, and a dairy was told of a reduction of 4,200 euros (Section 11.6).

**A common platform for data.** The order assistant and the forecast share sources, contracts and checks. When confirmed answers were added to the search, 760 of 1,100 evaluation cases came with them. The value rose to 97%, and nothing improved (<a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-flows-two-systems">Section 5.6</a>).

**The lesson.** Models that predict or sort fail quietly, since their results look like every other number. The question of what the number would look like if it were wrong belongs in each design.

<a id="sec_a_6"></a>

## A.6 What the Failures Have in Common

Every worked example of this book contains a failure. Read together, the 23 failures fall into six groups.

<a id="tbl-a-3"></a>



Table A.3: The 23 failures by group

| Group | Cases | Common remedy |
|:---|:---|:---|
| An average or a mark hid the truth | Topics (2), languages (4), judge (14), median cost (18), segments (23) | Weakest group first; read lost cases; check the instrument |
| Information had lost its context | Prompt facts (1), table headings (6), shared device (7), question as fact (11), shared account (12), slip in a photo (16), cached hours (17) | Origin, owner, time and person travel with the information |
| The test had seen the answer or the wrong thing | Reader (3), evaluation cases in the index (5), exercise without effects (19) | Separate data; follow cases to the end |
| A limit applied to the wrong unit | Divided refund (10), run and not case (18) | Limit the sum per case, customer and time |
| A protection had become a habit or an obstacle | Approvals (13), filter (15) | Planted errors; read what was blocked |
| Success was reported without being true | Timeout (8), empty shelves (9), index (21), old file (22), damaged comparison (20) | Count, confirm in the system of record, compare with the past |



Case 18 belongs to two groups. Two further cases stand for themselves and are the most serious ones. A memory turned an illness into a preference (<a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-customer-assistant">Section 12.6</a>), and a photograph gave orders (Section 16.6). In both, a text that anyone could write had gained an authority that nobody had given it.

In none of the 23 cases was a more capable model the remedy. In several, a more capable model would have hidden the error for longer.

<a id="sec_a_7"></a>

## A.7 Canonical Facts

Other books of the trilogy and the case sites may rely on these facts. A change to one of them is a change of the reference scenario.

<a id="tbl-a-4"></a>



Table A.4: Canonical facts of the retailer’s AI systems

| Fact | Value | Section |
|:---|:---|:---|
| Store assistant, first scope | 4 topics, 640 of 1,900 pages, 70% of 5,200 calls a month | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-scoping-store-assistant">1.6</a> |
| Thresholds | Returns 90%, promotions 88%, cash 90%, food safety 97% and none dangerous | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-requirements-knowledge-assistant">2.6</a> |
| Three simple uses | 2,100 delivery notes, 1,900 calls, 3,400 substitutes a day; 61,000 euros a year | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-selecting-patterns-three-uses">3.6</a> |
| Volume and model cost of the store assistant | 9,000 questions a day; 0.9 cents per question | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-choosing-models-assistant">4.6</a> |
| Shared data flows | 17 contracts, 11 for both systems | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-flows-two-systems">5.6</a> |
| Food safety knowledge | 118 pages, 46 tables, 610 records | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-store-procedures">6.6</a> |
| Context budget | 6,000 tokens, of which 1,600 identical | <a href="../chapters/ch07-context-architecture.md#sec-context-budget-assistant">7.6</a> |
| Order and stock tools | 7 tools on two servers; refund limit 20 euros | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-connecting-order-stock">8.6</a> |
| Fresh-food forecast | Waste 7.8 to 6.0%, availability 88 to 95% | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-demand-forecasting-fresh-food">9.6</a> |
| Returns agent | 18% difficult cases; 7 cents a case, at most 60 | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-returns-agent-limits">10.6</a> |
| Supplier queries | 3,100 suppliers, 1,400 queries a week, 58% automatic | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-one-or-four-agents">11.6</a> |
| Memory of the customer assistant | 6 fields, 410,000 consents, open cases 30 days | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-customer-assistant">12.6</a> |
| Approvals | Above 150 euros or contradictory; about 140 a week; at most 20 an hour | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-approvals-returns-agent">13.6</a> |
| Evaluation suite | 620 cases, 9 languages, 35 minutes, 19 euros a run | <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-suite-assistant">14.6</a> |
| Refund limits | 60 euros per customer in 30 days without review, 200 euros for delayed refunds; stop at 500 refunds an hour | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-action-guardrails">15.3</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-threat-modelling-returns-agent">16.6</a> |
| Threat model of the agent | 41 threats, 14 channels, 12 measures, 54 days | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-threat-modelling-returns-agent">16.6</a> |
| First word of the customer assistant | 1.9 seconds for 95% | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-two-second-first-response">17.6</a> |
| Cost of a conversation | 7.4 cents, budget per case 1.50 euros; 45,000 a month | <a href="../chapters/ch18-cost-architecture.md#sec-cost-one-conversation">18.6</a> |
| Second model | 3% of all returns every day; switch in 40 seconds | <a href="../chapters/ch19-reliability-and-resilience.md#sec-surviving-provider-outage">19.6</a> |
| Release path | Bundle, 5% by customer, stop at 3 points | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-releasing-assistant-version">20.6</a> |
| Knowledge index | 12 topics, 5,200 passages, difference below 1% | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-cause-of-wrong-answers">21.6</a> |
| Evidence file | 46 statements, 33 generated, 13 by people | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-evidence-file-assistant">22.6</a> |
| Model change | At least 40 cases per segment; owner signs for lost cases | <a href="../chapters/ch23-evolving-ai-systems.md#sec-changing-model">23.6</a> |
| Retention | Conversation 4 minutes on shared devices, traces 90 days (store assistant 30 days), evaluation cases 24 months | <a href="../chapters/ch07-context-architecture.md#sec-context-budget-assistant">7.6</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-privacy-rights-retention">16.5</a> |



Facts on the portfolio, the board, the tiers and the suppliers of the enterprise are in [Appendix A of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/appendices/appendix-a-worked-ai-governance-cases.md#sec_app_a) of the *Enterprise AI Governance Handbook*. Facts that describe the company outside AI come from the *Enterprise Architecture Handbook* and the *Security Architecture Handbook*.

<a id="sec_a_8"></a>

## A.8 Case Index

<a id="tbl-a-5"></a>



Table A.5: Worked examples and their failures

| Chapter | Worked example | Main result | Failure |
|:---|:---|:---|:---|
| <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a> | Scoping the store assistant | Six decisions, 60 cases | 31 facts in the prompt |
| <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a> | Requirements | Thresholds per topic | Average hid food safety |
| <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">3</a> | Patterns for three uses | No agent needed | Reader knew the expected answer |
| <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a> | Choosing models | 7.0 to 0.9 cents | Comparison in one language |
| <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a> | Data flows of two systems | 14 weeks instead of 22 | Evaluation cases in the index |
| <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a> | Retrieval for procedures | 65% to 98% | Tables without headings |
| <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a> | A context budget | 6,000 tokens | Context of the previous colleague |
| <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a> | Order and stock tools | Label in two minutes | Timeout taken for a failure |
| <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a> | Fresh-food forecast | Waste 7.8 to 6.0% | Empty shelves read as low demand |
| <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a> | A returns agent | 14 to 8 minutes | Divided refunds |
| <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">11</a> | One agent or four | 88% for 7 cents | A question became a fact |
| <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">12</a> | Memory for customers | Repeated questions 31 to 6% | Illness stored as a preference |
| <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> | Approvals | Answer in three hours | Approval in four seconds |
| <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> | An evaluation suite | 11 of 38 changes stopped | Judge preferred long answers |
| <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> | Guardrails for refunds | Limits in the payment service | Reports of danger blocked |
| <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> | Threat model of the agent | 300 attack messages withstood | Instruction in a photograph |
| <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">17</a> | Two seconds to the first word | 4.6 to 1.9 seconds | Opening hours of another store |
| <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a> | Cost of a conversation | 14 to <a href="../chapters/ch07-context-architecture.md#sec-instructions-examples">7.2</a> cents | 39 runs for one case |
| <a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a> | Surviving an outage | Switch in 40 seconds | Second tool call ignored |
| <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a> | A new version | One true point | Old version damaged by the new index |
| <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">21</a> | Cause of wrong answers | Cause found in 50 minutes the next time | 1,820 passages skipped |
| <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> | The evidence file | Answer on the second day | File of an old version |
| <a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> | Changing the model | 18 days | Three segments lost |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — AI System Artifact Schemas](appendix-b-artifact-schemas.md) →
