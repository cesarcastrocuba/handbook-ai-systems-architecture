← [21. Observability and Production Evaluation](ch21-observability-and-production-evaluation.md) · [Contents](../../README.md) · [23. Evolving AI Systems](ch23-evolving-ai-systems.md) →

<a id="sec-system-governance-evidence"></a>

# 22. System Governance and Evidence

At some time, somebody will ask. It may be an auditor, an authority, a business partner, a works council or a customer with a lawyer. The question is always similar. What does this system do, how do you know that, and what happened on 14 August? A good architecture has the answer ready, because it arises during the work. A weak one begins to write when the letter arrives. This chapter treats evidence as a product of the system. It describes the technical documentation, the cards for models and systems, and the records of operation. It adds the requirements for high-risk systems from the view of the person who designs them, and the handover to those who examine. In the closing case, an excellent file of 84 pages is handed over on time. It describes a system that has not existed for fourteen months.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Documentation is written after the development or before the audit.
> - An authority, customer or auditor may ask how a system decides.
> - A system may be high-risk under the <span data-source="eu-regulation-2024-1689">AI Act</span>, or a customer uses it for such a purpose.
> - Nobody can say for how long logs are kept and why.
> - Several departments ask for the same information in different forms.

> [!TIP]
>
> ### Key Takeaway
>
> Create evidence where the fact arises, and connect it to the version. What a machine knows, a machine should write: versions, results, approvals, numbers. People write what only they know: purpose, reasons, limits. Each statement has a source and a date on which it expires.

<a id="sec-technical-documentation"></a>

## 22.1 Technical Documentation

Documentation is useful if a person who was not involved can understand, examine and change the system. This section states what it contains and how it stays true.

At software level, the *AI Software Engineering Handbook* covers diagrams and documentation produced with agents in [Section 16.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch16-architecture-work-with-agents.md#sec-diagrams-documentation). <a href="#fig-22-1">Figure 22.1</a> shows that the pipeline and the register supply the facts and people supply the reasons, and that three views and the system card are built from the same statements.



<a id="fig-22-1"></a>

![Facts come from the pipeline, and reasons come from people](../../assets/diagrams/rendered/ch22-sources.png)

*Figure 22.1: Facts come from the pipeline, and reasons come from people*



<a id="sec_22_1_1"></a>

### 22.1.1 Questions Before Chapters

**Definition.** Question-led documentation is organized by the questions its readers will ask and not by the structure of a template.

**Purpose.** It prevents pages that nobody needs, and gaps that everybody notices.

**What it includes.** The readers in the table with their questions. For each question, a place where the answer is, and only one. The other places refer to it. A first page with the most important facts: purpose, users, limits, responsible people, current version, last evaluation. [Section 5.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch05-architecture-documentation.md#sec_5_3) discusses scope and form in general. The special questions in AI systems concern the origin of the data, measured quality, limits of use and supervision by people.

<a id="tbl-22-1"></a>



Table 22.1: Readers of the system documentation and what they ask

| Reader | Asks | Finds it in |
|:---|:---|:---|
| New developer | How does it work, and why like this? | Design and decisions |
| Person on call | What do I do now? | Operating manual |
| User and business department | What may I rely on? | System card |
| Auditor and authority | How do you prove it? | Evidence file |
| Affected person | What was decided about me? | Record of the case |



**Why it is needed.** A template with 60 headings is filled in with 60 paragraphs. Under “robustness”, it says that the system is robust. Nobody has asked this question, and no reader learns anything. If, on the other hand, the heading is “What happens if the search finds nothing?”, an honest answer almost writes itself.

<a id="sec_22_1_2"></a>

### 22.1.2 The Design and Its Reasons

**Definition.** Design rationale is the record of the important decisions with the alternatives, the reasons and the evidence of the time.

**Purpose.** It explains to successors and examiners why the system is as it is.

**What it includes.** A short decision record for each choice that is expensive to change: pattern, model, limits, supervision, sources. For AI, additional information: the measured comparison, the rejected variant with its number, the assumptions with a date. The architecture drawing with trust boundaries (<a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>). The threshold values with their derivation: why 90% and not 85? A reference to the evaluation run that supported the decision. Superseded decisions remain, marked as such. Records are created at the moment of the decision, in a quarter of an hour.

**Why it is needed.** “Why is the limit 60 euros?” After a year, three answers circulate. One is cautious, one is legendary, and one is probably right. Whoever wants to change the limit does not know what they are putting at risk. With the record, it is clear. The limit came from 38,000 returns of two months, and half a page contains the calculation.

<a id="sec_22_1_3"></a>

### 22.1.3 Documentation From the Pipeline

**Definition.** Generated evidence is documentation that the delivery process creates from its own data at each release.

**Purpose.** It keeps statements about the version automatically true.

**What it includes.** At each release: list of the parts with versions, results of the evaluation by segment, gates passed, approvals with names, open deviations. The list of tools with rights comes from the register and the sources from the index. The drawing of the data flows comes from the configuration, as far as possible. The output is a readable page and a file for machines. It bears the number of the bundle and cannot be edited afterwards. Whoever wants to change a statement has to change the system. The generation is a station of the pipeline: without the page, there is no release.

**Why it is needed.** Every document that is maintained by hand becomes wrong. It is only a question of when. The person responsible has a release on Thursday and wants to adapt the document on Friday. On Friday, there is an incident. After five such Fridays, the document and the system are strangers. A generated page does not know about Fridays.

<a id="sec_22_1_4"></a>

### 22.1.4 What People Have to Write

**Definition.** Authored evidence is the part of the documentation that requires knowledge or judgement and cannot be derived from the system.

**Purpose.** It concentrates scarce writing time on the statements that need it.

**What it includes.** Intended purpose and excluded uses. Known limits in clear words. Expected effects on people. Reasons for accepted risks, with the name of the person who accepted them. The description of supervision as it really takes place. Each statement has an author, a date and an expiry, for example after a year or if a certain part changes. The pipeline knows this connection. If the list of tools changes, the statement on purpose and limits is presented for confirmation. A confirmation without reading is made more difficult by showing what has changed.

**Why it is needed.** When everything is generated, a complete collection of facts without meaning is the result. It lists 14 tools and does not say what the system must never be used for. This sentence can only come from a person. It should be short, and it should have cost some discussion.

<a id="sec_22_1_5"></a>

### 22.1.5 One Source, Several Outputs

**Definition.** Evidence reuse derives the forms required by different regulations and customers from one common set of facts.

**Purpose.** It avoids contradictions between documents and duplicate work.

**What it includes.** A collection of statements with identifiers, sources and dates. Views on it for the <span data-source="eu-regulation-2024-1689">AI Act</span>, data protection, information security, customers and works council. A table that shows which statement fulfils which requirement. The *Enterprise AI Governance Handbook* describes the common controls behind it in [Section 10.5.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch10-ai-management-system.md#sec_10_5_3). The view adds an order and wording but no facts. If a fact changes, all the views become new. [Section 4.9 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_9) describes the general principle of evidence that is ready at any time.

**Why it is needed.** The data protection assessment says that conversations are stored for 30 days. The questionnaire for the customer says 90, and the technical document says “as long as necessary”. Each was right on the day on which it was written. An examiner needs ten minutes to find such a contradiction. After that, they believe none of the three.

**Example.** The documentation of the copilot had 210 pages in 14 files. A new developer was asked to note for two weeks what she looked up. She had opened four of the 14 files. She had found answers to 11 of 38 questions there, and she had asked colleagues the others. The team turned her 38 questions into the table of contents. The new documentation has 31 pages, of which 12 are generated at each release. The old files were archived and have been asked for once. It was a question about a company logo.

> [!WARNING]
>
> ### Common Pitfall
>
> Documentation as a phase. It is planned for the last three weeks, when everything is known. In the last three weeks, however, errors are corrected. The people who knew the reasons are already in the next project. Reasons are recorded on the day of the decision, or they are invented later.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how documentation is produced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Generated facts, written reasons | Systems with regular releases | Always current; the pipeline must be extended |
> | Written by hand with a checklist | One-off or small systems | Quick start; becomes outdated with each change |
> | Written by a central department | Strict formal requirements | Uniform language; distance from reality |

*Developed as a case:* [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html).

<a id="sec-model-system-cards"></a>

## 22.2 Model and System Cards

A card is the short form of the documentation, for people who have to decide on use. This section describes the kinds and how they are read.

At enterprise level, the *Enterprise AI Governance Handbook* covers the minimum record of the AI inventory in [Section 12.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch12-ai-inventory-and-risk-tiering.md#sec-what-inventory-records). <a href="#fig-22-2">Figure 22.2</a> shows the suppliers’ cards and the own evaluation flowing into a two-page system card, and the list of parts that answers where a model is used.



<a id="fig-22-2"></a>

![The cards of the suppliers flow into the card of the system](../../assets/diagrams/rendered/ch22-cards.png)

*Figure 22.2: The cards of the suppliers flow into the card of the system*



<a id="sec_22_2_1"></a>

### 22.2.1 The Model Card

**Definition.** A model card describes a model on a few pages: intended use, training, results by group, limits and risks.

**Purpose.** It allows people to judge whether a model is suitable for their purpose.

**What it includes.** Margaret Mitchell and others proposed the format in 2019. Its core was the statement of results for different groups and conditions and not only on average. For purchased models, the provider supplies the card. It is read with three questions: what was tested that resembles our use? What is expressly excluded? What is missing? For models of one’s own, the enterprise writes it. Under the <span data-source="eu-regulation-2024-1689">AI Act</span>, providers of general-purpose models have to give information to those who build systems with them. It covers capabilities, limits and technical conditions. This information belongs in the file.

**Why it is needed.** The cards of large models are now over 100 pages long and are read by very few people. They deal in detail with risks that do not concern a retailer. The statement that a language of a small country was not evaluated may be in a table on page 87. For one of the nine countries, this is the only sentence that matters.

<a id="sec_22_2_2"></a>

### 22.2.2 The System Card

**Definition.** A system card describes a complete AI system in its use: purpose, parts, quality, limits, supervision and contacts.

**Purpose.** It provides a common basis for users, business departments and examiners.

**What it includes.** Two pages, as in the table. The language can be understood without technical knowledge. The numbers come from the pipeline and the sentences from people. The section “What it does not do well” is mandatory and must contain something. The card has a number and a date, and it is linked in the place where the system is used. Previous cards remain available. It is written for the system and not for the model, because users deal with the system. The same model can be harmless in one and risky in another.

<a id="tbl-22-2"></a>



Table 22.2: Sections of the system card and their source

| Section | Content | Source |
|:---|:---|:---|
| Purpose and users | For what, for whom, not for what | Person |
| How it works | Pattern, model, sources, tools | Pipeline |
| Quality | By topic and language, with date | Pipeline |
| What it does not do well | Known weaknesses in clear words | Person, from incidents |
| Supervision | Who decides, who can stop it | Person |
| Data | What is stored, for how long | Register |
| Contact and version | Owner, reporting path, number | Pipeline |



**Why it is needed.** Users form their own idea of what a system can do. It arises from the first three attempts. A card that says “Do not ask about allergens, use the product database” prevents more damage than a guardrail. It has to be short, since nobody reads a long one. It has to be honest, since the first discovered euphemism takes away the value of everything else.

<a id="sec_22_2_3"></a>

### 22.2.3 Cards for Data

**Definition.** A data card describes origin, composition, rights, quality and limits of a data set.

**Purpose.** It carries knowledge about data to the people who use it later.

**What it includes.** Timnit Gebru and others proposed such datasheets by analogy with those for electronic parts. Where does the data come from, who collected it, and for what purpose? What is missing? Which groups are underrepresented? What was removed? What may be done with it? Until when? For search collections: sources, scope, date, what was excluded. For evaluation sets: how the cases were chosen and who wrote the answers. For high-risk systems, similar information is required for training, validation and test data.

**Why it is needed.** “Customer enquiries 2025” sounds complete. The set contains only emails and no telephone calls, because these were stored elsewhere. Older customers mainly call. Whoever trains or tests with this set builds a system for people who write emails. The sentence was known to the person who created the set. They now work in another department.

<a id="sec_22_2_4"></a>

### 22.2.4 The List of Parts

**Definition.** An AI bill of materials is a machine-readable list of all models, data sets, tools and libraries of a system with version and origin.

**Purpose.** It answers questions across many systems within minutes.

**What it includes.** For each part, name, version, supplier, licence, checksum and end date. Established formats for software have been extended for this purpose, such as the AI profile of <span data-source="spdx-2024-spdx-specification-3">SPDX</span> 3.0 and the model descriptions in <span data-source="cyclonedx-machine-learning-bill">CycloneDX ML-BOM</span>. The list arises in the pipeline from the bundle. It is collected centrally, so that a query across all uses is possible. The typical questions: where is this model used? Which systems contain this library with its new weakness? What ends in March? [Section 20.4 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-frameworks-regulation) names the frameworks that recommend such lists.

**Why it is needed.** A provider announces the end of a model with 60 days’ notice. In enterprise A, a query gives six systems and their owners. In enterprise B, an email goes to 400 people. After three weeks, eleven systems are known. The twelfth reports itself on day 61.

<a id="sec_22_2_5"></a>

### 22.2.5 Reading Other People’s Cards

**Definition.** Card review is the critical assessment of a supplier’s card before a component is used.

**Purpose.** It turns a marketing document into a basis for decisions.

**What it includes.** Questions with a consequence. Which statement can be verified by us? For which languages and groups are there numbers? What do they compare with? Since when has the version existed? What is missing in comparison with our template? Missing statements are requested, and the answer is recorded. Three to five statements are checked with separate tests. The result is a note of half a page: suitable for, not suitable for, to be checked before use. A new version of the card triggers a new look.

**Why it is needed.** “98% accuracy” is on the first page. The footnote says: “on our internal test set, for documents in English with good image quality”. Half of the retailer’s delivery notes are photographed in the rain. The supplier did not lie. It answered a question that nobody at the retailer had asked.

**Example.** The first system card of the store assistant was written by the communications department. It said that the assistant “supports colleagues reliably in all situations”. The works council asked for a section on weaknesses. The team resisted for a week and then wrote three points: it knows no prices or local agreements, it is weaker in questions with several articles, and it may be wrong when it sounds certain. The card was printed and hung beside the devices. Questions about prices fell by 80%. The number of users rose slightly. A store manager explained this at a meeting: “Since I have known what it can’t do, I believe it about the rest.”

> [!WARNING]
>
> ### Common Pitfall
>
> The card without a date. It describes the model of the pilot, with its results from that time, and is now in every presentation. Print version and date in the same size as the title. A number without a date is an advertisement.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who gets to see the system card.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Public | Customers and applicants are affected | Trust and pressure to be precise; careful wording |
> | Internal, for all employees | Internal tools | Open about weaknesses; little effort |
> | For examiners and partners on request | Security-relevant details | Details protected; benefit for users is lost |

<a id="sec-logs-record-keeping"></a>

## 22.3 Logs and Record-Keeping

The trace serves operation. The record serves proof. This section explains the difference and how both can arise from the same source.

At enterprise level, the *Enterprise AI Governance Handbook* covers the control groups of ISO/IEC 42001 and the statement of applicability in [Section 10.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch10-ai-management-system.md#sec-operational-controls). <a href="#fig-22-3">Figure 22.3</a> shows one stream of events producing a detailed trace for 90 days, an unalterable record and a statistic without personal data.



<a id="fig-22-3"></a>

![One stream of events becomes a trace, a record and a statistic](../../assets/diagrams/rendered/ch22-records.png)

*Figure 22.3: One stream of events becomes a trace, a record and a statistic*



<a id="sec_22_3_1"></a>

### 22.3.1 Trace and Record

**Definition.** A record is an unalterable entry about an event, kept for proof, with a fixed period and a fixed purpose.

**Purpose.** It remains credible when operation and memory have long moved on.

**What it includes.** The comparison in the table. The record is smaller and stricter than the trace. It contains what will be asked about: which version, which input, which result, which person decided, when. It refers to the documents of the time by identifiers and versions, and these are kept as well. It is written at the moment of the event, by the system and not by the person who is checked. Subsequent additions are visible as additions, with a new date.

<a id="tbl-22-3"></a>



Table 22.3: Trace and record compared

|  | Trace | Record |
|:---|:---|:---|
| Purpose | Explain and improve | Prove |
| Scope | Everything useful, as a sample if necessary | Little, complete, for each case |
| Period | Weeks to months | Months to years, by rule |
| Changes | Can be deleted | Unalterable, additions visible |
| Access | Team, recorded | Few people, with a reason |



**Why it is needed.** If the trace is also used as proof, both suffer. It would have to be kept for years, with all personal data, and nobody would be allowed to change its format. If there is only a trace, it is deleted after 90 days, and the question arrives on day 120. Two outputs from one source cost little if they are planned from the start.

<a id="sec_22_3_2"></a>

### 22.3.2 Which Events Are Recorded

**Definition.** The logging scope determines the events that must be recorded for traceability during the entire life of the system.

**Purpose.** It makes sure that risks, changes and supervision can be reconstructed.

**What it includes.** For high-risk systems, the <span data-source="eu-regulation-2024-1689">AI Act</span> demands automatic recording. It must allow situations of risk to be recognized, operation to be monitored and the system to be observed after its introduction. In practice, five groups: use of the system, decisions with inputs, interventions by people, changes of version, faults and stops. A common standard for this, <span data-source="iso-iec-24970">ISO/IEC 24970</span> on logging in AI systems, had been approved and was under publication at the end of 2026. The model in it is useful for other systems as well. For agents, each action with an effect is added, with its mandate.

**Why it is needed.** Recording is often equated with “log everything”. Then there are terabytes, and the most important event is missing: that the recruiter did not follow the recommendation, and why. A list of events that is derived from the questions is short. For the retailer’s returns agent, it has 14 entries.

<a id="sec_22_3_3"></a>

### 22.3.3 How Long

**Definition.** A retention schedule assigns a period, a reason and a manner of deletion to each kind of record.

**Purpose.** It resolves the conflict between the duty to keep and the duty to delete.

**What it includes.** For high-risk systems, at least six months for the automatically generated logs, for providers and deployers. Other laws may require more. The technical documentation has to be kept for ten years after the system has been placed on the market or put into service. For personal data: no longer than necessary for the purpose. The solution lies in separation: the record contains a pseudonym, and the assignment to the person is deleted earlier. In a dispute, a hold stops the deletion for certain cases. Deletion itself is recorded.

**Why it is needed.** Two departments are right. One wants to keep everything, since an authority might ask. The other one wants to delete everything, since a customer has the right to it. Without a schedule, nothing is decided, and everything remains. This is the worst of the three variants. It violates one duty and does not even fulfil the other, as nobody can find the data.

<a id="sec_22_3_4"></a>

### 22.3.4 Protection Against Change

**Definition.** Record integrity is the property that later changes to records are impossible or recognizable.

**Purpose.** It gives records value as proof.

**What it includes.** Writing into a store that permits only additions. Time stamps from a source that the writer cannot influence. Checksums linked in a chain, or a store with a guaranteed lock. Separation of duties: the team that operates the system cannot delete its records. A regular test: is a change noticed? Gaps are recorded too, for instance if the recording was down for two hours. An honest gap is less harmful than a closed one.

**Why it is needed.** Before an audit, 31 missing notes on supervision were added at the retailer, in good faith and with the correct content. They bore the date of the event and not the date of the entry. The *Enterprise AI Governance Handbook* tells how it was disclosed in [Section 21.6](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch21-assurance-audit-and-certification.md#sec-first-certification-audit). The architecture could have prevented it. A system that sets the time itself cannot be backdated, not even with good intentions.

<a id="sec_22_3_5"></a>

### 22.3.5 Records of Human Decisions

**Definition.** An oversight record documents that a person has examined a result, what they saw and what they decided.

**Purpose.** It proves that supervision took place and shows whether it was effective.

**What it includes.** What was displayed to the person, in the version of that time. The recommendation of the system. The decision and, in the event of a deviation, a short reason. The duration. Everything arises as a by-product of the work and not through an additional form. The evaluation shows patterns: share of deviations, time, planted errors (<a href="ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a>). It is agreed with employees what the data is used for. It is not used for measuring individuals. The person can see their own records.

**Why it is needed.** “A human always decides” is a sentence that stands in many descriptions. If the record shows 1,200 confirmations with an average of four seconds, it has been refuted. That is unpleasant and valuable. The enterprise discovers it itself, a year before somebody else does.

**Example.** A customer claimed in a dispute that the returns agent had promised a full refund and later paid only half. The trace of the conversation had been deleted after 90 days, and the complaint came on day 140. The record existed. It contained the case, the bundle, the version of the rule, the two photos as identifiers, the amount and the confirmed message to the customer. The message said: “We are refunding half of the price, as the packaging is missing.” The customer remembered another conversation, with another retailer. The matter was closed within a day. The lawyer of the retailer asked whether the other systems could also do that. Two of nine could.

> [!WARNING]
>
> ### Common Pitfall
>
> Recording the result without the basis. The record says: “Application placed in group C.” It does not say on which version of the criteria this was based, and the criteria were changed in June. The decision can no longer be explained, only repeated with other rules. Each record names the versions of the rules and sources used.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where records are stored.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central store for all AI systems | Many systems, common rules | One access, one schedule; attractive target |
> | With each system, common format | Independent business units | Short paths; quality varies |
> | At the supplier | Purchased system | No effort; access in a dispute must be in the contract |

<a id="sec-high-risk-requirements"></a>

## 22.4 Requirements for High-Risk Systems

If a system counts as high-risk, requirements become design tasks. This section translates them for the person who has to build. It does not replace legal advice.

At enterprise level, the *Enterprise AI Governance Handbook* covers the <span data-source="eu-regulation-2024-1689">AI Act</span>, its risk classes and its amended timetable in [Section 11.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline). <a href="#fig-22-4">Figure 22.4</a> shows Articles 9 to 15 turned into design properties whose evidence is produced by operation, and that an unplanned change needs a new assessment.



<a id="fig-22-4"></a>

![Each legal requirement becomes a property of the design and a piece of evidence](../../assets/diagrams/rendered/ch22-requirements.png)

*Figure 22.4: Each legal requirement becomes a property of the design and a piece of evidence*



<a id="sec_22_4_1"></a>

### 22.4.1 Who Has Which Role

**Definition.** The regulatory role states whether an enterprise is the provider or the deployer of a system in the sense of the <span data-source="eu-regulation-2024-1689">AI Act</span>.

**Purpose.** It decides who has to build and prove, and who has to use correctly and supervise.

**What it includes.** The provider develops a system or has it developed and offers it under its own name or uses it itself. The deployer uses it under its own responsibility. A deployer becomes a provider if it puts its name on a high-risk system or changes it substantially. The same applies if a new purpose makes a system high-risk. The architect notices such changes first. A connection of the recommendation to a personnel decision, for example, is a few lines of code. After the amendments of 2026, the duties for the uses listed in Annex III apply from 2 December 2027. For products under Annex I, it is 2 August 2028. Some deployers of a high-risk system must also assess the effects on fundamental rights before first use (Article 27). This covers public bodies, private providers of public services, and users of credit scoring or life and health insurance pricing. <span data-source="iso-iec-42005">ISO/IEC 42005</span> gives a structure for such an assessment. The architect supplies its facts: purpose, affected groups, oversight and logs.

**Why it is needed.** The classification is made by the legal department at the beginning. The change that overturns it takes place two years later in a sprint. “We also show the forecast to the staff planners” was such a change at the retailer. A rule in the pipeline helps: a new recipient of the result is a change that somebody must look at.

<a id="sec_22_4_2"></a>

### 22.4.2 From Article to Design

**Definition.** Requirement mapping assigns to each legal requirement a property of the system, a place in the design and a proof.

**Purpose.** It turns legal language into tasks with an acceptance criterion.

**What it includes.** The table for Articles 9 to 15. For each line, one or more building blocks from the earlier chapters. The proof should arise from operation and not be written separately. Where harmonized standards exist, they are the simplest path. Since October 2026, <span data-source="en-18286">EN 18286</span> on quality management is cited in the Official Journal. It gives a presumption of conformity for Articles 17(1) and 11(1). In the table it supports the line for documentation and logs (11, 12), for documentation only; Article 17 has no line because the quality management system belongs to the provider as a whole, not to one system. Others are still being prepared. The most demanding requirement is usually data and not technology. It is therefore examined first.

<a id="tbl-22-4"></a>



Table 22.4: High-risk requirements of the AI Act (article) mapped to design properties and evidence

| Requirement | Design property | Evidence |
|:---|:---|:---|
| Risk management (9) | Failure catalogue and threat model, kept current | List with measures and results |
| Data (10) | Known origin, checked for gaps and bias | Data cards, test by group |
| Documentation and logs (11, 12) | Generated file, records by event | Bundle page, record store |
| Information (13) | Instructions for use with limits | System card, manual for deployers |
| Human oversight (14) | Views that help, a button that stops | Planted errors, share of deviations |
| Accuracy, robustness, security (15) | Gates by segment, alternatives, defence in depth | Evaluation, exercises, attacks |



**Why it is needed.** Read as a legal text, the requirements seem foreign and endless. Read as a table, they are familiar. Two thirds of them are found in this book under other names, since they describe what a careful system needs anyway. The remaining third is real additional work. It is good to know which third it is.

<a id="sec_22_4_3"></a>

### 22.4.3 Oversight That Works

**Definition.** Effective human oversight means that a person can understand, question, override and stop the system in time.

**Purpose.** It fulfils the most frequently misunderstood requirement.

**What it includes.** The person sees the reasons and limits and not only a result. They have time, knowledge and authority. A deviation takes no more effort than agreement. The system points out cases in which it is uncertain. There is a way to stop everything, and it has been tried. The provider designs these possibilities, and the deployer appoints and trains the people. The effectiveness is measured with planted errors. If people almost never deviate, this is a finding and not proof of quality. <a href="ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a> describes the construction.

**Why it is needed.** In the specification, it says “human in the loop”, and there is a button in the interface. Between the two lies the question of whether a person at 16:30, after 140 cases, will press it. The law demands effectiveness. Whoever only builds the button fulfils the wording and is surprised by the examination.

<a id="sec_22_4_4"></a>

### 22.4.4 Changes After Approval

**Definition.** A substantial modification is a change after introduction that was not planned in advance and affects compliance or the intended purpose.

**Purpose.** Knowing the limit allows improvement without a new assessment each time.

**What it includes.** For systems that continue to change, the changes planned from the outset are described in the file: which parts may change, within which limits, with which test. Such changes do not count as substantial. This includes new documents, a new model version with the same results per group and adjusted thresholds within a range. Others trigger a new assessment: a new purpose, new groups of people, less supervision. The pipeline asks the question for each release and records the answer. The limits are chosen generously and tested strictly. The Act states this for systems that continue to learn (Article 43(4)). Whether a replaced model version qualifies needs legal confirmation.

**Why it is needed.** Without a plan, there are two bad ways. The system is frozen because each change could be substantial, and it ages. Or it is changed as usual, and the assessment refers to a system from last year. The plan of changes is one or two pages. It is one of the most valuable parts of the file and is often missing.

<a id="sec_22_4_5"></a>

### 22.4.5 Building Blocks for Suppliers and Customers

**Definition.** Regulatory interfaces are the information and functions that pass between provider, deployer and suppliers so that each can fulfil its duties.

**Purpose.** They close the chain of evidence across company boundaries.

**What it includes.** From suppliers of models: information on capabilities and limits, versions, end dates. From suppliers of tools: contracts, incidents. To deployers: instructions for use, access to the logs, description of supervision, requirements for input data, a contact for incidents. From deployers back: serious incidents and unexpected behaviour. Technically, this means an export of the logs, a page for each version and a reporting path. In contracts, it is one page as an annex. For systems that are not high-risk, a small form of it is also worthwhile.

**Why it is needed.** The deployer has to keep the logs for at least six months. The logs are at the provider, who deletes them after 30 days. Both have read the law. Neither has spoken to the other. The chain breaks at the interfaces, and the interfaces are the architect’s work.

**Example.** The retailer passes on its store assistant to 62 franchise stores. In one of them, the owner had an idea. He let the assistant evaluate the questions of his employees, in order to see who knew the rules poorly. He wanted to use this for the annual reviews. Technically, it was an export and a spreadsheet. An evaluation of employees is a high-risk use, however, and he would have become its provider. The export contained the names, since nobody had expected this use. The instructions were extended by a sentence, and this alone would have been weak protection. The export now contains the store and the topic and no longer the person. The owner was disappointed. He then asked the employees directly what they found difficult, and he received a list within ten minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Classifying low by means of wording. The system does not “assess” applicants, it “sorts documents”. The effect on people is the same, and an authority will look at the effect. If the classification depends on a verb, treat the system as high-risk and save yourself the argument.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to deal with a use at the boundary of high risk.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fulfil the requirements anyway | Effects on people are real | Safe in the long run; more effort now |
> | Change the design so that it is clearly outside | The critical function is dispensable | Simple system; benefit is reduced |
> | Document why it is not high-risk | Clear reasons, legal examination | Little effort; the reasons must hold for each change |

<a id="sec-handing-over-evidence"></a>

## 22.5 Handing Over Evidence

Evidence has an effect only when somebody else can use it. This section describes the examination from both sides.

At enterprise level, the *Enterprise AI Governance Handbook* covers how AI questions enter the existing governance processes in [Section 9.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch09-ai-governance-operating-model.md#sec-integrating-ai-governance). It also covers the assurance case with claim, argument and evidence in [Section 21.1 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch21-assurance-audit-and-certification.md#sec-assurance-case). <a href="#fig-22-5">Figure 22.5</a> shows that an answer to an authority is collected from the file of that day and compared with the running system by a second person.



<a id="fig-22-5"></a>

![From the question to the answer, with a check against the running system](../../assets/diagrams/rendered/ch22-handover.png)

*Figure 22.5: From the question to the answer, with a check against the running system*



<a id="sec_22_5_1"></a>

### 22.5.1 The Evidence File

**Definition.** An evidence file is the ordered collection of claims about a system together with the proof for each claim, for a certain version.

**Purpose.** It lets a third person form their own judgement.

**What it includes.** On the first page, the claims: what the system does, how good it is, how it is supervised. Behind each claim, the reasoning and a reference to the proof, such as an evaluation run or a record. Open points and known weaknesses, stated by the enterprise itself. A table that shows what applies to which version. The *Enterprise AI Governance Handbook* describes the assurance case with claim, argument and evidence as the logical form in [Section 21.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch21-assurance-audit-and-certification.md#sec-assurance-case). The file is a view of the common collection from <a href="#sec-technical-documentation">Section 22.1</a>. It is created for a version with a command and not compiled by hand.

**Why it is needed.** A folder with 300 documents is not proof but a search task. Whoever examines it will find something, and usually not what matters. A file that begins with claims leads the reader. It also shows the enterprise where it claims something for which there is no proof. This is better noticed internally.

<a id="sec_22_5_2"></a>

### 22.5.2 Different Readers

**Definition.** Audience-specific evidence is the selection of claims and proofs that suits the task and the rights of the recipient.

**Purpose.** It gives each reader enough and nobody too much.

**What it includes.** Auditors: procedures, samples, access to records. Authorities: exactly the requested information, with explanations, within the period. Business customers: system card, key figures, answers to a questionnaire. Works council: purpose, data on employees, evaluations. Affected people: a clear explanation of the decision that concerns them. Trade secrets and security details are marked and handed over separately. What has been handed over to whom is recorded, with the version. Two recipients never receive contradictory statements.

**Why it is needed.** A customer asks how the assistant is protected against manipulation. A well-meaning employee sends the threat model with all the 41 threats and the open points. The question required half a page. Openness is a virtue, and it needs a recipient. Whoever has a prepared answer for each reader does not have to choose between silence and too much.

<a id="sec_22_5_3"></a>

### 22.5.3 Answering a Request

**Definition.** An evidence request procedure determines how a question from outside is accepted, answered, checked and sent within its period.

**Purpose.** It ensures correct and consistent answers under time pressure.

**What it includes.** One point of entry, with a clock. Clarification of the question: which system, which period, which purpose? Collection by the owner of the system. A check by a second person against the running system and not only against the documents. Legal examination. One voice to the outside. A copy of everything that was sent. If something is found that is wrong, it is corrected and said. Prepared answers for the ten most frequent questions. An exercise once a year, with a real question and a stopwatch.

**Why it is needed.** The letter arrives on 20 July at the general address, and the clock starts on the same day. It reaches the right person on 3 August. Of 15 working days, five are left. In this time, a team that has never done this produces an answer that nobody has compared with reality. The closing case shows what may be in it.

<a id="sec_22_5_4"></a>

### 22.5.4 The Examination by Others

**Definition.** Independent review is the examination of a system by people who did not build it and are not responsible for its success.

**Purpose.** It finds what habit hides.

**What it includes.** Access to a test environment and not only to paper. Freedom to ask their own questions of the system. A sample chosen by the examiner. Comparison of the file with the running version. A conversation with users. Findings by severity, with a proposal and a date. For critical systems before the introduction and then every year, for others in the event of large changes. The examiner may come from another team of the enterprise. [Section 4.4 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_4) describes the organization of such reviews.

**Why it is needed.** The builders know the questions to which the system responds well. They have asked them a hundred times. A stranger asks something silly in the first five minutes, and the system does something silly. This is no reproach. Nobody can surprise themselves.

<a id="sec_22_5_5"></a>

### 22.5.5 The Cost of Evidence

**Definition.** Evidence effort is the time that a system and its team spend on proof, in proportion to its risk.

**Purpose.** It keeps evidence proportionate and thus credible.

**What it includes.** Measurement in days per release and year. Levels by risk: for harmless systems, the generated page and the card are sufficient. For important ones, the file is added, and for high-risk ones, everything in this chapter. Regular removal of evidence that nobody has read. Two questions: who has used this in the last twelve months? What would happen without it? A target value, for example at most 5% of the effort of a team. The first system carries the costs of the tools, and the tenth hardly notices them.

**Why it is needed.** If each small assistant needs 40 pages, two things happen. The small assistants are no longer registered, and the 40 pages are copied from one another. Both destroy the value of evidence where it is needed. Restraint with the harmless is part of strictness with the dangerous.

**Example.** For an exercise, the chief architect asked the owner of the copilot one question by email, as if she were an authority. “Which sources did the system use on 12 March for a question about gift cards?” she wrote. “And who had approved them?” The answer took four days and was wrong. It named the current sources. In the second exercise, half a year later, the bundle page was available, and the answer took 25 minutes. It was correct, apart from the name of the approver, who had left the company in the meantime. The field now contains the role as well as the person. The exercise takes place every quarter. The owners call it the fire drill, and they have begun to compare their times.

> [!WARNING]
>
> ### Common Pitfall
>
> The file that shines. It contains no weakness, no open point and no failed test. Experienced examiners then begin to search, and they are right to do so. State the three greatest weaknesses yourself, with what is being done about them. It is the page that creates the most trust.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much is disclosed on request.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Exactly what was asked, with context | Authorities, regular case | Clear; possible further questions |
> | The complete file | Auditors with a contract and confidentiality | Quick examination; many findings on side issues |
> | Summary and offer of a conversation | Customers, press, interested parties | Little risk; may seem evasive |

*Developed as a case:* [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html).

<a id="sec-evidence-file-assistant"></a>

## 22.6 Worked Example — The Evidence File of the Assistant

**Context and constraints.** Customer assistant version 4 had given wrong return periods (Chapter 20). After this incident, a customer had complained to the consumer authority of her country. In July, it wrote to the retailer. It wanted to know how the assistant worked, how its statements were checked, which version had answered on 14 May and who had released it. The period was 15 working days. The assistant was not a high-risk system. The retailer nevertheless had an evidence file for it, with 84 pages. It had been praised by an external consultant.

**Alternatives considered.** The team discussed how to answer.

<a id="tbl-22-5"></a>



Table 22.5: Ways of answering the request for evidence compared

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Send the file with a covering letter | Ready, looks professional | Chosen, and regretted |
| Answer the four questions one by one | Precise | Considered too much effort for August |
| Ask for a conversation first | Clarifies the purpose | Adopted later as a rule |



**Outcome.** The file was sent on the ninth day. It was well written. It described the purpose, the architecture with a drawing, the model, the 380 test cases, the two tools and the supervision by a weekly meeting. The legal department had checked each sentence for its wording. The covering letter stated that the file “describes the assistant in its current form”. <a href="#fig-22-6">Figure 22.6</a> shows that each bundle gets its own file of 33 generated and 13 human statements, and that the release stops if an affected statement is not confirmed.



<a id="fig-22-6"></a>

![The evidence file after the correction: created for a bundle, with statements that expire](../../assets/diagrams/rendered/ch22-retailer-file.png)

*Figure 22.6: The evidence file after the correction: created for a bundle, with statements that expire*



**Costs and measures.** The file had originally cost 27 days of work. The answer took four days. No other request had been answered as fast.

**Failure scenario.** Three weeks later, the authority replied with a friendly question. According to the file, the assistant had two tools and could not trigger any refunds. The customer’s screenshot showed a refund that the assistant had confirmed. Which of the two was true?

The team compared the file with the system, sentence by sentence, for the first time. It contained 46 statements that could be checked. Of these, 17 were no longer true. The model had been replaced twice. There were seven tools and no longer two. The number of test cases was 1,100. The weekly meeting had been abolished in winter and replaced by a daily sample, which was better but was described nowhere. The file corresponded to version 3 of the assistant, which had been switched off fourteen months before.

Nobody had wanted to deceive. The file had been created for the first release, by a consultant together with the team. It bore a date on page 2. For each new version, a task “update file” had been created. Four of these tasks were open. The legal department had checked whether the sentences were permissible and not whether they were true. The question of who had compared the file with the system was answered by a silence in the meeting.

And the actual question had not been answered at all. Which version had answered on 14 May? To reconstruct this, two people needed 31 days of work, because the bundle number had only been introduced after the incident. The correction went to the authority with an apology and a table of the 17 deviations. The authority did not impose a fine. It demanded a commitment and announced that it would look again in a year. A regional newspaper reported it with the headline “Retailer does not know its own AI”. The headline was unfair, and it was not entirely wrong.

The new file no longer has an author. For each release, the pipeline creates it from the bundle: parts, tools with rights, sources, results by country and topic, approvals. This covers 33 of the 46 statements. The other 13 are written by people, on purpose, limits and supervision. Each of them depends on certain parts and has an expiry date. If a tool is added, three statements are presented for confirmation, and until then there is no release. A second person compares ten statements with the running system each quarter. For any day, the file of that day can be called up.

In the following July, the authority asked again, as announced, about a day in March. The answer was sent on the second day. It had six pages and contained a section on two known weaknesses. The official called to thank the team, and she had one more question. She wanted to know how they had done that, since her own authority was just introducing an assistant.

> [!NOTE]
>
> ### Review Checklist — System Governance and Evidence
>
> - □ The documentation answers the questions of its readers, each in one place.
> - □ Facts about a version are generated by the pipeline and not written by hand.
> - □ Each written statement has an author, a date, an expiry and a link to the parts it depends on.
> - □ The system card states what the system does not do well.
> - □ A query shows in which systems a model, tool or library is used.
> - □ Records are separate from traces, unalterable and complete for each case.
> - □ Periods for keeping and deleting have been set, with reasons.
> - □ Each legal requirement has a design property and evidence from operation.
> - □ Permitted changes have been described in advance, and each release asks about them.
> - □ An answer to an outside question is compared with the running system before it is sent.

*Developed as a case:* [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html).

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- Evidence arises during work, or it becomes a description of the past.
- Machines write facts, and people write purposes, limits and reasons.
- A card is honest when it names weaknesses and carries a date.
- Trace and record come from one source and serve different purposes.
- Most requirements for high-risk systems describe careful engineering.
- Planned changes keep an approved system alive.
- An answer to an authority is a statement about reality and must be checked against it.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  Which statements can a pipeline make, and which only a person (<a href="#sec-technical-documentation">Section 22.1</a>)?
2.  What does a system card contain that a model card cannot (<a href="#sec-model-system-cards">Section 22.2</a>)?
3.  How can the duty to keep and the duty to delete both be fulfilled (<a href="#sec-logs-record-keeping">Section 22.3</a>)?
4.  Through which changes does a deployer become a provider (<a href="#sec-high-risk-requirements">Section 22.4</a>)?
5.  Which check would have prevented the wrong answer to the authority (<a href="#sec-evidence-file-assistant">Section 22.6</a>)?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Articles 9 to 19, 25, 26, 43 and 53 and Annexes IV and XII.
- EN 18286:2026. *Artificial Intelligence — Quality Management System for EU AI Act Regulatory Purposes*. CEN and CENELEC.
- ISO/IEC 24970. *Artificial Intelligence — AI System Logging*. Approved, under publication in December 2026.
- Mitchell, M. et al. “Model Cards for Model Reporting”. *Proceedings of the Conference on Fairness, Accountability, and Transparency (FAT\*)*, 2019.
- Gebru, T. et al. “Datasheets for Datasets”. *Communications of the ACM*, 64(12), 2021.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024.
- National Institute of Standards and Technology. *SI RMF 2.0*. NIST SP 2400-101, initial public draft, December 2026.
- Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025.
- SPDX. *SPDX Specification 3.0*, AI and Dataset profiles. 2024.
- CycloneDX. *Machine Learning Bill of Materials (ML-BOM)*. CycloneDX specification, version 1.5 and later.

<!-- /library -->

---

← [21. Observability and Production Evaluation](ch21-observability-and-production-evaluation.md) · [Contents](../../README.md) · [23. Evolving AI Systems](ch23-evolving-ai-systems.md) →
