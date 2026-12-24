# Outline — *AI Systems Architecture Handbook*

| Field | Value |
| --- | --- |
| Status | **Approved** — Gate 2, 2026-12-23 |
| Version | 0.1 |
| Date | 2026-12-23 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.2.0` |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway*. It ends with a *Worked Example*, a
*Chapter Review* (key takeaways and review questions) and *Further Reading*; the last two are not repeated
below. EA, SA and SW are the *Enterprise*, *Solutions* and *Software Architecture Handbooks*; SEC, SSD and
DIR the *Security Architecture*, *Secure Software Delivery* and *Detection and Incident Response Handbooks*;
AIG, AIS and AIE the three AI books. A ⚠ marks a topic with a counterpart in a published book: this book
treats it in more depth and links to it.

The sources are the starting catalogue of the trilogy. Each one is opened and checked before a chapter cites
it, and a source that cannot be confirmed is dropped.

## Front matter

- **Document Control**
- **Introduction**: purpose, scope, the three trilogies, audience, how to use this handbook, conventions, reference scenario
- **The AI Systems Architect Role**: responsibilities, work with other roles, competencies and career paths, anti-patterns

## Part I — Foundations and Framing

*What should be built, with which pattern and which model?*

### Chapter 1 — AI Systems Architecture Foundations ⚠ SA 19.1

1.1 What an AI System Is Made Of · 1.2 How Probabilistic Components Change Design · 1.3 Quality Attributes
of AI Systems · 1.4 The AI System Lifecycle · 1.5 Views and Documentation · 1.6 Worked Example — Scoping the
Store Knowledge Assistant

**Sources:** Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O'Reilly, 2025;
Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025; Bass, L., Lu, Q.,
Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*. Addison-Wesley, 2025;
Bass, L., Clements, P. and Kazman, R. *Software Architecture in Practice*, 4th ed. Addison-Wesley, 2021;
Yan, E. et al. *What We Learned from a Year of Building with LLMs*. O'Reilly, 2024; AWS, *Well-Architected
Framework: Generative AI Lens*, 2025; Google Cloud, *Well-Architected Framework: AI and ML perspective*;
Microsoft, *Azure Well-Architected Framework: AI workloads*, Microsoft Learn; ISO/IEC 5338:2023, *AI system
life cycle processes*.

### Chapter 2 — Framing the Problem and Requirements ⚠ SA 1, SA 19.1

2.1 From Use Case to System Goal · 2.2 Task, Users and Error Costs · 2.3 Functional and Quality Requirements
· 2.4 Acceptance Criteria for Probabilistic Behaviour · 2.5 Constraints, Data and Feasibility · 2.6 Worked
Example — Requirements for the Knowledge Assistant

**Sources:** Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O'Reilly, 2025;
Huyen, C. *Designing Machine Learning Systems*. O'Reilly, 2022; Kästner, C. *Machine Learning in Production:
From Models to Products*. MIT Press, 2025; Bass, L., Clements, P. and Kazman, R. *Software Architecture in
Practice*, 4th ed. Addison-Wesley, 2021; ISO/IEC 25059:2023, *Quality model for AI systems*.

### Chapter 3 — Solution Patterns and Selection ⚠ SA 3, SA 19.2

3.1 A Catalogue of AI Solution Patterns · 3.2 Rules, Classical Models and Generative Models · 3.3 Prompting,
Retrieval, Tuning and Agents · 3.4 Composing Patterns · 3.5 Choosing the Simplest Sufficient Pattern · 3.6
Worked Example — Selecting Patterns for Three Use Cases

**Sources:** Lakshmanan, V. and Hapke, H. *Generative AI Design Patterns*. O'Reilly, 2025; Lakshmanan, V.,
Robinson, S. and Munn, M. *Machine Learning Design Patterns*. O'Reilly, 2020; Yan, E. et al. *What We
Learned from a Year of Building with LLMs*. O'Reilly, 2024; Anthropic, "Building Effective Agents", 2024;
Lewis, P. et al. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks". NeurIPS, 2020.

### Chapter 4 — Model Selection and Sourcing ⚠ SA 19.4

4.1 Model Families and Modalities · 4.2 Selection Criteria and Trade-offs · 4.3 Comparing Models on Your Own
Data · 4.4 Hosted, Self-Hosted and Edge Models · 4.5 Fine-Tuning and Distillation · 4.6 Worked Example —
Choosing Models for the Assistant

**Sources:** Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O'Reilly, 2025;
Alammar, J. and Grootendorst, M. *Hands-On Large Language Models*. O'Reilly, 2024; Vaswani, A. et al.
"Attention Is All You Need". NeurIPS, 2017; Hu, E. et al. "LoRA: Low-Rank Adaptation of Large Language
Models". ICLR, 2022; Liang, P. et al. "Holistic Evaluation of Language Models". 2022.

## Part II — Knowledge, Data and Integration

*What does the system know, and what can it reach?*

### Chapter 5 — Data Architecture for AI Systems ⚠ SA 9, SA 19.3

5.1 Data Sources and Ownership · 5.2 Pipelines for Training, Retrieval and Evaluation · 5.3 Feature and
Embedding Stores · 5.4 Data Quality, Lineage and Versioning · 5.5 Feedback Data · 5.6 Worked Example — The
Data Flows of Two AI Systems

**Sources:** Huyen, C. *Designing Machine Learning Systems*. O'Reilly, 2022; Tranquillin, M., Lakshmanan, V.
and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O'Reilly, 2024; Kleppmann, M. *Designing
Data-Intensive Applications*. O'Reilly; ISO/IEC 5259 series (2024), *Data quality for analytics and machine
learning*; Sambasivan, N. et al. "Everyone Wants to Do the Model Work, Not the Data Work: Data Cascades in
High-Stakes AI". CHI, 2021.

### Chapter 6 — Retrieval and Knowledge Architecture ⚠ SA 19.3

6.1 Ingestion and Chunking · 6.2 Embeddings and Indexes · 6.3 Hybrid Search and Reranking · 6.4 Graphs and
Structured Knowledge · 6.5 Permissions, Freshness and Citations · 6.6 Worked Example — Retrieval for Store
Procedures

**Sources:** Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O'Reilly, 2025;
Lakshmanan, V. and Hapke, H. *Generative AI Design Patterns*. O'Reilly, 2025; Alammar, J. and Grootendorst,
M. *Hands-On Large Language Models*. O'Reilly, 2024; Lewis, P. et al. "Retrieval-Augmented Generation for
Knowledge-Intensive NLP Tasks". NeurIPS, 2020; Karpukhin, V. et al. "Dense Passage Retrieval for Open-Domain
Question Answering". EMNLP, 2020; Edge, D. et al. "From Local to Global: A Graph RAG Approach to
Query-Focused Summarization". 2024; Thakur, N. et al. "BEIR: A Heterogeneous Benchmark for Zero-shot
Evaluation of Information Retrieval Models". NeurIPS, 2021.

### Chapter 7 — Context Architecture ⚠ SA 19.3

7.1 The Context Window as a Budget · 7.2 Instructions, Examples and Templates · 7.3 Selecting and Ordering
Context · 7.4 Compaction and Long Tasks · 7.5 Context Quality and Failure Modes · 7.6 Worked Example — A
Context Budget for the Assistant

**Sources:** Berryman, J. and Ziegler, A. *Prompt Engineering for LLMs*. O'Reilly, 2025; Anthropic,
"Effective Context Engineering for AI Agents", 2025; Liu, N. et al. "Lost in the Middle: How Language Models
Use Long Contexts". TACL, 2024; Packer, C. et al. "MemGPT: Towards LLMs as Operating Systems". 2023.

### Chapter 8 — Integration and Tool Architecture ⚠ SA 10, SA 19.8

8.1 Tools as System Interfaces · 8.2 The Model Context Protocol · 8.3 Gateways and Tool Registries · 8.4
Reaching Systems of Record · 8.5 Events, Asynchrony and Idempotency · 8.6 Worked Example — Connecting Order
and Stock Systems

**Sources:** Hohpe, G. and Woolf, B. *Enterprise Integration Patterns*. Addison-Wesley, 2003; Anthropic,
"Writing Effective Tools for Agents", 2025; Agentic AI Foundation, *Model Context Protocol specification*,
version 2026-07-28.

### Chapter 9 — Predictive ML Solutions ⚠ SA 19.2

9.1 Forecasting Architecture · 9.2 Recommendation and Ranking · 9.3 Classification and Anomaly Detection ·
9.4 Batch, Online and Streaming Inference · 9.5 Combining Predictive and Generative Models · 9.6 Worked
Example — Demand Forecasting for Fresh Food

**Sources:** Huyen, C. *Designing Machine Learning Systems*. O'Reilly, 2022; Lakshmanan, V., Robinson, S.
and Munn, M. *Machine Learning Design Patterns*. O'Reilly, 2020; Tranquillin, M., Lakshmanan, V. and
Tekiner, F. *Architecting Data and Machine Learning Platforms*. O'Reilly, 2024; Hyndman, R. and
Athanasopoulos, G. *Forecasting: Principles and Practice*, 3rd ed. OTexts, 2021; Covington, P., Adams, J.
and Sargin, E. "Deep Neural Networks for YouTube Recommendations". RecSys, 2016; Makridakis, S. et al. "M5
Accuracy Competition: Results, Findings, and Conclusions". International Journal of Forecasting, 2022.

## Part III — Agentic Solutions

*How much may the system decide and do on its own?*

### Chapter 10 — Agent Architecture Patterns ⚠ SA 19.8

10.1 Workflows and Agents · 10.2 The Agent Control Loop · 10.3 Planning and Decomposition · 10.4 Autonomy
Levels and Bounded Authority · 10.5 When Not to Use an Agent · 10.6 Worked Example — A Returns Agent with
Refund Limits

**Sources:** Lakshmanan, V. and Hapke, H. *Generative AI Design Patterns*. O'Reilly, 2025; Albada, M.
*Building Applications with AI Agents*. O'Reilly, 2025; Anthropic, "Building Effective Agents", 2024; OWASP
GenAI Security Project, *Top 10 for Agentic Applications for 2026*; IMDA, *Model AI Governance Framework for
Agentic AI*, 2026; Yao, S. et al. "ReAct: Synergizing Reasoning and Acting in Language Models". ICLR, 2023;
Kwa, T. et al. "Measuring AI Ability to Complete Long Tasks". METR, 2025.

### Chapter 11 — Multi-Agent Systems and Protocols ⚠ SA 19.8

11.1 Reasons to Use Several Agents · 11.2 Orchestration Topologies · 11.3 Agent-to-Agent Communication ·
11.4 Shared State and Coordination · 11.5 Failure Modes of Multi-Agent Systems · 11.6 Worked Example — One
Agent or Four for Supplier Queries

**Sources:** Albada, M. *Building Applications with AI Agents*. O'Reilly, 2025; Anthropic, "How We Built Our
Multi-Agent Research System", 2025; Agentic AI Foundation, *Model Context Protocol specification*, version
2026-07-28; Agentic AI Foundation, *Agent2Agent (A2A) Protocol*; Wu, Q. et al. "AutoGen: Enabling Next-Gen
LLM Applications via Multi-Agent Conversation". 2023; Cemri, M. et al. "Why Do Multi-Agent LLM Systems
Fail?". 2025.

### Chapter 12 — Memory and State Architecture ⚠ SA 19.8

12.1 Kinds of Memory · 12.2 Session and Task State · 12.3 Long-Term Memory Stores · 12.4 Writing, Recalling
and Forgetting · 12.5 Privacy and Poisoning of Memory · 12.6 Worked Example — Memory for the Customer
Assistant

**Sources:** Albada, M. *Building Applications with AI Agents*. O'Reilly, 2025; Kleppmann, M. *Designing
Data-Intensive Applications*. O'Reilly; Anthropic, "Effective Context Engineering for AI Agents", 2025;
Park, J. S. et al. "Generative Agents: Interactive Simulacra of Human Behavior". UIST, 2023; Packer, C. et
al. "MemGPT: Towards LLMs as Operating Systems". 2023.

### Chapter 13 — Human-AI Interaction Design ⚠ SA 19.5, SA 19.8

13.1 Interaction Patterns · 13.2 Calibrating Trust · 13.3 Oversight and Approval Points · 13.4 Handover
Between People and Systems · 13.5 Disclosure and Accessibility · 13.6 Worked Example — Approvals for the
Returns Agent

**Sources:** Regulation (EU) 2024/1689 (AI Act), Articles 10 to 15 and Annex IV; IMDA, *Model AI Governance
Framework for Agentic AI*, 2026; Amershi, S. et al. "Guidelines for Human-AI Interaction". CHI, 2019;
Bainbridge, L. "Ironies of Automation". Automatica, 1983; Parasuraman, R. and Riley, V. "Humans and
Automation: Use, Misuse, Disuse, Abuse". Human Factors, 1997; Google PAIR, *People + AI Guidebook*.

## Part IV — Quality Attributes

*Is it good enough, safe enough, fast enough and worth its cost?*

### Chapter 14 — Evaluation Architecture ⚠ SA 16, SA 19.6

14.1 What to Evaluate and When · 14.2 Reference Datasets · 14.3 Metrics and Automated Judges · 14.4 Human
Evaluation · 14.5 Quality Gates and Regression Control · 14.6 Worked Example — An Evaluation Suite for the
Assistant

**Sources:** Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O'Reilly, 2025; Yan,
E. et al. *What We Learned from a Year of Building with LLMs*. O'Reilly, 2024; OWASP, *AI Testing Guide*;
ISO/IEC 25059:2023, *Quality model for AI systems*; ISO/IEC TS 4213:2022, *Assessment of machine learning
classification performance*; Liang, P. et al. "Holistic Evaluation of Language Models". 2022; Thakur, N. et
al. "BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models". NeurIPS,
2021; Zheng, L. et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena". NeurIPS, 2023; Es, S. et
al. "RAGAS: Automated Evaluation of Retrieval Augmented Generation". 2023; Ribeiro, M. T. et al. "Beyond
Accuracy: Behavioral Testing of NLP Models with CheckList". ACL, 2020; Shankar, S. et al. "Who Validates the
Validators?". UIST, 2024; Breck, E. et al. "The ML Test Score: A Rubric for ML Production Readiness". IEEE
Big Data, 2017.

### Chapter 15 — Safety and Guardrail Architecture ⚠ SA 19.5, SEC 20.3

15.1 Harms and Safety Requirements · 15.2 Input and Output Guardrails · 15.3 Action Guardrails · 15.4 Safe
Degradation and Kill Switches · 15.5 Testing Guardrails · 15.6 Worked Example — Guardrails for Refunds

**Sources:** Lakshmanan, V. and Hapke, H. *Generative AI Design Patterns*. O'Reilly, 2025; OWASP GenAI
Security Project, *Top 10 for LLM Applications*, 2026 edition; NIST, *Generative AI Profile*, NIST AI 600-1,
2024; Beurer-Kellner, L. et al. "Design Patterns for Securing LLM Agents against Prompt Injections". 2025;
Debenedetti, E. et al. "Defeating Prompt Injections by Design". 2025.

### Chapter 16 — Security and Privacy by Design ⚠ SA 13, SEC 20, SEC 9.5

16.1 Threats to AI Systems · 16.2 Containing Prompt Injection · 16.3 Agent Identity and Delegated Access ·
16.4 Protecting Data in Prompts, Indexes and Logs · 16.5 Privacy Rights and Retention · 16.6 Worked Example
— Threat-Modelling the Returns Agent

**Sources:** OWASP GenAI Security Project, *Top 10 for LLM Applications*, 2026 edition; OWASP GenAI Security
Project, *Top 10 for Agentic Applications for 2026*; OWASP, *AI Testing Guide*; OWASP, *AI Exchange*; MITRE,
*ATLAS*; Vassilev, A. et al., *Adversarial Machine Learning: A Taxonomy and Terminology*, NIST AI 100-2
E2025; ETSI EN 304 223 V2.1.1, *Baseline Cyber Security Requirements for AI Models and Systems*, 2025;
Greshake, K. et al. "Not What You've Signed Up For: Indirect Prompt Injection". AISec, 2023; Beurer-Kellner,
L. et al. "Design Patterns for Securing LLM Agents against Prompt Injections". 2025; Debenedetti, E. et al.
"Defeating Prompt Injections by Design". 2025.

### Chapter 17 — Performance, Latency and Capacity ⚠ SA 12, SA 19.4

17.1 Latency Budgets for AI Systems · 17.2 Streaming, Caching and Batching · 17.3 Routing and Model Cascades
· 17.4 Capacity, Quotas and Rate Limits · 17.5 Serving Your Own Models · 17.6 Worked Example — Meeting a
Two-Second First Response

**Sources:** Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O'Reilly, 2025; Bass,
L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*.
Addison-Wesley, 2025; AWS, *Well-Architected Framework: Generative AI Lens*, 2025; Microsoft, *Azure
Well-Architected Framework: AI workloads*, Microsoft Learn; Chen, L., Zaharia, M. and Zou, J. "FrugalGPT".
2023.

### Chapter 18 — Cost Architecture ⚠ SA 18, SA 19.7

18.1 What Drives Cost · 18.2 Unit Economics per Task · 18.3 Design Levers for Cost · 18.4 Budgets, Limits
and Alerts · 18.5 Cost of Agents · 18.6 Worked Example — The Cost of One Conversation

**Sources:** Storment, J. and Fuller, M. *Cloud FinOps*. O'Reilly; AWS, *Well-Architected Framework:
Generative AI Lens*, 2025; Google Cloud, *The Unit Economics of Agentic AI*, 2026; FinOps Foundation,
*FinOps for AI* working group papers; Chen, L., Zaharia, M. and Zou, J. "FrugalGPT". 2023.

### Chapter 19 — Reliability and Resilience ⚠ SA 14, SA 19.6

19.1 Failure Modes of AI Systems · 19.2 Provider Failure and Fallback · 19.3 Drift and Silent Degradation ·
19.4 Service Levels for Probabilistic Systems · 19.5 Recovery of Long-Running Tasks · 19.6 Worked Example —
Surviving a Provider Outage

**Sources:** Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025; Bass,
L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*.
Addison-Wesley, 2025; Nygard, M. *Release It!*, 2nd ed. Pragmatic Bookshelf, 2018; Beyer, B. et al. *Site
Reliability Engineering*. O'Reilly, 2016; AWS, *Well-Architected Framework: Generative AI Lens*, 2025;
Google Cloud, *Well-Architected Framework: AI and ML perspective*; Sculley, D. et al. "Hidden Technical Debt
in Machine Learning Systems". NeurIPS, 2015; Gama, J. et al. "A Survey on Concept Drift Adaptation". ACM
Computing Surveys, 2014.

## Part V — Delivery and Operation

*How does it reach production, stay healthy and leave?*

### Chapter 20 — Deployment and Release Architecture ⚠ SA 15, SA 19.6

20.1 Environments for AI Systems · 20.2 Versioning Models, Prompts and Data · 20.3 Pipelines and Promotion ·
20.4 Shadow, Canary and Staged Release · 20.5 Rollback · 20.6 Worked Example — Releasing a New Assistant
Version

**Sources:** Huyen, C. *Designing Machine Learning Systems*. O'Reilly, 2022; Bass, L., Lu, Q., Weber, I. and
Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*. Addison-Wesley, 2025; Google Cloud,
*Well-Architected Framework: AI and ML perspective*; ETSI EN 304 223 V2.1.1, *Baseline Cyber Security
Requirements for AI Models and Systems*, 2025; ISO/IEC 5338:2023, *AI system life cycle processes*; Breck,
E. et al. "The ML Test Score: A Rubric for ML Production Readiness". IEEE Big Data, 2017; Kreuzberger, D.,
Kühl, N. and Hirschl, S. "Machine Learning Operations (MLOps): Overview, Definition, and Architecture". IEEE
Access, 2023; Shankar, S. et al. "Operationalizing Machine Learning: An Interview Study". 2022.

### Chapter 21 — Observability and Production Evaluation ⚠ SA 14, DIR 21

21.1 Traces for AI Systems · 21.2 Telemetry Standards · 21.3 Online Evaluation and Feedback · 21.4
Dashboards, Alerts and Triage · 21.5 Incidents and Learning · 21.6 Worked Example — Finding the Cause of
Wrong Answers

**Sources:** Beyer, B. et al. *Site Reliability Engineering*. O'Reilly, 2016; Majors, C., Fong-Jones, L. and
Miranda, G. *Observability Engineering*. O'Reilly, 2022; OpenTelemetry, *Semantic Conventions for Generative
AI* (Development status); Shankar, S. et al. "Who Validates the Validators?". UIST, 2024; Shankar, S. et al.
"Operationalizing Machine Learning: An Interview Study". 2022.

### Chapter 22 — System Governance and Evidence ⚠ SA 4, SA 5, SEC 20.4

22.1 Technical Documentation · 22.2 Model and System Cards · 22.3 Logs and Record-Keeping · 22.4
Requirements for High-Risk Systems · 22.5 Handing Over Evidence · 22.6 Worked Example — The Evidence File of
the Assistant

**Sources:** Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025; NIST,
*Generative AI Profile*, NIST AI 600-1, 2024; NIST, *SI RMF 2.0*, SP 2400-101, initial public draft,
December 2026; EN 18286:2026, *Artificial intelligence: Quality management system*; Regulation (EU)
2024/1689 (AI Act), Articles 10 to 15 and Annex IV; Mitchell, M. et al. "Model Cards for Model Reporting".
FAT*, 2019.

### Chapter 23 — Evolving AI Systems ⚠ SA 18

23.1 Replacing a Model · 23.2 Technical Debt in AI Systems · 23.3 Continuous Improvement Loops · 23.4
Retiring an AI System · 23.5 Emerging Directions · 23.6 Worked Example — Changing the Model Without
Regressions

**Sources:** Kwa, T. et al. "Measuring AI Ability to Complete Long Tasks". METR, 2025; Sculley, D. et al.
"Hidden Technical Debt in Machine Learning Systems". NeurIPS, 2015; Gama, J. et al. "A Survey on Concept
Drift Adaptation". ACM Computing Surveys, 2014; Shankar, S. et al. "Operationalizing Machine Learning: An
Interview Study". 2022.

## Back matter and appendices

- Conclusions
- Appendix A — Worked AI System Cases on the Reference Scenario, with the canonical facts
- Appendix B — Artifact Schemas: system design, evaluation plan, context budget, agent specification, model
  and system card
- Appendix C — Reference Models and Viewpoints
- Appendix D — AI System Review Checklist
- Appendix E — Pattern and Anti-Pattern Catalog
- Appendix F — Decision Catalog
- Appendix G — Standards, Frameworks and Regulations
- Appendix H — Glossary of Terms and Acronyms
- References
