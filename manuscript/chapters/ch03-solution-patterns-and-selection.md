← [2. Framing the Problem and Requirements](ch02-framing-the-problem-and-requirements.md) · [Contents](../../README.md) · [4. Model Selection and Sourcing](ch04-model-selection-and-sourcing.md) →

<a id="sec-solution-patterns-selection"></a>

# 3. Solution Patterns and Selection

Most AI systems that seem new are combinations of a few recurring forms. A system finds passages and explains them. It sorts messages. It predicts a quantity. It fills in a form from a document. It works through several steps with tools. Whoever recognizes these forms designs faster, because the strengths, the costs and the typical failures of each are known. This chapter orders the most important patterns. It distinguishes rules, classical models and generative models, since the choice between them is often skipped. It compares the ways in which a generative model can be adapted to a task, from a better instruction to an agent. It shows how patterns are combined, and it proposes a procedure that leads to the simplest sufficient solution. In the closing case, a team chooses patterns for three uses at once. In one of them, a very capable model helped too much.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Requirements exist, and the team discusses products instead of forms of solution.
> - Every new use is supposed to become a chatbot or an agent.
> - Somebody proposes to train a model, and nobody knows whether this is necessary.
> - A system has grown to nine steps, and the reason for some of them is unknown.
> - Two teams solve the same kind of problem in completely different ways.

> [!TIP]
>
> ### Key Takeaway
>
> Start with the simplest pattern that could meet the requirements, and measure it. Add a step only when a group of cases fails and the step repairs it. Rules, small models and a person are full members of a design and not an admission of weakness.

<a id="sec-catalogue-of-patterns"></a>

## 3.1 A Catalogue of AI Solution Patterns

A pattern describes a problem that returns, a proven structure and its consequences. This section presents the patterns that cover most systems in an enterprise. They are ordered by the task that they perform and not by technology. <a href="#fig-3-1">Figure 3.1</a> shows the patterns grouped by what they do, with the protective patterns wrapped around all three groups.



<a id="fig-3-1"></a>

![Patterns ordered by the task that they perform](../../assets/diagrams/rendered/ch03-catalogue.png)

*Figure 3.1: Patterns ordered by the task that they perform*



<a id="sec_3_1_1"></a>

### 3.1.1 What a Pattern Contains

**Definition.** An AI solution pattern is a named structure of parts that solves a recurring task, together with its conditions, weaknesses and typical checks.

**Purpose.** It gives teams a shared language and a tested starting point.

**What it includes.** Name, task and form. The parts and their order. Conditions under which it works. Known failures. The measures that reveal them. Rough cost and speed. Neighbouring patterns, simpler and more powerful. [Section 19.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_2) introduces patterns from the viewpoint of a complete solution, including hosting. This chapter goes into the inner structure. Collections such as *Machine Learning Design Patterns* and *Generative AI Design Patterns* offer more detail on single techniques.

**Why it is needed.** Without names, every design is described from the beginning. “We split the texts, search with vectors, sort again and let the model write” takes ten minutes and still leaves questions. “Grounded answer with reranking” takes three seconds. The time saved goes into the question that matters: do the conditions of the pattern hold here?

<a id="sec_3_1_2"></a>

### 3.1.2 Patterns That Decide or Estimate

**Definition.** Patterns that decide or estimate return a value: a category, a number, a ranking or an alarm.

**Purpose.** They support decisions that occur often and whose results can be measured.

**What it includes.** The four forms in the table. Their results can be compared with reality, sometimes only after weeks. That makes them easy to evaluate in principle. They need past data that contain the answer, or a generative model that can judge by description. <a href="ch09-predictive-ml-solutions.md#sec-predictive-ml">Chapter 9</a> describes their architecture.

<a id="tbl-3-1"></a>



Table 3.1: Patterns that decide or estimate

| Pattern | Task | Example |
|:---|:---|:---|
| Classification | Assign one of several categories | Reason for a customer contact |
| Regression and forecast | Estimate a quantity | Demand for strawberries tomorrow |
| Ranking and recommendation | Order options by suitability | Substitute for an unavailable product |
| Anomaly detection | Find what deviates from normal | Refrigerator with a creeping defect |



**Why it is needed.** Attention goes to systems that speak. Those that estimate a number often have the greater economic effect, since they influence thousands of decisions every night. Fresh-food forecasting at the retailer has no user interface at all. It is worth more than three assistants together.

<a id="sec_3_1_3"></a>

### 3.1.3 Patterns That Understand and Write

**Definition.** Patterns that understand and write convert text, images or speech into structure or into other text.

**Purpose.** They remove work with language and documents that is repetitive but too varied for rules.

**What it includes.** *Extraction* reads fields from documents. *Transformation* summarizes, translates or changes tone. *Drafting* produces a text that a person completes. *Grounded answer* finds passages and explains them with references, a form that is also known as retrieval-augmented generation. The later forms in this list need more knowledge from outside. The first two receive everything that they need with the input, so their errors are easier to detect.

**Why it is needed.** These forms are often confused, because the same model performs all of them. The difference lies in where the truth comes from. For a summary, it is in the input. For an answer about a rule, it is in a source that must first be found. Whoever builds the second like the first receives fluent inventions.

<a id="sec_3_1_4"></a>

### 3.1.4 Patterns That Act

**Definition.** Patterns that act change something outside the system through tools, in fixed or self-chosen steps.

**Purpose.** They complete a task instead of only describing it.

**What it includes.** *Assisted action*: the system prepares, and a person triggers. *Workflow with AI steps*: code determines the order, and models solve individual steps. *Agent*: the model chooses steps and tools itself, within limits. *Monitoring with intervention*: the system observes and acts on events. Each form needs identity, limits, traces and a way back. <a href="ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a> treats workflows and agents in detail.

**Why it is needed.** The transition from words to actions changes the character of a system. A wrong sentence can be corrected, and a wrong booking has consequences elsewhere. The pattern should state clearly on which side it stands. “The assistant can also do small things” is a sentence with which a system crosses this line unnoticed.

<a id="sec_3_1_5"></a>

### 3.1.5 Patterns That Protect

**Definition.** Protective patterns surround others and limit the consequences of their errors.

**Purpose.** They provide reliability that a single model call does not offer.

**What it includes.** *Contract check* examines form and content. *Second opinion* lets a rule, another model or a person check. *Hand-over* passes the case with its facts to a person. *Fallback* answers more simply when a part fails. *Shadow operation* lets a new version run without effect. *Bounded action* enforces limits outside the model. They are combined with every other pattern and appear again in Chapters <a href="ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a>, <a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a> and <a href="ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a>.

**Why it is needed.** Catalogues usually show the impressive half of a design. The protective half decides whether it may be used. When a team estimates a grounded answer, it should count four parts for the answer and at least three for its protection. Leaving them out does not make the system simpler. It moves the effort to the week after the release.

**Example.** The retailer’s architects assigned the 12 funded uses to patterns. The result fitted on half a page: three grounded answers, two extractions, two transformations, two drafts, two forecasts and one ranking. The order assistant was the only one that also acted. The teams with the same pattern met for an hour. Two of them were just about to write the same component for splitting documents, and a third already had a working one.

<a id="sec_3_1_6"></a>

### 3.1.6 Patterns in the Physical World

**Definition.** Physical patterns let a model perceive or move things in a store, a warehouse or a vehicle, through cameras, sensors, robots or driverless trucks.

**Purpose.** They extend the catalogue to places where an error is a collision or a fall, and not a wrong sentence.

**What it includes.** Three forms are common in retail. *Seeing* reads shelves, labels or damage from images. *Guiding* tells a person or a machine where to go, for example a picking route. *Moving* lets a robot arm pick or a mobile robot carry goods. The first two only inform. The third acts on the world, and it needs a different architecture.

The rule for moving is simple: the model proposes, and a separate safety function decides whether motion is allowed. That function is built without machine learning, from sensors, speed limits and protective stops. Standards describe it: <span data-source="ii-2025-robotics-safety-requirements">ISO 10218-1 and ISO 10218-2</span> for industrial robots, revised in 2025, and <span data-source="iso-3691-4">ISO 3691-4</span> for driverless industrial trucks. <span data-source="iec-61508">IEC 61508</span> covers functional safety in general.

The law follows the same line. The Machinery <span data-source="eu-regulation-2023-1230">Regulation (EU) 2023/1230</span> applies from 20 January 2027. It lists safety components with fully or partially self-evolving behaviour using machine learning among the high-risk machinery that needs third-party conformity assessment. The <span data-source="eu-regulation-2024-1689">AI Act</span> now leaves AI in machinery to machinery law (Section B of its Annex I). The *Enterprise AI Governance Handbook* explains this timetable in [Section 11.1.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec_11_1_4).

<a id="tbl-3-2"></a>



Table 3.2: Seeing or guiding compared with moving in the physical world

| Question | Seeing or guiding | Moving |
|:---|:---|:---|
| Effect of an error | Wrong information, a person corrects | Damage or injury before anyone can react |
| Who stops it | The person who reads it | An independent safety function |
| Evidence | Accuracy on own data | Safety case, standards, conformity assessment |
| Updates of the model | Through evaluation (<a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>) | Also through a new safety assessment |



**Why it is needed.** Teams that come from chat systems carry over their habits. They test with a reference dataset and release when the average is good. A robot that is right 99.9% of the time still drives into a person once in a thousand journeys. Only a function that cannot be persuaded, and that does not learn, makes that number irrelevant.

**Example.** The retailer tested a picking arm in one of its distribution centres for small parts. The supplier’s model chose grip points from camera images and reached 96% first-time grips. The architects asked one question: what stops the arm when a person enters the cell? The answer was a light curtain and a safety controller, certified separately and unaffected by the model. The retailer’s own contract added that each model update comes with the supplier’s statement that the safety function is unchanged. The first update after three months arrived with that statement.

> [!WARNING]
>
> ### Common Pitfall
>
> Letting the model also watch for people. It is tempting to reuse the camera and the model that already see the goods. A safety function that shares a camera, a model or a computer with the task fails together with it. Keep the safety path separate in sensors, logic and power.

> [!WARNING]
>
> ### Common Pitfall
>
> Everything becomes a conversation. A chat window is chosen because the model can converse. Users must then formulate what a button could have said, and they type “invoice status 4711” as into a search field. Choose the interaction according to the task. Many of the best AI functions have no text field.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form in which the system supports a task.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Estimate or classify in the background | Frequent, uniform decisions | Great effect, hardly visible; needs measured results |
> | Answer or draft for a person | Judgement remains with people | Quick benefit; quality depends on attention |
> | Act within limits | Clear rules, reversible effects | Complete relief; needs control and evidence |

<a id="sec-rules-classical-generative"></a>

## 3.2 Rules, Classical Models and Generative Models

Three families of techniques stand behind the patterns. Each has areas in which it is better than the others. This section compares them without regard to fashion. <a href="#fig-3-2">Figure 3.2</a> shows the strengths and costs of rules, classical models and generative models, and that all three are measured on the same cases.



<a id="fig-3-2"></a>

![Three families of techniques and their strengths](../../assets/diagrams/rendered/ch03-families.png)

*Figure 3.2: Three families of techniques and their strengths*



<a id="sec_3_2_1"></a>

### 3.2.1 Rules and Algorithms

**Definition.** Rules and algorithms solve a task through steps that people have formulated explicitly.

**Purpose.** They provide exact, fast and explainable results wherever the solution can be described.

**What it includes.** Calculations, permissions, matching by key, validation, search by words, optimization. They cost almost nothing per case. They can be tested completely or almost completely. Their limits are variety and maintenance: with 400 rules for customer messages, nobody knows the effect of the next one. A combination is common. Rules treat the clear 60% of the cases, and a model treats the rest.

**Why it is needed.** Rules are considered old-fashioned, so they are rarely proposed. The retailer’s analysis of messages showed that 38% contained an order number and one of five clear words. For these, a rule of six lines was right in 99.4% of cases. No model reached this value, and none was as cheap. The question should always be asked, although the answer is sometimes disappointing.

<a id="sec_3_2_2"></a>

### 3.2.2 Classical Machine Learning

**Definition.** Classical machine learning derives a specialized model from past examples of the enterprise.

**Purpose.** It recognizes patterns in structured data better and more cheaply than people or rules.

**What it includes.** Methods for tables, time series and simple categories, for example linear models, decision trees and their combinations. Needed are several thousand examples with known results. Training takes minutes to hours, and the use takes milliseconds. The influence of features can be examined. Maintenance consists of new training when the world changes. The skills are different from those for language models: data preparation, validation and statistics.

**Why it is needed.** For numbers in tables, these methods are still hard to beat. Yet teams send sales figures as text to a language model and ask for a forecast. The answer sounds considered. In the retailer’s test, it was worse than last week’s value multiplied by a factor for the weather. The right tool existed for twenty years before the question was asked.

<a id="sec_3_2_3"></a>

### 3.2.3 Generative Models

**Definition.** Generative models are large pre-trained models that produce text, images or other content in response to an instruction.

**Purpose.** They solve tasks with language and variety without having been trained for them by the enterprise.

**What it includes.** Understanding free text, writing, translating, summarizing, extracting, planning, code. No training data are needed, only cases for evaluation. A first version exists after a day. Costs per case are higher than for the other two families, and the response takes seconds. The behaviour is hard to explain and can change with a new version. Weaknesses are exact calculation, completeness for long inputs and reliable knowledge about recent or internal facts.

**Why it is needed.** They made affordable what formerly required a project with 20,000 labelled examples. This is their real contribution. It explains why they are used first today even where another family is better. A good approach uses this advantage: the generative model produces the first version and the first labels. If volume grows, a small specialized model takes over.

<a id="sec_3_2_4"></a>

### 3.2.4 Comparing the Families

**Definition.** The comparison evaluates the three families for a concrete task according to a few uniform criteria.

**Purpose.** It makes the choice traceable and corrects habits.

**What it includes.** The criteria in the table, applied to the same cases. The comparison costs one to three days, because a simple version of each family is sufficient. The result is recorded with the numbers.

<a id="tbl-3-3"></a>



Table 3.3: Rules, classical models and generative models compared

| Criterion | Rules | Classical model | Generative model |
|:---|:---|:---|:---|
| Input | Structured, clear | Tables, series, short texts | Free text, images, mixed |
| Examples needed | None | Thousands | Cases for evaluation only |
| Cost per case | Close to zero | Very low | Noticeable |
| Explanation | Complete | Partial | Weak |
| Time to first version | Days | Weeks | Hours |
| Typical weakness | Variety | Changes of the world | Exactness, reliability |



**Why it is needed.** Teams choose the family that they know. Data scientists train, developers write rules, and everyone else asks a language model. A comparison on the same cases is quick and has surprised nearly every team that made it. It also provides the baseline that a business case will later ask for.

<a id="sec_3_2_5"></a>

### 3.2.5 When a Task Changes Family

**Definition.** A change of family replaces the technique behind a function while its interface and its evaluation cases remain.

**Purpose.** It allows a quick start without a permanent commitment.

**What it includes.** Typical directions. From generative to classical, when volume is high and labels have accumulated. From rules to a model, when exceptions proliferate. From a model to rules, when the pattern has been understood. Conditions: the function has a clear interface, and results are recorded. The right to use outputs for training has been clarified, since some provider terms restrict it. The change itself is an experiment with a comparison.

**Why it is needed.** The best technique for the first month is rarely the best for the third year. If the choice is hidden behind an interface, it can be corrected. Otherwise, a function that processes 40,000 messages a day remains for ever on the technique of the prototype, because the prototype was so convincing.

**Example.** The classification of customer messages began with a large generative model and reached 93% on the first day. After five months, there were 210,000 messages, of which 9,000 had been corrected or confirmed by employees. A small classical model was trained with the confirmed ones. It reached 94%, answered in eight milliseconds and cost about one hundredth. The generative model remained for messages in which the small one was uncertain, about 11%. The interface had not changed, and no other team noticed the replacement.

> [!WARNING]
>
> ### Common Pitfall
>
> The comparison without the simplest candidate. Three models are compared with great care, and all are good. Nobody has measured a rule, a search or last week’s value. Always include the simplest method. If it is almost as good, the discussion takes a different turn.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the family for a new classification task.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rule first, model for the rest | Many clear cases | Cheap and transparent; two paths to maintain |
> | Generative model by description | Few examples, categories still changing | Ready quickly; cost per case and dependence |
> | Trained small model | High volume, stable categories, labels available | Fast and cheap; needs training and monitoring |

<a id="sec-prompting-retrieval-tuning-agents"></a>

## 3.3 Prompting, Retrieval, Tuning and Agents

If a generative model does not yet solve the task, there are several ways to help it. They differ in effort, in risk and above all in the problem that they solve. This section assigns the remedies to the causes.

At software level, the *AI Software Engineering Handbook* covers prompt optimization and the point where it ends in [Section 6.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompt-optimization). <a href="#fig-3-3">Figure 3.3</a> shows that reading fifty failed cases sorts them by cause, and that each cause has a different remedy, only one of which is a stronger model.



<a id="fig-3-3"></a>

![The cause of a failure determines the remedy](../../assets/diagrams/rendered/ch03-remedies.png)

*Figure 3.3: The cause of a failure determines the remedy*



<a id="sec_3_3_1"></a>

### 3.3.1 Better Instructions

**Definition.** Prompting adapts the behaviour of a model through instructions, examples and a prescribed form of output.

**Purpose.** It is the fastest and cheapest way to improve quality.

**What it includes.** A precise description of the task and its purpose. The audience. Three to five examples, including a difficult one. A fixed output structure. Permission to say “not known”. Division into two calls if two tasks are mixed. Versioning like code, and a test after every change. <a href="ch07-context-architecture.md#sec-context-architecture">Chapter 7</a> describes the context as a whole.

**Why it is needed.** Many teams move to more complex remedies after an hour. An experienced colleague then often gains ten points with a clear description and four examples. This step has a natural end: when several careful versions bring no further improvement, the cause lies elsewhere. This point is usually reached after two to three days.

<a id="sec_3_3_2"></a>

### 3.3.2 Knowledge at the Right Moment

**Definition.** Retrieval supplies the model with suitable passages or data for each request.

**Purpose.** It solves the problem of missing, internal, recent or confidential knowledge.

**What it includes.** Search in documents, queries to databases, calls of services. The passages are given to the model together with the question, and the answer refers to them. Knowledge remains outside the model, so it can be changed, protected and deleted. The method was described in 2020 by Patrick Lewis and others for tasks that require much knowledge. Today it is the most common pattern in enterprises. <a href="ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a> treats its architecture.

**Why it is needed.** A model does not know the rule that was changed yesterday, and it should not learn the salary table. Retrieval answers both problems. It does not solve every problem, however. If the right passage lies before the model and the answer is still wrong, more search does not help. Whether this is so can be found out in an hour with ten cases.

<a id="sec_3_3_3"></a>

### 3.3.3 Changing the Model

**Definition.** Tuning changes the parameters of a model with the enterprise’s own examples, so that it takes on a certain behaviour permanently.

**Purpose.** It solves problems of form, style, format and specialized tasks that instructions do not solve reliably.

**What it includes.** Hundreds to thousands of good examples. A separate test set. Repetition with each new version of the base model. Operation of a separate variant, with cost and dependence. Suitable goals: a stable format, special terminology, a smaller model that imitates a larger one. Unsuitable goals: facts, since they become outdated and cannot be cited or deleted reliably. Chapter 4 describes methods and effort.

**Why it is needed.** “We train it with our documents” is one of the most frequent proposals and rests on a misunderstanding. Tuning teaches how something is said and hardly what is true today. A team that tunes in order to impart knowledge receives a model that is wrong in the enterprise’s own style. That is more convincing and therefore more dangerous.

<a id="sec_3_3_4"></a>

### 3.3.4 Several Steps and Tools

**Definition.** Tool use lets the model request functions, whose results enter the next step.

**Purpose.** It solves tasks that need exact values, current states or actions.

**What it includes.** The spectrum begins with one call: the model requests the stock level and formulates the answer. It continues with a fixed sequence and ends with an agent that chooses the sequence itself. Anthropic’s guide *Building Effective Agents* distinguishes workflows with predefined paths from agents that direct their own process, and it recommends the simplest solution that works. With every step, delay, cost and the probability of an error rise. Ten steps with 98% reliability each succeed together in only about 82% of cases.

**Why it is needed.** The calculation of the ten steps is sobering and useful. It explains why impressive demonstrations are disappointing in operation. Steps are worth their price when each one adds something that can be checked, for example a value from a database. Steps in which the model only talks to itself deserve suspicion.

<a id="sec_3_3_5"></a>

### 3.3.5 Diagnosing Before Treating

**Definition.** Failure diagnosis assigns failed cases to a cause before a remedy is chosen.

**Purpose.** It prevents effort in the wrong place.

**What it includes.** Fifty failed cases, read individually by two people. Assignment to the causes in the table. A quick counter-test per group: give the missing passage by hand, and see whether the answer is right. The most frequent cause is treated first. After that, the diagnosis is repeated, because the distribution changes.

<a id="tbl-3-4"></a>



Table 3.4: Observations, causes and remedies when answers fail

| Observation | Cause | Remedy |
|:---|:---|:---|
| Right passage was missing | Knowledge | Better retrieval, better sources |
| Passage present, answer wrong | Understanding | Clearer instruction, stronger model |
| Content right, form wrong | Behaviour | Examples, fixed structure, later tuning |
| Number calculated wrongly | Exactness | Tool or code |
| Question has several meanings | Task | Ask back, limit the scope |
| Experts disagree | Rule | Clarify in the business |



**Why it is needed.** Teams tend to apply the remedy that they were already planning to use. Often, the diagnosis shows something else. The last two lines in particular are not technical problems at all. No model can apply a rule that does not exist.

**Example.** The service copilot reached 81% and was supposed to receive a tuned model for 60,000 euros. A developer and an experienced employee read 60 failed drafts in one afternoon. In 27 cases, the relevant page of the service handbook had not been found. In 14, the handbook contradicted itself. Eleven were questions with a missing order. Only eight had to do with the ability of the model. The money went to a policy owner and to the retrieval. Two months later, the copilot stood at 93%, with the same model.

> [!WARNING]
>
> ### Common Pitfall
>
> Adding a remedy without removing the previous one. After a year, the system has long instructions, retrieval, a tuned model and three checking steps, and nobody knows what each contributes. Remove one part a month in the test environment and measure. What nobody misses is deleted.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the next step for a system with insufficient quality.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Improve context | Failures through missing or contradictory knowledge | Lasting benefit for other uses; needs the business |
> | Larger model or additional step | Failures despite complete context | Quick; cost and delay rise for every case |
> | Tuning | Stable task, clear behaviour, many examples | Consistent and possibly cheaper; repeated with every base model |

<a id="sec-composing-patterns"></a>

## 3.4 Composing Patterns

Real systems consist of several patterns. Their connection determines whether errors are stopped or passed on. This section describes proven compositions and the rules for joining parts. <a href="#fig-3-4">Figure 3.4</a> shows the four forms of composition, and that a loop ends only through an external check or a limit.



<a id="fig-3-4"></a>

![Four basic forms of composition](../../assets/diagrams/rendered/ch03-composition.png)

*Figure 3.4: Four basic forms of composition*



<a id="sec_3_4_1"></a>

### 3.4.1 Chains

**Definition.** A chain executes several steps one after the other, each of which processes the result of the previous one.

**Purpose.** It divides a difficult task into parts that can be tested individually.

**What it includes.** Steps with one task each. A defined result between them, preferably structured. A check after each step that can stop the chain. The original information stays available for later steps, so that errors of an early summary can be corrected. Steps that need no model are performed in code. A typical chain reads, checks, decides and writes.

**Why it is needed.** A single large instruction with six tasks often works for five of them. Which one fails changes from case to case. In a chain, the weak step can be found and improved without disturbing the others. The price is time. Every step should therefore be asked every few months whether it is still needed, because models improve.

<a id="sec_3_4_2"></a>

### 3.4.2 Routing

**Definition.** Routing assigns each input to one of several specialized paths.

**Purpose.** It allows simple cases to be treated simply and difficult ones thoroughly.

**What it includes.** An early, cheap classification by topic, risk or difficulty. Two to six paths with their own instructions, sources, models or people. A path for “none of these”. Measurement of the wrong assignments, since they weigh more than errors within a path. The option to change the path later. Rules are often sufficient as a router.

**Why it is needed.** Without routing, everything follows the path of the most difficult case. That is slow, expensive and surprisingly often worse, because the instruction must cover all exceptions. With routing, half of the messages take a path that costs a tenth. A sensitive topic such as an accident reaches a person without any detour.

<a id="sec_3_4_3"></a>

### 3.4.3 Parallel Paths and Comparison

**Definition.** Parallel execution lets several calls work on the same input or on parts of it at the same time and combines the results.

**Purpose.** It saves time or increases reliability.

**What it includes.** *Division*: 40 pages are read in 40 calls. *Voting*: three calls answer the same question, and agreement is a sign of certainty. *Checking alongside*: while the answer is being written, a second call examines the input for risks. The combination needs a rule for disagreement. Costs rise with the number of paths, delay only with the slowest. Errors of several calls to the same model are not independent of each other.

**Why it is needed.** The third form is underestimated. A check that runs before the answer delays every user, although it finds something in only one of 500 cases. If it runs in parallel, nobody waits. Voting, by contrast, is often overestimated. Three identical models can agree three times on the same error.

<a id="sec_3_4_4"></a>

### 3.4.4 Loops

**Definition.** A loop repeats a step until a criterion is met or a limit has been reached.

**Purpose.** It improves results that can be checked more easily than produced.

**What it includes.** A producer, a checker and a condition for stopping. The checker must know more than the producer: a rule, a test, a database, another source. A maximum of two to three rounds, with a time and cost limit. A defined result if the limit is reached, usually the hand-over. Recording of the number of rounds as a signal of difficulty.

**Why it is needed.** Loops look elegant and are the most frequent cause of unexplained costs. A model that criticizes its own text always finds something. It then changes it, rarely for the better. A loop with an external check is different: the invoice total is right or it is not. Without such a criterion, a loop is only an expensive way of waiting.

<a id="sec_3_4_5"></a>

### 3.4.5 Interfaces Between Steps

**Definition.** The interface between two steps determines which information is passed on, in which form and with which certainty.

**Purpose.** It prevents an error at the beginning from becoming a fact at the end.

**What it includes.** Structured data instead of prose. The origin of each value: from the input, from a system or assumed by the model. Open points as such, and not as the most plausible value. Only what the next step needs, because additional context influences it. The mark that a content comes from an untrusted source. A version of the format, as with any other interface.

**Why it is needed.** Prose hides uncertainty. “The customer probably means order 4711” becomes “order 4711” in the next step and a refund in the one after that. Each step was locally right. An interface with the field “assumed: yes” stops the case in time. The origin of a value is the most valuable field of all and the one that is most often missing.

**Example.** The call summaries first ran as a chain of five steps: transcribe, clean, divide, summarize, check. They took 48 seconds. The team removed steps one at a time and measured with 300 cases. Without the cleaning step, quality rose by one point, since the cleaning had deleted hesitations that were important for understanding. Without division, it remained the same. The final chain had three steps and took 19 seconds. The two removed steps had come from an article that was two years old.

> [!WARNING]
>
> ### Common Pitfall
>
> The checker that nods. A second model call is supposed to check the first one. It receives the same context, comes from the same model and approves 99% of the results, including wrong ones. Plant errors deliberately, and measure how many the checker finds. If it finds fewer than half, remove it or give it better information.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who determines the order of the steps.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Code, always the same order | Known process, clear steps | Predictable and testable; inflexible for special cases |
> | Code with routing | Several types of cases | Good balance; paths must be maintained |
> | Model, within limits | Order depends on intermediate results | Flexible; evaluation and limits become demanding |

<a id="sec-simplest-sufficient-pattern"></a>

## 3.5 Choosing the Simplest Sufficient Pattern

Simple solutions rarely win discussions, because complex ones sound more competent. A procedure helps. This section describes how a team climbs from the simplest candidate upwards, and how it knows when to stop.

At enterprise level, the *Enterprise AI Governance Handbook* covers the reasons to decline a use when AI is not the answer in [Section 5.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch05-use-case-discovery-and-intake.md#sec-when-ai-is-not-the-answer). <a href="#fig-3-5">Figure 3.5</a> shows the stages from no AI to several agents, and that a team moves up only when a requirement is missed and the next stage repairs it.



<a id="fig-3-5"></a>

![Each stage must earn its place with measured benefit](../../assets/diagrams/rendered/ch03-staircase.png)

*Figure 3.5: Each stage must earn its place with measured benefit*



<a id="sec_3_5_1"></a>

### 3.5.1 The Staircase

**Definition.** The staircase is an ordered sequence of patterns of increasing complexity, from which the lowest sufficient stage is chosen.

**Purpose.** It reverses the burden of proof: complexity must justify itself.

**What it includes.** The stages in the table. Each is measured with the same cases. A higher stage is only entered when the lower one misses a requirement and the diagnosis suggests that the next will help. Stages can be skipped if the reason is written down. Different steps of the same system may stand on different stages.

<a id="tbl-3-5"></a>



Table 3.5: Stages of the pattern staircase and reasons to go further

| Stage | Pattern | Typical reason to go further |
|:---|:---|:---|
| 0 | No AI: rule, search, form | Too much variety |
| 1 | One model call with a good instruction | Internal or current knowledge missing |
| 2 | One call with retrieval or a tool | Several different sub-tasks |
| 3 | Fixed workflow with routing and checks | Path not predictable |
| 4 | Agent within limits | Parallel, separate fields of work |
| 5 | Several agents | None |



**Why it is needed.** Teams usually enter at stage three or four, because that is where the articles begin. The way down is rare, for nobody removes what works. Whoever starts at the bottom reaches the right stage with two or three measurements. On the way, the cases, the baseline and the fallback come into being without additional work.

<a id="sec_3_5_2"></a>

### 3.5.2 What Another Stage Costs

**Definition.** The complexity cost of a stage comprises everything that it adds in money, time, failure possibilities and work.

**Purpose.** It places the price beside the gain.

**What it includes.** Additional cost and delay per case. New dependencies. New ways to fail. More cases for evaluation. Harder troubleshooting. Greater attack surface. Knowledge that the team must keep. As a rule of thumb, each stage doubles the effort for operation. The gain is stated in the same table: how many cases are additionally solved, and what are they worth?

**Why it is needed.** The gain of a stage is visible in the demonstration and its cost in the first year of operation. An agent that solves 4% more cases can be excellent, if these cases are expensive. It is a bad choice if they could be given to a person for less money. Only the comparison shows which of the two is true.

<a id="sec_3_5_3"></a>

### 3.5.3 The Selection Table

**Definition.** The selection table compares two to four candidates by measured quality, limits, cost, speed and operating effort.

**Purpose.** It makes the decision understandable for people who were not present.

**What it includes.** The candidates, including the simplest. Results per group and not only on average. Fulfilment of the limits, yes or no. Cost per successful case. The 95th percentile of the response time. People needed for operation. Open risks. The decision with its reason and the event that would reopen it. The table belongs in the decision record.

**Why it is needed.** Numbers alone do not decide, but they change the discussion. Differences of one point disappear in the uncertainty. A difference of a factor of ten in cost does not. When the table is on the wall, the person with the loudest voice must refer to a line in it.

<a id="sec_3_5_4"></a>

### 3.5.4 Room for Growth

**Definition.** Room for growth means that a simple design can take in further stages without being rebuilt.

**Purpose.** It removes the main argument for building complex systems early.

**What it includes.** Separate interfaces for model, knowledge and tools. Cases and traces from the first day. Instructions outside the code. Structured results. A router with one path, to which a second can be added. No preparations beyond that: no agent framework for later, no store for memories that nobody needs.

**Why it is needed.** “We will need it anyway” is the most expensive sentence of early architecture. Much of what is prepared is never used, and the rest is needed differently. A few clean interfaces cost two days and leave every option open. A prepared agent platform costs three months and closes several of them.

<a id="sec_3_5_5"></a>

### 3.5.5 Going Down Again

**Definition.** Simplification replaces a higher stage by a lower one when better models, sources or knowledge permit it.

**Purpose.** It prevents systems from only ever growing.

**What it includes.** A review twice a year and with each new model. The question for every step: what happens without it? Test with the complete set of cases. Removal of code, instructions and monitoring that belong to the step. Recording of the result, including steps that proved necessary. The saved money is reported in the same way as a new function.

**Why it is needed.** Models improve, and workarounds remain. A step that compensated for a weakness of last year’s model may harm the current one. Without a fixed date, nobody looks. The retailer’s teams removed 14 steps from nine systems in the first such review. In 11 cases nothing changed, and in three quality rose.

**Example.** For the search in operating rules, a supplier proposed an agent that plans its own searches. The team measured four stages with 240 cases. A search by words solved 52%. One call with retrieval solved 86%. Retrieval with reranking and a rewritten question solved 92%. The agent solved 93%, took four times as long and cost six times as much. The third variant was chosen. The decision record names the condition for the agent: if more than 10% of the questions concern several manuals at once, the comparison will be repeated.

> [!WARNING]
>
> ### Common Pitfall
>
> The framework decides the pattern. A team first chooses a product for agents, and then every task becomes an agent. Choose the pattern with a few lines of code and measured results. Select a framework afterwards, if it takes work away from you and shows what happens inside.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide at which stage a team begins.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At the bottom | New task, little experience | Complete baseline; the first results look modest |
> | At a stage proven for this pattern | Similar system in operation | Saves time; measure the lower stage once as a check |
> | At the top, to explore the limit | Feasibility is doubtful | Shows what is possible; must be followed by the way down |

<a id="sec-selecting-patterns-three-uses"></a>

## 3.6 Worked Example — Selecting Patterns for Three Use Cases

**Context and constraints.** Three uses of the retailer’s portfolio were to be designed in the same month by a team of six. The first was the matching of delivery notes with orders, about 2,100 a day. The second was the summary of service calls, 1,900 a day. The third was the suggestion of substitutes when an ordered product is missing at picking, 3,400 a day. A supplier had offered one agent platform for all three, for 280,000 euros a year. The team had ten working days for a recommendation.

**Alternatives considered.** The team climbed the staircase separately for each use, with 200 cases each.

<a id="tbl-3-6"></a>



Table 3.6: Results of each stage for three use cases

| Use | Stage 0 | Stage 1 or 2 | Stage 3 | Agent |
|:---|:---|:---|:---|:---|
| Delivery notes | Matching by number: 58% | One call reads and compares: 91% | Read, then rules compare: 96% | 92%, 14 seconds |
| Call summaries | None possible | One call: 90% useful | Two steps with check: 95% | Not tested |
| Substitutes | Fixed list: 61% accepted | Generative model: 66% | Classical ranking with rules: 78% | 69%, too slow |



**Outcome.** Three uses received three different patterns, and none needed an agent.

- **Delivery notes** became an extraction with a rule-based comparison. The model reads the document. Code compares it with the order and decides on tolerances. Deviations go to a person.
- **Call summaries** became a transformation in two steps. A check compares amounts and dates with the order.
- **Substitutes** became a classical ranking, trained with 1.2 million earlier decisions by pickers. Rules exclude allergens and higher prices. <a href="#fig-3-6">Figure 3.6</a> shows that the three uses follow different patterns but share the same contract, traces, evaluation and hand-over.



<a id="fig-3-6"></a>

![Three uses, three patterns, one shared set of protective parts](../../assets/diagrams/rendered/ch03-retailer-patterns.png)

*Figure 3.6: Three uses, three patterns, one shared set of protective parts*



**Costs and measures.** Building all three took 11 weeks. Operation cost about 61,000 euros a year, compared with 280,000 for the platform alone. All three shared the protective parts: contract check, traces, evaluation and hand-over. After three months, 71% of the delivery notes passed without a person. Call summaries saved 90 seconds per call. Customers accepted 80% of the substitutes, after an early error in the price feature had been removed (<a href="ch05-data-architecture-for-ai-systems.md#sec-pipelines">Section 5.2</a>).

**Failure scenario.** The delivery notes had first gone into operation in the second variant, since it was available sooner. One call received the scanned note and the order and returned the comparison. In the test it had reached 91%, and the remaining deviations seemed harmless. For four weeks, the reported differences fell steadily. The purchasing department was pleased and praised the suppliers for their increased care.

Then the stock count in one distribution centre showed 340 missing cartons. An employee took out the original notes. A supplier had delivered 12 cartons instead of 21, and the note said 12. The system had read 21. In a second case it had read a different article number, namely the one in the order. The model had seen both documents. Where the scan was blurred, it had completed what it saw with what it expected. It had been so helpful that it corrected exactly the deviations it was supposed to find. The missing goods were worth about 46,000 euros, and for a third of them the period for complaints had expired.

The change to the final pattern took nine days. The reading step no longer receives the order. It returns what is on the paper and marks uncertain characters. Only the rules know both sides. In addition, 40 notes with planted deviations are run through the system every day. The team wrote a sentence into its catalogue of patterns, and it now stands beside every extraction: “A reader must not know the expected answer.” The fault did not lie in the model, which had done what language models do. It lay in an interface that had passed on too much.

> [!NOTE]
>
> ### Review Checklist — Solution Patterns and Selection
>
> - □ The pattern of the system has a name, and its known weaknesses are listed.
> - □ A solution without AI has been measured with the same cases.
> - □ Rules, classical and generative models were compared for each step.
> - □ Failed cases were read and assigned to causes before a remedy was chosen.
> - □ Knowledge is supplied through retrieval and not through tuning.
> - □ Each additional step repairs a measurable group of failures.
> - □ Loops have an external criterion and a limit.
> - □ Values passed between steps carry their origin and open points.
> - □ A step that reads does not know the expected result; only the step that compares knows both sides.
> - □ The decision record names the event that would justify a more complex pattern.

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- Most systems combine a few patterns: estimate, understand, write, act and protect.
- Rules, classical models and generative models each have areas in which they are the best choice.
- The cause of failure determines the remedy: knowledge, understanding, form, exactness or an unclear rule.
- Retrieval supplies facts, and tuning shapes behaviour.
- Reliability falls with each step, so every step must earn its place.
- Climb the staircase from the bottom, and go down again when models improve.
- Give each step only the information that it needs, and pass on the origin of values.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  How do the sources of truth differ between a summary and a grounded answer (<a href="#sec-catalogue-of-patterns">Section 3.1</a>)?
2.  When is it worth moving a task from a generative to a classical model (<a href="#sec-rules-classical-generative">Section 3.2</a>)?
3.  Why is tuning unsuitable for imparting facts (<a href="#sec-prompting-retrieval-tuning-agents">Section 3.3</a>)?
4.  Which condition must a checker fulfil so that a loop improves the result (<a href="#sec-composing-patterns">Section 3.4</a>)?
5.  Why did the number of reported deviations fall although deliveries had not improved (Section 3.6)?

<a id="sec_3_8"></a>

## 3.8 Further Reading

<!-- library:further-reading ch03 -->

- Regulation (EU) 2023/1230 on machinery. 2023.
- Lakshmanan, V. and Hapke, H. *Generative AI Design Patterns*. O’Reilly Media, 2025.
- Lakshmanan, V., Robinson, S. and Munn, M. *Machine Learning Design Patterns*. O’Reilly Media,
  2020. 
- Anthropic. “Building Effective Agents”. Anthropic Engineering, December 2024.
- Lewis, P. et al. “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks”. *Advances in Neural Information Processing Systems 33*, 2020.
- Yan, E. et al. *What We Learned from a Year of Building with LLMs*. O’Reilly Radar, 2024.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Huyen, C. *Designing Machine Learning Systems*. O’Reilly Media, 2022.

<!-- /library -->

---

← [2. Framing the Problem and Requirements](ch02-framing-the-problem-and-requirements.md) · [Contents](../../README.md) · [4. Model Selection and Sourcing](ch04-model-selection-and-sourcing.md) →
