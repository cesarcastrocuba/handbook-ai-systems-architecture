← [16. Security and Privacy by Design](ch16-security-and-privacy-by-design.md) · [Contents](../../README.md) · [18. Cost Architecture](ch18-cost-architecture.md) →

<a id="sec-performance-latency-capacity"></a>

# 17. Performance, Latency and Capacity

Language models are slow. A database answers in milliseconds, and a model takes seconds. It also takes a different time on each occasion, depending on how much it reads and writes. An application that asks a model five times in a row therefore loses its users before it has said a word. Speed cannot be added later by a faster machine. It arises from decisions on the order of steps, on what is prepared, stored and left out. This chapter begins with a budget for time. It then describes how waiting is shortened or hidden, and how the right model is chosen for each request. Two sections treat capacity: with a provider, where quotas set the limit, and on one’s own machines. The closing case brings an assistant below two seconds. On the day before Christmas, it then sends customers to closed doors, very quickly indeed.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Users leave before the answer appears.
> - The average response time is good, and complaints continue.
> - A peak such as Black Friday approaches, and nobody knows the limits.
> - Every request goes to the largest model.
> - Operating models on the enterprise’s own hardware is under discussion.

> [!TIP]
>
> ### Key Takeaway
>
> Give each step a share of a time budget, and measure the slow cases rather than the average. The fastest call is the one that is not needed. Treat every cache as a statement that two questions are the same, and prove it.

<a id="sec-latency-budgets"></a>

## 17.1 Latency Budgets for AI Systems

How fast is fast enough? This section translates the expectation of users into limits for each component. <a href="#fig-17-1">Figure 17.1</a> shows how the two seconds before the first word are divided among the steps, and that the check of the first sentence runs while the person starts reading.



<a id="fig-17-1"></a>

![The time budget is divided among the steps before the first word](../../assets/diagrams/rendered/ch17-budget.png)

*Figure 17.1: The time budget is divided among the steps before the first word*



<a id="sec_17_1_1"></a>

### 17.1.1 What People Perceive

**Definition.** Perceived latency is the time that people feel they are waiting until they can continue their task.

**Purpose.** It shifts attention from the machine to the person in front of it.

**What it includes.** Known limits: about 0.1 seconds feels immediate, about one second does not interrupt the train of thought, and after about ten seconds attention is lost. Jakob Nielsen described these limits in 1993, and they have proven to be stable. For language, a second value counts: the time until the first useful word, and then the speed of reading. The table gives usual targets by situation. The target is set with the business and tested with users, on their devices and with their connection.

<a id="tbl-17-1"></a>



Table 17.1: Response times people perceive by situation

| Situation | First reaction | Complete result |
|:---|:---|:---|
| Suggestion while typing | Under 0.3 seconds | The same |
| Spoken dialogue | Under one second | Sentence by sentence |
| Chat with a customer | Under two seconds | Under ten seconds |
| Agent with several steps | Sign of progress within two seconds | Minutes, with interim results |
| Report in the background | Confirmation of receipt | At the agreed time |



**Why it is needed.** Without a target, each team optimizes as long as it enjoys doing so. With a wrong one, it saves 200 milliseconds in a nightly report. The most important insight is often that only the first reaction has to be fast. A person who can read already waits quite differently from a person looking at an empty field.

<a id="sec_17_1_2"></a>

### 17.1.2 The Anatomy of a Response

**Definition.** Response time is composed of transport, preparation, waiting, reading and writing by the model, and further processing.

**Purpose.** It shows where time passes, and which levers act there.

**What it includes.** Two parts of the model behave differently. Reading the input is fast and grows with its length. It determines the time until the first word. Writing takes place word by word and grows with the length of the answer. It usually accounts for the larger part of the total time. In between lies the queue at the provider, which nobody sees. Then there are one’s own steps: login, search, tools, checks. Each step is measured in the trace with its beginning and end (<a href="ch21-observability-and-production-evaluation.md#sec-observability-production">Chapter 21</a>).

<a id="tbl-17-2"></a>



Table 17.2: Components of a response time and their levers

| Component | Grows with | Lever |
|:---|:---|:---|
| Preparation and search | Number of steps in sequence | Do at the same time, prepare |
| Queue | Load at the provider | Reserved capacity, second provider |
| Reading | Length of the input | Shorter context, stable beginning |
| Writing | Length of the output | Shorter answer, smaller model |
| Checks at the end | Number and kind | Code first, in parallel |



**Why it is needed.** “The model is slow” is the usual diagnosis, and in half of the cases it is wrong. A measurement often shows that the model works for 1.2 seconds of <a href="ch04-model-selection-and-sourcing.md#sec-fine-tuning-distillation">4.5</a>. The rest is a search without an index, two unnecessary calls and a login that is repeated every time. Whoever does not know the parts replaces the model and gains nothing.

<a id="sec_17_1_3"></a>

### 17.1.3 A Budget for Each Step

**Definition.** A latency budget distributes the permitted total time among the steps and assigns each share to an owner.

**Purpose.** It makes speed an agreement between teams and not a hope.

**What it includes.** The target at the top, for example two seconds for the first word in 95% of cases. A share for each step on the critical path, and a reserve of about 10%. Steps outside the critical path do not count, so the first question is what can move there. A time limit for each step that follows from its share, with an agreed reaction if it is exceeded. A new function has to bring its time along or replace another one. The budget is checked automatically in the delivery process.

**Why it is needed.** An application never becomes slow in one step. It loses 80 milliseconds to a new check, 150 to a further search and 60 to better logging. Each change was reasonable. After a year, the answer takes four seconds, and nobody is responsible. The budget asks the question at the moment of the change, when somebody can still answer it.

<a id="sec_17_1_4"></a>

### 17.1.4 The Slow Cases

**Definition.** Tail latency is the response time of the slowest cases. It is usually given as the value that 95% or 99% of requests do not exceed.

**Purpose.** It describes the experience of the users who complain.

**What it includes.** Percentiles in place of averages, separately by kind of request, country and time of day. An explanation for the slowest ones: long inputs, a queue, a retry in the background. The effect of chains: if each of five consecutive calls is slow in 1% of cases, almost 5% of the answers are slow. Jeffrey Dean and Luiz André Barroso described countermeasures in 2013. One is a second identical request after a short wait, of which the faster answer wins. With models, this costs money, so it is used sparingly.

**Why it is needed.** “On average 1.4 seconds” may mean that everyone waits for 1.4 seconds. It may also mean that nine of ten wait for 0.8 and one waits for seven. The tenth is not a random person, but the one with the long history and the complicated question. The slow cases concern the most loyal customers, and the average conceals them with great reliability.

<a id="sec_17_1_5"></a>

### 17.1.5 Many Steps in Sequence

**Definition.** Task latency is the time that an agent needs from the assignment to the result, across all steps.

**Purpose.** It makes long processes plannable and bearable.

**What it includes.** Number of steps times duration, plus tools. Independent steps take place at the same time. Several tool calls in one step. Code for steps that need no judgement (<a href="ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a>). An upper limit for time, after which the interim result is delivered. A different promise to the user: not “please wait” but “I will report by 11:20”. Beyond about 30 seconds, the task moves into the background with a stored state (<a href="ch12-memory-and-state-architecture.md#sec-memory-state">Chapter 12</a>). The end is reported where the person is at that moment.

**Why it is needed.** Twelve steps of four seconds are 48 seconds, during which nobody stands in front of a screen. Attempts to push this below ten seconds fail or cost quality. A changed promise costs nothing. People gladly wait for an hour for a result, if they are allowed to do something else meanwhile. They do not wait for a minute if they do not know whether it will be a minute.

**Example.** The assistant for contract questions took nine seconds on average. The team suspected the model and tested a faster one, which saved 0.7 seconds. Then it drew the process on a time axis. Four searches in different sources ran one after the other, 1.1 seconds each. Before them, a model rewrote the question, and after them, a second one checked it. The searches were started at the same time. The rewriting was dropped for first questions, where it had never changed anything. The check moved to the end, since it only marked sources. The answer now took four seconds, with the original model. The change consisted of 60 lines.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring at the developer’s desk. The time is excellent, with a fast connection, a warm cache and nobody else in the system. Measure where the users are: on the handheld in the cold store, on Saturday at eleven, with the longest history that occurs. This number belongs in the report.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what is promised to the user.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fast first word | Dialogue, reading | Feels fast; checks at the end become harder |
> | Fast complete result | Result goes to a system or must be checked | Simple; requires short outputs and few steps |
> | Reliable time later | Several steps, high quality | Frees the design; needs state and messages |

<a id="sec-streaming-caching-batching"></a>

## 17.2 Streaming, Caching and Batching

Three old means against waiting work with models as well, though each has a trap. This section explains the means and the traps.

At software level, the *AI Software Engineering Handbook* covers latency and streaming tactics in code in [Section 9.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.md#sec-latency-streaming). <a href="#fig-17-2">Figure 17.2</a> shows that a stored answer is used only when all six fields are known and equal, that personal answers are never stored, and that hits are sampled.



<a id="fig-17-2"></a>

![A stored answer is used only if everything that determines it is the same](../../assets/diagrams/rendered/ch17-cache.png)

*Figure 17.2: A stored answer is used only if everything that determines it is the same*



<a id="sec_17_2_1"></a>

### 17.2.1 Showing Words as They Come

**Definition.** Streaming transmits the output while it is being produced.

**Purpose.** It shortens the time until reading can begin.

**What it includes.** A connection that remains open, through all intermediate systems, which often collect data and thereby cancel the effect. A decision on what is checked before display. A good compromise is to check sentence by sentence, with a delay of a few hundred milliseconds. Structured results are not streamed but displayed as a whole. An interruption by the user also stops the production, since otherwise it continues to cost money. If an error is noticed late, a visible correction appears, and the text does not simply vanish.

**Why it is needed.** An answer of 200 words takes six seconds. With streaming, the person reads after one. Nothing has become faster, and everything feels different. The trap lies in the checks. What has been read cannot be unread. If a wrong promise appears for two seconds and is then withdrawn, the customer has a screenshot. For statements on money and health, the complete, checked answer is worth the additional second.

<a id="sec_17_2_2"></a>

### 17.2.2 Reusing the Beginning

**Definition.** Prefix caching stores the processed beginning of an input at the provider, so that it does not have to be read again.

**Purpose.** It lowers time and cost for all requests that begin identically.

**What it includes.** The order of the context: stable parts first, then changing ones (<a href="ch07-context-architecture.md#sec-context-architecture">Chapter 7</a>). Identity down to the last character. Lifetime from a few minutes to hours, depending on the offer. Providers charge clearly reduced prices for the stored part. In October 2026, the reductions published for common models lay between 50% and 98%. A measure: the share of stored input. Long agent runs gain most, since every step repeats the entire history. Separation between customers is checked: in 2025, researchers found seven providers whose cache could be observed across accounts.

**Why it is needed.** This cache is the rare case of an improvement without a disadvantage for quality. The result is the same as without it. With some providers, writing to the cache costs more than normal reading, so it pays only for beginnings that are used again soon. It also requires discipline in the order. A date in the first line, an unsorted list of tools or a user name at the top cancel it completely, without any error message. Only the invoice shows it.

<a id="sec_17_2_3"></a>

### 17.2.3 Reusing Answers

**Definition.** An answer cache returns a stored answer if a request is regarded as equal to an earlier one. It is exact if the text must match, and semantic if a similar meaning is enough.

**Purpose.** It answers frequent questions in milliseconds and without cost.

**What it includes.** The key. It contains everything that determines the answer: question, person or role, store, country, language, date, version of the sources. The lifetime, which follows the most volatile source. Clearing when a source changes. For semantic caches, a proof of how often a similar question really has the same answer. Luis Schroeder and others showed for semantic caches that right and wrong hits overlap strongly in their similarity. No single threshold separates them. Personal answers do not belong in a common cache.

<a id="tbl-17-3"></a>



Table 17.3: Kinds of answer reuse: hit rate and risk

| Kind | Hit rate | Risk |
|:---|:---|:---|
| Exact, with complete key | Low to medium | Small: only outdated answers |
| Exact, after normalization | Medium | Small, if the rules are few |
| Semantic, with threshold | High | Wrong answers that look perfect |
| Prepared answers for frequent questions | Medium | Small: written and checked by people |



**Why it is needed.** “Can I return opened headphones?” and “Can I return unopened headphones?” differ in two letters. In any vector space, they are neighbours. The answers are opposites. A wrong hit does not look like an error. It is a well-formulated, checked and supported answer, to a different question. No quality check of the model will ever find it, because the model was not asked.

<a id="sec_17_2_4"></a>

### 17.2.4 Working in Advance and at the Same Time

**Definition.** Parallel and speculative execution starts steps before it is certain that their result is needed.

**Purpose.** It exchanges some computing effort for time.

**What it includes.** Independent steps at the same time: several searches, checks beside the answer. Speculation: the search begins while the user is still typing, or the probable tool is called while the model decides. Preparation overnight: summaries of contracts, answers to frequent questions, translations. Only steps without side effects may be speculative. Results that are not needed are thrown away, and their share is measured. For reading steps, a share of 30% may be acceptable, if the time gained is valuable.

**Why it is needed.** Most processes grow in the order in which somebody thought of them. Login, then profile, then orders, then search. Three of these do not need each other. On paper, the dependencies can be drawn in ten minutes, and the longest path through the picture is the actual minimum. Many teams discover that half of their waiting time was never necessary.

<a id="sec_17_2_5"></a>

### 17.2.5 Work That Can Wait

**Definition.** Batch processing collects tasks without urgency and executes them together at a favourable time.

**Purpose.** It relieves the fast path and uses cheaper capacity.

**What it includes.** Separation of tasks by urgency, with an honest question to the business: who is waiting? Offers from providers for delayed processing at a reduced price, usually about half, with a result within a day. A queue with priorities. Results of the previous night as a fallback if tonight’s are late. Repeatability: a run that breaks off continues where it stopped and does not produce anything twice. An evaluation run is also a task of this kind.

**Why it is needed.** Classifying 40,000 reviews shares its quota with the assistant for customers. At ten in the morning, the assistant becomes slow, because somebody started an analysis. Nobody needed the analysis before Thursday. Separation costs one queue. It often solves a capacity problem for which a larger contract had already been requested.

**Example.** The recipe assistant received the question “What can I cook with chicken and rice?” in a hundred variants a day. A semantic cache was considered. A test with 500 pairs of similar questions showed 6% wrong hits. “Without nuts” and “with nuts” had been considered equal, as had “for two” and “for twelve”. The team chose a different path. A small model extracts five fields: ingredients, exclusions, people, time, diet. The key consists of these fields. In 41% of the cases, there was a stored answer, and in the test no hit was wrong. Exclusions are additionally compared by code. The cache has understood nothing. It only compares fields that somebody had thought about.

> [!WARNING]
>
> ### Common Pitfall
>
> A cache as the last resort before a deadline. It is built in within a day, the times become excellent, and nobody writes down what the key contains. For each cache, write one sentence: “Two requests are the same if…”. If the sentence has gaps, so do the answers.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how repeated questions are answered.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Prepared answers | Few topics account for many questions | Checked and fast; need care |
> | Cache with fields as the key | Questions can be reduced to fields | Safe hits; extraction takes time |
> | Semantic cache | Errors are harmless, many similar questions | High hit rate; needs proof and constant sampling |

*Developed as a case:* [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html).

<a id="sec-routing-cascades"></a>

## 17.3 Routing and Model Cascades

Not every question needs the best model. This section shows how requests find a suitable one, and what it costs to be wrong. <a href="#fig-17-3">Figure 17.3</a> shows the router that sends a request to a template, a small model or a large model, and the 1% processed by both paths to check the routing.



<a id="fig-17-3"></a>

![Route before the call, or examine after it](../../assets/diagrams/rendered/ch17-routing.png)

*Figure 17.3: Route before the call, or examine after it*



<a id="sec_17_3_1"></a>

### 17.3.1 The Right Size

**Definition.** Model sizing assigns to each step the smallest model that fulfils its quality threshold.

**Purpose.** It lowers time and cost where great ability is not needed.

**What it includes.** Assignment per step and not per application: classification, extraction, writing and checking have different requirements. Evaluation with the cases of this step (Chapter 14). Beginning with a strong model to establish what is possible, and then downwards to the limit. A reserve above the threshold, since real requests are more difficult than test cases. The option of needing no model at all, because a rule is enough. A review with every new generation, in which the small models of today reach the level of yesterday’s large ones.

**Why it is needed.** The largest model is chosen at the beginning, so that the first demonstration succeeds. This is sensible. Later, nobody dares to change it. Yet small models have been recognizing a topic from a list of 12 for years, in a tenth of the time. The largest model there is not more careful. It is only more expensive and occasionally writes an essay in place of a word.

<a id="sec_17_3_2"></a>

### 17.3.2 Deciding Before the Call

**Definition.** Routing selects the model or path for a request on the basis of its properties, before the actual processing begins.

**Purpose.** It distributes requests according to difficulty, risk and urgency.

**What it includes.** Rules by known properties: topic, length, language, customer group. A small trained model that predicts the difficulty. In *RouteLLM*, Isaac Ong and others learned such a selection from comparisons made by people. They halved the costs in common benchmarks with little loss of quality. Risk overrides difficulty: questions about allergens take the safe path, even if they are simple. In doubt, the stronger path is chosen. The router itself must be fast, as its time is added to every request.

**Why it is needed.** The requests to an assistant are unevenly difficult. Two thirds are routine, and the rest is what the good model was bought for. Without routing, the routine pays the price of the exceptions. With a bad router, the exceptions receive the quality of the routine. This second error is the more serious one and does not appear in the cost report.

<a id="sec_17_3_3"></a>

### 17.3.3 Deciding After the Call

**Definition.** A cascade first asks a small model, examines the result, and passes the request on to a larger one if necessary.

**Purpose.** It uses the actual result and not a prediction.

**What it includes.** The examination decides on the value: rules, missing sources, disagreement between two answers, a calibrated judge. The small model’s own statement that it is sure is not sufficient. The table calculates the relative cost if the small model costs a tenth of the large one. Lingjiao Chen and others examined such chains in 2023 under the title *FrugalGPT*. The price is time: whoever is passed on waits twice. Cascades therefore fit well into background tasks and less well into dialogues.

<a id="tbl-17-4"></a>



Table 17.4: Deciding after the small model’s call: cost and waiting

| Accepted from the small model | Relative cost | Requests that wait twice |
|------------------------------:|--------------:|-------------------------:|
|                           90% |           0.2 |                      10% |
|                           70% |           0.4 |                      30% |
|                           40% |           0.7 |                      60% |
|                           10% |           1.0 |                      90% |



**Why it is needed.** The calculation is simple and is often not done. Below a certain share, the cascade is more expensive and slower than the large model alone. Above it, it is among the most effective levers of all. Between the two lies a measurement with 500 cases, which takes a day. The result also depends on the examination. If it lets bad results pass, the savings are bought with quality.

<a id="sec_17_3_4"></a>

### 17.3.4 Shorter Answers, Less Reflection

**Definition.** Output control limits how much a model writes and how long it reflects before it answers.

**Purpose.** It influences the largest part of the response time directly.

**What it includes.** A length as part of the requirement: “at most three sentences”. Structured fields in place of prose for machines. An upper limit as protection, with a reaction if it is reached. Adjustable effort for reflection: none for classification, much for planning. The effort is chosen for each step and tested, since more reflection does not improve every task. No repetition of the question, no introduction, no summary of the summary. Half the length is roughly half the writing time.

**Why it is needed.** An answer with 300 words takes three times as long as one with 100. It costs three times as much and is read less. This lever is unique in that it improves speed, cost and usability at the same time. It is used rarely, because long answers look diligent. <a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a> described what happened when a judge model shared this impression.

<a id="sec_17_3_5"></a>

### 17.3.5 Keeping the Router Honest

**Definition.** Router evaluation measures how often a request took the wrong path and what this cost.

**Purpose.** It keeps savings from being paid for silently with quality.

**What it includes.** A sample of requests that is processed by both paths. The share that the small path answered worse. The share that went to the large path without need. Both by topic and language, as routers often consider unfamiliar languages difficult, or easy. The threshold as a decision of the business. A new test whenever a model behind the router changes. A record in the trace of why which path was chosen. A switch that sends everything to the strong path.

**Why it is needed.** A router is a model whose errors nobody sees. The customer receives a weak answer and does not know that a better one was available. The team sees falling costs and is pleased. Processing 1% of requests twice costs almost nothing and makes this blind spot visible. It is the insurance premium for the savings.

**Example.** The order assistant used a large model for everything. An analysis of 2,000 requests showed 11 topics. For seven, a small model was as good. For two, a template without any model was sufficient, such as “Where is my parcel?”. Two remained with the large one. The router consisted of a small classifier with 11 answers and a rule: if the topic is unclear, the large model. The median time fell from 3.4 to 1.6 seconds, and costs by 58%. In the control sample, the small path was worse in 4% of the cases of one topic, vouchers. The team moved the topic back. The savings then amounted to 51%, and nobody regretted the difference.

> [!WARNING]
>
> ### Common Pitfall
>
> A clever router before a simple measure. The team trains a selection between four models for weeks, while each request drags along 9,000 superfluous tokens. First shorten the context, then the answer, then remove unnecessary calls. Only after that is the choice of model worth the effort.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how requests are distributed among models.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One model for the step | Uniform requests, small volume | Simple; expensive for routine |
> | Routing before the call | Recognizable topics, dialogue | Fast; errors of the router remain hidden |
> | Cascade with examination | Reliable check exists, no hurry | Uses real results; the passed-on requests wait twice |

<a id="sec-capacity-quotas"></a>

## 17.4 Capacity, Quotas and Rate Limits

Behind every model interface stands limited hardware, shared with others. This section plans for the day when everybody comes at once. <a href="#fig-17-4">Figure 17.4</a> shows four classes of demand, with critical work keeping its own share and accompanying work switched off first when the queue is full.



<a id="fig-17-4"></a>

![Under load, priority decides, and not the order of arrival](../../assets/diagrams/rendered/ch17-capacity.png)

*Figure 17.4: Under load, priority decides, and not the order of arrival*



<a id="sec_17_4_1"></a>

### 17.4.1 Forecasting the Load

**Definition.** A load model describes how many requests of which size are expected at which time.

**Purpose.** It turns the expectation of the business into numbers for contracts and tests.

**What it includes.** Requests per second at the peak and not per day. Tokens for reading and writing per request, with their distribution. Calls per request, which can be ten or more for agents. Growth and special days. Simultaneous requests follow from the rate multiplied by the duration: 20 requests per second of six seconds each mean 120 at the same time. This simple relation is known as Little’s law. It explains why slowness itself creates load. Three cases are calculated: normal, peak, and peak plus an incident.

**Why it is needed.** “9,000 questions a day” is one every ten seconds, which sounds harmless. In fact, half of them arrive in three hours, and on Saturday at eleven there are 40 in one minute. A second trap is the success itself. If the assistant becomes good, people ask twice as much. The load model is wrong in any case. But a wrong number that has been written down can be corrected.

<a id="sec_17_4_2"></a>

### 17.4.2 Quotas

**Definition.** Quotas are limits set by the provider for requests and tokens per unit of time.

**Purpose.** Knowing them protects against an outage that is not one.

**What it includes.** Separate limits for requests, input and output. Limits per account, region and model, which all applications of the enterprise share. Increases that need days or weeks. Reserved capacity against a fixed price, for the predictable part of the load. A display of consumption against the limit, with an alarm at 70%. An allocation within the enterprise: each application receives a share, so that one cannot exhaust everything. The common gateway from *Enterprise AI Governance* is the natural place for this.

**Why it is needed.** On the first morning of a campaign, the assistant returns errors. The provider is working perfectly. The quota was set for the pilot, and nobody had looked at it since. An increase takes four working days. Quotas are the dullest item on the list before a launch, and the one that most often spoils it.

<a id="sec_17_4_3"></a>

### 17.4.3 Priorities and Queues

**Definition.** Admission control decides, when capacity is scarce, which requests are processed immediately, later or not at all.

**Purpose.** It protects what is important from what is numerous.

**What it includes.** Three or four classes, as in the table, agreed with the business before the peak. Separate shares for each, so that the lowest cannot displace the highest. Queues with a maximum length, since a request that has been waiting for 30 seconds is no longer of use to anyone. An honest message on the expected time. Recognition of requests whose user has already left. Limits per user, so that a single one with a script does not occupy the capacity of a thousand.

<a id="tbl-17-5"></a>



Table 17.5: Priority classes under load

| Class | Example | Under load |
|:---|:---|:---|
| Critical | Report of an accident, payment | Always, own share |
| Interactive | Question from a customer or a store | Short queue, then a simpler answer |
| Accompanying | Suggestions, automatic summaries | Switched off first |
| Background | Evaluation, enrichment of data | Waits until night |



**Why it is needed.** Without classes, the order of arrival decides. Then the enrichment of 80,000 product texts competes with a customer who is standing in front of a wrong shelf. Computers consider this fair. Everyone who works in a store knows that the queue at the till and the inventory are not equally important. Nobody would ask them to take turns.

<a id="sec_17_4_4"></a>

### 17.4.4 Behaviour Under Overload

**Definition.** Overload protection keeps a system useful when demand exceeds capacity.

**Purpose.** It prevents a bottleneck from turning into a collapse.

**What it includes.** Reaction to a rejection by the provider: wait, with increasing and random intervals, and only a few repetitions. One place in the chain that repeats, and not every one. Reduced functions: shorter context, smaller model, prepared answers (<a href="ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">Chapter 15</a>). A break in calls when errors accumulate, so that the provider and the system can recover. Rejection at the entrance in place of a failure in the middle, since half-finished work is the most expensive kind. A return to normal in steps. <a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">Chapter 19</a> treats outages.

**Why it is needed.** Under load, a call takes ten seconds in place of three. The application gives up after eight and tries again, three times. The demand is now quadrupled, and none of the answers arrives in time. The system is fully occupied producing results for which nobody is waiting. Many “outages of the provider” are self-made in this way. The remedy costs one afternoon and is usually built after the first peak.

<a id="sec_17_4_5"></a>

### 17.4.5 Testing Under Load

**Definition.** A load test exposes the system to the expected peak and beyond in order to find its limit and its behaviour there.

**Purpose.** It replaces assumptions with observation, before customers provide it.

**What it includes.** Realistic requests from the load model, with long and short ones, and not the same sentence a thousand times. This would only test the cache. A slow increase until something gives way, followed by the question of what it was. Measurement of time and also of quality, since some protections change the answers. Agreement with the provider, and a budget, because the test costs real money. A simulated model for the frequent tests of one’s own components. A test of the background tasks at the same time.

**Why it is needed.** The first limit is nearly always a surprise. It is not the model but the database for sessions, the search or a connection limit in a component that nobody had on the list. Better to discover this on a Tuesday in October. The second insight is how the system fails: it becomes slower, or it falls over. The former can be explained to customers.

**Example.** Before Black Friday, the retailer expected six times the usual load for the order assistant. The test reached the limit at 3.8 times. The model still had reserves. The search service permitted only 200 connections, and each connection stayed open until the model had answered, although the search had long since finished. After the correction, the next limit was at 5.5, the provider’s quota for output. An increase was applied for, and in addition answers were shortened from 140 to 90 words. On the actual day, the load rose to 7.1 times the usual level. Accompanying suggestions were switched off for two hours, as agreed. Nobody asked about them.

> [!WARNING]
>
> ### Common Pitfall
>
> Reserving for the average. Capacity was bought for the mean load, since it looked favourable. At the peak, everything runs into the limit, and at night it lies idle. Reserve the base that is always needed, buy the peak on demand, and move everything into the night that does not mind.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how capacity is obtained from a provider.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | On demand | Uncertain or small load | No commitment; competes with other customers at the peak |
> | Reserved | Steady, predictable load | Reliable time; pays for idle hours |
> | Two providers | High importance, uneven load | Reserve and flexibility; double evaluation (<a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">Chapter 19</a>) |

<a id="sec-serving-own-models"></a>

## 17.5 Serving Your Own Models

Some enterprises operate models themselves. This section explains what then becomes their task, and when it is worthwhile. <a href="#fig-17-5">Figure 17.5</a> shows that the model is one of four parts of own operation, and that a week of measured use decides between own operation and a provider.



<a id="fig-17-5"></a>

![Own operation has four parts, and the model is only one of them](../../assets/diagrams/rendered/ch17-serving.png)

*Figure 17.5: Own operation has four parts, and the model is only one of them*



<a id="sec_17_5_1"></a>

### 17.5.1 When It Is Worthwhile

**Definition.** Self-hosting means that an enterprise runs an open model on hardware that it controls, whether owned or rented.

**Purpose.** It provides control over data, version, time and place.

**What it includes.** Good reasons: data that must not leave the premises, operation without a connection, a small specialized model with high volume, a fixed version for years. Weak reasons: “cheaper”, without a calculation, and “independent”, if nobody can operate it. The comparison includes people: at least two who can be reached. The middle way is a provider that operates open models as a service. It gives a free choice of model without one’s own machines. <a href="ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">Chapter 4</a> treats the choice of model and its licence.

**Why it is needed.** The price per token on one’s own hardware looks irresistible in a table that assumes full use. The second table, with the actual load, tells another story. The decision also binds for years, with hardware that ages faster than any other. It can be right. It should be based on one of the good reasons, and not on annoyance about an invoice.

<a id="sec_17_5_2"></a>

### 17.5.2 How a Model Is Served

**Definition.** A serving engine executes a model for many simultaneous requests and distributes memory and computing time among them.

**Purpose.** Its operation explains why time and quantity compete with each other.

**What it includes.** Two phases: reading the input requires much computing, and writing requires much memory bandwidth. For each running request, the engine keeps an intermediate state in memory. This grows with the length of the context and limits the number of simultaneous requests. Requests are combined in groups, and new ones join continuously. Larger groups increase the total quantity and slow down each individual one. Woosuk Kwon and others showed in 2023 that better management of this memory allows two to four times the quantity. Such methods are part of common open engines.

**Why it is needed.** Architects do not have to build an engine. They should know the levers in order to ask the right questions. Which context length was assumed? How many simultaneous requests at which speed? “It manages 5,000 tokens per second” is a statement about the total of all requests. It says nothing about how long a single customer waits.

<a id="sec_17_5_3"></a>

### 17.5.3 Sizing

**Definition.** Capacity sizing determines how many machines are needed for a load within a time target.

**Purpose.** It connects the load model with an investment.

**What it includes.** A measurement with one’s own requests and not from a data sheet. The useful throughput: only requests that keep the time target count. One machine as the unit, multiplied by the peak, plus a reserve for failure and maintenance. The degree of use over the week. The table shows its effect for a machine that costs four euros an hour and manages 10,000 answers in that time. Background tasks fill the gaps and improve the calculation.

<a id="tbl-17-6"></a>



Table 17.6: Sizing self-hosted capacity by average use

| Use on average | Answers per hour | Cost per 1,000 answers |
|---------------:|-----------------:|-----------------------:|
|            80% |            8,000 |             0.50 euros |
|            40% |            4,000 |              1.00 euro |
|            10% |            1,000 |             4.00 euros |



**Why it is needed.** An internal assistant is used from eight to six, on five days. This is less than a third of the week, and within these hours the use varies as well. Hardware for the peak is then idle for most of its life. The degree of use is the most important number in the whole calculation. It is also the one that is most often replaced by the word “assumed”.

<a id="sec_17_5_4"></a>

### 17.5.4 Making Models Faster

**Definition.** Inference optimization reduces the computing effort of a model with little or no loss of quality.

**Purpose.** It obtains more answers from the same hardware.

**What it includes.** Reduced precision of the numbers, which saves memory and often has a barely noticeable effect. A small model that has learned from a large one for exactly one task. Speculative decoding: a small model proposes several words, and the large one checks them in a single step. Yaniv Leviathan and others reached two to three times the speed in 2023, with an identical result. A common stored beginning, as with the providers. Each method is tested with one’s own cases, by language and topic, because losses are distributed unevenly.

**Why it is needed.** These methods are well understood and part of common tools. A team that doubles its machines without having tried them pays for a second set of an unused one. The caution concerns the test. A compressed model may remain at 91% on average and fall from 88% to 74% in Finnish. Compression is a new version and passes through the same gates.

<a id="sec_17_5_5"></a>

### 17.5.5 Operating It

**Definition.** Model operations on one’s own hardware comprise provision, monitoring, updates and reserve for the serving of models.

**Purpose.** They provide what a provider otherwise includes in the price.

**What it includes.** Starting time: loading a large model takes minutes, so capacity must be there before the load. Rules for scaling by queue length and not by processor load. Monitoring of memory, temperature and errors that lead to nonsense and not to a crash. Updates of the engine, with evaluation, as they can change results. A second location or a provider as a fallback. Security updates, access protection, and an inventory of the models. A plan for the end of life of hardware and model.

**Why it is needed.** A pilot on one machine under a desk works wonderfully. Operation means that it works on Sunday at four in the morning. An update has just run, a module is defective, and the only expert is on a mountain. This ability takes a year to build. It should exist before the first important application depends on it, and not as a result of its failure.

**Example.** The retailer examined its own operation of a model for product texts. The invoice of the provider was 5,200 euros a month. Two rented machines would have cost 5,800, plus half a position. For general texts, this was not worthwhile. For one step, it was. Assigning 48,000 articles to 1,400 categories needed 2.1 million short calls a month. Articles are checked again after every change of price, text or supplier. A small model trained for the purpose ran on one smaller machine at 71% use, mostly at night. With two days of care a month, it cost 1,700 euros instead of 2,600. The other steps remained with the provider. The architecture record contains the date on which this calculation will be repeated.

> [!WARNING]
>
> ### Common Pitfall
>
> Comparing the price of a machine with the price per token. The machine costs money even when nobody asks. Calculate with the measured load of a normal week, add the people and the reserve, and compare then. If the result is close, choose the solution that can be left again more easily.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where a model runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Interface of a model provider | Changing load, best quality needed | No operation; dependence on versions and quotas |
> | Open model operated by a service | Free choice of model, own version | Middle way; prices and care differ |
> | Own hardware | Data must stay, high steady load, specialized model | Full control; people, reserve and ageing hardware |

<a id="sec-two-second-first-response"></a>

## 17.6 Worked Example — Meeting a Two-Second First Response

**Context and constraints.** The customer assistant in the shop answered questions on orders, products and stores. In 95% of the cases, the first word appeared within 4.6 seconds. An analysis showed that 23% of customers had left by then. The product owner demanded two seconds before the Christmas season, which was ten weeks away. Quality was not to fall, and the budget was to rise by no more than 10%.

**Alternatives considered.** The team compared three ways.

<a id="tbl-17-7"></a>



Table 17.7: Ways compared to reach a two-second first response

| Option | First word (95%) | Reason for the decision |
|:---|:---|:---|
| Smaller model for everything | 2.9 seconds | Rejected: 7 points less quality, target missed |
| Restructured process with a budget | 1.9 seconds | Chosen |
| Semantic cache for frequent questions | 0.2 seconds for hits | Added in week eight as a supplement |



**Outcome.** The process was drawn as a time axis, and each step received a share.

<a id="tbl-17-8"></a>



Table 17.8: Time budget per step for the first response

| Step | Before | Budget |
|:---|---:|---:|
| Connection and session | 340 ms | 150 ms |
| Rewriting the question | 820 ms | 0 ms, only for follow-up questions |
| Classification and safety rule | 410 ms | 120 ms, at the same time as the search |
| Search and ranking | 1,150 ms | 450 ms |
| Reading by the model until the first word | 1,240 ms | 800 ms |
| Check of the first sentence | 640 ms | 250 ms |



The shares come from requests near the 95% value, since percentiles of single steps cannot simply be added. <a href="#fig-17-6">Figure 17.6</a> shows the revised path, in which 11 topics are answered from systems of record and the exact cache is used only when all fields are known.



<a id="fig-17-6"></a>

![The path to the first word after the revision, with the corrected cache](../../assets/diagrams/rendered/ch17-retailer-response.png)

*Figure 17.6: The path to the first word after the revision, with the corrected cache*



The context was reduced from 11,000 to 5,500 tokens, with a stable beginning. The check of the first sentence was taken over by code and a small model. The last supplement was a semantic cache. The team had read that 30% of all questions are repetitions. If a new question had a similarity of at least 0.95 to a stored one, the stored answer appeared.

**Costs and measures.** The conversion took nine weeks. The first word came after 1.9 seconds in 95% of cases, and after 0.7 in the median. The share of customers who left fell from 23% to 11%. The cache answered 34% of the questions and lowered the monthly costs by a quarter. In the evaluation suite, quality remained unchanged. The suite did not contain the cache, since it called the model directly.

**Failure scenario.** On 24 December, the store in Eastbridge closed at two in the afternoon, and the store in Westbridge at four. At nine in the morning, a customer asked: “How long is the store in Westbridge open today?” The answer was right and entered the cache. The question about Eastbridge had a similarity of 0.97. By the afternoon, 3,400 customers had received the opening hours of a different store. The assistant had been faster than ever before. A family drove 40 kilometres for a turkey that had been ordered and paid for. They stood in front of a dark window at half past two.

Customer service received 214 complaints on that day. The employee on duty tested the assistant at three o’clock and asked about his own store. The answer was right, as nobody had asked before him with similar words. He reported “cannot be reproduced”. Only in the evening did a developer read the trace of one complaint. There was no model call in it at all.

The review between the holidays examined 1,200 hits by hand. Of these, 5.8% were wrong. Stores had been confused most often. After them came “with receipt” and “without receipt”, then article numbers that differed in one digit. In 61 cases, a customer had received an answer that contained another person’s order date. The rule that personal questions were not stored had looked for the word “my”. “Has the parcel from Tuesday been sent?” does not contain it. These cases were reported to the data protection officer and to the people concerned.

The semantic cache was switched off and did not return. Two things took its place. Opening hours, returns, delivery costs and eight other topics receive prepared answers from the systems of record, with the store as a field. For the remaining questions, there is an exact cache. Its key contains topic, store, country, language, customer status, version of the sources and date. If one field is unknown, nothing is stored. Answers to signed-in customers are never stored. The evaluation suite now calls the complete system from the outside, as a customer does, and contains 80 pairs of similar questions with different answers.

The new solution answers 27% of the questions without a model, compared with 34% before. In a sample of 1,000, none was wrong. The time to the first word remained at 1.9 seconds. The family received the turkey on the evening of 24 December. The regional manager had driven it to them personally. She has been reading the measure “wrong hits” every month since then, before the measure “speed”.

> [!NOTE]
>
> ### Review Checklist — Performance, Latency and Capacity
>
> - □ There is a target for the first reaction and one for the complete result.
> - □ Each step on the critical path has a share of the budget and an owner.
> - □ Reports show the slow cases by group and not the average.
> - □ Independent steps run at the same time.
> - □ The key of each cache contains everything that determines the answer.
> - □ Wrong hits are measured with a sample, and personal answers are not shared.
> - □ Each step uses the smallest model that reaches its threshold.
> - □ Quotas, priorities and reduced functions were agreed before the peak.
> - □ The load test covered the whole system beyond the expected peak.
> - □ Self-hosting was calculated with the measured use, people and reserve.

*Developed as a case:* [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html).

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- The first reaction and the complete result need separate targets.
- Most waiting time arises from steps in sequence and not from the model.
- A stable beginning of the context saves time and money without loss.
- An answer cache claims that two questions are equal, and this must be proven.
- Shorter outputs improve speed, cost and usability at the same time.
- Under load, priorities decide, and uncontrolled repetition makes everything worse.
- The degree of use decides whether own hardware is worthwhile.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  Why is the average response time misleading (<a href="#sec-latency-budgets">Section 17.1</a>)?
2.  What must the key of an answer cache contain (<a href="#sec-streaming-caching-batching">Section 17.2</a>)?
3.  When is a cascade more expensive than the large model alone (<a href="#sec-routing-cascades">Section 17.3</a>)?
4.  How can repetition turn a bottleneck into an outage (<a href="#sec-capacity-quotas">Section 17.4</a>)?
5.  Why did the evaluation suite not discover the wrong opening hours (<a href="#sec-two-second-first-response">Section 17.6</a>)?

<a id="sec_17_8"></a>

## 17.8 Further Reading

<!-- library:further-reading ch17 -->

- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Bass, L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*. Addison-Wesley, 2025.
- Nielsen, J. *Usability Engineering*. Morgan Kaufmann, 1993.
- Dean, J. and Barroso, L. A. “The Tail at Scale”. *Communications of the ACM*, 56(2), 2013.
- Chen, L., Zaharia, M. and Zou, J. “FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance”. arXiv 2305.05176, 2023.
- Ong, I. et al. “RouteLLM: Learning to Route LLMs with Preference Data”. arXiv 2406.18665, 2024.
- Schroeder, L. G. et al. “vCache: Verified Semantic Prompt Caching”. arXiv 2502.03771, 2025.
- Gu, C. et al. “Auditing Prompt Caching in Language Model APIs”. arXiv 2502.07776, 2025.
- Kwon, W. et al. “Efficient Memory Management for Large Language Model Serving with PagedAttention”. *SOSP*, 2023.
- Leviathan, Y., Kalman, M. and Matias, Y. “Fast Inference from Transformers via Speculative Decoding”. *ICML*, 2023.
- Amazon Web Services. *AWS Well-Architected Framework: Generative AI Lens*. 2025.
- Microsoft. *Azure Well-Architected Framework: AI Workloads on Azure*. Microsoft Learn.

<!-- /library -->

---

← [16. Security and Privacy by Design](ch16-security-and-privacy-by-design.md) · [Contents](../../README.md) · [18. Cost Architecture](ch18-cost-architecture.md) →
