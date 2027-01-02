← [4. Model Selection and Sourcing](ch04-model-selection-and-sourcing.md) · [Contents](../../README.md) · [6. Retrieval and Knowledge Architecture](ch06-retrieval-and-knowledge-architecture.md) →

<a id="sec-data-architecture-ai"></a>

# 5. Data Architecture for AI Systems

A model can be exchanged in a week. The data that a system reads, learns from and is tested with accompany it for years. They come from systems that were built for other purposes, belong to other departments and change without notice. In a study of projects in sensitive areas, Nithya Sambasivan and others described “data cascades”: small neglected problems at the beginning that grow through all later steps and appear only at the end. The title of the study quotes a participant. Everyone wants to do the model work, not the data work. This chapter describes the part of the architecture that nobody wants to do. It covers sources and their owners, and the pipelines for training, retrieval and evaluation. It explains stores for features and embeddings, and quality, lineage and versions. It then treats feedback, the only data that the system produces itself. The closing case follows the data of two very different systems and shows how a test result became excellent through leaked answers.

The data trilogy develops the subject of this chapter in three books. The *Data Governance Handbook* covers policy, privacy and the data lifecycle from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch01-data-governance-foundations.md#sec-what-data-governance-is-for). The *Data Architecture Handbook* covers stores, platforms and resilience from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch01-data-architecture-foundations.md#sec-what-data-architecture-decides). The *Data Engineering Handbook* covers pipelines, data products and their operation from [Section 1.1](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch01-data-engineering-foundations.md#sec-de-lifecycle).

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A prototype with exported files is to become a system with live data.
> - Nobody can say which version of the data a model or an index was built from.
> - Training and operation calculate the same value in different ways.
> - User feedback is collected and never used, or used without examination.
> - Test results are excellent, and operation does not confirm them.

> [!TIP]
>
> ### Key Takeaway
>
> Give every source an owner, every transformation a version and every data set one purpose. Keep the paths for learning, for retrieval and for evaluation separate, and check that nothing crosses from one to the other. Surprisingly good results are a reason for checking the data.

<a id="sec-data-sources-ownership"></a>

## 5.1 Data Sources and Ownership

AI systems depend on data that other people maintain for other reasons. This section shows how sources are selected and how an agreement with their owners becomes part of the design. <a href="#fig-5-1">Figure 5.1</a> shows the steps before a source may be used, and that a source without an owner or permission is not connected at all.



<a id="fig-5-1"></a>

![A source becomes usable through an owner, a contract and a check](../../assets/diagrams/rendered/ch05-sources.png)

*Figure 5.1: A source becomes usable through an owner, a contract and a check*



<a id="sec_5_1_1"></a>

### 5.1.1 Four Roles of Data

**Definition.** Data play four roles in an AI system: they serve as knowledge, as training material, as evaluation material and as operating records.

**Purpose.** The distinction determines requirements, permissions and retention for each data set.

**What it includes.** The roles in the table. The same original record can appear in several of them, for instance a customer message. It is then copied for each role, with its own purpose and its own deadline. The role is part of the name of the data set, so that nobody takes a set for training that was meant for testing.

<a id="tbl-5-1"></a>



Table 5.1: Four roles of data and their particular requirements

| Role | Question | Particular requirement |
|:---|:---|:---|
| Knowledge | What does the system know when it answers? | Current, permitted, citable |
| Training | What has the model learned from? | Representative, correct, rights clarified |
| Evaluation | How do we know that it works? | Independent, confirmed, protected from leaks |
| Operating record | What did it do? | Complete, minimal, limited in time |



**Why it is needed.** A folder named “data_final_v3” serves all four roles in many projects. Each of them suffers. Knowledge becomes outdated, tests lose their independence, and personal data remain because somebody might need them for training. Four names cost nothing and prevent the most common confusions.

<a id="sec_5_1_2"></a>

### 5.1.2 Finding the Authoritative Source

**Definition.** The authoritative source is the system or document whose statement counts if several sources contradict each other.

**Purpose.** It decides which truth the system reports.

**What it includes.** For each fact that the system needs: where is it created, who may change it, and which copies exist? Preference for the origin over the copy. A rule for contradictions, for example “the policy is above the manual, and the manual is above the training slide”. Recognition of facts without an authoritative source. These belong on a list for the business. [Section 9.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_1) covers the principles of data ownership in a solution.

**Why it is needed.** A model that finds two return periods chooses one, and it does so convincingly. It cannot know that one text is a presentation from 2022. People in the enterprise know it, or they believe that they know it. The question of the authoritative source is therefore a question to the organization that only becomes visible through the AI system.

<a id="sec_5_1_3"></a>

### 5.1.3 Contracts with Owners

**Definition.** A data contract between a source owner and the AI team fixes content, quality, timing, changes and permitted use.

**Purpose.** It turns an accidental supply into a dependable one.

**What it includes.** Fields and their meaning. Freshness and completeness, with limits. Notice before changes. Permitted purposes: read, search, summarize, train. Contact in the event of faults. Automatic checks on both sides. An example from operation: “Prices are complete by 04:30. If more than 0.5% are missing, the owner receives an alarm, and the assistant gives no price.” The *Enterprise AI Governance Handbook* describes contracts from the viewpoint of the enterprise in [Section 17.2.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch17-data-and-knowledge-foundations.md#sec_17_2_2).

**Why it is needed.** The owner of a source does not know that a forecast depends on column 14. During a clean-up, the column receives a new meaning. Nothing fails, and the forecast becomes slowly worse. A contract with an automatic check reports the change on the same morning and names somebody who can be called.

<a id="sec_5_1_4"></a>

### 5.1.4 Permission and Purpose

**Definition.** Data permission determines for which purpose, by which system and for whose benefit data may be used.

**Purpose.** It prevents a technically simple access from becoming a legal or human problem.

**What it includes.** Legal basis and purpose for personal data. Rights to texts and images. Confidentiality levels. Agreements with employees. A check of whether the new use is compatible with the original purpose. Minimization: which fields are really needed? A decision for each role from <a href="#sec_5_1_1">Section 5.1.1</a>, since permission to search is not permission to train. The result is recorded as an attribute of the data set and checked by the pipeline.

**Why it is needed.** Data that lie in a common store appear to be available for everything. Customers gave their telephone number for the delivery. An assistant that uses it for suggestions exceeds this purpose without anyone having made a decision. If the permission is an attribute, the pipeline can say no before a person has to notice.

<a id="sec_5_1_5"></a>

### 5.1.5 Data from Outside

**Definition.** External data come from suppliers, partners, public sources or generated examples and enter the system under foreign conditions.

**Purpose.** They supplement the enterprise’s data where these are missing or too narrow.

**What it includes.** Weather, holidays and market data for forecasts. Product information from suppliers. Public documents. Synthetic examples that a model has generated. For each: licence, reliability, frequency, behaviour in the event of failure and the possibility of manipulation. Content from outside is untrusted and can contain instructions (<a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>). Synthetic data are marked as such, and they do not serve as the only basis for evaluation.

Content from the web needs tools of its own, and permission comes before technique. The site’s terms of use, the robots.txt file, copyright and the rules on text and data mining decide whether a page may be read and stored; a tool that can get round blocks does not change that.

<a id="tbl-5-2"></a>



Table 5.2: Market examples of tools for collecting data from outside (December 2026)

| Kind | Examples | What it does |
|:---|:---|:---|
| Crawling frameworks | <span data-product="crawlee">Crawlee</span>, <span data-product="scrapy">Scrapy</span> | Visit many pages under the team’s control, with queues, limits per site, retries and a real browser where needed |
| Extraction for models | <span data-product="crawl4ai">Crawl4AI</span>, <span data-product="firecrawl">Firecrawl</span>, <span data-product="trafilatura">Trafilatura</span> | Turn a page into clean Markdown or text without menus and advertising, ready for an index or a prompt |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

A framework is for a team that crawls regularly and must respect limits per site; extraction tools are for turning pages into text that a model can use. Crawl4AI, Crawlee, Scrapy and Trafilatura are open source under permissive licences; Firecrawl is a service whose server is also published under the AGPL. Pages read this way are untrusted content and can carry instructions for the model (<a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>); they also change without notice, so each copy keeps its address and date.

**Why it is needed.** The weather service is part of the forecast, although it appears in no diagram. When its format changed one Friday, the retailer ordered fresh food for the weather of the previous week. External sources need the same contract as internal ones, plus a plan for the day on which they are missing.

**Example.** For the service copilot, 14 sources had been requested. The architect asked three questions about each: who owns it, what happens in the event of a contradiction, and which question can only this source answer? Four sources had no owner, and four could be derived from others. Two were contradictory copies of the same rule, and one of them was dropped. The system started with five sources. The answers were better than in the prototype with 14, because the model no longer had to choose between versions of the truth.

> [!WARNING]
>
> ### Common Pitfall
>
> Connect everything that is available. More sources appear to mean more knowledge. In practice, each source without an owner adds contradictions and outdated statements. Start with the few sources that answer the most frequent questions, and add another only when a group of failed cases demands it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the system reaches the data of a source.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Query at the moment of need | Current values, few records per question | Always fresh; depends on speed and availability of the source |
> | Copy with regular updates | Search, analysis, slow source | Fast and robust; age must be known and shown |
> | Stream of changes | High timeliness and many readers | Fresh and decoupled; more demanding operation |

<a id="sec-pipelines"></a>

## 5.2 Pipelines for Training, Retrieval and Evaluation

Between a source and its use lie steps that select, clean and transform. This section describes three pipelines that look similar and must remain separate.

At software level, the *AI Software Engineering Handbook* covers test data for evaluations in code in [Section 10.5.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch10-testing-and-evaluation-in-code.md#sec_10_5_4). <a href="#fig-5-2">Figure 5.2</a> shows three pipelines that share sources and checks, while the evaluation cases are kept apart from training and retrieval.



<a id="fig-5-2"></a>

![Three pipelines with common sources and strict separation](../../assets/diagrams/rendered/ch05-pipelines.png)

*Figure 5.2: Three pipelines with common sources and strict separation*



<a id="sec_5_2_1"></a>

### 5.2.1 What All Pipelines Have in Common

**Definition.** A data pipeline is a repeatable sequence of steps that brings data from a source into a form suitable for a purpose.

**Purpose.** It replaces manual preparation, which nobody can repeat.

**What it includes.** Read, check, clean, transform, check, publish. Each run has an identifier. Inputs and code have versions. Faulty records are set aside and counted, not silently dropped. A run can be repeated without producing duplicates. Results become visible only when all checks have passed. Personal data are removed as early as possible. The general principles of data processing are well described in *Designing Data-Intensive Applications*.

**Why it is needed.** Prototypes begin with a notebook in which cells were executed in an order that only one person remembers. The result cannot be produced a second time. As long as the system is an experiment, this is acceptable. On the day on which somebody asks why a customer received a certain answer, it is not.

<a id="sec_5_2_2"></a>

### 5.2.2 The Training Pipeline

**Definition.** The training pipeline produces examples with input and known result and trains, tests and registers a model with them.

**Purpose.** It makes a model reproducible and its renewal an ordinary procedure.

**What it includes.** Joining of features with results that became known later. Division into training, validation and test data, by time for anything that predicts the future. Exclusion of information that was not known at the time of the decision. Training with recorded settings. Comparison with the current model and with a simple method. Registration of the model with data version, code and results. Release is a separate step (<a href="ch20-deployment-and-release-architecture.md#sec-deployment-release">Chapter 20</a>).

**Why it is needed.** The most dangerous error is invisible: a feature that reveals the result. The number of returns of a product is included in the data of the day of sale, although it was only known weeks later. The model is excellent in the test and useless in operation. The rule “only what was known at that moment” must be enforced by the pipeline, since no reader can see it in a table.

<a id="sec_5_2_3"></a>

### 5.2.3 The Retrieval Pipeline

**Definition.** The retrieval pipeline converts documents and records into searchable passages with their attributes.

**Purpose.** It keeps the knowledge of a system complete, current and permitted.

**What it includes.** Recognition of new, changed and deleted documents. Extraction of text, tables and images. Division into passages. Attributes: source, version, validity, language, permission. Computation of embeddings. Publication of the index as a version. Deletion as an equal operation, with proof. Measurement of the time from the change of a document to its appearance in answers. <a href="ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a> treats the content of these steps.

**Why it is needed.** The first filling of an index is done in a day. The daily maintenance is the real work, and in particular deletion. An index without deletion remembers every withdrawn rule. In one of the retailer’s first prototypes, 11% of the passages came from documents that no longer existed. Search preferred them, as they were longer and more detailed.

<a id="sec_5_2_4"></a>

### 5.2.4 The Evaluation Pipeline

**Definition.** The evaluation pipeline creates, checks and manages the cases with which a system is judged.

**Purpose.** It provides an independent standard that grows with operation.

**What it includes.** Selection from real operation by chance and by difficulty. Removal of personal data. Confirmation by experts. Assignment to groups. Division into cases for development and cases for acceptance. Protection against leaks into the other two pipelines, through identifiers and a comparison of content. A version for each published set. Renewal by a fixed share per quarter.

**Why it is needed.** Evaluation cases are often stored in a spreadsheet of a person who has already changed teams. They are the most valuable data set of the system, since they contain the judgement of the business. They deserve at least the same care as the training data. They also deserve a lock, because everyone who improves the system would like to use them.

<a id="sec_5_2_5"></a>

### 5.2.5 The Same Logic in Learning and in Operation

**Definition.** Consistency between training and operation means that values are computed in the same way at both points.

**Purpose.** It prevents a model from seeing something in operation that it did not learn.

**What it includes.** A single implementation of each transformation, used in both paths. Recording of the values that were actually used in operation, and use of these records for the next training. Comparison of distributions between the two paths. Attention to details: rounding, time zones, missing values, order of processing. For retrieval, the same applies: the question must be processed with the same embedding model and the same normalization as the documents.

**Why it is needed.** The data scientists compute the average of the last seven days in the analysis environment, including today. The developers compute it in the service, without today. Both are sensible. The model is wrong by 6%, and the search for the cause takes three weeks. The difference is known in the literature as skew between training and serving, and it has remained one of the most frequent causes of disappointment.

**Example.** The first model for substitutes reached 78% acceptance in the test and 69% in the pilot. The team compared the values in both paths for 500 cases. The feature “price difference” was calculated in training with the price of the day of the order. In operation, the current price was used, including promotions. On promotion days, cheap substitutes appeared expensive and vice versa. After both paths used the same function, acceptance in operation was 77%. The recorded values from operation have been the basis for training ever since.

> [!WARNING]
>
> ### Common Pitfall
>
> Random division of data that belong together. A customer writes four messages about one order. Three are placed in the training set and one in the test set. The model recognizes the case, and the result looks excellent. Divide by customer, order, document or time, depending on what connects the records.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often a pipeline runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed schedule | Regular changes, moderate timeliness | Simple and predictable; between two runs the data age |
> | On each change | Rules, prices, withdrawals | Fresh within minutes; load peaks, order of events matters |
> | On demand after a signal | Expensive training, slow changes | Work only when needed; the signal must be reliable |

<a id="sec-feature-embedding-stores"></a>

## 5.3 Feature and Embedding Stores

Some prepared data are used by several systems. Specialized stores keep them ready. This section explains what they do and when an ordinary database is sufficient. <a href="#fig-5-3">Figure 5.3</a> shows that one definition in code produces the history for training, the current values for operation and the vectors for search, so the three cannot drift apart.



<a id="fig-5-3"></a>

![One definition serves training, operation and search](../../assets/diagrams/rendered/ch05-stores.png)

*Figure 5.3: One definition serves training, operation and search*



<a id="sec_5_3_1"></a>

### 5.3.1 Features and Their Reuse

**Definition.** A feature is a prepared value that describes a property of an object for a model, such as sales of the last seven days.

**Purpose.** Reuse saves work and makes models comparable.

**What it includes.** Name, meaning, calculation, unit, owner, freshness and permitted purposes. A single definition in code. A catalogue in which others can find it. Statistics on its distribution, so that changes are noticed. A list of the models that use it. For features on people, the permission from <a href="#sec_5_1_4">Section 5.1.4</a> applies to every new use.

**Why it is needed.** In the third forecasting project, somebody computes the average temperature of a region for the third time, slightly differently each time. Three models then disagree about the weather. A shared definition avoids the discussion. It also shows who will be affected if the calculation changes.

<a id="sec_5_3_2"></a>

### 5.3.2 The Feature Store

**Definition.** A feature store manages features and supplies them for training with historical values and for operation with current ones.

**Purpose.** It guarantees that both paths use the same values.

**What it includes.** An offline part with long history for training. An online part with short response times. The ability to restore the state at a certain moment in the past. Computation from events or in batches. A catalogue and access control. The effort is considerable. It is worthwhile with several models that share features and need them within milliseconds. For one nightly model, a table with a date is sufficient.

**Why it is needed.** The restoration of a past state is the hardest part and the most frequently underestimated. “What did we know about this product at 10:14 on 3 May?” cannot be answered from an ordinary table that is overwritten. A store with this ability prevents leaks from the future by design and not by attention.

<a id="sec_5_3_3"></a>

### 5.3.3 The Vector Store

**Definition.** A vector store holds embeddings and finds the ones most similar to a given one, together with their attributes.

**Purpose.** It makes search by meaning possible in large collections.

**What it includes.** Index structures that search approximately and quickly. Filters by attributes, such as permission, language or validity. Insertion and deletion during operation. The version of the embedding model as an attribute of every vector. Combination with search by words. Many databases offer these functions as an extension. For up to a few million passages, this is usually sufficient and spares an additional system.

**Why it is needed.** A specialized product is chosen quickly, since every introduction to the subject begins with one. The enterprise then has another system with its own backups, access rules and nightly calls. The question should be reversed: what is the existing database unable to do? Often it is only one thing, and it does not matter at the present size.

<a id="sec_5_3_4"></a>

### 5.3.4 Changing the Embedding Model

**Definition.** The change of an embedding model requires that all stored vectors be recomputed, because vectors of different models are not comparable.

**Purpose.** Planning for it prevents a purchase decision from becoming permanent by accident.

**What it includes.** Original texts are always kept, so that everything can be recomputed. Construction of a second index beside the first. Comparison with evaluation cases for search. Switching at one moment, with a way back. Calculation of duration and cost: 600,000 passages take a few hours and rarely cost more than a small amount. The same procedure applies for a new division of the texts. A mixed index with two models is not possible, unless the provider guarantees a common space for a family of models.

**Why it is needed.** Providers retire embedding models as they retire others. An organization with 40 indexes and without the original texts then has a serious problem. If the pipeline can rebuild any index from its source at the push of a button, the change is an ordinary Tuesday. This is the best test of whether a retrieval pipeline has really been finished.

<a id="sec_5_3_5"></a>

### 5.3.5 Protection of Derived Data

**Definition.** Derived data are features, embeddings, summaries and caches that were created from original data.

**Purpose.** Protecting them prevents a secured original from having an unsecured shadow.

**What it includes.** The same confidentiality level as the original. Embeddings are not anonymous: parts of the original text can be reconstructed from them under certain conditions. Deletion reaches all derivatives, by means of an identifier of the original. Caches with an expiry. Separation of tenants. No export of vectors to test environments without examination. [Section 14.5 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-securing-analytics) covers the protection of analytics and data products.

**Why it is needed.** A personnel file is protected by three access rules. Its passages lie as vectors and plain text in an index that every developer can read. Nobody intended this, for the index was considered a technical detail. Derived data have no natural owner and are therefore the first to be forgotten, in protection as well as in deletion.

**Example.** The retailer planned a separate vector database for five assistants. An architect measured the needs: 1.4 million passages in total, about 30 searches a second at peak times and updates every hour. The existing relational database with an extension answered in 45 milliseconds and could filter by permission in the same query. The special product answered in 12. Compared with a model that takes 1,400 milliseconds, the difference was irrelevant. The additional system was postponed. The decision record names 20 million passages as the trigger for a new examination.

> [!WARNING]
>
> ### Common Pitfall
>
> A store before there is anything to share. A team introduces a feature store with great effort for its first model. Two years later, it still serves one model, and three people maintain it. Begin with a versioned table and one shared function. Introduce the store when a second team asks for the same feature.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where embeddings are stored.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Extension of the existing database | Up to some million passages, filters matter | One system, familiar operation; limits at very large scale |
> | Existing search engine with vectors | Search by words is already in use | Hybrid search in one place; tuning requires experience |
> | Specialized vector store | Very many passages, high rate of queries | Best performance; one more system to protect and run |

<a id="sec-quality-lineage-versioning"></a>

## 5.4 Data Quality, Lineage and Versioning

The behaviour of an AI system can only be explained if its data can be explained. This section describes how quality is checked, origin recorded and a state preserved.

At enterprise level, the *Enterprise AI Governance Handbook* covers data products and the promises of a data contract in [Section 17.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch17-data-and-knowledge-foundations.md#sec-data-products-contracts). <a href="#fig-5-4">Figure 5.4</a> shows the chain of records that leads from an answer back to the owner of the document, which answers who was affected by a withdrawal.



<a id="fig-5-4"></a>

![From an answer back to the original record](../../assets/diagrams/rendered/ch05-lineage.png)

*Figure 5.4: From an answer back to the original record*



<a id="sec_5_4_1"></a>

### 5.4.1 Checks in the Pipeline

**Definition.** Data checks are automatic tests that examine data against expectations at defined points of a pipeline.

**Purpose.** They stop bad data before a model turns them into good-looking results.

**What it includes.** Four levels. Structure: fields, types, mandatory values. Content: ranges, permitted values, relationships. Distribution: has the average or the share of missing values shifted compared with last week? Purpose: does the result still pass a small set of evaluation cases? For each check, a reaction: continue with a note, use the last good state or stop. The <span data-source="iso-iec-5259-series">ISO/IEC 5259 series</span> describes measures and processes of data quality for analytics and machine learning.

**Why it is needed.** A program crashes when a field is missing. A model takes the gap as information and continues. That is why the check has to be stricter than for ordinary software and not more lenient. The third level is the most valuable one. Most damage arises from data that are formally perfect and have simply changed.

<a id="sec_5_4_2"></a>

### 5.4.2 Quality Relative to the Task

**Definition.** Task-related quality judges data by their effect on the result of the system.

**Purpose.** It directs effort to defects that matter.

**What it includes.** An experiment for each suspected defect: what happens to the result if it is repaired for 100 cases? Ranking by effect. Tolerance for harmless defects. Special attention to groups with few data. A distinction between random errors, which often do less damage, and systematic ones, which are learned. The table shows defects and their typical effect.

<a id="tbl-5-3"></a>



Table 5.3: Data defects and their effect on a forecast and a grounded answer

| Defect | Forecast | Grounded answer |
|:---|:---|:---|
| Typing errors | Hardly any effect | Little effect |
| Outdated records | Slow loss of accuracy | Confidently wrong answers |
| Missing values in one region | Weak results there | Refusals or inventions |
| Duplicates | Too much weight for some cases | Several contradictory passages |
| Changed meaning of a field | Severe and hard to find | Depends on the use of the field |



**Why it is needed.** Data quality programmes try to improve everything, and they end when the budget ends. The question of the effect reverses the approach. For the forecast of fresh food, the spelling of supplier names was irrelevant, and the time of the last delivery decisive. Nobody had known this before the experiment with 100 cases.

<a id="sec_5_4_3"></a>

### 5.4.3 Lineage

**Definition.** Lineage documents from which sources and through which steps a data set, an index, a model or an answer arose.

**Purpose.** It allows questions in both directions: where does this come from, and what depends on it?

**What it includes.** Automatic recording by the pipelines. Identifiers of runs, versions and records. Backwards: from an answer to the passage, the document, its version and its owner. Forwards: from a withdrawn document to all indexes, models and answers. Different levels of detail: for training, the version of the data set is often enough; for answers, the single passage is needed. The question of who reads the lineage determines its form.

**Why it is needed.** A supplier recalls a data sheet because of an incorrect temperature. Which assistants have used it, and who received this answer? With lineage, the question takes ten minutes. Without it, the answer is a guess or a general warning to everyone. Data protection asks the same question in a different form when somebody requests deletion.

<a id="sec_5_4_4"></a>

### 5.4.4 Versions of Data

**Definition.** Data versioning preserves the exact state of a data set at the time of its use under a unique name.

**Purpose.** It makes results repeatable and comparisons fair.

**What it includes.** For small sets, such as evaluation cases, a copy in the repository. For large sets, a table format with snapshots, or a time-based query. For sources outside your control, a copy of what was read. A connection between the version and the release of the system. Retention only as long as there is a purpose, because deletion duties apply to versions as well. A procedure for removing a person from old versions.

**Why it is needed.** Two runs of an evaluation give 91% and 88%. Has the system become worse, or have the cases changed? Without versions, both explanations are possible, and the discussion ends with the louder voice. With them, the question is answered before it is asked.

<a id="sec_5_4_5"></a>

### 5.4.5 Representativeness

**Definition.** Representativeness means that data reflect the cases, people and conditions for which the system is used.

**Purpose.** It protects groups and situations that are rare in the data and real in life.

**What it includes.** A comparison between data and the actual users by region, language, season, product and channel. Naming of gaps. Three ways of dealing with them: collect more, weight, or limit the scope. Attention to records that only show part of reality. Sales figures show what was sold and not what customers wanted. Complaints show those who complained. Repeated comparison during operation, since users change.

**Why it is needed.** Data are a trace of past behaviour, including its gaps. An assistant trained and tested with e-mails knows customers who write e-mails. Those who telephone because writing is difficult for them do not appear. The system then works worst for the people who would have needed it most, and no measure shows it.

**Example.** The check of distributions in the forecasting pipeline raised an alarm on a Monday: the share of days with zero sales had doubled in 14 stores. All values were formally correct. An employee called one of the stores and learned that the bakery department was being renovated. Without the alarm, the model would have learned that nobody in these towns eats bread. The 14 stores were excluded from training for the period. The check had cost two hours of development in the previous year.

> [!WARNING]
>
> ### Common Pitfall
>
> Cleaning until the data look nice. Outliers, contradictions and incomplete records are removed because they disturb. In operation, they come back every day, and the system has never seen them. Remove what is wrong. Keep what is only inconvenient, and mark it as difficult.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens when a data check fails.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Stop and use the last good state | Consequences of wrong data are serious | Safe; the state ages, so its age must be limited |
> | Continue and mark | Small deviations, tolerant use | No interruption; marks must be read by somebody |
> | Exclude the affected part | Defect limited to a store, language or source | Most users are unaffected; exclusion must be visible |

*Developed as a case:* [Our best figures were our worst weeks](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/fresh-food-forecast/index.html).

<a id="sec-feedback-data"></a>

## 5.5 Feedback Data

In operation, a system produces new data about itself. They can improve it or deceive it. This section shows which signals are worth something and how they become usable. <a href="#fig-5-5">Figure 5.5</a> shows that an expert examines each signal before it changes a source, a case or a training example, and that sometimes the right answer is to change nothing.



<a id="fig-5-5"></a>

![A signal becomes knowledge only after examination](../../assets/diagrams/rendered/ch05-feedback.png)

*Figure 5.5: A signal becomes knowledge only after examination*



<a id="sec_5_5_1"></a>

### 5.5.1 Kinds of Signals

**Definition.** Feedback signals are observations in operation that say something about the quality of a result.

**Purpose.** They replace the missing exception: they show where an answer did not help.

**What it includes.** *Explicit* signals, such as a thumb or a comment. *Implicit* ones, such as a repeated question, an abandoned conversation, a copied text or a call shortly afterwards. *Corrections*, in which a person changes the result. *Outcomes*, which become known later, such as the actual sale or a complaint. The table compares them.

<a id="tbl-5-4"></a>



Table 5.4: Kinds of feedback signals: quantity and reliability

| Signal | Quantity | Reliability |
|:---|:---|:---|
| Thumb up or down | Few, often under 2% of cases | Low, influenced by mood and wording |
| Repeated question, call | Many | Medium, needs interpretation |
| Correction by an expert | Medium | High, if time was available |
| Actual outcome | Complete, but delayed | Very high for estimates |



**Why it is needed.** The thumb is built first, as it is easy. It is pressed by the very satisfied and the very annoyed. The correction, by contrast, contains the right answer. A design that captures what employees change in a draft receives several hundred lessons a day without asking anybody for anything.

<a id="sec_5_5_2"></a>

### 5.5.2 Capturing Corrections

**Definition.** Capturing corrections means that changes by people are recorded together with the original result and its context.

**Purpose.** It turns daily work into confirmed examples.

**What it includes.** Original, change, configuration, sources and time. A quick selection of the reason: wrong, incomplete, tone, not needed. No additional work for employees beyond one tap. A distinction between correction and taste, for instance through comparison of several people. Agreement with employee representatives, because corrections also reveal something about those who make them. Evaluation without reference to people.

**Why it is needed.** Employees correct the same error every day and consider it normal. Without recording, the team never learns of it. In the service copilot, employees had changed “Dear customer” to the name 9,000 times before somebody looked at the changes. The repair took ten minutes.

<a id="sec_5_5_3"></a>

### 5.5.3 From a Signal to a Case

**Definition.** The examination of feedback turns raw signals into confirmed cases with a cause.

**Purpose.** It prevents noise from being learned as truth.

**What it includes.** A weekly selection: all serious cases, a random part of the others. Assessment by an expert: was the answer really wrong? Assignment to a cause, as described in <a href="ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">Chapter 3</a>. Decision on use: repair of a source, evaluation case, training example or nothing. Removal of personal data. A note to the person who reported it. The volume is limited to what people can examine, typically 50 to 100 cases a week.

**Why it is needed.** About a third of the negative thumbs in the retailer’s store assistant referred to correct answers. The rule itself was unpopular. Whoever had trained the model with these thumbs would have taught it to invent more pleasant rules. Between a signal and learning, there must be a person who understands the matter.

<a id="sec_5_5_4"></a>

### 5.5.4 Feedback Loops

**Definition.** A feedback loop arises when a system influences the data from which it later learns or by which it is judged.

**Purpose.** Recognizing it prevents a system from confirming itself.

**What it includes.** Typical forms. A recommendation is bought because it was shown. A forecast of low demand leads to a small order, so little is sold. A filter rejects cases, and nobody learns whether they were good. Countermeasures: a small random share without the influence of the system. Recording of what was shown and not only of what was chosen. Comparison groups. Correction of the data for sold-out periods, as described in <a href="ch09-predictive-ml-solutions.md#sec-predictive-ml">Chapter 9</a>.

**Why it is needed.** A self-confirming system looks better every month. The forecast agrees with the sales, since it has caused them. Only an outside view shows that customers stood in front of empty shelves. A share of 2% to 5% of decisions without the influence of the model is the price for still knowing the truth.

<a id="sec_5_5_5"></a>

### 5.5.5 Retention and Rights

**Definition.** Rules for retention determine how long feedback and operating records are kept, in which form and for which purpose.

**Purpose.** They limit the risk of the data set that grows fastest.

**What it includes.** Short periods for complete texts, for example 30 days. Longer ones for numbers without content. Confirmed cases without personal data for as long as the system lives. Access for few people, recorded. Deletion on request, across all copies. No use for a new purpose without examination. Information for users that their inputs are used for improvement, and an option to object where required. [Section 16.4 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-retention-deletion) covers retention and deletion.

**Why it is needed.** Conversations contain what people would never enter in a form: illness, quarrels, worries about money. A complete archive is a treasure for improvement and a disaster after a leak. Most of its value lies in the few hundred examined cases. The rest can be deleted after a month, and hardly anyone will miss it.

**Example.** The invoice reader received about 700 manual corrections a week. In the first months, they were stored and ignored. Then an accountant looked at 100 of them for two hours every week. After four weeks, a pattern was clear: 41% of the corrections concerned three suppliers who printed the delivery date above the invoice date. Three examples in the instruction solved it. Corrections fell to about 420 a week. The most effective instrument of improvement had been a person with a list and two hours of time.

> [!WARNING]
>
> ### Common Pitfall
>
> Automatic learning from users. The system is retrained every night with everything that users have confirmed. A few users who confirm carelessly or with bad intent are enough to change it. Let people examine before the system learns, and keep every version, so that a bad night can be undone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what is mainly done with confirmed feedback.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Repair sources and rules | Causes lie in the knowledge | Permanent benefit for all users; depends on the business |
> | Add evaluation cases | Always, for a part | Protects against relapse; the set must be cleaned |
> | Use as training examples | Large, stable volume of corrections | Improves behaviour; strict separation from evaluation needed |

<a id="sec-data-flows-two-systems"></a>

## 5.6 Worked Example — The Data Flows of Two AI Systems

**Context and constraints.** The retailer wanted to use the same data platform for two of its most important AI systems. The order assistant answers customers and needs order data within seconds. The fresh-food forecast calculates 1.3 million quantities every night and needs three years of history. Two teams had begun to build separate pipelines. The data team of nine people could support one approach but not two. Personal data had to be deleted within 30 days of a request.

**Alternatives considered.** The architects compared three divisions of labour.

<a id="tbl-5-5"></a>



Table 5.5: Divisions of labour compared for the data flows of two systems

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Separate pipelines per system | Full freedom for each team | Rejected: double work, two deletion procedures |
| One common pipeline for everything | One procedure | Rejected: seconds and nights do not fit together |
| Common sources, checks and lineage, separate last step | Reuse without coupling | Chosen |



**Outcome.** Sources, contracts, checks and lineage became common. Only the last step is separate. The table shows the two profiles.

<a id="tbl-5-6"></a>



Table 5.6: Data profiles of the order assistant and the fresh-food forecast

| Property | Order assistant | Fresh-food forecast |
|:---|:---|:---|
| Access to current data | Query at the moment of need | Nightly load until 02:00 |
| Knowledge | 420 passages of customer policies | None |
| Training data | None, model of a provider | Three years of sales, weather, promotions |
| Evaluation | 1,100 cases, by contact reason | Comparison with actual sales, by product group |
| Feedback | Hand-overs, repeated contacts, samples | Waste and sold-out times |
| Personal data | Yes, deleted after 90 days, and within 30 days of a request | None, totals per store |



<a href="#fig-5-6">Figure 5.6</a> shows that the order assistant and the fresh-food forecast share 11 of the 17 data contracts and the checks, while a wall keeps the 1,100 evaluation cases out of the index.



<a id="fig-5-6"></a>

![Common beginning, separate last step and a wall in front of the evaluation](../../assets/diagrams/rendered/ch05-retailer-flows.png)

*Figure 5.6: Common beginning, separate last step and a wall in front of the evaluation*



**Costs and measures.** The common part took 14 weeks and replaced an estimated 22 weeks of separate work. Eleven of the 17 data contracts served both systems. A test of the deletion procedure found all copies of a test person in 40 minutes. The checks stopped nine faulty deliveries in the first quarter, seven of them before six o’clock in the morning.

**Failure scenario.** The team of the order assistant had a good idea. Employees in the service centre confirmed or corrected answers every day. The best 1,200 pairs of question and confirmed answer were added to the search index, so that the assistant could use them as models. The next evaluation run brought a leap: correct answers rose from 88% to 97%. The improvement was reported to the steering group, and the date for the next extension was brought forward by six weeks.

In operation, nothing improved. The weekly sample stood at 87%, and two weeks later at 84%. For a while, the team suspected the assessors. Then a developer searched the index for the text of an evaluation case, and found it word for word, with its answer. The evaluation cases had been drawn from the same confirmed conversations as the new examples. Of 1,100 cases, 760 were in the index. The assistant had not learned to answer. It had received the solutions. The decline in operation had a second cause. Confirmed answers from spring contained the old delivery times, and the search preferred them to the current policy.

The 1,200 pairs were removed on the same day, and the reported result was corrected in writing. The team rebuilt the evaluation set with 1,100 new cases, which took two people three weeks. Since then, a wall has stood between the pipelines. Every record carries its role, and the publication of an index fails if a passage resembles an evaluation case too closely. Confirmed answers are used again today, as hints for policy owners and not as knowledge. The steering group added a question to its agenda that is asked whenever a value rises by more than five points at once: “Who has checked the data?”

> [!NOTE]
>
> ### Review Checklist — Data Architecture for AI Systems
>
> - □ Every data set has one role: knowledge, training, evaluation or operating record.
> - □ Every source has an owner, a contract and a rule for contradictions.
> - □ Purpose and permission are attributes that the pipeline checks.
> - □ Training uses only information that was known at the time of the decision.
> - □ The same code computes values for training and for operation.
> - □ Deletion reaches indexes, features, caches and versions, with proof.
> - □ Distribution checks compare each delivery with the recent past.
> - □ An answer can be traced to its passage, document, version and owner.
> - □ Evaluation cases are technically separated from training data and indexes.
> - □ Feedback is examined by people before the system learns from it.

*Developed as a case:* [Seven degrees for minced meat](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/food-safety-knowledge/index.html).

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- Data problems grow on their way through the system and appear at the end.
- Four roles of data have different requirements, and a data set should have only one.
- An owner and a contract make a source dependable.
- Leaks from the future or from the evaluation produce excellent and worthless results.
- Embeddings and other derived data need the same protection as their origin.
- Judge data quality by its effect on the task.
- Corrections by experts are the most valuable feedback, once somebody has examined them.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  Why is permission to search a document not sufficient for training with it (<a href="#sec-data-sources-ownership">Section 5.1</a>)?
2.  What must be avoided when data are divided into training and test sets (<a href="#sec-pipelines">Section 5.2</a>)?
3.  Why must the original texts of an index be kept (<a href="#sec-feature-embedding-stores">Section 5.3</a>)?
4.  Which level of data checks finds changes that are formally correct (<a href="#sec-quality-lineage-versioning">Section 5.4</a>)?
5.  How could the leap from 88% to 97% have been recognized as suspicious on the same day (Section 5.6)?

<a id="sec_5_8"></a>

## 5.8 Further Reading

<!-- library:further-reading ch05 -->

- Sambasivan, N. et al. “‘Everyone Wants to Do the Model Work, Not the Data Work’: Data Cascades in High-Stakes AI”. *CHI Conference on Human Factors in Computing Systems*, 2021.
- Huyen, C. *Designing Machine Learning Systems*. O’Reilly Media, 2022.
- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 
- Tranquillin, M., Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O’Reilly Media, 2023.
- Lakshmanan, V., Robinson, S. and Munn, M. *Machine Learning Design Patterns*. O’Reilly Media,
  2020. 
- ISO/IEC 5259 series. *Artificial intelligence — Data quality for analytics and machine learning (ML)*, Parts 1 to 5. 2024 and 2025.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.

<!-- /library -->

- Section 5.1 in the data trilogy: *Data Governance Handbook*, [Section 3.2, Owners, Stewards and Custodians](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch03-operating-model-roles-and-stewardship.md#sec-owners-stewards-custodians).
- Section 5.2 in the data trilogy: *Data Engineering Handbook*, [Section 20.1, Feature Pipelines](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch20-data-pipelines-for-machine-learning.md#sec-feature-pipelines) and [Section 21.1, Extracting Documents from Storage](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch21-building-ingestion-for-retrieval.md#sec-extracting-documents).
- Section 5.3 in the data trilogy: *Data Architecture Handbook*, [Section 20.1, Feature Stores](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch20-data-architecture-for-ai.md#sec-feature-stores) and [Section 9.3, Dedicated, Integrated and Library Vector Stores](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch09-vector-databases-and-indexes.md#sec-kinds-of-vector-stores).
- Section 5.4 in the data trilogy: *Data Governance Handbook*, [Section 9.4, Impact Analysis](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch09-lineage-provenance-and-traceability.md#sec-impact-analysis); *Data Engineering Handbook*, [Section 20.3, Versioning Training Data](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch20-data-pipelines-for-machine-learning.md#sec-versioning-training-data).
- Section 5.5 in the data trilogy: *Data Architecture Handbook*, [Section 20.5, Evaluation and Feedback Data](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch20-data-architecture-for-ai.md#sec-evaluation-and-feedback-data).

---

← [4. Model Selection and Sourcing](ch04-model-selection-and-sourcing.md) · [Contents](../../README.md) · [6. Retrieval and Knowledge Architecture](ch06-retrieval-and-knowledge-architecture.md) →
