← [19. Reliability and Resilience](ch19-reliability-and-resilience.md) · [Contents](../../README.md) · [21. Observability and Production Evaluation](ch21-observability-and-production-evaluation.md) →

<a id="sec-deployment-release"></a>

# 20. Deployment and Release Architecture

In ordinary software, a release changes code. In a system with a model, one sentence in an instruction can change more than a thousand lines of code. It is often altered in a text field on a Friday. A new version of the index changes the answers without anyone calling it a release. A provider replaces a model, and the change comes from outside. This chapter treats all of these as what they are: changes to production. It describes the environments in which they are tested and the versions that belong together. It then follows the path of a change through the gates, its cautious introduction, and the way back. The closing case tells of a release that was introduced exactly according to the textbook. The new version looked nine points better than the old one. It had damaged the old one.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Instructions are changed directly in production.
> - Nobody can say which version answered a customer last Tuesday.
> - A new model or a new index is to be introduced without a risk for all users.
> - Returning to the previous state takes hours or has never been tried.
> - Releases are so laborious that improvements wait for months.

> [!TIP]
>
> ### Key Takeaway
>
> Release the whole and not its parts: model, instruction, index, tools and settings form one version with one number. Introduce it to a fixed group of users and not to a share of the requests. Compare it with the old version and compare the old version with its own past.

<a id="sec-environments"></a>

## 20.1 Environments for AI Systems

A change needs a place where it may fail. This section describes which places an AI system needs and what is different about them. <a href="#fig-20-1">Figure 20.1</a> shows the four places a change passes, each with data and tools closer to the real ones, while the version stays the same.



<a id="fig-20-1"></a>

![Four places for a change, with data and models that become more real](../../assets/diagrams/rendered/ch20-environments.png)

*Figure 20.1: Four places for a change, with data and models that become more real*



<a id="sec_20_1_1"></a>

### 20.1.1 Which Environments Are Needed

**Definition.** An environment is a separate installation of the system with its own data, rights and connections for a certain purpose.

**Purpose.** It limits the consequences of errors while a change is still being tested.

**What it includes.** The table as a starting point. The usual sequence of development, test and production is extended by an environment for evaluation. It resembles production as closely as possible in model, index and settings, but its tools have no effect. The number is kept small, since each environment has to be maintained. For small systems, a separation by configuration is sufficient. The transition from one to the next is by promotion of the same version and never by rebuilding it.

<a id="tbl-20-1"></a>



Table 20.1: Environments of an AI system

| Environment | Data | Tools | Who works here |
|:---|:---|:---|:---|
| Workshop | Artificial or released samples | Imitated | Developers, daily |
| Evaluation | Reference cases, full index | Imitated or test systems | Pipeline, automatically |
| Rehearsal | Copy of real questions, protected | Test systems | Business department, before large releases |
| Production | Real | Real, with limits | Users |



**Why it is needed.** Teams that have only one environment test on their customers. This is sometimes said jokingly, and it is a precise description. Teams with six environments have a different problem. In each of them, something is out of date. The error that appears in production could not appear in any of the six, because none of them had the current index.

<a id="sec_20_1_2"></a>

### 20.1.2 What Must Be Equal

**Definition.** Environment parity is the agreement of all properties that influence the result between evaluation and production.

**Purpose.** It ensures that a test result also applies to users.

**What it includes.** Equal: version of the model, region, settings, instruction, index, order of tools, limits. A different region may offer a different version of the same model. A smaller test index makes the search easier, as fewer similar passages compete. Unequal and permitted: size of the machines, volume, addresses. Each intentional difference is on a list. An automatic comparison of both configurations before each release. Its result is one line, “equal except for”, followed by the known exceptions.

**Why it is needed.** In the test index are 200 pages, and in production there are 40,000. In the test, the search finds the right page in 97% of cases. In production, eleven similar pages from earlier years stand beside it. The value falls to 74%, and the team looks for the error in the model. What makes a test easier than reality has to be known, or the number deceives.

<a id="sec_20_1_3"></a>

### 20.1.3 Data for Tests

**Definition.** Test data are the questions, documents and states with which a version is examined before users see it.

**Purpose.** They represent reality without exposing people.

**What it includes.** Real questions with personal details removed, for a stated purpose and with a period of retention (<a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>). Artificial customers with a complete history: orders, returns, complaints. States that seldom occur, such as a closed store or a half-cancelled order. Documents with planted attacks. Data for tests never comes from a simple copy of production. For agents, the state is at least as important as the question, since the same sentence demands different actions depending on the order. The collection is versioned like code.

**Why it is needed.** An evaluation with friendly questions about friendly orders is always passed. The cases in which systems fail are combinations: a partial delivery, paid with a voucher, returned in another country. Such an order must exist in the test system. Creating it takes half an hour once. Without it, the combination is tested by the first customer who has it.

<a id="sec_20_1_4"></a>

### 20.1.4 Tools Without Consequences

**Definition.** A tool double is a replacement for a real tool that behaves like it and has no effect outside the test.

**Purpose.** It allows agents to act in tests.

**What it includes.** Three kinds. An imitation returns prepared answers. A test system of the supplier behaves really but with artificial data. A recording replays earlier calls. In all kinds, the errors belong to the behaviour: timeouts, empty results, unknown fields, slow answers. The double is compared regularly with the original, by contract tests. The separation is technical and does not depend on a setting: the evaluation environment has no credentials for production. Outgoing messages end in a collecting mailbox.

**Why it is needed.** An evaluation run at a company sent 340 emails to real suppliers, because a variable had not been set. Nobody had done anything wrong, and a line in a file was missing. If the environment possesses no key for the real system, a missing line leads to an error message. This is the difference between a rule and a wall.

<a id="sec_20_1_5"></a>

### 20.1.5 Experiments and Their End

**Definition.** An experiment is a temporary variant for learning, with a stated question, limits and a date of expiry.

**Purpose.** It allows speed without letting provisional work slip into production.

**What it includes.** A separate space with a budget, permitted models and no connection to critical systems. A question that is to be answered, and the measure for it. A duration of a few weeks. At the end, a decision: stop, extend once or develop properly. “Properly” means that the version passes the usual path from the beginning. What is not decided is switched off automatically. A page on what was learned, even if the answer was no.

**Why it is needed.** Shreya Shankar and others interviewed people who operate learning systems. They described speed in trying things out as a decisive property of good teams. It is only harmless if the exit is as clear as the entrance. In many enterprises, the oldest “pilot” is three years old, serves 400 people and has neither an owner nor a test.

**Example.** The team of the store assistant wanted to use its rehearsal environment for a new topic, the hire of tools. The results were excellent: 95%. In production, they were 81%. The comparison of the configurations showed no difference. The difference lay in the questions. In the rehearsal, six store managers had asked, who had written the rules for hiring themselves. They used the right terms. In the stores, people asked: “Customer has the drill back one day late, what now?” The team now collects 60 questions for each new topic from people who do not know the rules. The recruiting is done by the trainees. They enjoy it, and nobody asks more honestly.

> [!WARNING]
>
> ### Common Pitfall
>
> The test key in production and the production key in the test. Both begin as a shortcut on a stressful evening. Keys are issued for each environment, with a name that shows it, and the gateway rejects each key that comes from the wrong network.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how close the evaluation environment is to production.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Same index, same model, imitated tools | Regular case | Meaningful results; costs of a second index |
> | Reduced index | Early development | Fast and cheap; results are too good |
> | Production itself with marked test users | Tools cannot be imitated | Most real; needs strict limits and clean-up |

<a id="sec-versioning"></a>

## 20.2 Versioning Models, Prompts and Data

What produced this answer? The question can only be answered if everything that influences an answer has a version. This section states what belongs to it.

At software level, the *AI Software Engineering Handbook* covers prompts under version control and the release bundle in the repository in [Section 6.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-version-control). <a href="#fig-20-2">Figure 20.2</a> shows the five parts in one bundle with one number, which every trace, cache key and written record carries.



<a id="fig-20-2"></a>

![One release number stands for all parts that were tested together](../../assets/diagrams/rendered/ch20-bundle.png)

*Figure 20.2: One release number stands for all parts that were tested together*



<a id="sec_20_2_1"></a>

### 20.2.1 Everything That Changes the Answer

**Definition.** A configuration item is each part whose change can alter the behaviour of the system.

**Purpose.** The complete list decides what is versioned and tested.

**What it includes.** The parts in the table, with their usual hiding places. In addition: the order in which tools are listed, the limits for length, the thresholds of the guardrails, the texts of the judge. The library that assembles the request is part of it too. A simple test shows whether the list is complete. Two people build the system from the list in an empty environment, and the answers to 50 questions are compared.

<a id="tbl-20-2"></a>



Table 20.2: Parts that change the answer, where they hide and how to version them

| Part | Usual hiding place | Version by |
|:---|:---|:---|
| Model | Name that moves along with updates | Dated version, region |
| Instruction | Text field in a console | Repository |
| Index | “The index”, only one | Number per build, with sources and method |
| Tools | Description in another team’s server | Version of the contract |
| Settings and thresholds | Environment variables | Repository |
| Evaluation cases and judge | Folder of one person | Repository or data store |



**Why it is needed.** After an incident, the first question is what has changed. “Nothing” is the usual answer, and it is meant honestly. The code has indeed remained unchanged for two weeks. The instruction was adapted on Tuesday, the index is rebuilt every night, and the tool server had a release on Thursday. Nobody saw it as a change because it did not pass through the place where changes are counted.

<a id="sec_20_2_2"></a>

### 20.2.2 The Release Bundle

**Definition.** A release bundle is the fixed combination of all parts that were evaluated together and that go into production together under one number.

**Purpose.** It prevents combinations that nobody has tested.

**What it includes.** A small file with the exact version of each part and a link to the evaluation result. Its number appears in each trace, each report and each error message. The parts are built independently, but they are only released in the bundle. The running system obtains all parts through the bundle and never through an address such as “latest”. If a part changes, a new bundle is created, and it passes the gates. For urgent corrections, there is a shorter path with fewer cases, but no path without a number.

**Why it is needed.** An instruction and an index are like a key and a lock. Each of them may be improved alone, and together they no longer fit. With five parts in three versions each, there are 243 combinations. One of them was tested. The bundle guarantees that this one runs. Everything else is a variant that arose by chance on a Thursday evening.

<a id="sec_20_2_3"></a>

### 20.2.3 Instructions as Code

**Definition.** Prompt versioning treats instructions as source text: in a repository, with review, tests and history.

**Purpose.** It gives the most effective part of the system the same care as the rest.

**What it includes.** Templates with named places for variables. Division into parts with one responsible person each: role, rules, format, examples. Comments that state why a rule exists and which case it solved. Review by a second person, including the business department for technical rules. Tests before merging. A surface on which specialists without knowledge of repositories can propose changes, which leads to the same path. No secrets and no personal data in the text. Periodic tidying, since instructions only ever grow.

**Why it is needed.** After a year, an instruction has 2,400 words, and 40 of its sentences begin with “never”. Each one was a reaction to an incident. Nobody dares to delete any, since nobody knows which incident it was. With a comment and a test case, this is different. A rule whose case is also passed without it can go. The team of the store assistant removed 700 words in this way, and quality rose by one point.

<a id="sec_20_2_4"></a>

### 20.2.4 Versions of the Index

**Definition.** An index version is a build of the search collection with fixed sources, method of division, vector model and time.

**Purpose.** It makes knowledge changeable in a controlled way and retrievable for the past.

**What it includes.** A distinction between two changes. New content in the same form flows continuously and is monitored (<a href="ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a>). A new form requires a complete rebuild, a new number and an evaluation: other vectors, other divisions, other fields. The new index is built beside the old one. The bundle names the one that is used. The old one remains for the way back, at least until the next version has proved itself. For each document, the period of validity is stored, so that the state on a certain day can be reconstructed.

**Why it is needed.** An index is usually addressed by a name such as “handbook”. When the new one is ready, the name is moved, and everyone uses it from this second on. This looks elegant. It is a release for all users without a gate, without a group and without a return. The worked example of this chapter began with just such a name.

<a id="sec_20_2_5"></a>

### 20.2.5 Reconstructing an Answer

**Definition.** Reproducibility is the ability to establish later what led to a certain result and to create the same conditions again.

**Purpose.** It serves the search for causes, complaints and proof.

**What it includes.** In the trace: number of the bundle, identifiers of the passages, results of tools, output. With these, the reason is explained, even if the model would formulate it differently today. Exact repetition is usually not possible, since models calculate with chance and providers change their hardware. A setting for less chance reduces the variation and does not remove it. What was relevant for a decision is therefore stored and not calculated again. Old bundles remain available for as long as complaints are possible.

**Why it is needed.** A customer complains in November about information from August. “Our system says something different” is no answer. With the trace, the answer is: on 14 August, this page applied, it was quoted correctly, and the rule was changed on 1 September. This took four minutes. Without the trace, the same matter takes two weeks and ends with a voucher.

**Example.** A specialist for warranty found an unclear sentence in the instruction of the copilot and improved it in the console. The change was good: his 20 test questions were answered better. Three days later, the copilot no longer returned the case number in calls about gift cards. The format check failed for 4% of calls, and the process continued without the number. The search took two days, as the repository contained the old text. The improved sentence had pushed an example out of the space reserved for it. Since then, the console has been for reading only. The specialist has a form that creates a proposal with a preview of the 410 cases of the copilot. He has made 31 improvements in this way, more than any developer.

> [!WARNING]
>
> ### Common Pitfall
>
> Version numbers for some of the parts. The code is versioned to perfection, and the bundle refers to “the current index”. One moving part is enough to make the number worthless. Search the configuration for the words “latest”, “current” and “default”, and replace each of them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where instructions are kept.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the repository with the code | Developers write them | One history; slower for specialists |
> | In a register with versions, loaded at start | Many specialists, many applications | Fast changes; the bundle must fix the version |
> | In the database, changeable at any time | Hardly ever | Immediate; changes without a test or number |

*Developed as a case:* [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html).

<a id="sec-pipelines-promotion"></a>

## 20.3 Pipelines and Promotion

The path from the proposal to production should be the same for everyone, and it should be shorter than any detour. This section describes its stations.

At software level, the *AI Software Engineering Handbook* covers the gate and its rule in continuous integration in [Section 10.4.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch10-testing-and-evaluation-in-code.md#sec_10_4_2). <a href="#fig-20-3">Figure 20.3</a> shows the gates from seconds to hours, and that changes to model or tools also need an approval by risk.



<a id="fig-20-3"></a>

![The gates become more expensive, and fewer changes reach them](../../assets/diagrams/rendered/ch20-pipeline.png)

*Figure 20.3: The gates become more expensive, and fewer changes reach them*



<a id="sec_20_3_1"></a>

### 20.3.1 The Stations

**Definition.** A delivery pipeline is the automated sequence of building, testing and introducing a version.

**Purpose.** It makes the correct path the convenient one.

**What it includes.** Cheap checks first: format, fields, secrets, length. Then 60 fast cases in a few minutes, for each proposal. Then the complete evaluation for the bundle, with all topics and languages. Then attacks and load, for versions with changes to tools or models. Finally, the introduction in steps. Each station has a maximum duration. The same pipeline serves instructions, indexes, models and code. [Section 15.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_15_1) describes the general construction. What is new here are only stations that give a share as their result and not a yes or no.

**Why it is needed.** If the path takes two days, there will be a second one. It is called “emergency”, and after three months, half of all changes are emergencies. The most effective means against bypassing is speed. The retailer shortened its complete evaluation from 3 hours to 35 minutes (<a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>). In the same quarter, changes outside the pipeline fell from eleven to one.

<a id="sec_20_3_2"></a>

### 20.3.2 Gates With Shares

**Definition.** A quality gate is a condition that a version has to fulfil in order to be allowed to proceed.

**Purpose.** It replaces a feeling with an agreed value.

**What it includes.** Three kinds of conditions. Absolute: no dangerous answer, no foreign data. Minimum: at least 90% for each topic, not only on average. Comparison: not noticeably worse than the current version, for each case in pairs. Repetition for cases with wavering results. A range for chance, so that half a point does not stop a release. Exceptions are possible with a name, a reason and a date. Each gate is examined once a year: did it stop anything, and was it right?

**Why it is needed.** The value falls from 92.4 to 91.9%, and a red lamp lights up. The team starts the evaluation again and gets 92.6%. Released. In this way, a gate educates people to repeat until it is green. A condition that takes chance into account is less strict on paper. In practice it is stricter, because nobody has a reason to outwit it.

<a id="sec_20_3_3"></a>

### 20.3.3 Who Approves

**Definition.** Release authority is the assignment of the right to approve a release according to the kind of change and the risk.

**Purpose.** It concentrates human attention on the changes that need it.

**What it includes.** The table as an example. Small changes with passed gates are released automatically. For larger ones, a person decides with one page: what changes, results, open points, way back. The person who made the change does not approve it. For high-risk systems, it is checked in addition whether the change is substantial in the legal sense (<a href="ch22-system-governance-and-evidence.md#sec-system-governance-evidence">Chapter 22</a>). The approval is a click in the pipeline and is recorded there. [Section 15.4 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_15_4) discusses the general principles.

<a id="tbl-20-3"></a>



Table 20.3: Gates and approvals by kind of change

| Change | Gate | Approval |
|:---|:---|:---|
| Correction of a text, a new document | Fast cases, format | Automatic |
| Instruction, threshold, index of the same kind | Complete evaluation | Second person in the team |
| New model, new vector model | Complete, load, attacks | Product owner and architect |
| New tool with an effect, new group of users | Complete, threat model | Product owner and risk department |



**Why it is needed.** A committee that approves every change to an instruction reads the first five attentively. From then on, it approves. The approval becomes a delay with a signature. If only four decisions a month remain, people will read them. The rest is examined better by several hundred cases than by seven people on a Thursday.

<a id="sec_20_3_4"></a>

### 20.3.4 Building the Index as a Release

**Definition.** An index pipeline builds, checks and introduces a search collection in the same way as a program.

**Purpose.** It extends the discipline of releases to knowledge.

**What it includes.** Steps: collect, divide, enrich, create vectors, write, check, make available. Checks after building: number of documents and passages compared with the source, share per topic, random questions with known pages, rights. A comparison with the previous version: which documents are missing, and which are new? A difference of more than 5% requires an explanation. The new index is only named in a bundle after the check. For daily content, a small set of questions runs after each update. The costs of a complete rebuild are known.

**Why it is needed.** An index is treated as data, and data is “loaded”. Nobody would replace a program at night with a version that has not been counted, tested or numbered. The effect on answers is the same. <a href="ch21-observability-and-production-evaluation.md#sec-observability-production">Chapter 21</a> describes what happens if a third of the passages are missing after a rebuild and the process reports success.

<a id="sec_20_3_5"></a>

### 20.3.5 Changes From Outside

**Definition.** An external change is a new version of a model, a service or a source that the enterprise did not initiate.

**Purpose.** It is given an entrance into the same path.

**What it includes.** A calendar with the end dates of all models used. A person who reads the notices. Automatic evaluation of each new version as soon as it is available, without the intention to use it. Hourly fixed questions for unannounced changes (<a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">Chapter 19</a>). Protection from the supplier’s automatic updates, as some platforms replace a version if this is not expressly prevented. Contracts with tool teams: announcement, a transition period, contract tests. The external change receives a bundle number like any other.

**Why it is needed.** Hyungjin Lukas Kim examined 3,933 changes in public projects that concerned retired models. By Kim’s weighted estimate, about 82% were made only after the model had been switched off. The median was 39 days later. In 94% of the changes, source code had to be edited, since the name of the model was written there. The end dates had been published. They had simply not reached any place at which somebody was planning work.

**Example.** The pipeline for the copilot had nine stations and took 26 hours, most of them waiting for a person. The team measured for a month where changes were stopped. Of 44, the format check stopped 9, the fast cases 7 and the complete evaluation 5. The approval by the committee stopped none. The committee was asked what it would need to be able to say no. Its answer was honest: more time and fewer cases. It now sees only new models, new tools and new groups of users, about two a month. In the second quarter, it rejected its first release. The new tool for goodwill credits had no daily limit.

> [!WARNING]
>
> ### Common Pitfall
>
> Evaluation of the parts in place of the bundle. The new instruction was tested with the old index, and the new index with the old instruction. Both passed. Together, they have never been tested, and together they go into production. The last gate always takes the bundle that will run.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how releases are timed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each change alone, as soon as ready | Fast evaluation, good traces | Causes are clear; many small releases |
> | Collected, for example every week | Evaluation is expensive | Less effort; the cause of a decline is unclear |
> | Fixed dates with a freeze | Seasonal business, regulated use | Calm in critical weeks; large jumps afterwards |

<a id="sec-staged-release"></a>

## 20.4 Shadow, Canary and Staged Release

No evaluation knows everything that users will ask. The introduction in steps is therefore the last test. This section explains how it yields a valid result. <a href="#fig-20-4">Figure 20.4</a> shows the steps from the shadow to all users, with each step compared against the old bundle and the old bundle in the week before.



<a id="fig-20-4"></a>

![From the shadow to all users, with a decision between the steps](../../assets/diagrams/rendered/ch20-stages.png)

*Figure 20.4: From the shadow to all users, with a decision between the steps*



<a id="sec_20_4_1"></a>

### 20.4.1 Running in the Shadow

**Definition.** Shadow operation lets the new version process real requests without anyone seeing its results.

**Purpose.** It tests with reality and without risk.

**What it includes.** Copies of real requests for a few days, for example 10%. Tools with an effect are not executed but recorded: what would the version have done? Comparison of the two results by code and judge, with people for the differences. Measurement of time, costs and errors. The limits of the method: a conversation develops differently after another answer. Only the first turn, or the next turn with the real history, can be compared. The copies are subject to the same protection as the originals, and the users have been informed about the purpose. Costs are doubled for the share.

**Why it is needed.** The reference cases were collected last spring. The questions of today concern a recall that did not exist then. In the shadow, the new version meets them, and its error remains without consequences. In most teams, the first shadow run finds something unexpected about costs and not about quality. In one case, the new version needed twice as many steps for questions in capital letters.

<a id="sec_20_4_2"></a>

### 20.4.2 A Fixed Group

**Definition.** A canary release gives the new version to a small, fixed group of users before all the others.

**Purpose.** It limits the damage and provides a comparison.

**What it includes.** Assignment by customer, store or case and never by single request. The same person stays with the same version, also tomorrow and in another channel. A calculation shows why. If 5% of the requests are distributed at random, 26% of all conversations with six turns meet both versions. The group is composed by chance from all relevant segments, or deliberately, for example six stores. The number of the version is in the trace. Employees see which version they have. The whole bundle is assigned and not only the instruction.

**Why it is needed.** Distribution by request comes from the world of web pages, in which each call stands for itself. A conversation has a memory. If the third answer comes from another version, it contradicts the second. The customer notices this, and the measurement does not. Quality falls, and it cannot be said for which version.

<a id="sec_20_4_3"></a>

### 20.4.3 How Large and How Long

**Definition.** Canary sizing determines how many cases are needed in order to recognize a decline of a certain size.

**Purpose.** It protects against a decision based on chance.

**What it includes.** The table, calculated for a normal share of 90% good answers. The assumption is the usual certainty: a real decline is discovered in 80% of cases, and a false alarm occurs in 5%. The last column shows the duration for a group that produces 75 assessed conversations a day. Serious errors need no statistics, and a single one is enough to stop. A whole week is the minimum if the days differ. Time and costs are recognized faster than quality.

<a id="tbl-20-4"></a>



Table 20.4: Size and duration of a comparison in operation

| Decline to be recognized | Conversations needed in each group | Duration at 75 a day |
|:---|---:|---:|
| 10 points (90 to 80%) | about 200 | 3 days |
| 5 points (90 to 85%) | about 690 | 10 days |
| 2 points (90 to 88%) | about 3,840 | 52 days |



**Why it is needed.** After one afternoon, 20 conversations have been assessed, and 19 are good. The new version is released for everyone. With a real quality of 80%, there would still have been a chance of 7% for such a result. Teams that release weekly will meet it sooner or later. Whoever cannot wait 52 days for two points should not claim to have checked them.

<a id="sec_20_4_4"></a>

### 20.4.4 Comparing Correctly

**Definition.** A valid comparison sets the new version against the old one at the same time, and the old one against its own past.

**Purpose.** It separates the effect of the release from everything else.

**What it includes.** Simultaneous comparison with comparable groups, as days of the week and campaigns affect both. A control group of the same size and composition. A third value: the old version last week. If the old one falls while the new one runs, the introduction itself may have damaged it. Possible paths are a shared index, a common quota or a cache. Several measures: quality, repeated contact, costs, time, complaints. The criteria are written down before the start. Evaluation by segment. A person reads 30 conversations from each group.

**Why it is needed.** “Better than the old one” can have two reasons, and only one of them is good. Shared parts connect the two groups invisibly. The new version consumes the quota, and the old one becomes slow. The new version fills the memory, and the old one reads it. The comparison with the past costs nothing, since the number is already there. It is simply seldom looked at.

<a id="sec_20_4_5"></a>

### 20.4.5 Steps to Everyone

**Definition.** A staged rollout increases the share of the new version according to a plan, with a decision before each increase.

**Purpose.** It finds problems that only appear with volume or in certain groups.

**What it includes.** For example 5, 25, 50 and 100%, with one to seven days each. Before each step: criteria fulfilled, quota sufficient, support informed. Automatic stop in the event of serious values, such as errors, costs per case or a safety rule. No steps on Fridays or before holidays. For systems by country or store, geography offers itself as a sequence, starting with the most patient and not with the largest. [Section 21.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-feature-flags) explains the technical means. The old version is maintained until the end of the last step and a period beyond it.

**Why it is needed.** At 5%, everything was good. At 50%, the quota of the vector service was reached. Search returned nothing for one in nine questions, and the model answered from its general knowledge. It is a typical failure of the second half. The steps are not there for the timid. Each of them answers a question that the previous one could not answer.

**Example.** The new version of the copilot for customer service was introduced by team. Team 4 in Eastbridge began and was enthusiastic: the time per call fell by 40 seconds. For the control group, it remained unchanged. The project leader wanted to go to 100%. A statistician in the planning department asked which calls team 4 receives. It was the team for delivery status, with the shortest and simplest calls of all. The second group was chosen by chance from all teams. The saving was 11 seconds, and for complaints, the calls became longer. The version was introduced for delivery status and revised for complaints. The statistician has since been invited to every release, and he always asks the same question.

> [!WARNING]
>
> ### Common Pitfall
>
> The canary that nobody looks at. The group receives the new version on Monday, and on Wednesday it goes to all because “nothing has been heard”. Users seldom complain about mediocre answers. Without an evaluation of the group, the step was a delay and not a test. Name the person who reads the result, and the hour.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a new version is introduced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shadow, then steps | New model, agents with an effect | Safest; two to four weeks |
> | Steps only | Changed instruction or index | Fast learning; some users carry the risk |
> | All at once after the evaluation | Small correction, low risk | Immediate; relies on the cases alone |

*Developed as a case:* [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html).

<a id="sec-rollback"></a>

## 20.5 Rollback

The most important function of a release is its reversal. This section describes what is needed so that going back takes minutes and is complete. <a href="#fig-20-5">Figure 20.5</a> shows that the previous bundle returns in under five minutes, while finding and correcting what the bad version left behind takes much longer.



<a id="fig-20-5"></a>

![Going back is simple for the version and laborious for its traces](../../assets/diagrams/rendered/ch20-rollback.png)

*Figure 20.5: Going back is simple for the version and laborious for its traces*



<a id="sec_20_5_1"></a>

### 20.5.1 Returning to the Bundle Before

**Definition.** A rollback replaces the current release bundle by the previous one, with all of its parts.

**Purpose.** It ends the damage before the cause has been found.

**What it includes.** One command or one switch, with the number of the bundle. All parts together, including the index and the thresholds. The previous version is still running or can be started within minutes. Its model is still available, and its quota has not been reassigned. Every person on call may do it, without a further approval. An entry is created automatically: who, when, which number. Afterwards, the fixed questions run in order to confirm the old state. The time from the decision to the effect is measured in the exercise. The target is under five minutes.

**Why it is needed.** In the first hour of an incident, there are two camps. One wants to find the error, and the other wants to go back. The first one usually wins, as the cause seems to be close. Two hours later, it is still close. If going back is simple and permitted, it becomes the first reaction. The error can be examined in the shadow, with coffee.

<a id="sec_20_5_2"></a>

### 20.5.2 What Cannot Be Taken Back

**Definition.** Irreversible effects are the consequences of a version that remain after its withdrawal.

**Purpose.** Knowing them decides how cautiously the introduction must take place.

**What it includes.** Actions: refunds, orders, letters. Statements to customers on which they rely. Entries in the memory, written by the new version in a new form. Caches with its answers. Data that other systems have taken over. For each of them, a means: correct, delete, inform or accept. Everything the version has written carries its number, so that it can be found. New forms of the state must also be readable by the old version. [Section 15.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch15-deployment-and-operations.md#sec_15_2) explains how changes of data are divided into compatible steps.

**Why it is needed.** The switch was turned back after 20 minutes, and everyone is relieved. In the memory of 3,000 customers, there are now entries that the old version does not understand. It ignores them, or it stumbles over them. The incident is over, and its consequences begin. A search for the bundle number finds the 3,000. Without a number, one would only know that there are some.

<a id="sec_20_5_3"></a>

### 20.5.3 Conversations in Progress

**Definition.** In-flight handling determines which version continues the tasks that were running at the moment of a change.

**Purpose.** It avoids contradictions in the middle of a case.

**What it includes.** The simplest rule: a conversation ends with the version with which it began. For short ones, this is fulfilled within minutes. Long tasks of agents need a rule per case: finish, restart or hand over. If the version is dangerous, everything stops, including running tasks. The stored state contains the number of the bundle and has a neutral format (<a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">Chapter 19</a>). Requests for approval that are waiting for a person are withdrawn if the version that proposed them has been withdrawn.

**Why it is needed.** A supplier task began on Monday with version 11, waits for a reply and is continued on Thursday by version 12. Version 12 has a new tool and a different order of steps. It finds a state that would never have arisen under its own rules. The result is unpredictable, and in the tests this case does not occur, as each test begins and ends with one version.

<a id="sec_20_5_4"></a>

### 20.5.4 Switches for Parts

**Definition.** A feature switch turns a single function off without changing the version.

**Purpose.** It offers a smaller intervention than going back.

**What it includes.** Switches for topics, tools, languages, memory and groups of users. A description of what users see then. Switches that act in the direction of safety may be used by many people, and those in the other direction only through a release. A list of all switches with owners and dates. Regular tidying, since each forgotten switch doubles the number of states. A test in which each switch is turned off once. The states are part of the trace.

**Why it is needed.** The new version is better in eleven topics and dangerous in the twelfth. Going back would lose eleven improvements. A switch removes the twelfth, and the users receive the page from the manual instead. This is the most frequent reaction to incidents at the retailer. In the last year, topics were switched off nine times, and the version was taken back twice.

<a id="sec_20_5_5"></a>

### 20.5.5 Practising the Return

**Definition.** A rollback drill carries out the return in production at a harmless time.

**Purpose.** It proves that the previous version still works.

**What it includes.** Once a month, or as part of every tenth release. Going back, ten minutes of operation, going forward again. Measurement of the time. A check of whether caches, state and quota join in. Execution by different people, including those who are on call for the first time. Notes on each hurdle. In addition, a drill for the day on which the previous version is not available either, because its model has been switched off. Then only the mode without a model remains.

**Why it is needed.** The rollback is the only function that is used only in a bad moment. It is therefore the least tested one. Typical discoveries in the first drill are a deleted index, expired credentials and a colleague who alone knew the command. Each of these would have cost an hour at the wrong moment. In the drill, each costs a line on a list.

**Example.** After a new version of the assistant for product questions, the share of answers with a wrong unit rose. The person on call went back within three minutes, exactly as practised. The errors continued. For half an hour, the team doubted its diagnosis. Then somebody thought of the cache. The answers of the new version had been stored for 24 hours and were still being delivered, now by the old one. After the cache had been emptied, all was well. The key of the cache has since contained the number of the bundle. Going back means that the old answers are found again and the new ones are not. This one field replaced a page in the operating manual.

> [!WARNING]
>
> ### Common Pitfall
>
> Repairing forwards under pressure. “It is only one word, that is quicker than going back”, somebody says. The word is changed without evaluation, it has a side effect, and a second word follows. After three corrections, the state is one that nobody has ever tested. First back, then repair.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how long the previous version is kept ready.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Running in parallel for some days | Critical systems | Return in seconds; double costs for a short time |
> | Stored, can be started in minutes | Regular case | Cheap; must be practised |
> | Rebuilt from the repository | Low importance | No costs; hours, and dependencies may be missing |

<a id="sec-releasing-assistant-version"></a>

## 20.6 Worked Example — Releasing a New Assistant Version

**Context and constraints.** The customer assistant of the retailer was to receive version 5. It had 45,000 conversations a month in nine countries. Two parts were new. The search divided the texts into smaller passages. The country was no longer in the first line of the text but in a field of its own. The instruction had been adapted: it used the field. In the evaluation, version 5 achieved 93% compared with 91% for version 4. The introduction was to take two weeks, without an interruption for customers.

**Alternatives considered.** Three ways of introduction were discussed.

<a id="tbl-20-5"></a>



Table 20.5: Ways of introducing a new assistant version compared

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| All at once at night | Simple, no parallel operation | Rejected: nine countries, no comparison |
| One country first | Clear separation | Rejected: smallest country has 40 conversations a day |
| 5% of requests, then 25, 50, 100% | Fast, with comparison | Chosen, and later corrected |



**Outcome.** The gateway had a ready function for distributing requests by share. The team set 5% for version 5. The new index was built at night, and in the morning, the name “customer-knowledge” was moved to it. The dashboard showed both versions side by side. After two days, the numbers were clear. Version 5 reached 91% and version 4 only 82%. The team was pleased and went to 25% a day earlier than planned. <a href="#fig-20-6">Figure 20.6</a> shows the gateway sending a fixed 5% of customers to the new bundle, and the stop rule if the old bundle deviates from its value in the week before by more than three points.



<a id="fig-20-6"></a>

![The release path after the correction: one bundle, one group, two comparisons](../../assets/diagrams/rendered/ch20-retailer-release.png)

*Figure 20.6: The release path after the correction: one bundle, one group, two comparisons*



**Costs and measures.** The preparation cost 23 days of work, of which the new index took 14. The parallel operation cost 180 euros. On the third day, a voucher was ordered for the team’s dinner.

**Failure scenario.** On the fifth day, an employee in the customer service of one of the smaller countries wrote a message. Several customers had been told that they had 60 days for a return. In their country, it is 30. The assistant itself had said so. The team tested version 5 and received the right answer each time. “Cannot be reproduced”, was the first reply. The employee sent three screenshots.

The explanation was in the name of the index. It had been moved for everyone and not only for the 5%. Version 4 therefore ran with the new index. Its instruction said: “Check the country in the first line of the passage.” This line no longer existed. Without a country, version 4 took the first passage that fitted, and this was usually the rule of the home market. Three of the nine countries have other periods. In five days, 460 conversations had received a wrong period.

The comparison had not been a sign of success but the symptom. Version 5 had not become better than expected: 91% was slightly less than in the evaluation. Version 4 had fallen from 91 to 82%. This number had been on the screen for four days, printed in green, since it was the lower one of the two. Nobody had compared it with the week before.

The distribution by request had made the matter worse. A conversation of six turns met both versions in one case out of four. Some customers were given 60 days in the second answer and 30 in the fifth. For this reason, the assessment of the conversations was also unusable for version 5: a part of its conversations contained answers from version 4.

The team went back to version 4 with the old index. This took 50 minutes, since the old index had been removed from the fast storage. Then the release path was changed. There is now a bundle with one number, and no part is addressed by a moving name. Customers are assigned to a version by an identifier, for the whole period of the introduction. The dashboard has a third column: the old version in the week before. If it deviates by more than three points, the introduction stops. The previous index stays in the fast storage for 30 days. The test before the introduction now includes the old version in the new surroundings.

Of the 460 customers, 170 had sent back their goods after the end of the period. The returns were accepted, which cost 9,400 euros. The other customers received a message. The second introduction took 16 days, and at the end version 5 had 92% and version 4 had 91%. This is a modest difference of one point. It is a true one. The employee who had sent the screenshots was invited to the dinner.

> [!NOTE]
>
> ### Review Checklist — Deployment and Release Architecture
>
> - □ The evaluation environment has the same model, index and settings as production.
> - □ No environment for tests possesses credentials for real tools.
> - □ Each release has one number for model, instruction, index, tools and settings.
> - □ No part is addressed by a name that can move.
> - □ The number of the bundle is in each trace, cache key and written record.
> - □ Users and not requests are assigned to a version.
> - □ The size and duration of the canary fit the decline that is to be recognized.
> - □ The old version is compared with its own past during the introduction.
> - □ Going back takes less than five minutes and has been practised this quarter.
> - □ Changes by providers pass through the same gates as one’s own.

*Developed as a case:* [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html).

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- Instructions, indexes and settings are production code and take the same path.
- Only the combination that was tested together may run together.
- A fast pipeline prevents more bypassing than any rule.
- Conversations and cases belong to one version from beginning to end.
- The size of a canary follows from the decline that must not be overlooked.
- A better value than the old version is only good if the old one has not fallen.
- First go back, then look for the cause.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  Which differences between environments make a test easier than reality (<a href="#sec-environments">Section 20.1</a>)?
2.  Which parts belong in a release bundle, and which one is usually forgotten (<a href="#sec-versioning">Section 20.2</a>)?
3.  How does a gate take chance into account without becoming harmless (<a href="#sec-pipelines-promotion">Section 20.3</a>)?
4.  Why is distribution by request unsuitable for conversations (<a href="#sec-staged-release">Section 20.4</a>)?
5.  Which number would have revealed the damage on the first day (<a href="#sec-releasing-assistant-version">Section 20.6</a>)?

<a id="sec_20_8"></a>

## 20.8 Further Reading

<!-- library:further-reading ch20 -->

- Huyen, C. *Designing Machine Learning Systems*. O’Reilly Media, 2022.
- Bass, L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*. Addison-Wesley, 2025.
- Breck, E. et al. “The ML Test Score: A Rubric for ML Production Readiness and Technical Debt Reduction”. *IEEE International Conference on Big Data*, 2017.
- Kreuzberger, D., Kühl, N. and Hirschl, S. “Machine Learning Operations (MLOps): Overview, Definition, and Architecture”. *IEEE Access*, 2023.
- Shankar, S. et al. “Operationalizing Machine Learning: An Interview Study”. 2022.
- Kim, H. L. “When the Model Retires: An Empirical Study of LLM Migration in Open-Source Applications”. arXiv 2609.31288, 2026.
- ISO/IEC 5338:2023. *Information technology — Artificial intelligence — AI system life cycle processes*.
- ETSI EN 304 223 V2.1.1. *Securing Artificial Intelligence (SAI); Baseline Cyber Security Requirements for AI Models and Systems*. 2025.
- Google Cloud. *Well-Architected Framework: AI and ML Perspective*. Google Cloud documentation.

<!-- /library -->

- Section 20.2 in the data trilogy: *Data Engineering Handbook*, [Section 22.3, Re-Indexing and Embedding Model Changes](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch22-working-with-vector-and-search-stores.md#sec-reindexing-model-changes).

---

← [19. Reliability and Resilience](ch19-reliability-and-resilience.md) · [Contents](../../README.md) · [21. Observability and Production Evaluation](ch21-observability-and-production-evaluation.md) →
