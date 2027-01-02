← [Document Control](document-control.md) · [Contents](../../README.md) · [The AI Systems Architect Role](ai-systems-architect-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for the design of one AI system. It begins with the first sentence of a use case and ends on the day on which the system is switched off. It covers the decisions that lie around the model: which pattern is sufficient, which knowledge the model sees, which tools it may use and who checks what it does. It is written to be consulted while drawing a design, preparing a review or searching for the cause of a wrong answer. It does not need to be read from cover to cover.

A first version of an AI system is astonishingly easy to build. A prompt, a few documents and an afternoon are enough for a demonstration that convinces a management meeting. The distance between this afternoon and a system on which 7,200 employees rely is the subject of this book. It does not consist mainly of better models. It consists of cases, sources, limits, records and people, put together so that errors are rare, visible and reversible.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help an architect who is responsible for an AI system:

<div class="rc2-list-group">

1.  Turn a use case into a goal, requirements and acceptance criteria that a probabilistic system can fulfil or fail.
2.  Choose the simplest sufficient pattern and the smallest sufficient model, with evidence from your own cases.
3.  Design data, retrieval, context and tools so that the model sees what it needs and nothing else.
4.  Give agents a bounded authority, with memory, supervision and cooperation that people can follow.
5.  Achieve quality, safety, security, speed, cost and reliability by design and not by appeal to the model.
6.  Release, observe, prove, improve and retire the system without losing control of its versions.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Foundations and views of AI systems, requirements and acceptance criteria. Solution patterns, model selection, hosting and tuning. Data architecture, retrieval, context and tools. Predictive machine learning, alone and together with generative models. Agents, multi-agent systems, memory and interaction with people. Evaluation, guardrails, security and privacy by design. Performance, cost and reliability. Release, observability, evidence, model changes and retirement.

**Out of scope.** The funding of a use and the governance of all uses together, which the *Enterprise AI Governance Handbook* covers. The writing of the software, its prompts and its tests in detail, and the work with coding agents, which the *AI Software Engineering Handbook* covers. The protection of an enterprise as a whole ([Chapter 20 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security)) and the response to security incidents that involve AI ([Chapter 21 of the *Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-detection-response-ai)). The training of large models from the beginning, the mathematics of machine learning, product-specific configuration, and legal advice.

<a id="B_sec_ai_systems_architecture_68f385c639"></a>

## AI Systems Architecture and the Three Trilogies

This handbook is the second book of the third trilogy. The architecture trilogy decides what an organization builds, at the level of the enterprise, the solution and the system. The security trilogy protects what was built. The AI trilogy follows the same descent for systems whose behaviour is learned and not written.

The starting point of this book is one chapter of the *Solutions Architecture Handbook*. [Chapter 19](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_ch_19) explains what a solutions architect must know about AI. This book needs twenty-three chapters, because every familiar concern changes when one component gives estimates instead of results. This applies to requirements, data, interfaces, testing and operation alike.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the AI trilogy

|  | Enterprise AI governance | AI systems architecture (this book) | AI software engineering |
|:---|:---|:---|:---|
| Question | Where should AI be used, under which rules and on which foundations? | How is one AI system designed so that it is useful and safe? | How is software built with models and with coding agents? |
| Time horizon | Quarters to years | Weeks to months | Hours to iterations |
| Typical artifacts | Strategy, portfolio, inventory, assessments, board report | Architecture description, evaluation plan, threat model, release bundle | Code, prompts, tests, evaluation suites, agent instructions |
| Primary readers | Enterprise architects, executives, risk and audit | Solutions and AI architects, product owners | Engineers, team leads, platform teams |



The books meet at seams. The first book supplies the approved use, its tier and the shared platform. This book returns evidence, costs and incidents. The third book receives contracts, cases and limits, and turns them into code. Where a topic belongs to another book, this one states what the design needs from it and names the book that continues. A cross-reference never replaces an explanation.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are solutions architects and those who carry the responsibility for an AI system under another title. Product owners use the book to set goals and thresholds. Data and machine learning engineers use it to see their part in the whole. Security, privacy and operations specialists find the chapters in which their work meets the design.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| AI systems architect | The whole system and its decisions | The AI Systems Architect Role; Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>–<a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">3</a> |
| Solutions architect | What changes compared with other systems | Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">3</a>, <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a> and <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> |
| Product owner | Goals, thresholds, interaction, benefit | Chapters <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a>, <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a>, <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> and <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a> |
| Data or knowledge engineer | Data, retrieval, context | Chapters <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>–<a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a> and <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a> |
| Agent developer | Control loop, tools, memory, limits | Chapters <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a> and <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>–<a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> |
| Security or privacy specialist | Threats, identity, retention | Chapters <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">12</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> and <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| Platform or operations engineer | Capacity, reliability, release, traces | Chapters <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">17</a>–<a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">21</a> |
| Data scientist | Prediction in a business process | Chapters <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a> and <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> |
| Auditor or risk specialist | Evidence and its origin | Chapters <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> and <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a>; <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |
| Enterprise architect | What a system needs from the platform | Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a>, <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a> and <a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> |



Readers should know the basics of solutions architecture: quality attributes, interfaces, integration and operation. The *Solutions Architecture Handbook* explains them. Knowledge of machine learning is helpful and not required. No industry, cloud provider, framework or model supplier is assumed. Special terms are explained where they first appear and listed in the glossary (Appendix H).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Foundations and Framing | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>–<a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a> | What is to be built, and which pattern and model are sufficient? |
| II — Knowledge, Data and Integration | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>–<a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a> | What does the system know, and what can it reach? |
| III — Agentic Solutions | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>–<a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> | What may it do on its own, and how do people stay in control? |
| IV — Quality Attributes | <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>–<a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a> | How good, safe, fast, affordable and reliable is it? |
| V — Delivery and Operation | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a>–<a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> | How does it reach production, stay healthy and leave? |



- **The AI Systems Architect Role** describes how the role works and with whom.
- **Part I (Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>–<a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a>)** covers foundations, requirements, solution patterns, and the selection of models.
- **Part II (Chapters <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>–<a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a>)** covers data architecture, retrieval, context, tools and integration, and solutions with predictive machine learning.
- **Part III (Chapters <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>–<a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a>)** covers agents, multi-agent systems, memory and state, and the interaction between people and AI.
- **Part IV (Chapters <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>–<a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a>)** covers evaluation, guardrails, security and privacy. It then covers performance, cost and reliability.
- **Part V (Chapters <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a>–<a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a>)** covers release, observability, evidence and evolution.
- **Conclusions** draw the principles together. **Appendices <a href="../appendices/appendix-a-worked-ai-system-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a>** provide the worked cases with the canonical facts, artifact schemas, reference models and a review checklist. **Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a>** provide patterns and anti-patterns, a decision catalog, the standards and regulations cited, the glossary and the answers to the review questions. **References** list the sources.

Every chapter follows the same anatomy. It opens with when to use it and a key takeaway. Its sections are made of units that say what a concept is, what it is for, what it includes and why it is needed. Each section adds an example, a common pitfall and a decision table. A worked example with a failure, a review checklist, a chapter review and further reading close the chapter.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows follow the reading sequence of the handbook.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Draw the first picture of an AI system | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">Chapter 1</a> |
| Say when the system is good enough | Chapters <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a> and <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> |
| Decide between a rule, a prompt, retrieval, tuning and an agent | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">Chapter 3</a> |
| Choose a model or replace one | Chapters <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a> and <a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> |
| Clarify where the data come from and who owns them | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">Chapter 5</a> |
| Find out why the right document is not found | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a> |
| Shorten a prompt that has grown for a year | Chapters <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a> and <a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> |
| Let a model use an existing system | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">Chapter 8</a> |
| Use a forecast or a classification in a process | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">Chapter 9</a> |
| Build an agent that may spend money | Chapters <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>, <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> and <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> |
| Decide whether several agents are justified | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">Chapter 11</a> |
| Remember something about a customer | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">Chapter 12</a> |
| Design approvals that do not become a habit | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a> |
| Test guardrails or contain prompt injection | Chapters <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> and <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| Make the system faster or cheaper | Chapters <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">17</a> and <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a> |
| Survive the outage of a model provider | <a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">Chapter 19</a> |
| Release a new version without a surprise | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">Chapter 20</a> |
| Find the cause of wrong answers | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">Chapter 21</a> |
| Answer an auditor or an authority | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">Chapter 22</a> |
| Switch a system off | <a href="../chapters/ch23-evolving-ai-systems.md#sec-retiring-ai-system">Section 23.4</a> |
| Review a design against a checklist | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |
| Check your answers to the review questions | <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**System and model.** A model is one component. A system is everything that is necessary for a result: sources, instructions, tools, checks, interfaces and people. When this book speaks of the quality of an assistant, it means the system.

**Numbers.** All targets and figures of the reference scenario are illustrative. They show how to reason and must be calibrated to each system. Figures from research are cited with their source and, where it matters, with their limits.

**Law and standards.** Laws are cited to show their consequences for a design, in the version in force or published in December 2026. Dates that lie in the future are marked as such. Readers should confirm current duties with their legal function.

**Products.** Frameworks, protocols and products are named as labelled examples. The handbook endorses no supplier and names no model of a supplier in its recommendations.

**Cross-references.** References such as “<a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-embeddings-indexes">Section 6.2</a>” point within this handbook. References to the books of the other trilogies name the book and link to the exact section in its published edition. References to the sibling AI books name the book and the topic it continues.

**Sources.** Each chapter lists its further reading. The References bring all sources together.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All handbooks of the three trilogies use the same organization. It is a fictitious, mid-size omnichannel retailer, described in the *Enterprise Architecture Handbook*. Its assumptions are fixed:

- The retailer sells through about 220 stores (180 own and 40 from an acquired chain) and has about 7,200 employees. It also sells through a web shop, a mobile app and a marketplace. It works in nine countries and supplies 62 franchise stores.
- It operates in the European Union, so the <span data-source="eu-regulation-2024-1689">AI Act</span>, data protection law and the rights of employee representatives apply.
- Its enterprise AI practice is described in the *Enterprise AI Governance Handbook*. Uses have been funded, tiers assigned and a shared platform with a gateway and an evaluation service exists or is being built.
- Four systems accompany the reader. A store assistant answers questions on internal rules. A customer assistant informs about orders and products. A returns agent decides on returns within limits. A forecast proposes the orders of fresh food.

Each chapter develops one of these systems, or a smaller one, and shows at least one failure. The failures are not decoration. Most of the rules in this book were derived from one. <a href="../appendices/appendix-a-worked-ai-system-cases.md#sec_app_a">Appendix A</a> assembles the examples into cases and lists the canonical facts of the scenario.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The AI Systems Architect Role](ai-systems-architect-role.md) →
