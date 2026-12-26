← [23. Evolving AI Systems](../chapters/ch23-evolving-ai-systems.md) · [Contents](../../README.md) · [Appendix A — Worked AI System Cases on the Reference Scenario](../appendices/appendix-a-worked-ai-system-cases.md) →

<a id="sec_conclusions"></a>

# Conclusions

AI systems architecture is the discipline of building something reliable around a component that is not. The model estimates, writes and proposes. Everything that makes this useful lies around it: a goal, sources, context, tools, limits, checks, records and people. The twenty-three chapters of this handbook describe these parts one after the other. This section draws the principles together, shows how the chapters build on one another and suggests how to begin.

<a id="B_sec_cross_cutting_principle_5e3e8f9b1a"></a>

## Cross-Cutting Principles

<div class="rc2-list-group">

1.  **Design the system and not the model.** The model will be replaced several times. Sources, cases, contracts and limits stay (Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a> and <a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a>).
2.  **Say what an error costs before asking how often it happens.** Thresholds follow from consequences, for each group and not on average (<a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">Chapter 2</a>).
3.  **Begin with the simplest candidate.** A rule, a search or last week’s value is included in every comparison. Each further stage must earn its price (<a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">Chapter 3</a>).
4.  **Trust your own cases.** Rankings and demonstrations choose candidates. Real cases decide, in the languages and on the bad days of real users (Chapters <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a> and <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>).
5.  **A fact has a home.** Knowledge lives in sources with an owner. Prompts describe behaviour, and memory holds references (Chapters <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a> and <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">12</a>).
6.  **Read what the model reads.** If an expert could not answer with this context, no model will (Chapters <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a> and <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a>).
7.  **Enforce outside the model.** What must never happen is prevented by identity, rights and code. A sentence in a prompt is a request (Chapters <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> and <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a>).
8.  **Unknown is not failed.** After a timeout, nobody knows what happened. Identifiers and a query of the status make repetition harmless (Chapters <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a> and <a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a>).
9.  **Measure the decision and not the prediction.** A better forecast that changes no order is an exercise (<a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">Chapter 9</a>).
10. **Limit the sum.** Limits per action are bypassed by dividing. Count per case, customer, day and system (Chapters 10, 15 and 18).
11. **Divide only where a measurement demands it.** Each handover between agents loses something. One agent with good tools is hard to beat (Chapter 11).
12. **Count the minutes of the person.** Supervision without time, information and authority is decoration (Chapter 13).
13. **Test the test.** Judges prefer long answers, filters block the wrong people, and gates grow old. Every instrument needs its own check (Chapters 14 and 15).
14. **Look at the weakest group and the largest case.** Averages hide a small country and the one conversation that costs 410 euros (Chapters 2, 18 and 23).
15. **Release a bundle, and know the way back.** Only what was tested together may run together (Chapter 20).
16. **Count what did not happen.** Traces show events. Missing passages, lost tasks and silent checks have to be looked for (Chapters 19 and 21).
17. **Let evidence arise from work.** Machines write the facts, people write the reasons, and both expire (Chapter 22).

</div>

<a id="B_sec_how_the_chapters_fit_to_27460e5fd1"></a>

## How the Chapters Fit Together

- **Foundations and Framing (Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>–<a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a>).** The foundations supply a language and a picture. The requirements turn a wish into thresholds. Pattern and model are then chosen by comparison. A project that is stopped here has cost weeks and not years.
- **Knowledge, Data and Integration (Chapters <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>–<a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a>).** Data receive roles and owners. Retrieval finds them, context selects them, and tools reach the systems that hold the truth. The chapter on prediction recalls that much of the value of AI is still produced by models that never write a sentence.
- **Agentic Solutions (Chapters <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>–<a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a>).** Freedom is granted in small portions. An agent receives a loop, limits and an end. Several agents need reasons, and memory needs a purpose. The last chapter of the part belongs to the people who work beside the agent.
- **Quality Attributes (Chapters <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>–<a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a>).** Evaluation makes quality visible, and the other five chapters depend on it. Safety and security set the outer limits. Performance, cost and reliability decide whether anybody will use the system for longer than a month.
- **Delivery and Operation (Chapters <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a>–<a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a>).** Releases bring changes under control. Observation explains, evidence proves, and evolution replaces one part after another. The loop then returns to the requirements, with better cases.

<a id="B_sec_the_reference_scenario__079e969d32"></a>

## The Reference Scenario as One Story

The store assistant began as the prototype of an enthusiastic developer. It answered 71% of 60 cases correctly. Then it received owners, thresholds, tables with headings, a budget for its context and a smaller model. It learned that a third of its users write in other languages. It lost its memory after four minutes, since the next question often comes from another person. At the end, it answered 9,000 questions a day in 180 stores. People there began to believe it about the things it could do, because it said what it could not.

The returns agent received a limit of 20 euros and divided 57 euros into three parts. It received approvals, and eleven employees learned to give them in four seconds. It received a filter, and the filter blocked 63 customers who wanted to report a dangerous kettle. A slip of paper in a photograph gave it instructions. During an outage, the replacement of its model promised 140 labels that nobody sent. With each of these events, a protection moved out of the model and into the place where the effect occurs. It now decides on returns for seven cents a case, and hardly anybody talks about it.

The customer assistant gave wrong opening hours on Christmas Eve, very quickly. It went round in circles for 39 runs. A new version of it looked nine points better than the old one, because it had damaged the old one. Its file described a system that no longer existed. When its model was replaced without any change on average, customers in two small countries noticed.

The forecast learned that empty shelves mean low demand. It was put right by a store manager who missed the rye bread.

> [!TIP]
>
> ### Key Takeaway
>
> In almost all of these failures, every component did exactly what it had been built to do. The error lay in an assumption between two of them, and nobody had written it down. Writing down such assumptions, and testing them, is the work of the architect.

<a href="../appendices/appendix-a-worked-ai-system-cases.md#sec_app_a">Appendix A</a> assembles the cases with the canonical facts.

<a id="B_sec_putting_the_handbook_to_13525ed02b"></a>

## Putting the Handbook to Work

The following sequence is a practical beginning for a first or a next system. Each step has a result of its own.

1.  **Collect 50 real cases.** Include the unpleasant ones. Write the right answer beside each, with the person who does the work today (Chapters <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a> and <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>).
2.  **Try the simplest solution first.** A rule, a search, a form. Measure it with the 50 cases (<a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">Chapter 3</a>).
3.  **Name an owner for each source and each effect.** Do not continue with an empty field (Chapters 1, 5 and 8).
4.  **Read 20 complete contexts.** Repair sources and search before the prompt, and the prompt before the model (Chapters <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a> and <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a>).
5.  **Place limits where the effect occurs.** Call each tool directly and try to exceed them (Chapters <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> and <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a>).
6.  **Release to a small, fixed group.** With one version number, a trace, a stop switch and a practised way back (Chapters <a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a> and <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a>).
7.  **Read cases every week.** Turn each error into a case and the most frequent cause into work (Chapters <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">21</a> and <a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a>).
8.  **Write two pages.** What the system does, how good it is, and what it does not do well (Chapter 22).

After three months, a team that has followed these steps has a system that is smaller than planned and better known than most. <a href="../appendices/appendix-b-artifact-schemas.md#sec_app_b">Appendix B</a> offers schemas for the artifacts and <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> the checklists. <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">Appendix E</a> collects the patterns, and <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> the decisions that will come up on the way.

<a id="B_sec_looking_ahead_manuscrip_1c4bf209ac"></a>

## Looking Ahead

Three developments will probably shape the next years. Models will complete longer tasks, and the examination of results will become scarcer than their production. Whoever can check cheaply will be able to delegate much. Systems will consist of many small models and a few large ones, so that the boundaries between steps will matter more and not less. And systems will meet other systems that write as politely as people and are never tired. Limits, identity and the origin of a message will then be ordinary parts of every interface.

Forecasts in this field age badly, and this one will as well. The principles of this book were chosen with that in mind. None of them depends on the ability of a certain model. Some will become easier to fulfil. An architect who has good cases, owned sources and limits outside the model can greet each new generation with curiosity and not with concern.

<a id="B_sec_a_closing_note_on_the_t_3e9854fc37"></a>

## A Closing Note on the Trilogy

This handbook is the second of three. The *Enterprise AI Governance Handbook* decides where AI belongs and on what it stands. This one designs a single system from use case to operation. The *AI Software Engineering Handbook* describes how software is built with models and with coding agents. All three use the same retailer. A limit in this book can be followed upwards to the decision of a board and downwards to a test in the code.

Good architecture is hardly visible to those who use a system. They ask a question in a cold room with gloves on, and the answer is right. When it is not, somebody notices, and it is right the next time. Behind this lie sources, cases, limits and a few people who read. That is what this book has tried to describe.

---

← [23. Evolving AI Systems](../chapters/ch23-evolving-ai-systems.md) · [Contents](../../README.md) · [Appendix A — Worked AI System Cases on the Reference Scenario](../appendices/appendix-a-worked-ai-system-cases.md) →
