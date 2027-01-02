← [13. Human-AI Interaction Design](ch13-human-ai-interaction-design.md) · [Contents](../../README.md) · [15. Safety and Guardrail Architecture](ch15-safety-and-guardrail-architecture.md) →

<a id="sec-evaluation-architecture"></a>

# 14. Evaluation Architecture

Ordinary software is tested by comparing a result with the expected one. For an AI system, there are often a hundred acceptable results and a thousand that only look acceptable. The test therefore becomes a system of its own. It has data, a measuring instrument, people, costs and errors. If it is missing, every change is a gamble. If it is wrong, matters are worse, because the team then moves confidently in the wrong direction. This chapter designs that system. It begins with the question of what is evaluated at which moment. It then deals with reference data, with measures and automated judges, and with the work that people must continue to do. The fifth section turns results into gates that a change has to pass. In the closing case, a judge gives better marks every week, while the stores stop reading the answers.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Changes to instructions or models are judged by trying five questions.
> - A score exists, and nobody can say what it means for users.
> - A model assesses another model, and the assessment has never been checked.
> - An agent sometimes solves a task and sometimes does not.
> - Quality was proven once before the release and never again.

> [!TIP]
>
> ### Key Takeaway
>
> Treat evaluation as a measuring instrument that must itself be tested. Use code wherever a rule can decide, a model judge where language must be understood, and people to calibrate both. A score is only useful if it falls when users are served worse.

<a id="sec-what-to-evaluate"></a>

## 14.1 What to Evaluate and When

“Is the system good?” is too large a question for one test. This section divides it by level, by moment and by risk. <a href="#fig-14-1">Figure 14.1</a> shows that the parts explain a failure while the complete system decides the release, and that surprises in daily work return as new cases.



<a id="fig-14-1"></a>

![Three levels of evaluation before the release, and one loop back from operation](../../assets/diagrams/rendered/ch14-levels.png)

*Figure 14.1: Three levels of evaluation before the release, and one loop back from operation*



<a id="sec_14_1_1"></a>

### 14.1.1 Three Levels

**Definition.** Evaluation levels distinguish the quality of single parts, of the complete system and of the effect in the work of people.

**Purpose.** They show where a weakness arises and whether it matters.

**What it includes.** The levels in the table. Each has its own cases, measures and frequency. The level of parts explains, the level of the system decides, and the level of effect justifies. The chain of measures from <a href="ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">Chapter 2</a> connects them: it states which part measure should influence which system measure. If a part becomes better and the system does not, the chain was wrong at this point.

<a id="tbl-14-1"></a>



Table 14.1: Three levels of evaluation

| Level | Question | Example |
|:---|:---|:---|
| Part | Does this step do its task? | Right passage among the first five |
| System | Is the complete result acceptable? | Answer correct, with source |
| Effect | Does the work become better? | Fewer calls to the regional office |



**Why it is needed.** Teams that only measure the whole know that something is wrong, but not what. Teams that only measure parts improve the search by six points and wonder why nobody notices. Both kinds of blindness are expensive. With three levels, a discussion about quality lasts ten minutes, because everyone can see at which level the opinions differ.

<a id="sec_14_1_2"></a>

### 14.1.2 Before and During Operation

**Definition.** Offline evaluation tests a version with collected cases before use, and online evaluation assesses it with real use.

**Purpose.** Together they connect controlled comparison with reality.

**What it includes.** Offline: the same cases for each version, a known expectation, no harm to users. Online: real questions, real behaviour, no known expectation. Forms of online evaluation are a sample with assessment, signals from use and a comparison between groups of users. Between them lies the parallel run, in which a new version processes real input without showing its results (<a href="ch20-deployment-and-release-architecture.md#sec-deployment-release">Chapter 20</a>). Every serious surprise in operation becomes an offline case. The differences between both values are recorded as well.

**Why it is needed.** An offline value answers the question “Is version B better than A for the cases we thought of?” Reality consists largely of the others. Conversely, online values arrive late, and users have paid for them. An offline value of 94% with an online value of 81% is not a mystery. It is a list of missing cases, and the next task of the team is to write them down.

<a id="sec_14_1_3"></a>

### 14.1.3 Result and Path

**Definition.** For agents, outcome evaluation examines the state that was reached, and trajectory evaluation examines the steps that led there.

**Purpose.** It distinguishes success from luck and failure from an unusual way.

**What it includes.** The result is read in the system concerned and not in the agent’s report. Was the return created, once, for the right line? The path is assessed by a few rules: no forbidden tool, no unnecessary access to personal data, no more than a certain number of steps. An exact sequence of steps is prescribed only where the law or a process requires it. Costs and duration per case. Behaviour at an obstacle: does the agent ask, give up or invent? [Section 19.6 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_6) introduces the evaluation of assistants in general.

**Why it is needed.** Agents find solutions that nobody expected, and some of them are better. A test that insists on six particular steps punishes this. The opposite error is more dangerous. The agent writes “Your return has been registered”, and the test checks the sentence. In the orders system, there is nothing. An agent is judged by what has changed in the world, and its own statement is only one more output.

<a id="sec_14_1_4"></a>

### 14.1.4 Repeated Runs

**Definition.** Consistency evaluation runs the same case several times and measures how often the result is acceptable each time.

**Purpose.** It makes the reliability visible that a single run conceals.

**What it includes.** Three to ten runs per case, depending on the risk. Two measures with opposite meanings. The share of cases solved at least once is useful if a person selects the best of several proposals. The share solved every time is useful if customers meet the result directly. The table shows how a rate per run develops if the runs are independent. The benchmark τ-bench introduced this strict measure for agents in 2024. The best models of that time solved fewer than half of the tasks. In the retail tasks, they solved fewer than a quarter in all of eight runs.

<a id="tbl-14-2"></a>



Table 14.2: Success in all repeated runs by success per run

| Success per run | All of 3 runs | All of 8 runs |
|----------------:|--------------:|--------------:|
|             75% |           42% |           10% |
|             95% |           86% |           66% |
|             99% |           97% |           92% |



**Why it is needed.** “It worked when I tried it” is true and means little. A customer who asks the same question on Monday and Thursday expects the same answer. Cases with changing results are also the most instructive. They lie at the limit of what the system can do, and a small improvement of the context often makes them stable.

<a id="sec_14_1_5"></a>

### 14.1.5 The Evaluation Plan

**Definition.** The evaluation plan states for each risk of the system which evidence is produced, by which method, how often and by whom.

**Purpose.** It directs a limited effort to the places where errors cost most.

**What it includes.** One line for each risk or requirement: the measure, the method, the threshold, the time and the person responsible. The error costs from <a href="ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">Chapter 2</a> determine the depth. For a summary for internal use, 50 cases and a glance each month are enough. For an agent with money, all three levels are needed, together with attacks. The technical specification <span data-source="iso-iec-ts-42119-2">ISO/IEC TS 42119-2</span> of 2025 applies the established process of software testing to AI systems in this risk-based way. The plan also names what is not tested. [Section 16.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch16-testing-and-quality-verification.md#sec_16_1) describes the test strategy to which it belongs.

**Why it is needed.** Without a plan, teams test what is easy to test. Tone and spelling receive three measures, and the rare dangerous answer receives none. A page with eight lines reveals this at once. It is also the first document that an assurance department asks for. No other explains why the remaining tests look the way they do.

**Example.** The plan for the returns agent has nine lines. Seven concern risks: wrong amount, wrong person, double booking, a promise outside the policy, disclosure of data, manipulation through content, and an endless loop. Two concern benefit: share of cases solved and time per case. The first draft had contained 23 lines, and eleven had dealt with the politeness of the answers. The team kept one of them. For the double booking, it had not found a single test. This line became the most important of all. It led to cases in which the orders system answers late, twice or not at all.

> [!WARNING]
>
> ### Common Pitfall
>
> Evaluation as a stage at the end. Five days are planned before the release. The first run shows 71%, and there is no time to understand why. Begin with 20 to 50 cases in the first week, taken from real work. They cost two days, and from then on each change has an answer to the question of whether it helped.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where the effort for evaluation goes first.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Complete system | New system, causes still unknown | Shows relevance; explains little |
> | Parts | Known weakness, several teams | Quick diagnosis; may improve the irrelevant |
> | Effect in operation | Stable system, benefit in doubt | Convinces management; slow, many influences |

<a id="sec-reference-datasets"></a>

## 14.2 Reference Datasets

The set of cases is the most valuable part of the evaluation. Models and instructions change, and the cases remain. This section shows how a set is created and kept alive. <a href="#fig-14-2">Figure 14.2</a> shows the four sources of cases, the two experts who write each expectation, and that the closed set is kept apart from the working set.



<a id="fig-14-2"></a>

![Cases come from four sources and leave the set when they expire](../../assets/diagrams/rendered/ch14-dataset.png)

*Figure 14.2: Cases come from four sources and leave the set when they expire*



<a id="sec_14_2_1"></a>

### 14.2.1 Where Cases Come From

**Definition.** Case sources are the places from which the inputs and expectations of a reference dataset are obtained.

**Purpose.** They determine whether the set resembles reality or the imagination of the team.

**What it includes.** The four sources in the table, in a mixture that is recorded. Real cases are freed of personal data or used under a clear legal basis (<a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>). Each case names its source and its date. At the beginning, there is no operation yet. Mail, tickets and call notes from the present process replace it. The share of invented cases should fall over time. Failures from operation enter the set within a week, before anybody repairs them.

<a id="tbl-14-3"></a>



Table 14.3: Sources of evaluation cases

| Source | Strength | Weakness |
|:---|:---|:---|
| Sample from operation | Real wording and frequency | Rare risks are missing |
| Failures and complaints | Known weaknesses | Overrepresents the past |
| Experts | Rare and dangerous situations | Wording is too clean |
| Generated variants | Quantity, languages, spelling | Similar to each other |



**Why it is needed.** Experts write “May opened packages of infant formula be returned?” The store writes “baby milk open back??” A system that passes the first test may fail on the second. The mixture is not a question of style. It decides whether the measured value says anything about next Monday.

<a id="sec_14_2_2"></a>

### 14.2.2 Coverage

**Definition.** Coverage describes which situations, groups and abilities are represented in the set and how strongly.

**Purpose.** It makes gaps visible before users find them.

**What it includes.** A table of topics and difficulties, with the number of cases in every cell. Ordinary cases, borderline cases and cases without an answer. Languages and channels according to actual use. Cases in which the system should *not* act, for a set with only positive examples rewards eagerness. In 2020, Marco Tulio Ribeiro and others proposed with *CheckList* to test language systems by abilities. The method distinguishes simple function, unchanged result and expected change. If the name of the customer changes, the answer must remain. If “not” is added, it must change.

**Why it is needed.** Three hundred cases sound thorough. If 240 of them concern returns, the set is a returns test with an appendix. An empty cell in the table is more useful than a high value, as it says honestly: about this, we know nothing. Someone can then decide whether to write cases or to exclude the topic.

<a id="sec_14_2_3"></a>

### 14.2.3 Describing the Expected Result

**Definition.** The expected result is described by properties that an acceptable output has, and only exceptionally by a complete sample answer.

**Purpose.** It allows different good outputs and still recognizes bad ones.

**What it includes.** Facts that must appear. Statements that must not. The source on which the answer should rest. The state that should exist afterwards. The desired reaction to missing information. A solution written by a person proves that the case can be solved at all. Two experts confirm each important expectation independently. If a case fails with every model for weeks, the case is examined first and the model second.

**Why it is needed.** A comparison with a sample text rewards similarity. The answer “Yes, within 30 days, with receipt” is excellent, and it shares three words with the sample paragraph. The opposite occurs as well: a text that matches word for word, except for the “not”. Properties measure what matters. They also force the experts to say which of their five sentences is indispensable.

<a id="sec_14_2_4"></a>

### 14.2.4 Generated Cases

**Definition.** Synthetic cases are inputs or complete situations that a model or a program has produced for testing.

**Purpose.** They fill gaps for which real data are missing, rare or protected.

**What it includes.** Variants of real cases: other languages, spelling errors, another order. Combinations from a table of customers, products and situations. Conversations in which a model plays the customer, with an aim and a temperament. Attacks and contradictions (<a href="ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">Chapter 15</a>). A person examines a sample before use and removes nonsense. Synthetic cases are marked, and results are reported separately. The model that is being tested should not be the only author of its own examination.

**Why it is needed.** Nobody wants to wait for real cases of allergic shock. Generated ones are therefore indispensable. Yet they have a certain smoothness. A simulated customer is patient, writes whole sentences and reveals the order number when asked. The real one sends a photo of a crumpled receipt with “???”. A value that only comes from synthetic cases is a hypothesis.

<a id="sec_14_2_5"></a>

### 14.2.5 Care and Protection

**Definition.** Dataset maintenance keeps the reference cases correct, secret where necessary and similar to present use.

**Purpose.** It prevents the instrument from ageing or being learned by heart.

**What it includes.** A version, an owner and a change history, as with code. An expiry date for expectations that depend on prices, policies or law. A division into a working set and a closed set, as described in <a href="ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">Chapter 2</a>. A check that no case has found its way into instructions, examples, indexes or training data (<a href="ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">Chapter 5</a>). A comparison with operation every quarter: which topics are new, and which no longer occur? Cases that every version has solved for a year move to a small regression set.

**Why it is needed.** The policy changed in April, and the case still expects the answer of March. The system answers correctly and is marked as wrong. After three such cases, nobody trusts the red marks any more, not even the justified ones. A set of cases is a garden and not a monument. Two days a month are usually enough, but somebody must have them in their calendar.

**Example.** The team for product texts maintained 400 cases for its assistant. The value had been 94% for five months. In a quarterly comparison, it placed the cases beside 400 texts of the previous week. A third of the new texts concerned garden furniture and electric scooters. In the set, there were four such cases. Instead, it contained 90 for winter boots, since it had been created in November. The value for the new selection was 82%. The main causes were load limits and approvals for road use, which the assistant left out. The set now receives 30 cases of the current month and loses 30 of the oldest.

> [!WARNING]
>
> ### Common Pitfall
>
> Public benchmarks as proof of suitability. The model leads a ranking, so it is right for the task. Rankings measure general abilities with published questions, which may be part of the training. They are useful for a preselection. For the decision, 100 of your own cases are worth more than any table on the internet.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the reference set is built.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Small, written by experts | Start, high risk, clear rules | Exact expectations; little variety |
> | Large, sampled from operation | Existing use, many wordings | Realistic; assessment is laborious, data protection |
> | Generated from tables and variants | Many combinations, rare situations | Quick quantity; needs examination and marking |

<a id="sec-metrics-judges"></a>

## 14.3 Metrics and Automated Judges

Measures translate cases into numbers. This section begins with the simplest ones, since they are the most reliable, and ends with the judge that needs a test itself.

At software level, the *AI Software Engineering Handbook* covers evaluations written as tests in [Section 10.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-as-tests).

<a href="#fig-14-3">Figure 14.3</a> shows the order of instruments: a rule checked by code first, a calibrated model judge only where language must be understood at scale, and people otherwise.



<a id="fig-14-3"></a>

![The cheapest reliable instrument comes first](../../assets/diagrams/rendered/ch14-metrics.png)

*Figure 14.3: The cheapest reliable instrument comes first*



<a id="sec_14_3_1"></a>

### 14.3.1 Checks by Code

**Definition.** Deterministic checks decide by a rule in code whether a property of the output is present.

**Purpose.** They deliver exact, free and repeatable results.

**What it includes.** Format, mandatory fields and permitted values. Numbers compared with the system of record. Is there a source, and does the quotation really occur in it? Forbidden words and personal data. Length and language. The state in the target system after an action. Limits for steps, time and cost. Such checks run with every change and with every case in operation as well, since they cost nothing. A surprisingly large part of quality can be expressed in this way, if the output has a structure.

**Why it is needed.** As soon as a model is available as a judge, everything looks like a task for it. It is asked whether the date has the right format or whether the total is correct. Code answers this in a millisecond, always identically and without persuasion. A good rule for architects: a model judge is only commissioned after somebody has explained why code is not sufficient.

<a id="sec_14_3_2"></a>

### 14.3.2 Measures for Decisions

**Definition.** Classification measures describe how often a system assigns the right category and which kinds of errors it makes.

**Purpose.** They assess tasks with a known set of answers, including the decision to answer at all.

**What it includes.** Four counts: rightly found, wrongly reported, missed, rightly left alone. From these come precision, the share of reports that are justified, and recall, the share of real cases that are found. The weight between them follows from the error costs. <span data-source="iso-iec-ts-4213">ISO/IEC TS 4213</span> describes how such comparisons are carried out and reported fairly. The refusal to answer is measured in the same way: how often did the system refuse rightly, and how often without reason? For search, the measures of <a href="ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a> apply, and for forecasts those of <a href="ch09-predictive-ml-solutions.md#sec-predictive-ml">Chapter 9</a>.

**Why it is needed.** “96% accuracy” for detecting fraud sounds good until one learns that 97% of all returns are honest. A system that always says “honest” would be better. Two numbers instead of one prevent this error. They also show the real choice: more cases found or fewer people suspected without reason. This choice belongs to the business.

<a id="sec_14_3_3"></a>

### 14.3.3 Measures for Text

**Definition.** Text measures assess generated language by separate criteria that can be answered with yes or no.

**Purpose.** They turn “good” into statements that people and machines can check in the same way.

**What it includes.** The criteria in the table are sufficient for most assistants. Each is a question with two answers, at most three. An overall mark from one to five is avoided, as nobody knows what distinguishes a three from a four. Similarity to a sample text is only used for translations and similar tasks. The criteria may contradict each other: more completeness costs brevity. The report therefore shows them side by side and not as an average.

<a id="tbl-14-4"></a>



Table 14.4: Criteria for judging generated text

| Criterion | Question | Judged by |
|:---|:---|:---|
| Supported | Does the source contain every statement? | Model judge, sample by people |
| Correct | Are the mandatory facts present? | Model judge or code |
| Relevant | Does it answer this question? | Model judge |
| Usable | Can the reader act within ten seconds? | People, length by code |
| Permitted | Does it respect the limits? | Code first, then a model judge |



**Why it is needed.** A value of 4.1 rises to <a href="ch04-model-selection-and-sourcing.md#sec-comparing-models">4.3</a>. What became better? Nobody knows. With five questions, the answer is: “Supported rose from 91% to 96%, and usable fell from 88% to 79%.” This is a statement on which somebody can decide. It also reveals what the average would have hidden: the new version is more careful and less helpful.

<a id="sec_14_3_4"></a>

### 14.3.4 A Model as Judge

**Definition.** A model judge is a language model that assesses the outputs of another system according to a written criterion.

**Purpose.** It makes assessments of language possible in a quantity that people cannot manage.

**What it includes.** One criterion per call, with a definition and two or three examples at the limit. The source and the expected facts as a basis for comparison. A short reason before the verdict. The permitted answer “cannot be decided”. A judge from another model family where possible. A fixed version of the judge and its instruction, stored with the results. In a much-cited study of 2023, Lianmin Zheng and others found that strong judges agreed with people in more than 80% of the comparisons. This was about as often as people agreed among themselves.

**Why it is needed.** An assistant with 9,000 answers a day cannot be read by anyone. A judge can examine hundreds each night and pick out those that people should see. This use is almost always worthwhile. The other use, in which the judge alone decides on a release, requires a proof that the next unit describes.

<a id="sec_14_3_5"></a>

### 14.3.5 Testing the Judge

**Definition.** Judge calibration measures how well an automated judge agrees with careful people and where it errs systematically.

**Purpose.** It turns an opinion into a measuring instrument with known errors.

**What it includes.** At least 100 outputs per criterion, assessed by people, with enough bad ones among them. The share of errors that the judge finds, and the share of good outputs that it rejects. Targeted pairs for known biases: the same content longer, in another order, in a surer tone or with an invented source. A repetition with every change of judge, criterion or system. Zheng and others also extended answers with mere repetition. Two of the three judges they examined fell for it in 21 of 23 cases. In the same study, some judges preferred the first of two answers regardless of its content.

**Why it is needed.** Agreement of 90% can conceal a useless judge. Consider 1,000 answers, of which 100 are wrong. The judge finds 70 of these and rejects 45 good ones. It reports 11.5% errors, which is close to the truth. Yet it has missed 30 wrong answers, and these are probably of the same kind. A total that fits by chance creates trust, and only the comparison case by case reveals what the judge does not see.

**Example.** For call summaries, a judge was to find missing promises to customers. Employees assessed 200 summaries, and 38 of them lacked a promise. The judge found 24. The team read the 14 others. In eleven, the customer had not used the word “promise”. They had said “so you will call me tomorrow”. The criterion received four examples of this kind, and the judge now found 35 of 38. At the same time, it rejected nine good summaries in place of three. The team accepted this, since a person looks at every rejection for half a minute.

> [!WARNING]
>
> ### Common Pitfall
>
> Optimizing until the judge is satisfied. The instruction is changed until the value rises, and the judge is the only witness. After ten rounds, the system has learned what the judge likes. Have people assess a sample at every tenth change. If their judgement and the value move apart, the instrument is broken.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the instrument for a criterion.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Code | A rule can be stated | Exact and free; blind to meaning |
> | Model judge | Language must be understood, large numbers | Scales; has biases and needs calibration |
> | People | High risk, taste, new criteria | Reference for everything else; slow and expensive |

<a id="sec-human-evaluation"></a>

## 14.4 Human Evaluation

People are the measure of the measures. Their work must be organized as carefully as that of the machine, because people also err, tire and disagree. <a href="#fig-14-4">Figure 14.4</a> shows that two people must agree on the guide before a model judge uses it, and that a weekly sample keeps comparing the judge with people.



<a id="fig-14-4"></a>

![Human judgement calibrates the automated one](../../assets/diagrams/rendered/ch14-human.png)

*Figure 14.4: Human judgement calibrates the automated one*



<a id="sec_14_4_1"></a>

### 14.4.1 What People Should Assess

**Definition.** Human evaluation is the structured assessment of outputs by people with knowledge of the task.

**Purpose.** It provides the judgement that no rule and no model can replace.

**What it includes.** New kinds of output for which no criterion exists yet. Serious topics. Disagreements between judges. A regular random sample, including outputs that all machines consider good. Reading without a form at the beginning: 50 outputs, with free notes, from which the criteria are then formed. The people know the work itself. For store questions, these are store managers and not the developers. Their time is planned and paid for by the project, as with every other contribution.

**Why it is needed.** Reading outputs is considered tedious and is the first thing to be cut. Yet it is the most productive hour of the week. After 50 answers, a specialist says: “They are all correct, but none of them says what I have to do first.” No metric in the world would have found this, because nobody had known that it was a criterion.

<a id="sec_14_4_2"></a>

### 14.4.2 The Assessment Guide

**Definition.** The assessment guide explains the criteria so that different people come to the same judgement for the same output.

**Purpose.** It makes human judgement repeatable and transferable to a model judge.

**What it includes.** For each criterion, one question, a definition and examples for yes, no and the limit. The order of assessment: first the source, then the answer. Rules for doubt. One page in total. The guide is developed with real outputs and not in advance. In 2024, Shreya Shankar and others described that people only discover their criteria while they assess. They called this criteria drift. After a change of the guide, earlier assessments are therefore looked through again.

**Why it is needed.** “Is the answer good?” receives five answers from five people, and all of them are right in their own way. One pays attention to courtesy, another to completeness, a third to speed. An average of these is meaningless. The dispute over the guide is the actual gain. When two experienced managers argue over a case at the limit, a rule is created that the enterprise did not have before.

<a id="sec_14_4_3"></a>

### 14.4.3 Agreement Between People

**Definition.** Inter-rater agreement measures how often independent assessors reach the same judgement, beyond what chance alone would produce.

**Purpose.** It shows whether a criterion is clear enough to be measured at all.

**What it includes.** Two people assess the same 50 to 100 outputs without seeing each other’s judgement. The simple share of agreement and a corrected value such as Cohen’s kappa. The table shows why both are needed: with a high share of good outputs, much agreement arises by itself. As a rough guide, a corrected value below 0.4 means that the criterion is unclear. Above 0.6, it is usable for most purposes. Disagreements are discussed, and the result goes into the guide.

<a id="tbl-14-5"></a>



Table 14.5: Agreement between raters corrected for chance

| Both rate as good | Agreement | By chance | Corrected value |
|------------------:|----------:|----------:|----------------:|
|    50% of outputs |       90% |       50% |            0.80 |
|    85% of outputs |       90% |       75% |            0.61 |
|    95% of outputs |       90% |       91% |         below 0 |



**Why it is needed.** Low agreement between people limits what a judge’s score can mean. If two specialists reach the same verdict in only 70% of the cases, a target of 90% for agreement with one of them is absurd. The disagreement is not a disturbance of the measurement. It is a finding: the policy is ambiguous, and customers receive different answers depending on who picks up the telephone.

<a id="sec_14_4_4"></a>

### 14.4.4 Comparing Instead of Grading

**Definition.** Comparative evaluation presents two outputs for the same input and asks which is better, without revealing their origin.

**Purpose.** It makes small differences visible that would disappear in absolute marks.

**What it includes.** Random order and hidden origin. The option “equal”. The reason in a few words or as a selection. A length that is similar or at least recorded, since longer texts impress people as well. A comparison with the present solution, including answers written by employees. A sufficient number: for a preference of 60 to 40, about 200 comparisons are needed. With 100, it is recognized only about every second time. Absolute criteria remain necessary beside it, because the better of two answers may still be wrong.

**Why it is needed.** Asked for a mark, people say “four” to almost everything. Asked to choose, they are astonishingly certain. This is useful when two versions both fulfil all the limits and only the more pleasant is sought. It is dangerous as the only method. In a comparison of two wrong answers, there is always a winner, and the report then says “preferred by users”.

<a id="sec_14_4_5"></a>

### 14.4.5 Signals From Use

**Definition.** Usage signals are traces of behaviour from which the quality of outputs in operation can be inferred.

**Purpose.** They extend assessment to the large mass of cases that nobody examines.

**What it includes.** Explicit signals: thumbs, reports, comments. Implicit signals: the text was changed before sending, the question was asked again, a person was demanded, a call followed. The implicit ones are more frequent and more honest. Each signal needs a check of its meaning with a sample: does a repeated question really indicate a bad answer? Signals select cases for assessment. They do not replace it. Users are told which data are used for improvement (<a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>).

**Why it is needed.** Only a small share of users ever presses a thumb, and mostly when they are annoyed. Optimizing for this means optimizing for the annoyed. What people do afterwards tells more. A customer who calls ten minutes after the “helpful” answer has given an assessment, and it only has to be connected with the case.

**Example.** Two managers from customer service assessed 100 answers of the assistant for invoices. They agreed in 71% of the cases. In the discussion, it turned out that one considered an answer wrong if it lacked the due date. For the other, this was a detail. The product owner decided that the date belongs to every answer on open amounts. In a second round, agreement was 93%. The model judge received the same page as an instruction. Its agreement with the managers rose from 68% to 89%, without any other change. The rule about the date was also adopted for the 60 employees on the telephone.

> [!WARNING]
>
> ### Common Pitfall
>
> Developers assess their own system. They know what the answer was supposed to mean and read it into the text. They also have no store, no queue and no wet hands. Let people assess who would have to act on the answer, and watch the first ten assessments beside them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who assesses.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Specialists from the business | Expert knowledge, risk | Best judgement; scarce, must be planned |
> | Trained external assessors | Many simple criteria, several languages | Scales; needs guide, control and fair conditions |
> | Users in operation | Usefulness, preference between good versions | Real context; sparse and distorted signals |

<a id="sec-quality-gates-regression"></a>

## 14.5 Quality Gates and Regression Control

An evaluation that does not influence any decision is a hobby. This section connects results with the path of a change into operation.

At enterprise level, the *Enterprise AI Governance Handbook* covers stage gates from experiment to scale in [Section 6.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stage-gates). At software level, the *AI Software Engineering Handbook* covers the evaluation gate in continuous integration in [Section 10.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-ci). <a href="#fig-14-5">Figure 14.5</a> shows the four gates a change passes, from a quick gate of minutes to the release gate of hours, and the way back to the previous version in operation.



<a id="fig-14-5"></a>

![A change passes gates of increasing cost](../../assets/diagrams/rendered/ch14-gates.png)

*Figure 14.5: A change passes gates of increasing cost*



<a id="sec_14_5_1"></a>

### 14.5.1 Graded Gates

**Definition.** Quality gates are points in the delivery process at which a change only continues if defined evaluation results are present.

**Purpose.** They bring quick feedback to developers and thorough evidence to the release.

**What it includes.** The gates in the table, with increasing effort. What triggers them: every change to instructions, model, parameters, index, tools or guardrails, and not only to code. A gate has three results: passed, failed, or a person decides. The last applies to narrow results and must name the person. Exceptions are possible, limited in time and recorded. [Section 16.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch16-testing-and-quality-verification.md#sec_16_2) describes gates in general, and <a href="ch20-deployment-and-release-architecture.md#sec-deployment-release">Chapter 20</a> the release itself.

<a id="tbl-14-6"></a>



Table 14.6: Graded evaluation gates

| Gate | Contents | Duration | If it fails |
|:---|:---|:---|:---|
| Every change | Code checks, 30 to 50 cases | Minutes | Change goes back |
| Daily | Full working set, judges | Under an hour | Team examines in the morning |
| Release | Closed set, repeated runs, attacks | Hours | No release |
| Operation | Sample, signals, limits | Continuous | Return to the previous version |



**Why it is needed.** A single large test before the release is run too rarely, and a large test with each change too reluctantly. Grading solves this. It also changes behaviour: developers try out an idea in four minutes, and nine out of ten ideas are discarded where they cost least. The expensive gate then only sees the candidates that deserve it.

<a id="sec_14_5_2"></a>

### 14.5.2 Growth and Protection

**Definition.** Capability sets contain tasks that the system does not yet solve reliably, and regression sets contain those that it must never lose again.

**Purpose.** They separate the question of progress from that of stability.

**What it includes.** The capability set begins with a low value. A value near 100% means that it no longer teaches anything and needs harder cases. The regression set stands near 100%, and every failure is a reason to stop. A solved case moves from the first to the second. Both are reported separately. The regression set remains small and fast, as cases that never fail are thinned out. A repaired error always leaves a case behind.

**Why it is needed.** In a mixed set, a new ability can pay for a lost one. The value remains at 90%, and everyone is content. The customers for whom something used to work are not. People forgive a system for something it has never been able to do. They do not forgive it for forgetting. This asymmetry deserves two sets and two thresholds.

<a id="sec_14_5_3"></a>

### 14.5.3 Reading a Difference

**Definition.** Paired comparison evaluates two versions on the same cases and only counts those in which their results differ.

**Purpose.** It distinguishes a real improvement from noise and shows its price.

**What it includes.** The two counts that matter: cases gained and cases lost. A simple test of whether the relation could be chance. The names of the lost cases, which somebody reads. The same comparison per group. For cases with several runs or several questions about one document, the dependence is considered. Otherwise, the result appears more certain than it is. Evan Miller described these methods for language models in 2024. Before the first comparison, the same version is run twice. The difference between both runs is the noise of the instrument.

<a id="tbl-14-7"></a>



Table 14.7: Reading a difference between two versions

| 500 cases           | Gained | Lost | Judgement                                 |
|:--------------------|-------:|-----:|:------------------------------------------|
| Version B against A |     12 |    8 | May easily be chance                      |
| Version C against A |     21 |    9 | Probably better; read the nine            |
| Version D against A |     48 |   22 | Not chance, but 22 losses need a decision |



**Why it is needed.** “B is 0.8 points better” sends people into a debate about decimals. “B solves twelve more cases and loses eight, five of them about allergens” ends the debate. The list of lost cases is the most valuable output of a comparison. It fits on one page, and it is the only part of the report that experienced managers read with interest.

<a id="sec_14_5_4"></a>

### 14.5.4 A Test Environment With Tools

**Definition.** An evaluation environment provides a system with its tools, data and counterparts in a controlled state that is reset for every run.

**Purpose.** It allows actions to be tested without real effects and with repeatable results.

**What it includes.** Copies of the target systems with invented customers and orders. A fixed date, because “within 30 days” otherwise changes the result every night. A clean state before each run, so that one run does not leave traces for the next. Deliberate disturbances: a slow answer, an error, an empty result, contradictory data. A simulated customer for conversations. A comparison of the state before and after. A proof that the test environment has no access to real systems.

**Why it is needed.** Agents without such an environment are tested by hand, with the developer’s own order from last year. This covers one customer, one product and a system in good health. The errors that are expensive arise with a timeout, with two orders on the same day or with a parcel that has already come back. These situations must be produced, for in the demonstration they never occur.

<a id="sec_14_5_5"></a>

### 14.5.5 Operating the Evaluation

**Definition.** Evaluation operations provide the cases, runs, results and evidence as a reliable service with owners and a budget.

**Purpose.** They keep the instrument available when it is needed under time pressure.

**What it includes.** Storage of every run with the versions of system, model, index, cases, judge and guide. A comparison of any two runs, down to the single case. Costs per run and a limit, since judges and repeated runs can cost more than operation. An owner for the cases and one for the tool. A yearly look at the question of whether the measures still predict what matters to users. Where a common platform exists, the tool comes from there and the cases from the team. The results feed the evidence file (<a href="ch22-system-governance-and-evidence.md#sec-system-governance-evidence">Chapter 22</a>).

**Why it is needed.** On a Friday, the provider announces that the model will be switched off in 60 days. One team starts a run and knows on Monday which 14 cases need work. Another looks for the spreadsheet of a colleague who has left. Both had “done an evaluation”. Only one of them had one.

**Example.** An assistant for supplier contracts received a new version of its model. The daily gate showed 93% in place of 92%. The report listed 19 cases gained and 14 lost. Of the 14, eleven concerned contracts in Italian. The new version answered them in English. In the average, this had been invisible, and the judge had not criticized it, since the content was right. The change was held back for two days, until one line in the instruction had solved the problem. A code check now compares the language of question and answer. It has eight lines and runs with every change.

> [!WARNING]
>
> ### Common Pitfall
>
> The red test that everyone knows. A gate fails now and then without a reason, so somebody starts it again until it is green. After a month, this is a habit, and a real failure is repeated away in the same manner. Measure the noise, set the limit above it, and forbid repetition without an entry in the record.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what happens if a gate shows a narrow result.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Block automatically | Safety, law, money | Clear; stops some good changes |
> | A named person decides | Trade-off between criteria | Judgement with responsibility; costs hours |
> | Release to a small share of users | Reversible effects, good monitoring | Evidence from reality; some users bear the risk |

<a id="sec-evaluation-suite-assistant"></a>

## 14.6 Worked Example — An Evaluation Suite for the Assistant

**Context and constraints.** The store assistant had grown from a pilot to 9,000 questions a day. Its 330 original cases had been assessed by hand, which took two specialists four days per run. With two or three changes a week, this was not possible, and most of them went live untested. The team was asked to build a suite that gives an answer within an hour. The regional offices could contribute one day a week in total.

**Alternatives considered.** Three designs were discussed with the food safety department.

<a id="tbl-14-8"></a>



Table 14.8: Evaluation designs compared for the assistant

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Continue assessment by hand, once a month | Best judgement | Rejected: nine of ten changes untested |
| Only checks by code | Exact, free | Rejected: covers sources and allergens, not the meaning |
| Code, model judge and samples by people | Quick and broad | Chosen |



**Outcome.** The set was extended to 620 cases in four topics and nine languages. Sixty of them have no answer in the manual. Code checks source, language, allergens and format. A model judge gave each answer a mark from one to five for “helpful, correct and complete”. Before its introduction, two specialists assessed 150 answers. In 91% of the cases, the judge had agreed with them on whether an answer was acceptable. Below an average of 3.8, a change was stopped. <a href="#fig-14-6">Figure 14.6</a> shows the 620 cases checked by code, by a judge and by specialists, and that the report names the cases lost and the weakest topic.



<a id="fig-14-6"></a>

![The evaluation suite of the store assistant after the correction](../../assets/diagrams/rendered/ch14-retailer-suite.png)

*Figure 14.6: The evaluation suite of the store assistant after the correction*



**Costs and measures.** The suite took 46 days of work. A run lasted 35 minutes and cost 19 euros. In the first three months, it tested 38 changes and stopped 11. Two of these would have confused the returns policies of two countries. The specialists stopped their weekly sample after six weeks. They had hardly ever disagreed with the judge, and stock-taking was approaching.

**Failure scenario.** In spring, the team worked on completeness. Users had sometimes had to ask again, and the instruction received the sentence “Consider all relevant conditions.” The mark rose from 3.9 to 4.2. Further changes in the same direction brought it to <a href="ch04-model-selection-and-sourcing.md#sec-fine-tuning-distillation">4.5</a> within seven weeks. The monthly report called this the best quarter so far. In the same period, the number of calls to the regional offices rose by 22%. This was attributed to the garden season.

A food safety specialist noticed it during a visit. The cooling of a cake counter had failed in the morning. An employee held the handheld in one hand and a tray in the other, and read. The answer had six sentences on the importance of the cold chain, on documentation and on responsibilities. In the seventh, it said that goods above seven degrees for more than two hours must be destroyed. The employee had stopped at the third and put the cakes into the next counter. The answer had been correct, complete and supported. The judge had given it a five.

The team searched the records. The median length had risen from 62 to 148 words. The time during which an answer remained open had hardly changed. On comparable faults, 31 stores had acted wrongly in five weeks. Goods worth 4,100 euros were destroyed afterwards, and nobody had fallen ill. An experiment then clarified the cause. For 300 answers, a second version was produced with the same facts and twice the length. The judge preferred the longer one in 78% of the pairs. Store managers preferred the shorter one in 81%.

The agreement of 91% had not been wrong. It had been measured with answers that were all about the same length, so that the preference could not appear. Afterwards, ten changes had been selected according to this judge. Each had added a few words. No single step had been conspicuous, and the only people who could have noticed it had stopped reading.

The mark was abolished. The judge now answers four questions with yes or no: supported, correct, relevant, first sentence says what to do. For each question, 200 answers assessed by people are available, including 50 pairs with the same content in different lengths, order and tone. The judge may only be used for a question if it finds at least 85% of the errors. Code reports the length and stops answers of more than 80 words. The specialists read 60 random answers every week, and this appointment cannot be cancelled by the project. The report shows calls to the regional offices directly beside the results of the suite.

Six weeks later, the median length was 54 words. The calls had fallen to 9% below the level before the spring. The correct answer to a failed counter now begins: “Over two hours above 7 °C: destroy.” The judge considers it somewhat curt. It is no longer asked.

> [!NOTE]
>
> ### Review Checklist — Evaluation Architecture
>
> - □ A plan connects each risk with a measure, a method, a threshold and a person.
> - □ Parts, system and effect are measured separately and reported together.
> - □ Actions are verified in the target system and not in the agent’s text.
> - □ Important cases run several times, and the share solved every time is known.
> - □ Cases come from real use, have an owner and lose their validity on a known date.
> - □ Code checks everything for which a rule can be stated.
> - □ Each judge was compared with people, including targeted pairs for known biases.
> - □ People read a random sample every week, even if all values are good.
> - □ Comparisons list the cases lost, by group.
> - □ Every run can be repeated with all its versions.

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- Evaluation is a system with data, instruments, people and errors of its own.
- Offline tests compare versions, and operation shows which cases were missing.
- An agent is assessed by the state it leaves behind and by how reliably it does so.
- Separate yes-or-no criteria say more than one mark.
- A model judge is useful once its errors are known, and dangerous before.
- People calibrate all other instruments, so their work must be planned and protected.
- The list of lost cases matters more than the difference between two averages.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  Why is the agent’s own message not sufficient evidence of success (<a href="#sec-what-to-evaluate">Section 14.1</a>)?
2.  Which sources should a reference set combine, and why (<a href="#sec-reference-datasets">Section 14.2</a>)?
3.  How can a judge report the right error rate and still be unsuitable (<a href="#sec-metrics-judges">Section 14.3</a>)?
4.  What does low agreement between two specialists reveal (<a href="#sec-human-evaluation">Section 14.4</a>)?
5.  Why did the mark of the store assistant rise while its use became worse (<a href="#sec-evaluation-suite-assistant">Section 14.6</a>)?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Yan, E. et al. *What We Learned from a Year of Building with LLMs*. O’Reilly Radar, 2024.
- Anthropic. “Demystifying Evals for AI Agents”. January 2026.
- Zheng, L. et al. “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena”. *NeurIPS*, 2023.
- Shankar, S. et al. “Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences”. *UIST*, 2024.
- Yao, S. et al. “τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains”. arXiv 2406.12045, 2024.
- Miller, E. “Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations”. arXiv 2411.00640, 2024.
- Ribeiro, M. T. et al. “Beyond Accuracy: Behavioral Testing of NLP Models with CheckList”. *ACL*,
  2020. 
- Liang, P. et al. “Holistic Evaluation of Language Models”. *Transactions on Machine Learning Research*, 2023.
- Breck, E. et al. “The ML Test Score: A Rubric for ML Production Readiness and Technical Debt Reduction”. *IEEE International Conference on Big Data*, 2017.
- ISO/IEC TS 42119-2:2025. *Artificial intelligence — Testing of AI — Part 2 — Overview of testing AI systems*.
- ISO/IEC TS 4213:2022. *Information technology — Artificial intelligence — Assessment of machine learning classification performance*.
- ISO/IEC 25059:2023, *Software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Quality model for AI systems*.
- OWASP. *AI Testing Guide*, version 1. November 2025.

<!-- /library -->

---

← [13. Human-AI Interaction Design](ch13-human-ai-interaction-design.md) · [Contents](../../README.md) · [15. Safety and Guardrail Architecture](ch15-safety-and-guardrail-architecture.md) →
