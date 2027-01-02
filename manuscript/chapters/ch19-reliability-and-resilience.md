← [18. Cost Architecture](ch18-cost-architecture.md) · [Contents](../../README.md) · [20. Deployment and Release Architecture](ch20-deployment-and-release-architecture.md) →

<a id="sec-reliability-resilience"></a>

# 19. Reliability and Resilience

When a database fails, everyone notices. When a model becomes worse, it continues to answer, politely and in complete sentences. AI systems therefore fail in two ways. The loud one is familiar: a provider does not answer, a connection breaks, a queue grows. The silent one is new: everything is green, and the answers are wrong. Reliability has to cover both. In addition, there are long tasks that run for hours and must survive an interruption in the middle. This chapter arranges the kinds of failure and shows how a system survives the loss of its model provider. It then deals with gradual decline, and with service levels for results that are only right most of the time. A section on the recovery of tasks follows. In the closing case, the switch to the second provider succeeds in 40 seconds. For 140 customers, this is where the trouble begins.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Important work stops if one model provider does not answer.
> - A second model has been configured, and its use has never been practised.
> - Users say that the system “used to be better”, and all displays are green.
> - An agreement on availability is to be signed for a system with a model.
> - Agents work on tasks that last longer than the connection.

> [!TIP]
>
> ### Key Takeaway
>
> Plan for the loud failure with alternatives that are in use every day, and for the silent one with measurements that run every hour. An alternative that has only been tested with questions has not been tested for actions. Keep the state of every task in your own hands.

<a id="sec-failure-modes"></a>

## 19.1 Failure Modes of AI Systems

Before protection comes the list of what can go wrong. This section extends the usual list by the failures that are typical of models. <a href="#fig-19-1">Figure 19.1</a> shows that loud failures raise an alarm in minutes, while silent ones are found only after days, unless checks of age, count and plausibility make them loud.



<a id="fig-19-1"></a>

![Loud failures stop the system, and silent ones let it continue](../../assets/diagrams/rendered/ch19-modes.png)

*Figure 19.1: Loud failures stop the system, and silent ones let it continue*



<a id="sec_19_1_1"></a>

### 19.1.1 Loud and Silent

**Definition.** A loud failure prevents a result or reports an error, and a silent failure delivers a wrong or worse result that looks normal.

**Purpose.** The distinction decides on the means: alarm and alternative, or measurement and comparison.

**What it includes.** Loud: no answer, timeout, rejection, invalid format, quota exceeded. Silent: outdated source, wrong passage, changed model, lost context, omitted step, a check that no longer finds anything. Between them lie partial failures: the search returns two results in place of five. Good design makes silent failures loud. If the source is older than permitted, the system says so. If a tool returns an empty list, a check asks whether this is plausible. Each silent failure that was discovered receives such a check.

**Why it is needed.** Operations departments have been trained on loud failures for decades. For the silent ones, nobody is on call. In the retailer’s list of the 30 most serious incidents with AI systems, seven were loud. They lasted 71 minutes on average. The 23 silent ones lasted 19 days. The damage was distributed accordingly.

<a id="sec_19_1_2"></a>

### 19.1.2 A List by Component

**Definition.** The failure catalogue names for each component how it fails, how this is recognized and what then happens.

**Purpose.** It turns experience into a checklist for new designs.

**What it includes.** The table as a beginning. Each system adds its own lines, above all from its incidents. For each line, a decision: prevent, recognize and bridge, or accept. The last one is permitted if the consequence is small and the person responsible agrees. The catalogue is used at three moments: in the design, in the planning of exercises, and as the first page of the operating manual.

<a id="tbl-19-1"></a>



Table 19.1: Loud and silent failures by component

| Component | Loud | Silent |
|:---|:---|:---|
| Model | No answer, rejection | New version, worse in one language |
| Search and index | Service unavailable | Half the documents missing after an update |
| Tools | Error message, timeout | Success reported, nothing done |
| Memory and state | Cannot be loaded | Belongs to another person or is outdated |
| Guardrails | Block everything | Find nothing any more |
| Evaluation | Run breaks off | Measures an old version |



**Why it is needed.** The right-hand column is empty in most operating manuals. The authors were asked what can fail, and they thought of red lamps. The question “How could this be wrong without anyone noticing?” fills the column within half an hour. The resulting lines are the ones that later appear in the post-incident reviews, with the remark “not foreseen”.

<a id="sec_19_1_3"></a>

### 19.1.3 Chains and Their Availability

**Definition.** Chain availability is the probability that all components necessary for a result work at the same time.

**Purpose.** It shows that many good parts can make up a mediocre whole.

**What it includes.** Multiplication of the individual values, as in the table. A distinction between necessary and helpful parts: if the ranking fails, the unranked order is used. Each helpful part has a time limit, after which work continues without it. The number of necessary parts is reduced before each of them is improved. The values are measured from one’s own point of view and not copied from a contract. The path to the provider also belongs to them. [Section 14.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_2) explains the usual measures and their agreements.

<a id="tbl-19-2"></a>



Table 19.2: Availability of a chain by number of necessary parts

| Necessary parts | Each 99.5% available | Each 99.9% available |
|----------------:|---------------------:|---------------------:|
|               1 |                99.5% |                99.9% |
|               4 |                98.0% |                99.6% |
|               6 |                97.0% |                99.4% |



**Why it is needed.** An assistant needs login, search, model, two tools and a safety check. Each part has excellent values. The whole is unavailable for almost 22 hours a month at 97%. Nobody promised this, and nobody calculated it. The question “Do we really need this in order to answer?” is the cheapest measure for reliability. It often turns out that three of the six parts are helpful and not necessary.

<a id="sec_19_1_4"></a>

### 19.1.4 Common Causes

**Definition.** Correlated failure is the simultaneous loss of several parts because they depend on the same thing.

**Purpose.** It checks whether alternatives are really independent.

**What it includes.** Same region, same platform, same login service, same network. The same model in main path, guardrail and judge. The same quota for all applications. The same release that reaches everything at once. The same reaction of everyone else: if a provider fails, its customers move to the others within minutes. On 3 September 2026, three large providers had disruptions of two to three and a half hours that overlapped. Whether they were connected remained disputed. A drawing with all the layers side by side reveals common boxes.

**Why it is needed.** “We have two providers” is a statement about contracts. The *Enterprise AI Governance Handbook* describes how the retailer’s first and second providers were in the same cloud region and disappeared together. A third way is therefore always considered: one without any model. It shares nothing with the others, and for this reason alone it is valuable.

<a id="sec_19_1_5"></a>

### 19.1.5 Analysing Failures in Advance

**Definition.** Failure analysis examines a design systematically for its possible failures, their consequences and their recognition, before operation.

**Purpose.** It moves the first incident into a meeting room.

**What it includes.** Two hours with development, operation and business. For every arrow in the diagram: what if nothing arrives, too late, twice, or something wrong? Assessment by consequence, frequency and time until discovery. The last of these deserves the greatest weight in AI systems. A list with at most ten measures. For the three most important failures, an exercise that shows whether the assumption is right. Repetition after larger changes. The result is a table and not a report.

**Why it is needed.** Teams know the weaknesses of their system. Ask at lunch what will fail first, and you will receive a precise answer. It is not written down, because nobody asked officially. The analysis is this official question. It costs an afternoon, and it often finds failures for which one line of code is enough.

**Example.** The team for call summaries went through its seven arrows. At the arrow from the recording to the transcription, somebody asked: “And if the recording is empty?” It was tried out. The transcription returned an empty text, and the model wrote a summary: “Customer asked about the status of the order. The matter was resolved.” It had invented the most frequent call. A look at the last quarter found 212 such summaries, all from one telephone system with a defective channel. The new check has three lines: under 20 words, there is no summary. It now reports defective devices earlier than the technicians do.

> [!WARNING]
>
> ### Common Pitfall
>
> Silent helpfulness in the code. An error is caught, a default value is used, and everything continues. For a colour, this is fine. For a price, a source or a permission, a loud failure becomes a silent one. Each default value in such places is reported and counted, and somebody looks at the number.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what happens when a helpful part fails.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Continue without it and say so | Users can judge the difference | Honest; the message must be understandable |
> | Continue without it and record it | Difference is small | Undisturbed use; risk of silent decline |
> | Stop | The part protects against serious harm | Safe; availability falls |

*Developed as a case:* [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html).

<a id="sec-provider-failure-fallback"></a>

## 19.2 Provider Failure and Fallback

The model usually belongs to somebody else. This section describes how a system recognizes its loss and continues to work.

At enterprise level, the *Enterprise AI Governance Handbook* covers the criticality of a use and the levels of fallback in [Section 7.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch07-ai-in-the-business-architecture.md#sec-business-continuity-without-ai). At software level, the *AI Software Engineering Handbook* covers circuit breakers and fallback in the component in [Section 9.3.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_3). <a href="#fig-19-2">Figure 19.2</a> shows the three ways to continue after a failure, with the second model kept warm by 3% of traffic every day, and a way that needs no model at all.



<a id="fig-19-2"></a>

![Three ways to continue, of which one needs no model](../../assets/diagrams/rendered/ch19-fallback.png)

*Figure 19.2: Three ways to continue, of which one needs no model*



<a id="sec_19_2_1"></a>

### 19.2.1 Recognizing the Failure

**Definition.** Failure detection decides from one’s own observations whether a provider is usable at the moment.

**Purpose.** It triggers the right reaction within seconds and not after a telephone conference.

**What it includes.** Rate of errors, time until the first word, share of unusable formats, in windows of one minute. A small permanent test call for each model and region, even when there is no traffic. The status page of the provider as an additional source, since it often follows later than one’s own measurement. A distinction between “does not answer” and “answers slowly”. The second is more harmful, because it ties up one’s own resources. A threshold with a hold time, so that the system does not switch back and forth.

**Why it is needed.** A provider that is completely down is the simple case. More frequent is the one that fails for 8% of requests and is slow for the others. Without a threshold, this is discussed for an hour. Is it serious enough? Will it be over in a moment? A number that was agreed on a quiet day ends the discussion. It may be imperfect. It is available immediately.

<a id="sec_19_2_2"></a>

### 19.2.2 Reacting in Steps

**Definition.** The failure reaction is the fixed sequence of repeat, avoid, replace and simplify.

**Purpose.** It treats a short disturbance differently from a long one.

**What it includes.** First, one repetition after a short, random wait, for reading calls only. Then a breaker: if errors accumulate, no further calls are made for some time, except for individual probes. Then the alternative. Finally, the simplified mode (<a href="ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">Chapter 15</a>). Each step has a time limit that fits into the total budget (<a href="ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">Chapter 17</a>). Michael Nygard described these patterns for ordinary systems. For models, two features are added. Repetition costs money, and the second answer may differ from the first. The sequence is implemented once, in the gateway.

**Why it is needed.** If each application invents its own reaction, twelve variants arise. Three repeat endlessly, two never switch, and one switches after a single error. In an outage, they disturb each other. One common sequence is less elegant than the best of the twelve. But it is known, tested, and can be explained at three in the morning.

<a id="sec_19_2_3"></a>

### 19.2.3 The Second Model

**Definition.** A model fallback is a different model that takes over the tasks of the first and has been tested for exactly this purpose.

**Purpose.** It maintains the full function with a small, known loss.

**What it includes.** The layers in the table. The text of the instruction is the smallest difference. Agents need equality of behaviour with tools: format of parameters, several calls at once, reaction to errors. The history of a conversation must be in a neutral format, as each provider structures it differently. A separate version of the instruction for each model, with a common core. Use in daily operation, for example 3% of the traffic, so that it is known to work. The same gates as for the main path. A sufficient quota, requested in advance, for the entire load.

<a id="tbl-19-3"></a>



Table 19.3: Layers in which a second model differs and their tests

| Layer | What differs | Test |
|:---|:---|:---|
| Text | Tone, length, languages | Reference cases |
| Structure | Fields, empty values, numbers | Format checks |
| Tools | Parallel calls, order, end signal | Tool cases in a test environment |
| History | Roles, identifiers, stored reflection | Change in the middle of a conversation |
| Limits | Context length, quota, speed | Load test with the full volume |



**Why it is needed.** In the configuration, the second model is one line. This line is the reason why the risk register says “solved”. A model that is never used is a claim. It has a quota for tests, an instruction from last year and a colleague who had access. Whoever sends it 3% of the work every day no longer needs to believe in it.

<a id="sec_19_2_4"></a>

### 19.2.4 Continuing Without a Model

**Definition.** A model-free mode provides the core of a service with search, rules, forms and people.

**Purpose.** It protects against the simultaneous loss of all models.

**What it includes.** The question of what users need at the very least. Search results without a formulated answer. Forms for the most frequent matters. Prepared texts for the most important topics. Acceptance of a request with a promised time. A telephone number with sufficient staff. For internal processes, the procedure from before, with people who still know it (<a href="ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a>). The mode is visible: “The assistant is not available at the moment. You can search here directly.” It is also useful on days without an outage, namely for those who do not want an assistant.

**Why it is needed.** The passages found by the search answer the question in many cases, only less elegantly. In the store assistant, 71% of the users in an outage exercise were satisfied with the marked passage. The team had expected 30%. A simple mode that works for certain is worth more than a third model in the same data centre as the first two.

<a id="sec_19_2_5"></a>

### 19.2.5 Exercising and Returning

**Definition.** A failover exercise switches off a dependency deliberately in order to test the switch, the alternative and the return.

**Purpose.** It turns a plan into an ability.

**What it includes.** Start small: one application, in the morning, announced. Later without notice and with everything. Not only a model is switched off but also a region, a login or an index. Measures: time until recognition, time until the switch, errors, quality in the alternative, tasks in progress. The return is part of it, with a gradual increase, since the recovering provider is overloaded at first. A list of findings with owners. [Section 14.4 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_4) describes such experiments in general. At least two per year for critical systems.

**Why it is needed.** The first exercise always fails, and this is its value. An address is wrong, a quota is missing, a person is on holiday. In an exercise, these are notes on a list. The second most frequent discovery concerns the return. Nobody had planned it, and the system remained on the second model for eleven days, because everything seemed to be working.

**Example.** For an exercise, the retailer blocked the first provider for the copilot in customer service on a Wednesday at ten. The gateway switched after 35 seconds. The answers came, and their quality was as expected. After twelve minutes, the second provider began to reject requests. The quota had been calculated for the average and not for ten in the morning. The simplified mode took over and showed only passages. An employee called and asked who had improved the assistant, as it was now so pleasantly brief. The quota was tripled. The comment went to the product owner, who shortened the answers two weeks later.

> [!WARNING]
>
> ### Common Pitfall
>
> Switching off as the test. The first model is blocked, the second one answers, and the exercise has been passed. Nobody looked at what the answers led to. Follow ten cases to the end: is the return in the system, did the label arrive, is the state correct? An alternative is only as good as its effect.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a second model is kept ready.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Constantly in use with a small share | Critical systems | Known quality; double care of instructions |
> | Tested monthly, otherwise unused | Moderate importance | Cheap; surprises between the tests |
> | None, only the mode without a model | Interruption of hours is acceptable | Simple and honest; function is lost |

*Developed as a case:* [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html).

<a id="sec-drift-silent-degradation"></a>

## 19.3 Drift and Silent Degradation

Systems with models age even if nobody touches them. This section names the causes and shows how the decline is noticed early. <a href="#fig-19-3">Figure 19.3</a> shows that the hourly fixed questions tell a change in the system from a change in the world, and that each leads to a different response.



<a id="fig-19-3"></a>

![Fixed questions show changes in the system, and samples show changes in the world](../../assets/diagrams/rendered/ch19-drift.png)

*Figure 19.3: Fixed questions show changes in the system, and samples show changes in the world*



<a id="sec_19_3_1"></a>

### 19.3.1 What Changes

**Definition.** Drift is the gradual or sudden change of conditions through which a system becomes worse without having been changed.

**Purpose.** Distinguishing its kinds leads to the right countermeasure.

**What it includes.** The kinds in the table. João Gama and others described in 2014 how relationships change in learning systems, suddenly, gradually or in recurring patterns. In systems with language models, the knowledge often ages fastest, and then come the questions. D. Sculley and others had pointed out in 2015 that such systems depend on data and behaviour outside their own code. These dependencies appear in no diagram. For each kind, a source of measurement and an approximate speed are noted.

<a id="tbl-19-4"></a>



Table 19.4: Kinds of change in operation and how they are recognized

| Kind | Example | Recognized by |
|:---|:---|:---|
| Questions | New product group, new language | Comparison of topics with last month |
| World | Customers behave differently | Forecast against actual values |
| Knowledge | Policy changed, page is old | Age and contradictions of sources |
| Model | Provider changes behaviour | Fixed questions, every hour |
| Environment | Tool returns a new field | Contract tests, share of errors |



**Why it is needed.** “The model has become worse” is the usual suspicion. At the retailer, it was right in one of five cases. The wrong diagnosis leads to weeks of work on instructions, while the cause is a document that nobody has updated since the spring. A table with five rows and one measurement each answers the question in an hour.

<a id="sec_19_3_2"></a>

### 19.3.2 Changes at the Provider

**Definition.** Provider-side change is any alteration of model, serving or safety settings that a provider makes without the customer’s action.

**Purpose.** Expecting it prevents trust in an unchanging service.

**What it includes.** Use of fixed versions and not of names that move along. Reading the notices, by a named person. Knowledge that a fixed version is not a fixed behaviour either. Hardware, software and settings underneath it change. Lingjiao Chen and others compared two versions of the same model in 2023, three months apart. In one task, recognizing prime numbers, accuracy had fallen from 84% to 51%. Critics saw a change of habit rather than of ability, but for a user the effect is the same. In September 2025, Anthropic described three overlapping faults in the operation of its models. They had impaired quality for weeks, and the usual evaluations had not shown them.

**Why it is needed.** Providers want to improve, and on average they succeed. Your use is not the average. A model that has become more careful refuses questions that it used to answer. One that has become more talkative destroys a format. The provider cannot know this. Only a customer who measures for themselves will notice, and the message with ten examples is then welcome.

<a id="sec_19_3_3"></a>

### 19.3.3 Fixed Questions, Every Hour

**Definition.** Canary cases are a small set of known questions that is run at short intervals against the live system.

**Purpose.** They separate changes in the system from changes in use.

**What it includes.** 20 to 40 cases from the regression set, covering all paths: languages, topics, tools, second model. Checks by code as far as possible. A run every hour, which costs between twenty cents and a few euros. A comparison with the last days and not only with a threshold. Marks on the calls, so that they are excluded from statistics and trigger no actions. Alarm if two runs in succession deviate. Since the questions remain the same, a change beyond the usual variation has its cause in the system: model, index, tool or configuration.

**Why it is needed.** In normal traffic, everything varies: questions, times of day, people. A fall by three points may be Monday. The fixed questions have no Mondays. They are the cheapest instrument of this chapter and often the first to report. In one case at the retailer, the provider announced a problem on its status page after nine hours. The canary cases had noticed it after two.

<a id="sec_19_3_4"></a>

### 19.3.4 Comparing With the Normal

**Definition.** Baseline comparison evaluates current values against the usual pattern of the same system.

**Purpose.** It finds changes for which nobody has set a threshold.

**What it includes.** Distributions and not only averages: length of the answers, number of steps, share of refusals, languages, sources used, tools called. Comparison with the same day of the previous weeks. Evaluation by group, as a decline usually begins in one place. An account of known events beside the curve: release, new index, campaign, public holiday. A person who looks at the ten curves every week. Automatic detection reports strong deviations, and people see the slow ones.

**Why it is needed.** Many silent failures leave a trace somewhere else. The index lost half its documents, and quality is only measured next week. On the same evening, however, the share of the answer “I could not find anything” doubles. Nobody had a threshold for it. On the curve, a child can see it. The simple values are the best detectives, because they have no opinion about quality.

<a id="sec_19_3_5"></a>

### 19.3.5 Reacting to Decline

**Definition.** The degradation response is the agreed procedure from the first sign to the correction and to the new test case.

**Purpose.** It prevents weeks of watching.

**What it includes.** Three levels: watch, examine, act, each with a value and a deadline. On “act”, the scope is first limited, for example by removing the topic or using the previous version (Chapter 20). Then the cause is sought (<a href="ch21-observability-and-production-evaluation.md#sec-observability-production">Chapter 21</a>). A question about the past: since when, and who was affected? Information to these people if the consequences matter. A new canary case. A reflection on why it was not noticed earlier. For learning systems, new training is one possible answer and not the first.

**Why it is needed.** A slow decline has no moment at which it becomes an incident. In each weekly meeting, it is noted that the values are “somewhat lower, to be watched”. After two months, eight such sentences stand in the minutes. A value and a deadline agreed beforehand create the moment artificially. In the third week on “watch”, it automatically becomes “examine”.

**Example.** In October, the share of refused answers in the store assistant rose from 6% to 9% within three weeks. The canary cases were unchanged, so the system was the same. The comparison of topics showed the reason. Employees were asking about electric blankets, a new product group since the first of the month. The manual had no page on them. The assistant refused correctly. The team sent the 40 most frequent questions to the product department, and three pages were written within two days. The values returned to normal. A proposal to loosen the rule for refusing had already been prepared. It would have lowered the number as well, by means of invented answers.

> [!WARNING]
>
> ### Common Pitfall
>
> Availability as the only measure of reliability. The dashboard shows 99.98%, and this means that something was returned. Place beside it the share of useful answers from the sample. If this second number is missing, write “unknown” in its place. The word has an astonishing effect in management meetings.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a changed model version is handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed version until its end | Regulated or sensitive tasks | Predictable; larger jump at the end |
> | Regular change after a test | Good evaluation available | Small steps, up to date; constant effort |
> | Name that moves along | Experiments, low risk | No effort; changes come without notice |

<a id="sec-service-levels-probabilistic"></a>

## 19.4 Service Levels for Probabilistic Systems

What can be promised if results are right in 94% of cases? This section transfers the established method of service levels to quality. <a href="#fig-19-4">Figure 19.4</a> shows the two error budgets, one for failures measured on all requests and one for wrong results measured on a sample, and what happens when a budget is used up.



<a id="fig-19-4"></a>

![Two budgets for errors: one for failures and one for wrong results](../../assets/diagrams/rendered/ch19-levels.png)

*Figure 19.4: Two budgets for errors: one for failures and one for wrong results*



<a id="sec_19_4_1"></a>

### 19.4.1 What Is Promised

**Definition.** A service level for an AI system states which share of requests receives a usable result within the agreed time.

**Purpose.** It connects technical availability with benefit.

**What it includes.** Several promises side by side, as in the table, as none covers everything. A refusal at the right place counts as usable, and an unfounded one does not. A simplified mode counts with a share that is agreed. The definition of “usable” comes from the evaluation (<a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>). Absolute limits are not levels: a dangerous answer on allergens is not permitted in 0.1% of cases but is an incident. Each promise names its measurement, its period and the person who reports it.

<a id="tbl-19-5"></a>



Table 19.5: Promises of service and how they are measured

| Promise | Example | Measured by |
|:---|:---|:---|
| Answers at all | 99.5% of requests per month | Every request |
| Answers in time | 95% with the first word in 2 seconds | Every request |
| Answers usefully | 94% per month, weakest topic 90% | Sample of 300 a week |
| Hands over properly | 98% accepted within 10 minutes | Every handover |



**Why it is needed.** If only availability is promised, the operator has fulfilled the contract with wrong answers. If “correct” answers are promised, nobody can fulfil it. The middle is a promise about shares with a method of measurement. Business departments understand this at once. They know from their own work that nobody is right every time, and they are grateful for a number.

<a id="sec_19_4_2"></a>

### 19.4.2 Measuring by Samples

**Definition.** Quality indicators for operation are estimated from samples, with an uncertainty that belongs to the report.

**Purpose.** They make a statement possible although not every result can be examined.

**What it includes.** A random sample for the average, and additional samples for rare and risky topics. Assessment by judge and people. The size follows from the change that is to be noticed. The table assumes that 2% wrong answers are normal, that 300 are examined each week, and that 12 or more wrong ones trigger an alarm. Small declines need several weeks or a larger sample. The report shows the range beside the value.

<a id="tbl-19-6"></a>



Table 19.6: Alarms from weekly samples of 300 answers

| True share of wrong answers | Expected in 300 | Chance of an alarm in one week |
|----------------------------:|----------------:|-------------------------------:|
|                 2% (normal) |               6 |                             2% |
|                          4% |              12 |                            54% |
|                          6% |              18 |                            95% |



**Why it is needed.** A sample of 30 finds nothing smaller than a catastrophe. The team looks at its 30 answers every week, finds one or two errors and is reassured. The table shows what an instrument can see at all. This is an uncomfortable calculation, and it is better to do it before the report is trusted. Signals from use shorten the time until discovery (<a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>).

<a id="sec_19_4_3"></a>

### 19.4.3 Budgets for Errors

**Definition.** An error budget is the amount of failure or wrong results that a service level permits within a period.

**Purpose.** It turns a promise into a resource for decisions.

**What it includes.** Two separate budgets: for unavailability and for quality. At 99.5%, the first is about 3.6 hours a month. At 94% useful answers and 9,000 questions a day, the second is 540 a day. The speed of consumption triggers alarms. An agreement on what happens when a budget has been used up: no new functions, work on reliability only. Unused budget may be used for experiments, such as a new model for a small group. [Section 14.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_2) describes the method with its usual alarm values.

**Why it is needed.** “540 useless answers a day” sounds alarming, and it is what was agreed. The number makes it possible to speak about it. Is this acceptable? What would 270 cost? Without a budget, each single error is a scandal or a triviality, depending on who reports it. With it, there is a third possibility: it is within what we decided.

<a id="sec_19_4_4"></a>

### 19.4.4 What Providers Promise

**Definition.** Provider commitments are the contractual assurances for availability, support and change of a purchased model service.

**Purpose.** They limit what can be promised to one’s own users.

**What it includes.** Availability with its definition: which errors count, over which period? In many offers, a rejection because of the quota does not count, nor does slowness. Compensation is usually a credit and has no relation to the damage. No assurance about quality. Notice periods for versions. Support with response times. One’s own measurement as evidence. The rule: what is promised to users must be achievable even in the provider’s worst permitted month, or there is an alternative.

**Why it is needed.** A sales department promises a partner 99.9% for an assistant that rests on a service with 99.5%. This is arithmetic that cannot work out, and it is found in signed contracts. The second surprise is the credit. For five hours without an assistant in the Christmas business, a retailer received 212 euros. The contract had been fulfilled to the letter.

<a id="sec_19_4_5"></a>

### 19.4.5 Informing Users

**Definition.** Reliability communication tells users what they can expect of a system now and in general.

**Purpose.** It enables them to adapt their behaviour.

**What it includes.** In general: what the system does well, and where checking is worthwhile. At the moment: a restriction in plain words, where the user is. Afterwards: a correction for people who received a wrong result, if it matters. A status page for internal users with quality beside availability. The same facts for the service staff before customers call. No apology without a statement on what happens next. Honest statements about uncertainty do not damage trust in the long run, whereas a single concealed week does.

**Why it is needed.** On the day after a faulty release, 1,900 customers have a wrong delivery date. The team corrects the error and is relieved. The 1,900 are still waiting at home on the wrong day. The technical correction ends the cause and not the consequence. Whoever can find the affected people in the trace can write to them. This is the last step of every recovery, and it is often forgotten.

**Example.** The assistant for product questions had a target of 95% useful answers per month. In the second week of May, the sample showed 91%. The quality budget for the month was consumed by the 19th. According to the agreement, the team stopped a planned function, a comparison of products with pictures, and searched for the cause. A supplier had delivered 6,000 data sheets in a new layout, in which units were missing. The correction took four days. The product owner was not enthusiastic about the postponement. She admitted later that without the rule, there would have been a comparison with pictures and wrong centimetres.

> [!WARNING]
>
> ### Common Pitfall
>
> One number for everything. “Our AI has a reliability of 97.3%.” This was calculated from availability, quality and speed, weighted by somebody who no longer works here. Nobody can act on it. Report three numbers with three owners, and begin with the worst.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what is agreed with the users of a system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Availability and time only | Quality is assessed by users themselves | Simple; says nothing about benefit |
> | Shares of useful results with samples | Regular use for clear tasks | Meaningful; needs assessment every week |
> | No agreement, only published values | Early phase, experiments | Honest learning; no basis for critical use |

<a id="sec-recovery-long-tasks"></a>

## 19.5 Recovery of Long-Running Tasks

An agent that works for an hour will be interrupted at some time. This section ensures that work continues, once and only once. <a href="#fig-19-5">Figure 19.5</a> shows that the stored state decides after an interruption whether to continue, repeat with the same identifier or undo the completed steps.



<a id="fig-19-5"></a>

![After an interruption, the state decides what is repeated](../../assets/diagrams/rendered/ch19-recovery.png)

*Figure 19.5: After an interruption, the state decides what is repeated*



<a id="sec_19_5_1"></a>

### 19.5.1 Saving Progress

**Definition.** Durable execution stores the state of a task after each step, so that it can be continued elsewhere after an interruption.

**Purpose.** It decouples the life of a task from the life of a process.

**What it includes.** The stored state: goal, completed steps with results, open steps, budget used, versions. Storage before and after each action with an effect. Storage under one’s own control and not only in the session of a provider. Results of the model are stored as well, since a repetition would produce different ones. Tools for this have existed for ordinary processes for years, and since 2025 they have been widely used for agents. The rule from <a href="ch12-memory-and-state-architecture.md#sec-memory-state">Chapter 12</a> applies: state in fields, not as a transcript of the conversation.

**Why it is needed.** After 40 minutes, the server is restarted because of an update. Without a stored state, the agent begins again, with other words, other steps and a second email to the supplier. Interruptions are not an exception. They occur with every release. In an ordinary program, they cost a few milliseconds. With an agent, they cost its memory.

<a id="sec_19_5_2"></a>

### 19.5.2 Repeating Without a Double Effect

**Definition.** Safe repetition ensures that an action has its effect only once, even if it is requested several times.

**Purpose.** It makes repetition the simplest answer to uncertainty.

**What it includes.** An identifier for each intended action, stored before the call and passed to the target system (<a href="ch08-integration-and-tool-architecture.md#sec-integration-tools">Chapter 8</a>). The target system recognizes the repetition and returns the first result. For systems without this ability, a query before the repetition: does the return already exist? For actions that cannot be queried, a person decides. The identifier follows from the task and the step and not from the wording, since a model formulates the same intention differently the second time. The test interrupts a run at every possible point.

**Why it is needed.** The connection breaks after the request was sent. Was the money refunded? There are three answers: yes, no, unknown. The third is the normal case in distributed systems. An agent that treats it as “no” pays twice. One that treats it as “yes” may leave the customer without money. Only the identifier makes the question harmless.

<a id="sec_19_5_3"></a>

### 19.5.3 Deadlines and Forgotten Tasks

**Definition.** Task supervision observes all open tasks from outside and reports those that make no progress.

**Purpose.** It finds work that has been lost without an error message.

**What it includes.** A list of all accepted tasks with their promised time. A comparison: which are overdue, which have shown no activity for an hour? A component of its own, because the lost task itself cannot report. A reaction by kind: wake, begin again, hand over. The count of accepted tasks against completed ones, every day. The difference must be explained down to the last one. For tasks that wait for a person, a reminder and a deputy. The customer is informed before the promised time has passed.

**Why it is needed.** Errors are reported, and disappearances are not. A task falls out of the queue because a message was confirmed before it was processed. There is no red entry anywhere. The customer waits, and after a week he calls. A daily count like that of the cash register would have found it on the same evening. It needs one line: accepted 1,204, completed 1,187, open 15, missing 2.

<a id="sec_19_5_4"></a>

### 19.5.4 Undoing Half a Task

**Definition.** Compensation reverses the completed steps of a task that can no longer be finished.

**Purpose.** It restores a clean state if continuing is not possible.

**What it includes.** For each action with an effect, a counter-action, defined in the design. An order: usually from the last to the first. Actions without a counter-action, such as a sent letter, come as late as possible in the process. The decision between continuing and undoing is made according to rules. The execution is by code and not by the agent, since an agent in trouble should not improvise. A result that is handed to a person if the compensation fails as well. [Section 15.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch15-distributed-workflows-resilience.md#sec-sagas) explains the pattern for ordinary services.

**Why it is needed.** The replacement has been ordered, the old label has been cancelled, and the refund cannot be made. In this state, the customer receives two parcels and no money. For a program, half a task is an error. For an agent, it may look like a completed one, because it has written a friendly message. The table of counter-actions is dull work. In an emergency, it is the difference between a procedure and a search.

<a id="sec_19_5_5"></a>

### 19.5.5 Restoring Everything

**Definition.** System recovery brings models, indexes, state and configuration back into a consistent state after a major loss.

**Purpose.** It prepares for the day on which more than one process is gone.

**What it includes.** What must be backed up: configuration, instructions, evaluation cases, state of the tasks, memory, register of derived data. What can be created again: indexes and vectors, with the time needed. This time is measured, as for large collections it can be days. The order: state before agents, rights before search. A deletion list that is applied after restoring (<a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>). A check with the canary cases before users return. Targets for the permitted loss and the permitted duration. [Section 12.4 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_12_4) describes recovery in general.

**Why it is needed.** “The index can be rebuilt from the documents at any time.” This is true. For two million passages, it takes 31 hours, if the provider for the vectors permits the quota and its model still exists in that version. Nobody had calculated this. A copy of the index costs a few euros a month and is restored in 20 minutes. Such calculations are made on a quiet afternoon or on the worst day of the year.

**Example.** The agent for supplier master data processed 800 changes a night. After an update of the platform, the process stopped at number 312. The night shift started it again, and it began with number one. The target system recognized 290 repetitions by their identifiers. For 22 others, there was none, since the tool for bank details had been added later. These 22 suppliers received a second letter asking for confirmation. Eleven called, two of them suspecting fraud. The identifier has since been mandatory for every tool that has an effect, and the platform rejects registrations without it. In the next test, the run was interrupted 50 times at random points. The result was the same each time.

> [!WARNING]
>
> ### Common Pitfall
>
> The state at the provider. The session with its history is comfortably stored in the provider’s service, and only an identifier is kept. If the provider fails, the task disappears with the model. Store the state yourself, in a neutral format, even if it seems to be duplicated work until the first outage.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what happens to tasks in progress during an outage.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Wait for the first model | Hours do not matter | No change of behaviour; customers must be informed |
> | Continue with the second model | Time matters, tools have been tested | Little delay; risk at the transition |
> | Hand over to people | Few, important or half-finished cases | Safe; needs capacity and a good summary |

<a id="sec-surviving-provider-outage"></a>

## 19.6 Worked Example — Surviving a Provider Outage

**Context and constraints.** After a failure in a common cloud region, the retailer had moved its second provider to another one. The critical assistants were to survive the loss of the first provider for four hours, with a quality loss of at most three points. The switch was to take place without a person. Among the applications was the returns agent, which had not had an alternative before. The team had seven weeks.

**Alternatives considered.** Three ways were compared for the returns agent.

<a id="tbl-19-7"></a>



Table 19.7: Ways compared to survive a provider outage

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| No alternative, handover to people | No new risks | Rejected: 900 cases in four hours, 60 employees |
| Same agent with the second model | Full function | Chosen |
| Simplified process without an agent | Independent of all models | Retained as the last level |



**Outcome.** The gateway observed error rates and times in windows of one minute. If the threshold was exceeded twice, it switched to the second provider within 40 seconds. The instruction was adapted to the second model. The evaluation with 600 cases showed 92%, compared with 94% for the first. The exercise in June went smoothly: the first provider was blocked for 15 minutes, and the answers continued. <a href="#fig-19-6">Figure 19.6</a> shows the gateway switching models in 40 seconds, with the history in a neutral format and the message to the customer created only from confirmed state.



<a id="fig-19-6"></a>

![The path of the returns agent during an outage, after the correction](../../assets/diagrams/rendered/ch19-retailer-outage.png)

*Figure 19.6: The path of the returns agent during an outage, after the correction*



**Costs and measures.** The project cost 61 days of work. Operation of the second path cost about 400 euros a month in tests and minimum use. The risk register changed the entry “loss of the model provider” from red to green.

**Failure scenario.** On a Tuesday in September, the first provider stopped answering at 14:05. At 14:06, the second took over. The outage lasted two hours and five minutes. In this time, 2,900 customers used the assistants, and hardly any noticed anything. The management sent a message of thanks to the team in the evening. On Thursday, the telephones in customer service began to ring more often than usual. The callers all had the same question. Where was the label for their return?

The trace provided the explanation. For a return, two tools are needed: one creates the return, and the other sends the label. The first model calls them one after the other. The second model often calls both in a single message, which its interface permits and which even saves time. The frame of the agent had been written for the first model. It executed the first call and ignored the second, without an error. The model received one result, assumed that both had been completed, and wrote: “Your label is on its way to you by email.” This happened 140 times, in about three of ten returns.

There was a second group. When the switch took place, 312 conversations were in progress. Their history was stored in the session of the first provider. The second model began without knowledge. It asked customers for the order number that they had given two minutes earlier. Of these, 95 gave up. In 14 cases, the return already existed and was created again.

The review compared the exercise with the outage. The exercise had checked whether answers came. The 600 cases had assessed the text of the answers, and the texts had been excellent. Not one test had looked into the orders system. The interruption had lasted 15 minutes and had begun at six in the morning, when no conversation was in progress.

Five changes followed. The history is now stored by the retailer in a neutral format, and each adapter translates it for its model. An unknown or additional tool call is an error and is no longer ignored. The agent may only say that something has been done if the system of record confirms it. The sentence is created by code from the confirmed state. The second model handles 3% of all returns every day. And 45 tool cases have been added to the evaluation. They contain parallel calls, empty results and a change of model in the middle of the conversation. In the first run, 11 of the 45 failed.

The 140 customers received their label on Thursday evening, with an apology and a voucher for five euros. The next exercise took place at two in the afternoon. It lasted an hour, and at the end two employees counted returns and labels. There were 217 of each. The entry in the risk register is yellow. The head of architecture finds this colour more reassuring than the green of the summer.

> [!NOTE]
>
> ### Review Checklist — Reliability and Resilience
>
> - □ The failure catalogue contains silent failures, with the time until discovery.
> - □ Helpful parts can fail without stopping the result.
> - □ Main path and alternative share no region, platform or login.
> - □ The second model does real work every day, including with tools.
> - □ There is a mode without any model, and it has been used.
> - □ Fixed questions run against the live system every hour.
> - □ Service levels cover useful results, with a sample of sufficient size.
> - □ The state of each task is stored in a neutral format under one’s own control.
> - □ Every action with an effect has an identifier against repetition.
> - □ Accepted and completed tasks are counted against each other every day.

*Developed as a case:* [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html).

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- Silent failures last longer and cost more than loud ones.
- Fewer necessary parts improve reliability more than better ones.
- An alternative that is not used daily is an assumption.
- Fixed questions reveal changes in the system, and samples reveal changes in the world.
- Service levels for AI promise shares of useful results and name their measurement.
- Long tasks need their own state, identifiers and supervision from outside.
- Recovery includes the people who have already received a wrong result.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  How does a loud failure become a silent one through well-meant code (<a href="#sec-failure-modes">Section 19.1</a>)?
2.  In which layers can a second model differ from the first (<a href="#sec-provider-failure-fallback">Section 19.2</a>)?
3.  Why do fixed questions need to be separated from normal traffic (<a href="#sec-drift-silent-degradation">Section 19.3</a>)?
4.  What does a weekly sample of 300 answers reveal, and what not (<a href="#sec-service-levels-probabilistic">Section 19.4</a>)?
5.  Why did the successful exercise not discover the missing labels (<a href="#sec-surviving-provider-outage">Section 19.6</a>)?

<a id="sec_19_8"></a>

## 19.8 Further Reading

<!-- library:further-reading ch19 -->

- Nygard, M. T. *Release It! Design and Deploy Production-Ready Software*. Pragmatic Bookshelf, 2nd edition, 2018.
- Beyer, B. et al. *Site Reliability Engineering*, 2nd ed. O’Reilly, 2026.
- Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025.
- Bass, L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*. Addison-Wesley, 2025.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.
- Gama, J. et al. “A Survey on Concept Drift Adaptation”. *ACM Computing Surveys*, 46(4), 2014.
- Chen, L., Zaharia, M. and Zou, J. “How Is ChatGPT’s Behavior Changing over Time?”. arXiv 2307.09009, 2023.
- Anthropic. “A Postmortem of Three Recent Issues”. September 2025.
- Info-Tech Research Group. “Overlapping AI Outages Expose an Enterprise Resilience Gap”. September
  2026. 
- Amazon Web Services. *AWS Well-Architected Framework: Generative AI Lens*. 2025.
- Google Cloud. *Well-Architected Framework: AI and ML Perspective*. Google Cloud documentation.

<!-- /library -->

---

← [18. Cost Architecture](ch18-cost-architecture.md) · [Contents](../../README.md) · [20. Deployment and Release Architecture](ch20-deployment-and-release-architecture.md) →
