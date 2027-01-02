← [3. Solution Patterns and Selection](ch03-solution-patterns-and-selection.md) · [Contents](../../README.md) · [5. Data Architecture for AI Systems](ch05-data-architecture-for-ai-systems.md) →

<a id="sec-model-selection-sourcing"></a>

# 4. Model Selection and Sourcing

Every few weeks, a new model is presented with tables in which it surpasses all others. For an architect, this news is less important than it seems. The question is not which model is the best but which one is sufficient for a certain task, under certain conditions, at a justifiable price. It also matters how easily the answer can be revised. This chapter gives an overview of model families as far as an architect needs it. It describes criteria for the choice and a procedure for comparing models with your own data. It then discusses where a model runs: with a provider, in the enterprise’s own environment or on a device. Finally, it explains when it is worth adapting a model. The closing case chooses models for the store assistant. The comparison was careful, and it still missed a third of the employees.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A model must be chosen, and the arguments come from public rankings.
> - The current model works, and the costs grow with every new user.
> - Data may not leave a region, a country or a building.
> - A team plans to train or tune a model of its own.
> - A provider has announced the end of the version that you use.

> [!TIP]
>
> ### Key Takeaway
>
> Choose models with your own cases, for each group of users, and record the numbers. Use the smallest model that meets the requirements. Treat the choice as temporary, and invest in the comparison and not in the loyalty to a model.

<a id="sec-model-families-modalities"></a>

## 4.1 Model Families and Modalities

An architect does not need to know how a model is trained. It is necessary to know which properties follow from its construction. This section explains the terms that appear in every decision about models.

At software level, the *AI Software Engineering Handbook* covers tokens, context and sampling from the view of the engineer in [Section 2.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch02-how-models-and-coding-agents-behave.md#sec-tokens-context-sampling). <a href="#fig-4-1">Figure 4.1</a> shows four properties of a model, each paired with the design answer it calls for, such as supplying sources because the model has none.



<a id="fig-4-1"></a>

![Properties of a model that shape the design around it](../../assets/diagrams/rendered/ch04-model-properties.png)

*Figure 4.1: Properties of a model that shape the design around it*



<a id="sec_4_1_1"></a>

### 4.1.1 How a Language Model Works

**Definition.** A language model estimates which piece of text is likely to follow a given text, and it generates output by repeating this step.

**Purpose.** This simple idea explains many properties that surprise users.

**What it includes.** Text is divided into tokens, often parts of words. The model computes a probability for each possible next token and selects one. Most current models use the transformer architecture, which Ashish Vaswani and others presented in 2017. Its attention mechanism lets each position take all earlier ones into account. After basic training on large amounts of text, further training teaches the model to follow instructions. Knowledge is stored in parameters and not in retrievable records. *Hands-On Large Language Models* explains the mechanism with many illustrations.

**Why it is needed.** Several consequences for design follow directly. Output is generated token by token, so long answers take longer. The model does not look anything up, so it cannot say where it knows something from. It continues patterns, so examples in the input have a strong effect. And it has no built-in signal for “I do not know this”. Whoever knows these four points is surprised less often.

<a id="sec_4_1_2"></a>

### 4.1.2 Tokens and the Context Window

**Definition.** The context window is the maximum number of tokens that a model can take into account in one call, including input and output.

**Purpose.** It limits what the model can see, and it is the unit of cost and time.

**What it includes.** Instructions, history, retrieved passages, tool descriptions, the question and the answer share the window. Large windows allow whole manuals. Quality often declines before the limit is reached (<a href="ch07-context-architecture.md#sec-context-architecture">Chapter 7</a>). The number of tokens per sentence depends on the language. Aleksandar Petrov and others showed that the same content can need several times as many tokens in some languages as in others. Those languages are then more expensive, slower and leave less room.

**Why it is needed.** Estimates are usually made in English and with short examples. In operation, the text is longer, comes in several languages and contains tables. The bill is then twice as high as planned. A measurement of tokens with 50 real cases per language takes an hour and belongs at the beginning.

<a id="sec_4_1_3"></a>

### 4.1.3 Reasoning Models

**Definition.** Reasoning models generate intermediate steps before they answer, and they were trained to use them.

**Purpose.** They solve tasks with several dependent steps more reliably.

**What it includes.** More computing time per answer, often adjustable. Strengths in planning, mathematics, code and weighing of several conditions. Little or no advantage in simple extraction, classification or wording. The displayed reasoning is not necessarily the real cause of the answer, so it must not be used as an explanation for a decision. Costs per case vary strongly, because the model determines the length of its work itself.

**Why it is needed.** These models are impressive and are therefore used everywhere. For a question about opening hours, eight seconds of reflection are a disadvantage. For the check of a contract against 12 conditions, they are a gain. The choice of effort per step has become a design decision of its own, comparable to the choice of the model.

<a id="sec_4_1_4"></a>

### 4.1.4 Images, Speech and Documents

**Definition.** Multimodal models process or generate several kinds of content, such as text, images, audio and video.

**Purpose.** They open tasks in which the information is not available as text.

**What it includes.** The table shows typical uses with their weak points. Before a multimodal model is used, a specialized one should be examined, for example for text recognition or speech. Combinations are frequent: a specialized model reads, and a general one understands. Images and speech contain more personal data than text. A photo of a damaged parcel shows an address, and a voice can identify a person.

<a id="tbl-4-1"></a>



Table 4.1: Modalities beyond text: typical uses and weak points

| Modality | Typical use | Weak point |
|:---|:---|:---|
| Scanned documents | Invoices, delivery notes | Blurred characters are completed plausibly |
| Photos | Damage, shelves, products | Counting, small details, lighting |
| Speech to text | Calls, spoken questions | Dialects, noise, names |
| Text to speech | Telephone, accessibility | Numbers, abbreviations, tone |
| Generated images | Drafts, campaigns | Text in images, rights, disclosure |



**Why it is needed.** In stores, warehouses and calls, most information does not exist as text. A system that expects typed questions excludes people who are holding a box. On the other hand, each modality adds its own errors. They multiply with those of the language model, so they must be measured separately.

<a id="sec_4_1_5"></a>

### 4.1.5 Embedding and Specialized Models

**Definition.** Specialized models perform one narrow task, such as representing texts as vectors, sorting search results or recognizing categories.

**Purpose.** They take over steps for which a large generative model is too slow or too expensive.

**What it includes.** Embedding models turn content into numbers, so that similar content lies close together. Rerankers judge how well a passage fits a question. Classifiers detect language, topic or risk. Forecasting models estimate quantities. Many have fewer than a billion parameters and run on ordinary servers. Some recent embedding models and rerankers have several billion and need an accelerator. In most systems, several of them work beside one generative model.

**Why it is needed.** The large model receives the attention, and the small ones often decide on quality. In a system with retrieval, a better embedding model can bring more than a better language model. A change of the embedding model, however, requires that the complete index be computed anew. That makes it one of the less reversible decisions.

**Example.** The retailer measured which model types were in operation in its 12 funded uses. There were 31 models: nine generative, seven for embeddings, four rerankers, eight classical ones and three for speech or documents. The nine generative models caused 94% of the costs and appeared in every presentation. Then the team exchanged one of the inconspicuous rerankers. The share of correct answers in three assistants rose by two to four points at once.

> [!WARNING]
>
> ### Common Pitfall
>
> Asking the model about itself. Teams ask a model for its version, its knowledge date or the reason for an answer, and they document the reply as a fact. The model writes what usually follows such a question. Take versions from the interface, and take reasons from the trace.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the type of model for a step.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Specialized small model | Narrow, frequent step | Fast and cheap; one more part to maintain |
> | General model without long reasoning | Language task with variety | Good compromise; the standard choice for beginning |
> | Reasoning model | Several dependent conditions, few cases | Better results; variable cost and noticeable delay |

<a id="sec-selection-criteria"></a>

## 4.2 Selection Criteria and Trade-offs

Models differ in more than quality. This section orders the criteria into those that exclude and those that weigh. It also shows how much public comparisons can contribute.

At enterprise level, the *Enterprise AI Governance Handbook* covers the range of sourcing options for models in [Section 18.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch18-sourcing-models-and-vendors.md#sec-sourcing-options). <a href="#fig-4-2">Figure 4.2</a> shows the order of choice, in which constraints exclude models before any comparison and the record names a second model and the triggers for a change.



<a id="fig-4-2"></a>

![Exclusion first, then comparison, then the smallest sufficient model](../../assets/diagrams/rendered/ch04-selection.png)

*Figure 4.2: Exclusion first, then comparison, then the smallest sufficient model*



<a id="sec_4_2_1"></a>

### 4.2.1 Exclusion Criteria

**Definition.** Exclusion criteria are conditions that a model must meet regardless of its quality.

**Purpose.** They reduce a market of hundreds of models to a handful before anyone tests.

**What it includes.** Permitted region of processing. No use of inputs for training by the provider. Approval in the model catalogue of the enterprise. Licence that permits the intended use. Languages and modalities. Minimum size of the context. Availability commitment. Remaining lifetime of the version. The criteria come from the constraints of <a href="ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">Chapter 2</a>. They are answered with yes or no and with a document as proof.

**Why it is needed.** Teams fall in love with a model during the test. When it turns out that it is only offered in another region, the criterion is suddenly discussed instead of the model. If exclusion comes first, no one has invested anything. The check takes half a day, since the platform has already answered most of the questions for the models in its catalogue.

<a id="sec_4_2_2"></a>

### 4.2.2 Criteria That Are Weighed

**Definition.** Weighed criteria describe properties that may be better or worse and are traded against each other.

**Purpose.** They make the choice between several permitted models comprehensible.

**What it includes.** The criteria in the table, always measured for the task at hand. The weight follows from the drivers of the requirements. Two criteria are frequently forgotten. Steerability means how reliably the model follows instructions and formats. Stability means how little the behaviour varies between runs and versions. [Section 19.4 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_4) treats the choice of model and platform for a complete solution.

<a id="tbl-4-2"></a>



Table 4.2: Criteria weighed in choosing a model and how each is measured

| Criterion | How it is measured |
|:---|:---|
| Task quality | Share of acceptable results per group |
| Steerability | Violations of format and instructions per 1,000 calls |
| Speed | Time to first token and to completion, 95th percentile |
| Cost | Euros per successful case, not per million tokens |
| Stability | Different results for identical input |
| Behaviour at the limits | Unnecessary refusals, invented answers |
| Dependence | Effort of changing to the second-best model |



**Why it is needed.** A price list compares tokens, and an enterprise pays for solved cases. A model with half the price per token that needs two attempts and longer instructions is not cheaper. The calculation per successful case can change the ranking. It also corrects the opposite error, in which an expensive model saves so much correction that it is the most economical.

<a id="sec_4_2_3"></a>

### 4.2.3 What Public Benchmarks Say

**Definition.** Public benchmarks are standardized sets of tasks with published results of many models.

**Purpose.** They give a first indication of which models deserve a test of their own.

**What it includes.** Tests of knowledge, reasoning, code, languages or usage of tools. Rankings by preference of users. Broad comparisons such as the *Holistic Evaluation of Language Models* by Percy Liang and others, which examines several qualities at once and not only correctness. Limitations: tasks can appear in training data. Tasks differ from yours. Small differences are within the uncertainty. Settings of the test are often chosen by the provider.

**Why it is needed.** Benchmarks are useful for the question “is this model in the right class?” and unsuitable for “is it right for us?”. A model may be first in mathematics and ignore an instruction about the return period. Two hours spent with your own cases say more than two days of reading tables. The tables save time only if they are read as a preliminary selection.

<a id="sec_4_2_4"></a>

### 4.2.4 The Smallest Sufficient Model

**Definition.** The smallest sufficient model is the cheapest and fastest one that meets all requirements with a margin.

**Purpose.** It prevents ability that nobody needs from being paid for in every case.

**What it includes.** A search from two directions. The strongest model shows what is possible. The smallest shows what is sufficient. Then instructions and context are optimized for the small one, since it reacts more sensitively. The margin takes care of new kinds of cases. If a small model fails only in some groups, routing helps: simple cases to the small one, others to the large one (<a href="ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">Chapter 17</a>).

**Why it is needed.** The large model of the prototype usually remains, because it works and nobody has a reason to look. With 2,000 cases a day, this is a matter of taste. With 200,000, it is a sum with six digits. Speed improves at the same time, and users notice this more than two points of quality.

<a id="sec_4_2_5"></a>

### 4.2.5 The Horizon of the Decision

**Definition.** The decision horizon is the period for which a model choice is made, together with the events that end it early.

**Purpose.** It adapts the effort of selection to the short life of models.

**What it includes.** An assumed period of nine to 18 months. Triggers: end of support, price change, new model with a clear advantage, new language or task. A pinned version, so that the date of the change is chosen by the team. A second model that has been tested and could take over. The estimated effort for the next change. This information belongs in the decision record.

**Why it is needed.** Some teams examine for four months and choose a model that is retired after eight. Others change every month and never have a stable baseline. A horizon helps both. It says that a good decision within two weeks is better than an excellent one after a quarter. The advantage lies in being able to repeat it.

**Example.** For product descriptions, five models passed the exclusion criteria. The strongest achieved 84% usable texts at 1.9 cents each. A medium one achieved 79% at 0.3 cents. Each unusable text cost an editor about 1.10 euros of rework. Including rework, a usable text therefore cost 19.5 cents with the strong model and 23.4 cents with the medium one. The expensive model was the cheaper one. For shortening the texts to 160 characters, the calculation gave the opposite result, since even the smallest model was almost always right.

> [!WARNING]
>
> ### Common Pitfall
>
> One model for everything. The team chooses the best model on average and uses it for each of the seven steps. Two steps would need a stronger one, and five would work with one that costs a twentieth. Decide per step, and limit the variety to three or four models that the platform supports.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the model choice is prepared for the future.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One model, change when necessary | Low criticality, small team | Little effort now; pressure at the end of support |
> | Second model tested with each release | Critical use | Change possible in days; double evaluation |
> | Second model with a share of real traffic | High availability required | Immediate switch; differences between answers must be accepted |

<a id="sec-comparing-models"></a>

## 4.3 Comparing Models on Your Own Data

A comparison is an experiment. It can be done in a week or produce wrong conclusions for months. This section describes a procedure that is fair, quick and repeatable.

At enterprise level, the *Enterprise AI Governance Handbook* covers due diligence on suppliers and models in [Section 18.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch18-sourcing-models-and-vendors.md#sec-vendor-model-due-diligence). <a href="#fig-4-3">Figure 4.3</a> shows that both models get their own adapted instruction and a blind assessment, so the comparison can be repeated with the next candidate.



<a id="fig-4-3"></a>

![A comparison that can be repeated with the next model](../../assets/diagrams/rendered/ch04-comparison.png)

*Figure 4.3: A comparison that can be repeated with the next model*



<a id="sec_4_3_1"></a>

### 4.3.1 The Comparison Set

**Definition.** The comparison set is a selection of cases that represents the task, its difficult parts and its groups of users.

**Purpose.** It ensures that the result applies to reality and not only to the test.

**What it includes.** 150 to 400 cases. A random part from real operation, which shows frequency. A chosen part with rare and dangerous cases. All relevant languages, channels and groups, with at least 30 to 50 cases each. Expected properties confirmed by the business. No cases that were used for writing the instructions. The set receives a version and an owner. <a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a> describes its management.

**Why it is needed.** The set determines the winner. Whoever selects cases by feeling selects the ones that came to mind, and these are usually in the language of the team. An hour of discussion about the composition of the set is worth more than any later statistics. The question for this hour is simple: who uses the system and does not appear here?

<a id="sec_4_3_2"></a>

### 4.3.2 Fair Conditions

**Definition.** Fair conditions give every model the same task, the same information and an instruction that suits it.

**Purpose.** They prevent the model for which the instruction was originally written from winning.

**What it includes.** The same context for all. For each model, a limited and equal time for adapting the instruction, for example half a day. The recommended settings of the provider. Several runs per case, in order to see the variation. Measurement of speed at the time of day and from the place of later use. Recording of all settings. Exclusion of cached results.

**Why it is needed.** The existing model has a home advantage, since hundreds of hours of fine work are in its instruction. A new model tested with the same text appears weaker than it is. The result “no change necessary” is then a self-fulfilling statement. Half a day of adaptation per candidate is a small price for a fair verdict.

<a id="sec_4_3_3"></a>

### 4.3.3 Judging the Results

**Definition.** The assessment determines for every output whether it is acceptable, using rules, people or models as judges.

**Purpose.** It turns hundreds of outputs into numbers that can be compared.

**What it includes.** Automatic rules for everything that can be checked exactly. People for content, without knowledge of which model has written the text. Two people for a part of the cases, in order to know how far they agree. A model as judge for large numbers, calibrated against the people. Pairwise comparison: “which of the two answers is better?” is easier to answer than a grade. Reasons for rejection are recorded.

**Why it is needed.** Assessors prefer longer and more polite texts, and they recognize the style of their favourite. Blind assessment removes a large part of this influence. The recorded reasons are the second result of the comparison. They show not only which model is better but also what the instruction lacks for all of them.

<a id="sec_4_3_4"></a>

### 4.3.4 Reading Differences

**Definition.** Reading differences means separating real distinctions between models from chance and from irrelevant advantages.

**Purpose.** It prevents a change that costs weeks and improves nothing.

**What it includes.** Comparison in pairs on the same cases: how many did only A solve, and how many only B? If 18 and 14, there is no real difference. If 31 and six, there is one. Results per group. The severity of errors, since a model with fewer errors can have worse ones. The table shows an example in which the average would have misled.

<a id="tbl-4-3"></a>



Table 4.3: Two models compared by group of cases

| Group            | Model A | Model B | Comment                |
|:-----------------|--------:|--------:|:-----------------------|
| All cases        |     91% |     93% | B appears better       |
| Returns          |     92% |     97% | B clearly better       |
| Food safety      |     98% |     88% | B misses the threshold |
| Dangerous errors |       0 |       2 | Decides against B      |



**Why it is needed.** The total line of a comparison is read first and often read alone. In the example, it leads to the wrong model. A team that begins with the lowest line and works its way upwards decides differently. The order in which numbers are presented is part of the procedure.

<a id="sec_4_3_5"></a>

### 4.3.5 A Comparison That Can Be Repeated

**Definition.** A repeatable comparison can be run again for a new model with little work and gives results that fit the earlier ones.

**Purpose.** It turns a one-time project into a permanent ability.

**What it includes.** Cases, instructions, settings and judges under version control. A single command or pipeline. Storage of all outputs, not only of the numbers. A report with a fixed structure. Costs per run, usually between ten and a few hundred euros. A date on which the cases are renewed. An open list of candidates that anyone may extend.

**Why it is needed.** The value of the first comparison is a decision. The value of the second is independence. When a provider announces a price increase, the enterprise can answer within two days whether it needs to be concerned. This changes conversations with suppliers more than any clause in a contract.

**Example.** The platform team of the retailer needed 19 working days for its first comparison of models. Half of the time was spent on cases, a quarter on assessment and the rest on discussions about conditions. The second comparison took six days and the fifth took one and a half. In the second year, 11 new models were examined. Two were adopted. Nine short reports ended with the sentence “no advantage for our tasks”. They cost less than 4,000 euros together and saved 11 meetings.

> [!WARNING]
>
> ### Common Pitfall
>
> The comparison by conversation. Five colleagues try out a new model for an afternoon and report that it “feels smarter”. Impressions are formed by style, speed and expectation. Use such an afternoon to find new test cases, and let the complete set decide about the model.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who judges the outputs of a comparison.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Experts, blind | Consequential task, up to 300 outputs per model | Reliable; one to two minutes per output |
> | Rules | Fields, numbers, formats | Exact and free; covers only a part |
> | Calibrated model judge | Many candidates, frequent repetition | Fast; needs regular checks against experts |

<a id="sec-hosted-self-hosted-edge"></a>

## 4.4 Hosted, Self-Hosted and Edge Models

The same model can run at a provider, in a rented cloud environment, in the enterprise’s data centre or on a device. The place changes cost, control and responsibility. This section compares the possibilities.

At enterprise level, the *Enterprise AI Governance Handbook* covers sourcing by layer and when to build, buy, partner or wait in [Section 2.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch02-ai-strategy-and-ambition.md#sec-build-buy-partner-wait). <a href="#fig-4-4">Figure 4.4</a> shows that the system keeps one interface while the model runs at a provider, on its own servers or on the device, each with a different trade-off.



<a id="fig-4-4"></a>

![The place of the model shifts control and responsibility](../../assets/diagrams/rendered/ch04-hosting.png)

*Figure 4.4: The place of the model shifts control and responsibility*



<a id="sec_4_4_1"></a>

### 4.4.1 Models as a Service

**Definition.** A hosted model is operated by a provider and used through an interface, with payment by consumption.

**Purpose.** It gives immediate access to strong models without the effort of running them.

**What it includes.** Access through the provider of the model or through a cloud platform. Payment per token, or reserved capacity for predictable load. Commitments on data use, storage and region. Quotas. A lifecycle of versions determined by the provider. Little influence on internal changes such as filters. The gateway of the enterprise lies in between, as the *Enterprise AI Governance Handbook* describes.

The three large cloud platforms offer the same building blocks under different names. The table helps to translate a design between them. It does not compare quality or price.

<a id="tbl-4-4"></a>



Table 4.4: Market examples of models as a service (December 2026)

| Building block | Amazon Web Services | Google Cloud | Microsoft Azure | Open source to run yourself |
|:---|:---|:---|:---|:---|
| Catalogue of hosted models | <span data-product="amazon-bedrock">Amazon Bedrock</span> | <span data-product="model-garden">Model Garden in Gemini Enterprise Agent Platform</span> (formerly Vertex AI) | <span data-product="microsoft-foundry-models">Microsoft Foundry Models</span> | Serving software for open-weight models, such as SGLang and <span data-product="vllm">vLLM</span> (<a href="#sec_4_4_2">Section 4.4.2</a>) |
| Runtime for agents | <span data-product="amazon-bedrock-agentcore">Amazon Bedrock AgentCore</span> | <span data-product="google-agent-engine">Agent Runtime</span> | <span data-product="microsoft-foundry-agent-service">Foundry Agent Service</span> | <span data-product="google-agent-development-kit">Agent Development Kit</span>, <span data-product="langgraph">LangGraph</span>, <span data-product="microsoft-agent-framework">Microsoft Agent Framework</span> |
| Filters for input and output | <span data-product="amazon-bedrock-guardrails">Amazon Bedrock Guardrails</span> | <span data-product="google-model-armor">Model Armor</span> | <span data-product="azure-ai-content-safety">Azure AI Content Safety</span> | <span data-product="llama-guard">Llama Guard</span>, <span data-product="nemo-guardrails">NeMo Guardrails</span> |
| Evaluation | <span data-product="amazon-bedrock-evaluations">Amazon Bedrock Evaluations</span> | <span data-product="google-gen-ai-evaluation-service">Agent Platform evaluations</span> | <span data-product="microsoft-foundry-evaluations">Foundry evaluations</span> | <span data-product="deepeval">DeepEval</span>, <span data-product="promptfoo">promptfoo</span>, <span data-product="ragas">Ragas</span> |
| Search over embeddings | <span data-product="amazon-opensearch-service">Amazon OpenSearch Service</span>, <span data-product="amazon-s3-vectors">Amazon S3 Vectors</span> | <span data-product="google-vector-search">Vector Search</span> | <span data-product="azure-ai-search">Azure AI Search</span> | See <a href="ch06-retrieval-and-knowledge-architecture.md#sec_6_2_3">Section 6.2.3</a> |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The catalogue gives access to models of several makers under one contract, one bill and one set of data commitments. The runtime for agents hosts the loop of an agent with identity, memory and tracing, so that the team does not build them. Filters check inputs and outputs for harmful content, attacks and personal data (<a href="ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">Chapter 15</a>). Evaluation runs reference datasets and judges (<a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>). Search over embeddings stores the index (<a href="ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a>). A team that uses all five from one cloud gains speed and accepts dependence; a team that runs the open-source column keeps control and carries the operation. Most enterprises mix: the catalogue and filters from a cloud, evaluation and orchestration in their own code, so that the design survives a change of provider.

**Why it is needed.** For most enterprises, this is the sensible beginning and often remains so. Capacity grows with demand, and new models arrive without any investment. The price is dependence on somebody else’s calendar and on their availability. It must be managed consciously, through tests, a second provider and pinned versions.

<a id="sec_4_4_2"></a>

### 4.4.2 Self-Hosted Models

**Definition.** A self-hosted model runs with available parameters on infrastructure that the enterprise controls.

**Purpose.** It provides control over data, version and behaviour.

**What it includes.** An open-weight model whose licence permits the use. “Open” can mean very different things, so the licence is read. Accelerators, rented or bought. Serving software, scaling, monitoring and updates. Own responsibility for safety filters and for checking the origin of files. Two to four people with rare skills. In exchange: no change without your decision, fixed costs, data in a known place. <a href="ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">Chapter 17</a> discusses serving.

The serving software depends on who uses the model. On one person’s computer or in a test, the goal is a quick start: download a model, run it on the available processor and offer a local interface. For many users in production, the goal is throughput and control: many requests at the same time, efficient use of expensive accelerators, scaling, versions and metrics.

<a id="tbl-4-5"></a>



Table 4.5: Market examples of tools for running models yourself (December 2026)

| Kind | Examples | What it is built for |
|:---|:---|:---|
| Running a model on one computer or in a test | <span data-product="docker-model-runner">Docker Model Runner</span>, <span data-product="llama-cpp">llama.cpp</span>, <span data-product="lm-studio">LM Studio</span>, <span data-product="ollama">Ollama</span>, <span data-product="ramalama">RamaLama</span> | A model downloaded and started with one command or one window, on a laptop or workstation, often reduced in precision; a local interface compatible with common model APIs |
| Serving a model to many users | <span data-product="sglang">SGLang</span>, <span data-product="tensorrt-llm">TensorRT-LLM</span>, <span data-product="vllm">vLLM</span> | Many requests at the same time on server accelerators, with batching, reuse of the beginning of prompts and splitting of large models across devices |
| Platforms for serving on a cluster | <span data-product="kserve">KServe</span> | Models deployed, scaled and versioned on Kubernetes, with an engine of the row above inside |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Most of these are open source. LM Studio is a desktop application free for use at work but not open source, and parts of TensorRT-LLM fall under a licence of NVIDIA, whose accelerators it is built for. The two uses meet in the middle: Docker Model Runner can use vLLM as an engine, and RamaLama runs models in containers that can also serve in production. The local tools are the easy way to try an open-weight model and to work without a network; they are not a production service, since they lack authentication, scaling and limits, and Docker Model Runner documents that its interface has no authentication at all. A model left reachable on the network is a service that anyone can use. Projects also end: a serving engine that many teams used was put into maintenance in 2026 and its makers now point to others. <a href="ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">Chapter 17</a> treats latency, caching and batching; the *AI Software Engineering Handbook* describes in [Section 20.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch20-multi-agent-development-workflows.md#sec-agents-parallel) the workstations on which developers run models and agents locally.

**Why it is needed.** Reasons that carry weight are strict requirements for the location of data, very high constant volume, and adapted models. “It is free” is not one of them. The licence costs nothing, and everything else does. An enterprise that hosts for a good reason accepts this price knowingly, and does not discover it in the first annual report.

<a id="sec_4_4_3"></a>

### 4.4.3 Models at the Edge

**Definition.** Edge models run on devices or local servers close to the place where the data arise.

**Purpose.** They work without a network, with low delay and without transferring raw data.

**What it includes.** Handheld devices, checkouts, cameras, store servers. Small models, often reduced in precision by quantization. Limits on memory, energy and heat. Distribution and update to hundreds of devices, with several versions at the same time. Monitoring without seeing the inputs. A central model for difficult cases. [Section 12.6 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_6) covers the architecture of edge systems.

**Why it is needed.** In a cold store without a network, the best cloud model is worth nothing. A camera that counts people locally and sends only a number raises fewer questions of data protection than one that sends images. The difficulty is less the model than the fleet. After a year, 220 stores easily have nine versions in operation.

<a id="sec_4_4_4"></a>

### 4.4.4 Comparing the Cost

**Definition.** The cost comparison relates all costs of each type of hosting to the same number of cases.

**Purpose.** It replaces the comparison of a price per token with that of a graphics processor per hour.

**What it includes.** Consumption, or hourly price times hours, including those in which nobody asks. Utilization, which is the decisive quantity. Reserve for peaks and failures. Work for operation, security and updates. An example: a dedicated server for a medium model costs about 3,070 euros a month. If a hosted question costs 1.2 cents, the server is worthwhile from around 256,000 questions a month. This is without personnel. With a quarter of an engineer’s time, the figure rises to about 460,000.

<a id="tbl-4-6"></a>



Table 4.6: Cost types of hosted and self-hosted models

| Cost type      | Hosted                 | Self-hosted                         |
|:---------------|:-----------------------|:------------------------------------|
| Grows with use | Fully                  | Hardly, until capacity is reached   |
| Idle time      | Free                   | Paid                                |
| Peaks          | Quota, sometimes delay | Own reserve or waiting time         |
| New model      | Test and switch        | Test, licence, installation, tuning |
| Personnel      | Little                 | Permanent                           |



**Why it is needed.** Calculations of this kind are often made with full utilization. Real systems of an enterprise are busy for ten hours on working days, which is about 30% of the month. A server that is idle at night has three times the cost per case that the first table showed. The honest number for utilization usually decides the question.

<a id="sec_4_4_5"></a>

### 4.4.5 Mixed Forms

**Definition.** A mixed form combines several places of execution according to data, risk, load or availability.

**Purpose.** It uses the advantages of each form where they count.

**What it includes.** Division by data class: sensitive tasks in the enterprise’s environment, others at the provider. Division by load: base load on own capacity, peaks at the provider. Division by availability: a small local model as a reserve. One interface for all, so that the application does not know the place. Separate evaluation for each combination, since two models never behave identically. Clear rules on which case may go where.

**Why it is needed.** An all-or-nothing decision is seldom necessary. Two of 40 uses may have strict requirements for location, and they should not determine the cost of the other 38. The effort lies in the double operation. Therefore, a mixed form needs a reason that can be named in one sentence, and no more than two or three places.

**Example.** The recruiting functions and the analysis of complaints about employees were not to leave Europe or be processed by a provider outside European jurisdiction. The retailer examined an own server for them. With about 9,000 calls a month, utilization would have been 2%, and one call would have cost 34 cents. A European provider with contractual commitments cost 1.1 cents. The dedicated server was not bought. The exit plan notes from which volume and under which legal change the calculation will be repeated.

> [!WARNING]
>
> ### Common Pitfall
>
> Self-hosting for the feeling of safety. An unmaintained model server with a shared password stands in the enterprise’s data centre and is considered safe because it is there. Location is only one property of protection. Compare access control, patches, logs and staff at both places before you decide.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where the model runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider or cloud platform | Variable load, quick access to new models | Low effort; dependence on versions and availability |
> | Self-hosted | Constant high load, strict location, adapted model | Control and fixed cost; skills and reserve needed |
> | Device or store server | No network, very low delay, sensitive raw data | Independent; small models and a fleet to maintain |

<a id="sec-fine-tuning-distillation"></a>

## 4.5 Fine-Tuning and Distillation

Adapting a model has become technically easy. The decision about it has not. This section describes the methods, the conditions and the permanent obligations that arise from a model of one’s own. <a href="#fig-4-5">Figure 4.5</a> shows that a small model is trained on examples confirmed by people, and that the large model still sees a sample of its cases.



<a id="fig-4-5"></a>

![From confirmed examples to an adapted model and back](../../assets/diagrams/rendered/ch04-tuning.png)

*Figure 4.5: From confirmed examples to an adapted model and back*



<a id="sec_4_5_1"></a>

### 4.5.1 Methods of Adaptation

**Definition.** Adaptation methods change the behaviour of a pre-trained model through further training with selected examples.

**Purpose.** They transfer a desired behaviour from examples into the model.

**What it includes.** *Full tuning* changes all parameters and is rarely necessary. *Parameter-efficient tuning* trains only a small addition. The best-known method is LoRA, described by Edward Hu and others, in which the base model remains unchanged and small matrices are added. *Preference training* teaches the model to prefer one of two answers. *Distillation* lets a small model learn from the outputs of a large one. Providers offer several of these methods as a service. The *AI Software Engineering Handbook* describes in [Section 6.4.5](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch06-prompts-and-context-as-software-artifacts.md#sec_6_4_5) when work on prompts is exhausted and other levers, tuning among them, are needed.

*Reinforcement tuning* needs no model answers. The model tries several answers to each question, a grader gives points, and training strengthens what scores well. The grader is a program or a second model. This suits tasks whose result can be checked, such as a calculation or a query that must run. The guidance of one cloud provider starts with 100 to 200 examples. If the model scores nothing at the beginning, it recommends tuning with sample answers first. If it already scores above 95%, the method may be unnecessary. The risk lies in the grader. The model learns exactly what earns points, including gaps in the rule. People therefore read answers with a high score, before the training and at each interim version.

**Why it is needed.** The additions of efficient methods are small files. One base model can carry 20 of them for 20 tasks and load the right one for each request. This has changed the economics: an adaptation costs tens or hundreds of euros for computing and not tens of thousands. The large items are now the examples, the evaluation and the repetition.

<a id="sec_4_5_2"></a>

### 4.5.2 Conditions for Success

**Definition.** Conditions for success are properties of task, data and organization that must exist before an adaptation is worthwhile.

**Purpose.** They protect against starting a training project to avoid a different problem.

**What it includes.** Five questions, all of which should be answered with yes. Have instruction, examples and context been exhausted? Is the behaviour stable for at least a year? Are there at least several hundred verified examples? Is there an evaluation that shows the gain? Is there a team for the repetition? In addition, there must be a measurable reason: quality, speed or cost. “To have our own model” is not measurable.

**Why it is needed.** Training is attractive work, and it postpones the unpleasant one. Contradictory rules, missing sources and unclear goals do not disappear through it. They are learned as well. In the retailer’s first year, nine requests for tuning were examined with these five questions. Two passed. For the other seven, better context had solved the problem within a month.

<a id="sec_4_5_3"></a>

### 4.5.3 Examples of Sufficient Quality

**Definition.** Training examples are pairs of input and desired output that represent the behaviour to be learned.

**Purpose.** They are the actual specification of the adapted model.

**What it includes.** Correct, consistent and varied examples. Difficult and refused cases, too, otherwise the model forgets how to say no. Removal of personal data. Clarified rights, including the terms of the model that may have generated the examples. Strict separation from the evaluation cases. A sample read by people, since one systematic error in 5% of the examples is learned with diligence. Five hundred excellent examples are better than 10,000 collected ones.

**Why it is needed.** Historical records show what was done and not what was right. If an experienced team has taken shortcuts for years, the model learns the shortcuts. The preparation of the examples takes about two thirds of the total time. It is the part in which the business is indispensable, and it is almost always planned too short.

<a id="sec_4_5_4"></a>

### 4.5.4 Distillation in Practice

**Definition.** Distillation in practice means solving a task with a strong model first and then training a small one with its verified results.

**Purpose.** It combines the quality of a large model with the cost and speed of a small one.

**What it includes.** Operation with the large model until enough confirmed cases exist. Selection of cases in which the large one was right. Training of the small model for exactly this task. Comparison on separate cases. Gradual takeover, with the large model for uncertain cases. A check of the provider’s terms, since some prohibit training competing models with their outputs. Geoffrey Hinton and others described the idea in 2015.

**Why it is needed.** This is the most frequent economic reason for training a model. With high volume, a small model that costs one twentieth pays for the project within weeks. It is limited to what it has learned. When the task changes, it does not notice, and the large model that could have noticed is no longer asked. A permanent sample with the large model is therefore part of the design.

<a id="sec_4_5_5"></a>

### 4.5.5 The Obligation Afterwards

**Definition.** The follow-up obligation comprises everything that an adapted model requires during its lifetime.

**Purpose.** It makes the permanent price of a one-time success visible.

**What it includes.** Repetition when the base model is retired, typically every one to two years. Examples kept current when rules change. A renewed evaluation, also of properties that nobody wanted to change, such as refusals. Storage of data, code and versions for reproduction. Deletion requests that concern training data. Possibly a new legal role, because substantial changes can make the enterprise a provider of a model or system. For general-purpose models, the Commission’s guidelines set the mark at about one third of the original training compute, which ordinary tuning does not reach. The *Enterprise AI Governance Handbook* explains these roles in [Section 11.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-roles-value-chain).

**Why it is needed.** An instruction can be adapted to a new base model in a day. An adapted model must be trained, tested and approved again. A portfolio of 15 adapted models means a renewal nearly every month. Whoever counts this effort from the start adapts fewer models, and these with good reason.

**Example.** The call summaries needed a fixed format with eleven fields and the vocabulary of the service centre. With instructions alone, a large model produced it correctly in 97% of cases and a small one in 82%. The team trained the small model with 1,400 summaries that employees had confirmed. It then reached 96%, answered in a third of the time and cost 6% of the previous amount. Preparing the examples took 17 days, and training took 40 minutes. When the base model was replaced a year later, the repetition took four days, because everything had been kept.

> [!WARNING]
>
> ### Common Pitfall
>
> Training facts into the model. The enterprise’s price list becomes training material. The model learns it approximately, mixes old and new prices and cannot name a source. After the next price change, everything begins again. Keep facts in systems and documents, and train only how the model deals with them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a model is adapted.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No adaptation, better context | Knowledge, rules or tasks still change | Flexible; longer inputs in every call |
> | Adapt a small model to a narrow task | High volume, stable format, verified examples | Fast and cheap; repetition with each base model |
> | Adapt a large model | Special language or domain, proven gain | High quality; expensive and strongly tied to one model |

<a id="sec-choosing-models-assistant"></a>

## 4.6 Worked Example — Choosing Models for the Assistant

**Context and constraints.** The store assistant had met its requirements in the laboratory with a large model. At full extension, 9,000 questions a day were expected, about 50 per store. This is far more than the calls, since most questions had never been asked by telephone. With the large model, they would have cost about 230,000 euros a year. The budget for operation was 60,000. The first reaction had to appear within three seconds. Only models from the catalogue of the platform were permitted, processed within the European Union. Three steps needed a model: understanding the question, sorting the passages and writing the answer.

**Alternatives considered.** Of nine models in the catalogue, five passed the exclusion criteria. The team compared them with 330 cases, 116 of them on food safety. For these, the right table rows were inserted by hand, since the search did not yet deliver them completely (<a href="ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a>). The comparison thus measured the models and not the search.

<a id="tbl-4-7"></a>



Table 4.7: Options for writing the assistant’s answers compared

| Option for writing the answer | Correct | Food safety | First words | Cost per question |
|:---|---:|---:|---:|---:|
| Large model (previous) | 95% | 98% | 2.9 s | 7.0 cents |
| Medium model | 94% | 97% | 1.4 s | 1.6 cents |
| Small model | 91% | 91% | 0.7 s | 0.3 cents |
| Small model, medium for food safety | 93% | 97% | 0.9 s | 0.5 cents |



**Outcome.** The fourth option was chosen. A small classifier recognizes the topic. Questions about food safety go to the medium model, and all others to the small one. A specialized reranker sorts the passages. The large model remained in use as a judge for the evaluation, since it runs there only once a night. <a href="#fig-4-6">Figure 4.6</a> shows the design after the language correction described below: a classifier routes each question to a small or medium model, with food safety and other languages going to the medium one, while a large model judges every night.



<a id="fig-4-6"></a>

![Three tasks, three sizes of model and one judge](../../assets/diagrams/rendered/ch04-retailer-models.png)

*Figure 4.6: Three tasks, three sizes of model and one judge*



**Costs and measures.** The comparison took nine days and cost 640 euros for calls. The expected operating cost fell to about 16,000 euros a year. The decision record named three triggers for a new comparison: end of support, a new topic, and a weakest group below its threshold. The pilot in twelve stores began on its new date with three topics. Food safety followed when its tables had been repaired (<a href="ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-store-procedures">Section 6.6</a>).

**Failure scenario.** After five weeks, the sample from the pilot showed 93% correct answers. In three stores, however, hardly anyone used the assistant any longer. The contact people there reported politely that colleagues “preferred to call”. An architect spent a day in one of the stores and listened. A woman from the bakery department asked a question in Romanian, received a fluent answer and read it twice. Then she called the regional office. “It writes nicely,” she said, “but it says the opposite of what my manager says.”

The team examined the languages. All 330 comparison cases had been in the official language, because they came from notes on telephone calls. In the stores, 36% of the questions were asked in another one of 23 languages. For these, the small model was right in only 74% of cases. For the five rarest languages, the figure was 58%. It confused negations, for example “may not be frozen again”. In addition, questions in some languages needed up to three times as many tokens. The sample had shown 93%, because the assessors had skipped answers in languages that they could not read. They had recorded them as “not assessable”, and nobody had looked at this column.

The correction took three weeks. Cases were added for 12 languages, written by employees from the stores during paid hours. Questions in other languages than the official one now go to the medium model. For the rarest eleven, the assistant shows the rule in the official language with a simple translation of the key sentence. It also offers a call. Across all languages, 92% was reached, and 90% for the weakest group. The cost per question rose to 0.9 cents, or about 30,000 euros a year, still within the budget. The report on samples now begins with the number of answers that were not assessed. The team had asked which model was the best for its cases. It had not asked whose cases they were.

> [!NOTE]
>
> ### Review Checklist — Model Selection and Sourcing
>
> - □ Exclusion criteria were checked with documents before any test.
> - □ The comparison set contains all languages, channels and groups of users.
> - □ Each candidate received the same time for adapting its instruction.
> - □ Assessors did not know which model had produced an output.
> - □ Cost is stated per successful case, including rework.
> - □ Results are shown per group, together with the share that was not assessed.
> - □ The smallest sufficient model was chosen for each step.
> - □ The place of the model follows from data, load and skills, with realistic utilization.
> - □ An adapted model has verified examples, a measurable reason and a team for its repetition.
> - □ The decision names a horizon, triggers and a tested second model.

*Developed as a case:* [A reliable answer in the store](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/store-assistant/index.html).

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- A language model continues patterns. It does not look anything up and does not know what it does not know.
- Exclude first, then compare, and choose the smallest sufficient model for every step.
- Public benchmarks help with the preliminary selection and not with the decision.
- The composition of the comparison set determines the winner.
- Cost per successful case can reverse a comparison of prices per token.
- Self-hosting pays with high utilization or for reasons of control, and seldom otherwise.
- Tuning teaches behaviour, and it must be repeated whenever the base model changes.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  Which design consequences follow from the fact that a model generates text token by token (<a href="#sec-model-families-modalities">Section 4.1</a>)?
2.  Why can the more expensive model be the cheaper one (<a href="#sec-selection-criteria">Section 4.2</a>)?
3.  How can two models be compared on the same cases without being misled by chance (<a href="#sec-comparing-models">Section 4.3</a>)?
4.  What role does utilization play in the comparison of hosted and self-hosted models (<a href="#sec-hosted-self-hosted-edge">Section 4.4</a>)?
5.  Why did the monthly sample not reveal the weakness in other languages (<a href="#sec-choosing-models-assistant">Section 4.6</a>)?

<a id="sec_4_8"></a>

## 4.8 Further Reading

<!-- library:further-reading ch04 -->

- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Alammar, J. and Grootendorst, M. *Hands-On Large Language Models: Language Understanding and Generation*. O’Reilly Media, 2024.
- Vaswani, A. et al. “Attention Is All You Need”. *Advances in Neural Information Processing Systems 30*, 2017.
- Hu, E. et al. “LoRA: Low-Rank Adaptation of Large Language Models”. *International Conference on Learning Representations (ICLR)*, 2022.
- Dettmers, T. et al. “QLoRA: Efficient Finetuning of Quantized LLMs”. *Advances in Neural Information Processing Systems 36*, 2023.
- Hinton, G., Vinyals, O. and Dean, J. “Distilling the Knowledge in a Neural Network”. arXiv 1503.02531, 2015.
- Liang, P. et al. “Holistic Evaluation of Language Models”. *Transactions on Machine Learning Research*, 2023.
- Petrov, A. et al. “Language Model Tokenizers Introduce Unfairness Between Languages”. *Advances in Neural Information Processing Systems 36*, 2023.
- Bass, L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*. Addison-Wesley, 2025.
- Amazon Web Services. “Customize a model with reinforcement fine-tuning in Amazon Bedrock”. Documentation, 2026.

<!-- /library -->

---

← [3. Solution Patterns and Selection](ch03-solution-patterns-and-selection.md) · [Contents](../../README.md) · [5. Data Architecture for AI Systems](ch05-data-architecture-for-ai-systems.md) →
