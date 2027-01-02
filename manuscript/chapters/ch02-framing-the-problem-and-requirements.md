← [1. AI Systems Architecture Foundations](ch01-ai-systems-architecture-foundations.md) · [Contents](../../README.md) · [3. Solution Patterns and Selection](ch03-solution-patterns-and-selection.md) →

<a id="sec-framing-problem-requirements"></a>

# 2. Framing the Problem and Requirements

“We need an assistant for the stores” is a wish and not a requirement. It names a solution, leaves the problem open and says nothing about errors. Requirements for AI systems are often weak at exactly these points. Teams either adopt the sentence as it is or answer with a target such as “95% accuracy” that nobody can explain. This chapter describes the way from a funded use case to requirements that guide a design and can be tested. It starts with a goal that a business owner would sign. It then examines the task, its users and the cost of different errors. From these it derives functional and quality requirements, absolute limits and acceptance criteria for behaviour that is never perfect. Finally, it looks at constraints and asks whether the task is feasible with the data at hand. The closing case derives requirements for the store assistant. It shows how a good average nearly concealed a dangerous weakness.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A use case has been approved, and the team asks what exactly it should build.
> - The only quality requirement is a percentage that nobody can justify.
> - Business and developers argue about whether an answer was correct.
> - The consequences of errors have not been discussed with the people who bear them.
> - It is unclear whether the necessary data exist and may be used.

> [!TIP]
>
> ### Key Takeaway
>
> Begin with the task and the price of each kind of error. Write requirements as cases, rates for each group and limits that must never be crossed. Compare with today’s process and not with perfection. A requirement that cannot be tested on real cases is still a wish.

<a id="sec-use-case-to-goal"></a>

## 2.1 From Use Case to System Goal

The portfolio decides that a use is worth trying. It does not decide what the system is. This section turns the intention into a goal that limits the work and connects it with a result.

At enterprise level, the *Enterprise AI Governance Handbook* covers the one-page description of a use and the cost of its errors in [Section 5.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch05-use-case-discovery-and-intake.md#sec-describing-use-case). <a href="#fig-2-1">Figure 2.1</a> shows that each level needs the one below, from fewer calls to regional offices down to finding the right passage, and that each step is a hypothesis tested with real use.



<a id="fig-2-1"></a>

![From the business goal down to the measure of a model](../../assets/diagrams/rendered/ch02-goal-chain.png)

*Figure 2.1: From the business goal down to the measure of a model*



<a id="sec_2_1_1"></a>

### 2.1.1 The Goal Statement

**Definition.** The goal statement describes in one or two sentences for whom the system improves which task, and how the improvement will be recognized.

**Purpose.** It gives the team a criterion for deciding what belongs to the system and what does not.

**What it includes.** A group of users. A task in their language. An expected change with a measure and a period. The owner who confirms the change. For example: “Store employees get a reliable answer about operating rules within two minutes, instead of eleven. Calls to regional offices fall by a third within six months.” The statement contains no technology. If the word “AI” can be deleted without loss, the statement is well written.

**Why it is needed.** A goal that names the solution cannot be missed. “Introduce an assistant” is achieved on the day of the introduction, whether anyone benefits or not. A goal that names a change leaves room for better ideas. It also gives the team permission to stop when the change does not happen.

<a id="sec_2_1_2"></a>

### 2.1.2 The Chain of Measures

**Definition.** The chain of measures connects the business result with user behaviour, system quality and model quality.

**Purpose.** It shows which improvement of the model has an effect on the business and which has none.

**What it includes.** Four levels, each with one or two measures. The connection between them is a hypothesis that must be tested. The table shows the chain for the store assistant. A change is examined from bottom to top: did the better retrieval lead to better answers, more use and fewer calls?

<a id="tbl-2-1"></a>



Table 2.1: Chain of measures from business to model, with the assistant’s measures

| Level | Question | Measure in the example |
|:---|:---|:---|
| Business | What changes for the enterprise? | Calls to regional offices per month |
| User | What do people do differently? | Employees using it in most weeks |
| System | How good is the result? | Correct answers in a weekly sample |
| Model and parts | Which part limits the result? | Correct passage among the first five |



**Why it is needed.** Teams like to optimize the lowest level, because it can be measured quickly and alone. A gain of three points in retrieval feels like progress. If employees do not use the assistant because the handheld is locked in the office, it changes nothing. The chain makes such interruptions visible.

<a id="sec_2_1_3"></a>

### 2.1.3 The Process Today

**Definition.** The baseline describes how the task is done today, with its duration, cost, quality and errors.

**Purpose.** It is the standard against which every version of the system is compared.

**What it includes.** Observation of the real process, not of its description. Number of cases and their distribution over time. The share of difficult cases. The error rate of people, measured with the same cases that the system will receive. Informal solutions, such as a list on the wall. What people like about the present way. A baseline needs one to two weeks and is often the most instructive part of the framing.

**Why it is needed.** Without a baseline, a system is compared with perfection and always loses. Or it is compared with nothing and always wins. In the retailer’s service centre, two experienced employees agreed on the right answer in only 88% of a set of cases. This number changed the discussion about what could be expected from a machine.

<a id="sec_2_1_4"></a>

### 2.1.4 What the System Will Not Do

**Definition.** Non-goals name tasks, users and situations that the system deliberately does not serve.

**Purpose.** They protect the team from silent growth and users from false expectations.

**What it includes.** Topics that are excluded, with a reason. Users who are not intended. Decisions that remain with people. What happens when somebody asks anyway: refusal, reference or hand-over. A date on which the exclusions are reviewed. Three to six non-goals are enough. They should be things that a reasonable person might expect.

**Why it is needed.** An assistant invites every question. Users do not see its limits, since a text field looks the same for every topic. If the exclusions are not designed, the model will improvise. It then gives advice on a work contract because somebody asked politely. Every non-goal therefore becomes a requirement for behaviour and a group of test cases.

<a id="sec_2_1_5"></a>

### 2.1.5 The Question Before the Model

**Definition.** The question before the model asks whether the task needs AI at all, and if so, for which part.

**Purpose.** It keeps the design as simple as the problem allows.

**What it includes.** Three tests. Can the cause of the task be removed? Can a rule, a form or a search solve most cases? If AI is needed, which step cannot be done without it? The answer is recorded in the design, with the simple alternative as a comparison. The alternative also serves as a fallback later. The *Enterprise AI Governance Handbook* asks the same question for the portfolio in [Section 5.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch05-use-case-discovery-and-intake.md#sec-when-ai-is-not-the-answer). Here it is asked for each step.

**Why it is needed.** By the time a team begins, AI has been promised, and nobody wants to reopen the subject. The question remains worthwhile at the level of steps. A use may well need a model for understanding a message and none for the other six steps. Whoever asks once per step usually builds a smaller system.

**Example.** The supplier department asked for a model that predicts late deliveries. The framing began with a week in the department. Of 120 late deliveries, 71 had been announced by the supplier in an e-mail that nobody had read in time. The goal was reformulated: “Planners know about a delay within one hour of the supplier’s message.” The system now reads messages and recognizes order number and new date. A prediction was not built. Three fifths of the late deliveries, 71 of 120, were known from the messages.

> [!WARNING]
>
> ### Common Pitfall
>
> The goal that describes the project. “Build a chatbot with retrieval and three integrations by June” is a plan without a purpose. When the integrations take longer, the team delivers a chatbot with one integration and no benefit, on time. Keep the plan, and write the change for the user above it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the goal is limited at the beginning.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One task completely | Clear boundary, measurable benefit | Real relief for users; edge cases must be solved |
> | One step in many tasks | Similar step in several departments | Reusable part; benefit is thin and hard to prove |
> | Exploration with an open goal | Unknown field, small budget | Learning; needs a date at which a goal must exist |

<a id="sec-task-users-errors"></a>

## 2.2 Task, Users and Error Costs

Two systems with the same accuracy can be excellent and unacceptable. The difference lies in who uses them, under which conditions, and in what an error costs. This section examines these three questions. <a href="#fig-2-2">Figure 2.2</a> shows that the cost of each error sets the threshold, which sends a result to automatic action, to a person or away from the system, while unacceptable errors are blocked outside the model.



<a id="fig-2-2"></a>

![The cost of each error determines the threshold and the path](../../assets/diagrams/rendered/ch02-error-cost.png)

*Figure 2.2: The cost of each error determines the threshold and the path*



<a id="sec_2_2_1"></a>

### 2.2.1 The Anatomy of the Task

**Definition.** The anatomy of a task describes its inputs, steps, decisions, results and exceptions.

**Purpose.** It reveals which parts require judgement and which only require diligence.

**What it includes.** Typical and unusual inputs, with real examples. The information that a person uses, including what is never written down. The decisions, and who may take them. The form of the result and its recipient. The share of standard cases. The time pressure. The description is made by observing at least two people, because each of them has personal shortcuts.

**Why it is needed.** Tasks look simple from outside. “Reading delivery notes” turned out to be reading, comparing and recognizing the abbreviations of suppliers. It also meant knowing that one supplier always delivers a day early. A model that only reads would have taken over the easiest quarter of the work. The anatomy shows where the effort really lies.

<a id="sec_2_2_2"></a>

### 2.2.2 Users and Their Situation

**Definition.** The user situation comprises knowledge, language, device, time, surroundings and motivation of the people who work with the system.

**Purpose.** It determines how results must be presented and which errors users can notice.

**What it includes.** Who asks, and who is affected by the answer? These are often different people. Expertise: can the user judge the answer? Attention: is somebody waiting? Devices and connection. Languages and reading ability. Impairments. Experience with earlier systems. Three to five short descriptions of real situations are more useful than an average user.

**Why it is needed.** Experts recognize a wrong answer, and beginners follow it. The same system therefore needs stronger checks for beginners, although the beginners are the ones who benefit most. A seasonal employee with a customer at the counter will not read four paragraphs with footnotes. The design must fit the thirty seconds that this person has.

<a id="sec_2_2_3"></a>

### 2.2.3 Kinds of Errors

**Definition.** Errors differ in their nature, for example wrong, missing, unsuitable, excessive or late results.

**Purpose.** The distinction prevents all errors from being counted as equal.

**What it includes.** For classifications, the two classic kinds: a false alarm and a missed case. For texts, the kinds in the table. The team names the kinds in the language of the business and collects examples of each. For every kind, it notes who would notice the error and when.

<a id="tbl-2-2"></a>



Table 2.2: Kinds of errors, examples in the store and who notices them

| Kind | Example in the store | Who notices it |
|:---|:---|:---|
| Wrong content | Period of 30 days instead of 14 | Often nobody, or the customer later |
| Missing condition | “Except for opened hygiene products” is left out | A supervisor |
| Unnecessary refusal | “I cannot answer this” although the rule exists | The user, immediately |
| Unsuitable form | Correct, but too long to read | The user, immediately |
| Answer without a basis | A rule that does not exist | Nobody, until harm occurs |



**Why it is needed.** The table shows an uncomfortable pattern: the errors that users notice immediately are the harmless ones. User feedback therefore gives a distorted picture. It reports refusals and long texts, and it is silent about invented rules. Only a sample examined by experts finds the others.

<a id="sec_2_2_4"></a>

### 2.2.4 What an Error Costs

**Definition.** The error cost is the expected damage of a kind of error, including the effort of correcting it.

**Purpose.** It allows errors to be weighed against each other and against the benefit.

**What it includes.** Money, time, health, legal consequences and trust. Who pays: the enterprise, an employee or a customer? Can the error be reversed? Rough classes are sufficient, such as trivial, annoying, expensive and unacceptable. Estimates come from the people who deal with today’s errors. Unacceptable errors receive no price. They receive a limit and a separate mechanism.

**Why it is needed.** Models are optimized for a measure that treats all errors alike, unless somebody says otherwise. For a fraud check, a missed case may cost 300 euros and a false alarm four euros and an offended customer. Both numbers are uncertain. Their ratio is still better guidance than any percentage.

<a id="sec_2_2_5"></a>

### 2.2.5 From Costs to Thresholds

**Definition.** A threshold determines from which level of certainty a result is used automatically, shown to a person or rejected.

**Purpose.** It turns error costs into behaviour of the system.

**What it includes.** Three areas: automatic, with review, without the system. The limits follow from the costs. If a wrong automatic result costs 40 euros and a review costs two euros, automatic processing pays when fewer than 5% of results are wrong. The certainty must be calibrated: of all results with “90%”, about 90% must be right. For texts, indirect signs replace certainty, such as agreement of two runs or a matching source. Thresholds are configured outside the model and reviewed with operating data.

**Why it is needed.** Without a threshold, a system is either everywhere automatic or nowhere. With one, it can take over 70% of the cases completely and leave the rest to people who have time for them. The threshold is a business decision. If developers choose it by feeling, they decide on money and service without knowing it.

**Example.** The invoice reader extracted supplier, amount and date. The first version paid automatically when the model reported more than 90% certainty. A check of 1,000 invoices showed that at this level 3.8% were wrong. A wrong payment cost about 60 euros to correct, and a manual check 1.80 euros. The limit for automatic processing was therefore 3%. The team calibrated the certainty with its own data and found that a reported certainty of 96.5% corresponds to a true rate of 97%. The threshold was set there. From then on, 64% of invoices passed without a person, and 1.1% of those contained an error.

> [!WARNING]
>
> ### Common Pitfall
>
> Asking the model how certain it is. A language model that writes “I am 95% sure” produces a plausible sentence and not a measurement. Teams build thresholds on this number, and it hardly differs between right and wrong answers. Check any measure of certainty against real results before a decision depends on it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which kind of error the system should rather make.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rather refuse | Wrong answers are harmful or go unnoticed | More work for people; users may lose patience |
> | Rather answer with a warning | Users can judge, and time is short | Useful for experts; warnings wear out quickly |
> | Rather raise a false alarm | A missed case is very expensive | Needs capacity for checks; alarms must stay credible |

<a id="sec-functional-quality-requirements"></a>

## 2.3 Functional and Quality Requirements

Requirements for AI systems consist of the same types as for other systems. What changes is their form. This section shows how behaviour, qualities, limits and evidence are described, so that a design can answer them.

At software level, the *AI Software Engineering Handbook* covers specifications that agents can use in [Section 12.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch12-specification-driven-development.md#sec-writing-specifications). <a href="#fig-2-3">Figure 2.3</a> shows that each of the four types of requirement has its own test, from evaluation cases for behaviour to attempts to break the limits.



<a id="fig-2-3"></a>

![Four types of requirements and where each one is tested](../../assets/diagrams/rendered/ch02-requirements.png)

*Figure 2.3: Four types of requirements and where each one is tested*



<a id="sec_2_3_1"></a>

### 2.3.1 Requirements for Behaviour

**Definition.** A behavioural requirement describes how the system should respond to a class of inputs.

**Purpose.** It connects the task with observable properties of the output.

**What it includes.** A situation, an expected property and examples. “If the question concerns a product recall, the answer names the current instruction first and offers a call to the hotline.” Behaviour in normal cases, in unclear cases, for missing knowledge, for excluded topics and for hostile input. Tone and language. Properties are described, not the exact wording. [Section 1.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch01-architecture-requirements.md#sec_1_1) covers functional requirements in general.

**Why it is needed.** Classic requirements describe functions: the system displays the order. With a language model, almost every function exists already, in some form and quality. What must be described is therefore not what is possible but what is appropriate. Requirements for behaviour are the only place where the business can say this before the users do.

<a id="sec_2_3_2"></a>

### 2.3.2 Quality Scenarios

**Definition.** A quality scenario describes a source, a stimulus, conditions, the part concerned, the reaction and a measure for it.

**Purpose.** It makes qualities such as speed or robustness concrete enough for design decisions.

**What it includes.** The established form from software architecture, extended by conditions that are typical for AI. [Section 1.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch01-architecture-requirements.md#sec_1_3) explains the form in detail. Five to ten scenarios are enough. Each names the group of cases to which its measure applies.

<a id="tbl-2-3"></a>



Table 2.3: Quality scenarios with their measures

| Quality | Scenario | Measure |
|:---|:---|:---|
| Speed | 40 stores ask at the same time on a Saturday | First words within 3 seconds in 95% of cases |
| Freshness | A rule is changed in the manual | New answer within 60 minutes |
| Robustness | A question contains typing errors and two languages | At most 3 points worse than clean questions |
| Changeability | The provider retires the model | Replacement tested and released within 4 weeks |
| Controllability | A wrong answer is reported | Topic can be blocked within 10 minutes |



**Why it is needed.** “Fast, robust and flexible” produces agreement and no design. “Within 60 minutes after a change” immediately raises a question: how does the index learn about it? Each scenario of this kind excludes some designs. A scenario that excludes nothing can be deleted.

<a id="sec_2_3_3"></a>

### 2.3.3 Limits That Must Hold

**Definition.** A limit is a requirement whose violation is unacceptable in every single case, regardless of average quality.

**Purpose.** It directs the design to mechanisms that do not depend on the model.

**What it includes.** Few and absolute sentences. “Statements about allergens come only from the product database.” “No refund above 20 euros without a person.” “No answer shows data of another customer.” For each limit, an enforcing mechanism outside the model is named, and a test that tries to break it. If no such mechanism exists, the function is not released. Seven limits are a sensible maximum.

**Why it is needed.** A probabilistic part cannot guarantee “never”. A requirement such as “100% correct on allergens” is therefore not a demanding goal but a design error. The task must be taken away from the model. Limits show early where the architecture needs a deterministic path, and this knowledge shapes the whole structure.

<a id="sec_2_3_4"></a>

### 2.3.4 Requirements for Data and Evidence

**Definition.** Data and evidence requirements state which sources, records and proofs the system needs to work, to be tested and to be accounted for.

**Purpose.** They prevent the lack of data or traces from being discovered shortly before the release.

**What it includes.** Sources with owner, freshness and permission. Cases for evaluation, with number, origin and person who confirms them. Records of operation: what is stored, for how long, who may read it. Documents that the risk tier demands. Explanations that affected people may request. These requirements have the longest lead time of all, because other departments must deliver them.

**Why it is needed.** A function can be rebuilt in a week. Six months of missing traces cannot be recovered, and 300 confirmed cases do not arise overnight. Projects are rarely late because the model was difficult. They are late because the business expert had no time for the cases, and nobody had asked for that time.

<a id="sec_2_3_5"></a>

### 2.3.5 Setting Priorities

**Definition.** Prioritization determines which requirements shape the architecture, which are desirable and which are given up in a conflict.

**Purpose.** It prevents a design that satisfies everything a little.

**What it includes.** Two ratings per requirement: importance for the goal and difficulty for the design. The requirements that are high in both are the drivers of the architecture, and there should be about five. For known conflicts, a rule is agreed in advance: “If speed and completeness conflict, completeness wins for food safety and speed for all other topics.” The business owner signs the rule.

**Why it is needed.** Conflicts are certain. Longer context improves answers and delays them. Stricter filters prevent harm and block harmless questions. If the conflict is only discovered in the build, a developer decides it at eleven o’clock at night. A sentence written in week two would have been enough.

**Example.** For the service copilot, the first list contained 64 requirements. The rating reduced the drivers to five. Two concerned the draft: no wrong amount, and ready within four seconds. The others were use of the customer’s history, correction in one step, and no training with customer texts. The other 59 stayed on the list. During the next six months, 21 of them turned out to be superfluous. Nobody had ever missed them.

> [!WARNING]
>
> ### Common Pitfall
>
> The percentage from the brochure. The requirement says “accuracy of at least 95%”, because a supplier’s page says so. Nobody can say what counts as accurate, on which cases, or why 94% would be a failure. Replace the number with the error costs and the baseline, and calculate from which quality the use pays.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how detailed the requirements are before the first experiment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Goal, limits and 20 cases | Feasibility unclear | Fast start; details follow from evidence |
> | Drivers, scenarios and 100 cases | Normal case after a first test | Good basis for design; two to four weeks |
> | Complete specification | Contract with a supplier, high-risk use | Clear obligations; must allow changes in a controlled way |

<a id="sec-acceptance-criteria"></a>

## 2.4 Acceptance Criteria for Probabilistic Behaviour

When is a system that sometimes errs good enough? The answer cannot be left to the mood on the day of release. This section shows how acceptance criteria are written that business, developers and assurance can apply in the same way. <a href="#fig-2-4">Figure 2.4</a> shows that the release rule is signed before the test, and that one weak group leads to a smaller scope rather than to a failed release.



<a id="fig-2-4"></a>

![From cases and thresholds to a decision agreed in advance](../../assets/diagrams/rendered/ch02-acceptance.png)

*Figure 2.4: From cases and thresholds to a decision agreed in advance*



<a id="sec_2_4_1"></a>

### 2.4.1 Cases as Specification

**Definition.** A case consists of an input, its conditions and the properties that an acceptable output must have.

**Purpose.** It expresses requirements in a form that people can discuss and machines can repeat.

**What it includes.** A real or realistic input. The context: user, date, store, order. Mandatory properties, forbidden properties and desirable ones. The source on which the expectation is based. The group to which the case belongs. The severity of a failure. The person who confirmed it. Several correct answers are allowed. Cases on which experts disagree are kept, since they show that a rule is unclear.

**Why it is needed.** In a workshop on cases, more requirements are discovered than in any interview. “A customer returns a gift bought with a voucher that has expired” produces silence, then a debate and finally a rule. The business learns its own rules, and the developers learn what matters. The set of cases is the most honest specification that an AI system can have.

<a id="sec_2_4_2"></a>

### 2.4.2 Rates and Their Uncertainty

**Definition.** An acceptance rate states the minimum share of acceptable results, together with the size of the sample on which it is measured.

**Purpose.** It prevents accidents of a small sample from being mistaken for quality.

**What it includes.** The rate, the number of cases and the uncertainty range. The table shows typical ranges for a measured rate of 90%, with 95% confidence. For errors that must be very rare, a simple rule helps. If no error occurs in *n* independent cases, the true rate can still be up to about three divided by *n*.

<a id="tbl-2-4"></a>



Table 2.4: Measured rates and their plausible true range by number of cases

| Cases | Measured | Plausible true rate |
|------:|:---------|:--------------------|
|    50 | 90%      | 79% to 96%          |
|   200 | 90%      | 85% to 93%          |
| 1,000 | 90%      | 88% to 92%          |



**Why it is needed.** Version A reaches 91% and version B 93%, on 100 cases. The team celebrates B, and the difference is two cases. Such decisions are made weekly. Whoever knows the range asks for more cases or compares both versions on the same cases in pairs, which needs far fewer of them.

<a id="sec_2_4_3"></a>

### 2.4.3 Thresholds for Each Group

**Definition.** A group threshold sets a minimum quality for each important group of cases or people.

**Purpose.** It prevents a strong majority from hiding a weak minority.

**What it includes.** Groups by topic, language, channel, difficulty and affected people. A threshold per group, stricter where errors cost more. A minimum number of cases per group, usually at least 50. The rule that the weakest group decides on the release and not the average. The option to exclude a weak group from the first version. Groups that are relevant for discrimination receive special attention.

**Why it is needed.** Averages follow the frequent cases. If 80% of the questions concern returns and are easy, the assistant can be useless for food safety and still reach 90%. The group that suffers notices it immediately. In the report, it does not appear until somebody asks for it.

<a id="sec_2_4_4"></a>

### 2.4.4 Better Than Today

**Definition.** The comparison criterion requires that the system performs at least as well as the present process under the same conditions.

**Purpose.** It replaces the demand for perfection with a fair standard.

**What it includes.** The same cases for people and system. Blind assessment: the assessors do not know who gave the answer. Total effect: also time, reach and consistency, not only correctness. A new kind of error is examined separately, even if there are fewer errors overall. Machines make different mistakes from people, and some of them are hard to explain to a customer.

**Why it is needed.** “It still makes mistakes” ends many projects that would have been an improvement. “It makes fewer mistakes than we do” starts some that should have been stopped, since the remaining ones are grotesque. The comparison needs both sentences: how many errors, and which.

<a id="sec_2_4_5"></a>

### 2.4.5 The Decision Rule

**Definition.** The decision rule states before the test which results lead to release, improvement or stopping.

**Purpose.** It protects the decision from hope, pressure and fatigue.

**What it includes.** Thresholds and limits that must all be met. What happens if one group misses its threshold narrowly. Who decides, and who may veto. The maximum number of attempts or the final date. The date and signature of the owner, before the first run. Changes to the rule are possible and are recorded with their reason.

**Why it is needed.** After three months of work, every team finds reasons why 86% is actually sufficient for a threshold of 90%. Some of these reasons are good. If they are examined openly against a rule that was written earlier, the decision remains credible. Without the rule, everyone knows that the result defined the criterion.

**Example.** The assistant for contract terms was to find termination periods in supplier contracts. The rule was signed in advance: at least 95% found, at most 2% wrong, each of three contract types separately, three attempts. The first run reached 91%. The second reached 97% overall and 83% for contracts older than ten years, which had been scanned. The team wanted to release with a remark. The rule said no. The old contracts were excluded, and a person read them within four days. The release took place on the planned date, with a smaller scope and without a remark.

> [!WARNING]
>
> ### Common Pitfall
>
> The test set that the team knows by heart. The same 80 cases are used for improvement and for acceptance. After ten rounds, the system solves all of them, and in operation it fails on the ordinary eighty-first. Keep a separate set that developers do not see, and use it only for decisions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the basis for acceptance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed threshold | Costs of errors are known | Clear; the number must be justified |
> | At least as good as people | A measurable process exists today | Fair and understandable; needs a blind comparison |
> | No worse than the previous version | Changes in operation | Fast; slow decline over many versions must be watched |

<a id="sec-constraints-feasibility"></a>

## 2.5 Constraints, Data and Feasibility

Requirements describe what is wanted. Constraints describe what cannot be chosen. Between the two lies the question of whether the task can be solved at all. This section shows how to answer it early and cheaply.

At enterprise level, the *Enterprise AI Governance Handbook* covers data, platform, skill and control readiness across the enterprise in [Section 3.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch03-ai-capability-model-and-maturity.md#sec-readiness). <a href="#fig-2-5">Figure 2.5</a> shows the two tests of the most doubtful step, first with ideal context and then with real context, before any money goes into the design.



<a id="fig-2-5"></a>

![Constraints and assumptions are tested before the design is fixed](../../assets/diagrams/rendered/ch02-feasibility.png)

*Figure 2.5: Constraints and assumptions are tested before the design is fixed*



<a id="sec_2_5_1"></a>

### 2.5.1 Data That Exist and May Be Used

**Definition.** Data readiness for a task means that the necessary information exists, is accessible, is permitted for the purpose and has sufficient quality.

**Purpose.** It clarifies the most frequent reason for failure at the beginning.

**What it includes.** Four questions per source: does it exist, can we reach it, may we use it, is it good enough? A sample of 50 real records is read by people, not only counted by a script. For learning systems, there is a fifth question: do past data contain the right answer, or only what somebody did? [Section 9.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_3) covers trust in data, and <a href="ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">Chapter 5</a> its architecture.

**Why it is needed.** “We have all the data” is usually meant honestly and is true in a technical sense. The sample then shows free-text fields with three spellings, a period without records and a column whose meaning changed in 2023. Fifty records read in one morning are worth more than an inventory with 200 columns.

<a id="sec_2_5_2"></a>

### 2.5.2 Legal and Organizational Constraints

**Definition.** Legal and organizational constraints result from laws, contracts, policies and agreements with employees.

**Purpose.** They shape the design before it exists, when considering them is free of charge.

**What it includes.** Risk tier and its controls. Purpose and legal basis for personal data. Permitted regions and providers. Rights to texts and images. Agreements on the monitoring of work. Duties of disclosure. The team receives them as a short list of consequences and not as a list of laws. The *Enterprise AI Governance Handbook* describes how this list is derived from the facts about a use in [Section 11.6](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-regulatory-applicability-matrix).

**Why it is needed.** The store assistant was not allowed to record who had asked. This one sentence changed the design of the traces, the feedback and the training. In week one, it was a constraint. In week ten, it would have been a conversion.

<a id="sec_2_5_3"></a>

### 2.5.3 Technical and Operational Constraints

**Definition.** Technical and operational constraints arise from existing systems, networks, devices, budgets and the skills available for operation.

**Purpose.** They exclude designs that would work only in the laboratory.

**What it includes.** Response times and limits of core systems. Quality of the network in the stores. Age and size of devices. Quotas of the model provider. Budget per case. Operating hours, and people who can help at night. Platforms that must be used. For each constraint, its hardness is noted: a law of nature, a contract or a habit. Habits can be negotiated.

**Why it is needed.** An order system that answers in four seconds makes an assistant with a two-second target impossible, whatever model is chosen. Such facts can be found with a few measurements. They are often discovered during integration because everyone assumed that someone else had asked.

<a id="sec_2_5_4"></a>

### 2.5.4 The Feasibility Test

**Definition.** A feasibility test examines with minimal effort whether the critical part of the task can be solved.

**Purpose.** It turns the largest uncertainty into a number.

**What it includes.** The most doubtful step, not the most pleasant one. A strong model without regard to cost, to find out what is possible. The correct context, assembled by hand, to separate understanding from retrieval. Fifty to a hundred cases, assessed by the business. Three possible results: clearly possible, possible with conditions, not at present. If even the best model with perfect context fails, no architecture will help.

**Why it is needed.** Many tests begin with the easy part and end with a pleasant surprise. The difficult part comes later, together with the budget. The order should be reversed. A test with perfect context takes three days. It shows whether the problem lies in the model or in the knowledge, and these two lead to completely different projects.

<a id="sec_2_5_5"></a>

### 2.5.5 Assumptions as Open Items

**Definition.** The list of assumptions names statements on which the design depends and which have not yet been verified.

**Purpose.** It ensures that uncertain foundations are examined in the order of their importance.

**What it includes.** The statement, the consequence if it is wrong, the cheapest test, a date and an owner. For example: “Employees will hold the handheld while they speak with a customer.” Assumptions about people, sources, volume, prices and behaviour of partners. The five most dangerous are examined first. Confirmed ones become facts with a source, and refuted ones change the design.

**Why it is needed.** Every design contains dozens of silent assumptions, and most are correct. The dangerous ones are recognized by the sentence “surely they will”. Writing them down costs an hour. It turns an unpleasant surprise in the pilot into a small test in the third week.

**Example.** For automatic replies to delivery complaints, the team tested the critical step first. A strong model received the message, the order and the policy, all assembled by hand. It decided correctly in 94% of 100 cases. Then the same model received what the systems could actually deliver. The rate fell to 61%, since the carrier’s scan data arrived only once a day. The model had been able to do the task all along. The project was changed into an integration with the carriers. After that, 90% was reached with a smaller model.

> [!WARNING]
>
> ### Common Pitfall
>
> The successful test with clean examples. For the feasibility study, somebody selects 30 “typical” cases. They are complete, polite and in one language. The result is 97%, and the project is approved. Draw cases at random from last month, including those in which nobody knows the answer.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to proceed when feasibility is uncertain.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reduce the scope to the feasible part | A clear, useful part works | Early benefit; the difficult part needs a later decision |
> | Improve the conditions first | Data or integration are the obstacle | Lasting value; result is visible only later |
> | Stop and observe | Even ideal conditions do not suffice | Money saved; the cases remain for a new test in some months |

<a id="sec-requirements-knowledge-assistant"></a>

## 2.6 Worked Example — Requirements for the Knowledge Assistant

**Context and constraints.** After the scoping, the team of the store assistant had two weeks for the requirements. The goal had been signed by the head of store operations: a reliable answer within two minutes, and one third fewer calls to regional offices within six months. The works council had excluded personal logs. The pilot was to start in twelve stores. The first configuration answered 71% of 60 cases correctly.

**Alternatives considered.** The team discussed how quality should be demanded.

<a id="tbl-2-5"></a>



Table 2.5: Ways of demanding quality compared for the knowledge assistant

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| One target: 90% correct | Simple, easy to report | Used at first, then replaced |
| Target per topic according to error costs | Reflects the real risk | Chosen after the first run |
| No target, decision by experience in the pilot | Fast | Rejected: stores would bear the uncertainty |



**Outcome.** Two architects spent four days in stores and regional offices and collected 240 cases. The baseline was measured in the same way: regional offices answered 91% of the questions correctly. The error costs were estimated with managers from the stores, food safety and finance.

<a id="tbl-2-6"></a>



Table 2.6: Error thresholds by topic for the knowledge assistant

| Topic | Share of questions | Typical consequence of an error | Threshold |
|:---|---:|:---|:---|
| Returns | 44% | About 25 euros and an annoyed customer | 90% correct |
| Promotions | 27% | About 5 euros at the till | 88% correct |
| Cash handling | 18% | Difference in the till, extra work | 90% correct |
| Food safety | 11% | Possible harm to health | 97% correct, none dangerous |



Three limits were set in addition. Allergens are answered only from the product database. An answer without a source is not shown. A blocked topic disappears from all devices within ten minutes. Six quality scenarios followed, the most important being the freshness of 60 minutes after a change in the manual. <a href="#fig-2-6">Figure 2.6</a> shows that four days in stores produced 240 cases and a 91% baseline, and that the thresholds differ by topic, with food safety at 97%.



<a id="fig-2-6"></a>

![Requirements of the store assistant, derived from the task and its errors](../../assets/diagrams/rendered/ch02-retailer-requirements.png)

*Figure 2.6: Requirements of the store assistant, derived from the task and its errors*



**Costs and measures.** The requirements took 31 days of work, of which 14 were contributed by the business. The document had four pages, plus the cases. After four further weeks of development, a run over all 240 cases showed 91% correct answers. The target of the first version of the requirements had been reached, two weeks early.

**Failure scenario.** The team had prepared the announcement for the pilot. In the evening, a food safety specialist went through the wrong answers, out of curiosity rather than duty. There were 22 of them, and nine belonged to food safety. With 26 cases on this topic, only 65% had been correct. One answer stated that thawed fish could be frozen again if it had been in the cold room. The topic was so small that its failure cost only four points of the average.

At that time, the requirement still said “90% correct”. The system fulfilled it. Two members of the team argued that the pilot could begin and the weakness could be repaired in parallel. The date had been announced, and the average was excellent. The head of store operations asked a single question: “Would you eat the fish?” The pilot was postponed by three weeks, and it then began without food safety.

The change to the requirements was larger than the change to the system. The threshold per topic, shown in the table, was written on the following day. Food safety received 90 additional cases, and dangerous errors were counted separately from all others. The cause proved to be simple: temperature tables had lost their column headings when the text was split into passages. <a href="ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a> returns to it. Since then, every report of the retailer’s AI systems begins with the weakest group. The average stands at the bottom, in small print.

> [!NOTE]
>
> ### Review Checklist — Framing the Problem and Requirements
>
> - □ The goal names users, a task and a measurable change, and it contains no technology.
> - □ Business, user, system and part measures are connected in a chain.
> - □ Today’s process has been measured with the same cases that the system will receive.
> - □ Non-goals are listed, and the behaviour for each of them is defined.
> - □ Kinds of errors have a cost class, and it is known who would notice them.
> - □ Absolute limits are enforced outside the model.
> - □ Thresholds exist for each group, and the weakest group decides.
> - □ The decision rule was signed before the first run.
> - □ A random sample of real data has been read by people.
> - □ The most doubtful step was tested first, with ideal and with real context.

*Developed as a case:* [A reliable answer in the store](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/store-assistant/index.html).

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- A goal describes a change for users and contains no technology.
- Errors differ in kind and cost, and the dangerous ones are often those nobody notices.
- Thresholds are derived from error costs and from the quality of today’s process.
- “Never” cannot be promised by a model, so limits need a mechanism outside it.
- Cases are the most honest specification of probabilistic behaviour.
- The weakest group decides on a release, and the average only accompanies it.
- Test the most doubtful step first, and separate the ability of the model from the quality of the context.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  How does the chain of measures show that an improvement of the model has no effect (<a href="#sec-use-case-to-goal">Section 2.1</a>)?
2.  Why do users mainly report the harmless kinds of errors (<a href="#sec-task-users-errors">Section 2.2</a>)?
3.  What distinguishes a limit from a high quality target, and what does it demand of the design (<a href="#sec-functional-quality-requirements">Section 2.3</a>)?
4.  What can be concluded from 100 cases without a single error (<a href="#sec-acceptance-criteria">Section 2.4</a>)?
5.  Why did a system with 91% correct answers not fulfil the real requirement (<a href="#sec-requirements-knowledge-assistant">Section 2.6</a>)?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Huyen, C. *Designing Machine Learning Systems*. O’Reilly Media, 2022.
- Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025.
- Bass, L., Clements, P. and Kazman, R. *Software Architecture in Practice*, 4th ed. Addison-Wesley,
  2021. 
- ISO/IEC 25059:2023, *Software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Quality model for AI systems*.
- Ribeiro, M. T. et al. “Beyond Accuracy: Behavioral Testing of NLP Models with CheckList”. *ACL*,
  2020. 

<!-- /library -->

---

← [1. AI Systems Architecture Foundations](ch01-ai-systems-architecture-foundations.md) · [Contents](../../README.md) · [3. Solution Patterns and Selection](ch03-solution-patterns-and-selection.md) →
