# Editorial brief — *AI Systems Architecture Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 1, 2026-12-23 |
| Version | 0.1 |
| Date | 2026-12-23 |
| Repository | `handbook-ai-systems-architecture` |
| Catalog slug | `ai-systems-architecture-handbook` |
| Cross-book key | `AIS` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

The owner chose the titles of the AI trilogy and created its three repositories on 2026-12-23, and asked for
the books to be written. Merging the pull request that adds this brief and its outline approves both (Gates
1 and 2). It approves no chapter text.

## 2. Purpose

This is the second book of an AI trilogy that follows the architecture and security trilogies. Its subtitle
is *From Use Case to Operation*. Chapter 19 of the *Solutions Architecture Handbook* gives AI one chapter:
patterns, knowledge, model choice, evaluation, economics and agents. That is enough to recognize an AI
solution, not to design one end to end. This book designs it: how to frame the problem, choose the pattern
and the model, build the knowledge and the agents, meet the quality attributes and run the system.

The *Enterprise AI Governance Handbook* (key `AIG`) decides which systems are worth building and under which
rules. The *AI Software Engineering Handbook* (key `AIE`) writes the code of each component. This book stays
at the level of one system: its parts, their relations and its qualities.

The trilogy has one book per level: enterprise, solution and software. This one works at the solution level,
beside the *Solutions Architecture Handbook*. The level orders the trilogy; it is not part of the title.

## 3. Reader and reader promise

**Primary readers:**

- solution architects who design systems with AI in them;
- AI and machine learning engineers who own a system end to end;
- technical leads and platform teams for AI;
- product managers who define AI features;
- security, risk and operations staff who review or run AI systems.

Readers know the basics of software delivery and have used an AI assistant. No machine learning background,
vendor, cloud provider or industry is assumed.

**After reading, the reader can:**

1. turn a use case into measurable requirements for a probabilistic system;
2. choose the simplest sufficient pattern and a model compared on own data;
3. design retrieval, context, tools and predictive components;
4. design agents with bounded authority, memory and human oversight;
5. design for evaluation, safety, security, latency, cost and reliability;
6. release, observe, document, evolve and retire an AI system.

**Reader promise.** *This book teaches how to design an AI system that works, can be measured and is worth
its cost.*

## 4. Scope

**In scope:**

- Foundations and Framing: AI Systems Architecture Foundations, Framing the Problem and Requirements,
  Solution Patterns and Selection, Model Selection and Sourcing;
- Knowledge, Data and Integration: Data Architecture for AI Systems, Retrieval and Knowledge Architecture,
  Context Architecture, Integration and Tool Architecture, Predictive ML Solutions;
- Agentic Solutions: Agent Architecture Patterns, Multi-Agent Systems and Protocols, Memory and State
  Architecture, Human-AI Interaction Design;
- Quality Attributes: Evaluation Architecture, Safety and Guardrail Architecture, Security and Privacy by
  Design, Performance, Latency and Capacity, Cost Architecture, Reliability and Resilience;
- Delivery and Operation: Deployment and Release Architecture, Observability and Production Evaluation,
  System Governance and Evidence, Evolving AI Systems.

**Out of scope** (linked where another book covers it):

- AI strategy, portfolio, regulation and enterprise platforms — *Enterprise AI Governance Handbook*;
- component code, prompt engineering in the repository and coding agents — *AI Software Engineering
  Handbook*;
- AI threats and controls in depth — *Security Architecture Handbook*, Chapter 20;
- model research, training foundation models and machine learning theory.

## 5. Editorial stance

- **Vendor-neutral.** Products, models and providers appear only as labelled examples.
- **Durable first.** Each chapter teaches the decision before the current technique, and dates every fact
  that will age: standards, regulation, protocols and study results.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision trade-off.
- **Deeper, not repeated.** A topic that a published book covers is treated here in more depth and linked.
  Back-links from the published books arrive in their next review edition.
- **Evidence over assertion.** No invented sources, measurements or validation claims. Where studies
  disagree, the book says so and gives the limits of each.
- **Readable.** Sentences of 25 words at most and chapters of similar length.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices A–H and references. The full outline is in
[`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Foundations and Framing | 1–4 | What should be built, with which pattern and which model? |
| II — Knowledge, Data and Integration | 5–9 | What does the system know, and what can it reach? |
| III — Agentic Solutions | 10–13 | How much may the system decide and do on its own? |
| IV — Quality Attributes | 14–19 | Is it good enough, safe enough, fast enough and worth its cost? |
| V — Delivery and Operation | 20–23 | How does it reach production, stay healthy and leave? |

The first edition is planned to the level of the six published books, measured on their `main` branches
on 2026-12-23.

| Measure | Range of the six books | Target for this book |
| --- | --- | --- |
| Words | 167,644 to 207,369 | 170,000 or more |
| Words per chapter | 5,500 to 14,000 | 6,500 to 8,000 |
| Figures | 122 to 147 | 125 or more |
| Tables | 175 to 307 | 190 or more, at most five columns |
| Callouts | 299 to 371 | 300 or more |
| References | 111 to 205 | 160 or more |

Each chapter has five content sections of four to five units, a worked example, a chapter review and
further reading. Every unit follows *Definition · Purpose · What it includes · Why it is needed*. Every
section closes with an *Example* on the reference scenario, a *Common Pitfall* and a *Decision &
Trade-off*. Every section has at least one figure from the first draft.

## 7. Reference scenario

The fictitious **mid-size omnichannel retailer** of the other two trilogies, unnamed in the books: about
150 applications, 180 stores, a web storefront and marketplaces. The AI facts already published are
inherited. EA 22.2 records 47 AI systems, 19 of them inside purchased products and 9 employee tools used
without approval; of 31 proposed use cases, 12 were funded and 6 were stopped. The knowledge assistant of
SA 19.9 and the order-support assistant of SW 25.6 are the same systems here. New facts are fixed in a
canonical table in Appendix A.

## 8. Sources

The trilogy starts from a catalogue of 246 references, with at least three for every chapter; they are
listed per chapter in [`outline.md`](outline.md). Each source is opened before it is cited, its edition is
checked, and one that cannot be confirmed is dropped. Standards behind a paywall are cited by number and
public abstract, never paraphrased as if they had been read. Quotations and figures need a rights check.

## 9. Owner decisions

| Date | Decision | Evidence |
| --- | --- | --- |
| 2026-12-23 | Titles of the three AI books; the enterprise, solution and software level is a label, not part of a title | Owner's answer on the decision card in the project thread |
| 2026-12-23 | Public repositories, created by the owner; writing starts | Owner's messages in the project thread |
| 2026-12-23 | The brief and outline are approved; every chapter pull request of the three AI books merges once its checks are green. Releases and the catalog need a separate decision | Owner's answer on the decision card in the project thread |
