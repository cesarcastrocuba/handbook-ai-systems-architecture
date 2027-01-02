← [22. System Governance and Evidence](ch22-system-governance-and-evidence.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-evolving-ai-systems"></a>

# 23. Evolving AI Systems

An AI system is never finished, and it is not even allowed to stand still. Its model will be switched off in a year, its documents change every week, and its users have learned to ask other questions. Every architecture decision in this book was made for a certain moment. This last chapter deals with the time afterwards. It describes how a model is replaced and which debts accumulate in AI systems. It shows how improvement becomes a routine and how a system ends with dignity. A look at the directions of development asks what of them concerns a design made today. In the closing case, a model is replaced on time, on budget and with the same average quality. For one customer in eight, it was a different story.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The provider has announced the end of a model that is in use.
> - Each change to the system takes longer than the one before.
> - The backlog is full, and nobody knows which improvement would help the most.
> - A system is hardly used any more and is still running.
> - Management asks whether the next generation of models makes the present system obsolete.

> [!TIP]
>
> ### Key Takeaway
>
> Plan the replacement of every part on the day it is introduced. Your evaluation cases, your sources and your tool contracts will survive several models, so invest there. When you compare versions, look at the cases that were lost and not at the average.

<a id="sec-replacing-model"></a>

## 23.1 Replacing a Model

No part of an AI system has a shorter life than the model. This section turns its replacement from a project into a procedure.

At enterprise level, the *Enterprise AI Governance Handbook* covers the multi-provider strategy and what is portable between providers in [Section 16.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-multi-provider-portability). It also covers the calendar of model and platform change and the renewal procedure in [Section 23.3 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-model-platform-change). At software level, the *AI Software Engineering Handbook* covers localizing what depends on the model and the course of a model change in [Section 9.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.md#sec-modifiability-model-change). <a href="#fig-23-1">Figure 23.1</a> shows a replacement starting 180 days before the end date, comparing models in pairs by segment, and ending with a clean-up of old habits.



<a id="fig-23-1"></a>

![A replacement begins with the calendar and ends with the removal of old habits](../../assets/diagrams/rendered/ch23-replacement.png)

*Figure 23.1: A replacement begins with the calendar and ends with the removal of old habits*



<a id="sec_23_1_1"></a>

### 23.1.1 Knowing the End Date

**Definition.** Model lifecycle tracking records for each model in use its end date, its successor and the systems affected.

**Purpose.** It turns a surprise into an appointment.

**What it includes.** The list of parts from <a href="ch22-system-governance-and-evidence.md#sec-system-governance-evidence">Chapter 22</a> with an end date per entry. Notice periods differ greatly: from about 60 days for some direct offers to a year or more on some cloud platforms. The period in one’s own contract is decisive. A warning at 180, 90 and 30 days, to the owner of the system and not to a general mailbox. A check in the pipeline that rejects models whose end is near. Three dates are noted: the announcement, the end, and one’s own date by which the change has to be complete. The names of the models are in the bundle and not in the code.

**Why it is needed.** The study by Hyungjin Lukas Kim, mentioned in <a href="ch20-deployment-and-release-architecture.md#sec-deployment-release">Chapter 20</a>, found a clear relationship. The longer the notice, the fewer changes were made only after the end. It also describes silent failures. Error handling converted the message “model does not exist” into a friendly apology, and for weeks nobody noticed that the function was gone. A date in a calendar costs nothing. It only needs somebody who reads the calendar.

<a id="sec_23_1_2"></a>

### 23.1.2 Finding a Successor

**Definition.** Candidate selection chooses two or three possible successors and examines them with one’s own cases.

**Purpose.** It avoids adopting the provider’s suggestion without examination and testing everything.

**What it includes.** Candidates: the successor recommended by the provider, a smaller model and one from another provider. A first run with the existing instruction, without adaptation. It shows the distance. Examination of all properties that matter: quality by segment, format, tools, times, costs per case, languages, refusals. The smaller model is always included, since abilities move downwards. What only the largest one could do two years ago is often done today by one for a tenth of the price. Models that have been tested continuously (<a href="ch20-deployment-and-release-architecture.md#sec-deployment-release">Chapter 20</a>) save this step.

**Why it is needed.** Most teams take the successor with the similar name. In a comparison for the call summaries, the obvious successor was in third place. The smallest candidate was better, because it wrote more briefly, and it cost an eighth. Nobody would have tested it if the rule had not required it.

<a id="sec_23_1_3"></a>

### 23.1.3 Adapting the Instruction

**Definition.** Prompt migration is the revision of instructions, examples and limits for a new model.

**Purpose.** It lets the new model show what it can do and removes crutches for the old one.

**What it includes.** The order: first run unchanged, then remove, then add. Many sentences in the instruction repaired a weakness of the old model. With the new one, they are superfluous or harmful. Each such sentence is removed on a trial basis, and its test case shows whether it is still needed. Then the lost cases are examined in groups, and rules or examples are added. Settings are chosen anew: length, depth of thought, limit for tokens. The guardrails and the judge are examined as well. A judge that was calibrated for one style may prefer it.

**Why it is needed.** “Answer in JSON only. Do not write anything before it. Really nothing.” This was necessary three models ago. Today it leads to the new model omitting a warning that would have been important. Instructions are like old houses, in which each generation has added something. Moving is the best occasion to clear out.

<a id="sec_23_1_4"></a>

### 23.1.4 Comparing Cases in Pairs

**Definition.** Paired comparison sets the results of the old and the new model for the same cases side by side and counts wins and losses.

**Purpose.** It shows what an average hides.

**What it includes.** Four numbers: both good, both bad, won, lost. The losses are read completely, as they are the price of the change. They are classified by segment, topic and severity. A segment needs enough cases, at least 40, for a statement to be possible. For each segment, a limit for the permitted loss. The table shows two changes with the same average and a different meaning. The decision on accepted losses is made by the owner of the business and not by the development team.

<a id="tbl-23-1"></a>



Table 23.1: Two changes compared case by case

| 500 cases             | Change A | Change B |
|:----------------------|---------:|---------:|
| Both good             |      455 |      435 |
| Won                   |       10 |       30 |
| Lost                  |       10 |       30 |
| Both bad              |       25 |        5 |
| Good before and after |      93% |      93% |



**Why it is needed.** Both changes have “no difference in quality”. In change A, users notice nothing. In change B, about one in seventeen receives an answer that is worse than yesterday, and just as many a better one. Those who win do not write. Those who lose call. The average is the correct answer to a question nobody has asked.

<a id="sec_23_1_5"></a>

### 23.1.5 Introducing and Cleaning Up

**Definition.** Model cutover is the introduction of the new model in steps, followed by the removal of everything that belonged to the old one.

**Purpose.** It completes the change and does not leave two worlds.

**What it includes.** Shadow and steps as in <a href="ch20-deployment-and-release-architecture.md#sec-deployment-release">Chapter 20</a>. The old model remains available as a way back, as long as its provider permits. The change is therefore completed at least 30 days before the end. Then the clean-up: old instruction, adapters, thresholds, comments, entries in the register, quotas, contracts. The mode for an outage is examined again, since the second model may now be the older one. A short note with effort, surprises and new test cases. The number of days is compared with the last change. It should fall.

**Why it is needed.** The last 5% of traffic remained on the old model, because one application had a special case. On the day of its end, this application failed. It was the one for the accessible version of the website. Unfinished changes collect the difficult cases, and difficult cases have people behind them.

**Example.** The retailer has recorded the effort for every model change of the store assistant. The first took 64 days, because there were no cases and nobody knew all of the places at which the model was named. The second took 38 days and the third 17. In between, no better model had appeared. The suite had grown from 240 to 620 cases, and the names of the models had moved from 23 places to one. For the fourth change, the team planned 15 days and needed 22. The new model processed tables differently, and the 610 records on food safety had to be examined again. The product owner now reports the number of days per change to the management every year. She says it is the most honest measure of the architecture.

> [!WARNING]
>
> ### Common Pitfall
>
> Using the replacement for improvements. The new model also brings a new search, a new interface and three wishes from the business department. If something becomes worse, nobody knows which of them it was. First change the model with the same behaviour. Then improve, in a separate release.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose when a model is replaced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | As soon as a better one has been tested | Fast evaluation, active development | Always modern; more frequent work |
> | Once a year at a fixed time | Many systems, limited capacity | Can be planned; some benefits come late |
> | Only before the end date | Stable, less important use | Least work; pressure of time and larger jumps |

*Developed as a case:* [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html).

<a id="sec-ai-technical-debt"></a>

## 23.2 Technical Debt in AI Systems

Debt arises where something was solved quickly today and has to be paid for later. This section shows its forms in AI systems, where it often does not lie in the code.

At enterprise level, the *Enterprise AI Governance Handbook* covers exceptions, waivers and AI debt in [Section 20.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch20-architecture-governance-for-ai.md#sec-ai-exceptions-debt). At software level, the *AI Software Engineering Handbook* covers duplication, dead code and debt from generated code in [Section 17.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-duplication-dead-code). <a href="#fig-23-2">Figure 23.2</a> shows the five places where debt collects around the model, how it slows every change, and the fifth of capacity reserved to pay it down.



<a id="fig-23-2"></a>

![Debt collects around the model, in places without an owner](../../assets/diagrams/rendered/ch23-debt.png)

*Figure 23.2: Debt collects around the model, in places without an owner*



<a id="sec_23_2_1"></a>

### 23.2.1 Where It Accumulates

**Definition.** AI technical debt is the future additional effort that arises from hidden dependencies, provisional solutions and missing care in AI systems.

**Purpose.** Naming it makes it possible to decide about it.

**What it includes.** D. Sculley and others showed in 2015 that the learning part is only a small box in a large system. The debts lie around it: data dependencies, undeclared consumers, configuration, feedback loops. With language models, others have been added, as shown in the table. Typical of all of them is that no tool for code quality displays them. The interest is paid as slowness. Each change needs more tests, more people and more courage.

<a id="tbl-23-2"></a>



Table 23.2: Forms of accumulated debt in AI systems and how to reduce them

| Form | How it shows | How it is reduced |
|:---|:---|:---|
| Grown instruction | Nobody dares to delete anything | Test case for each rule, yearly clearing |
| Hidden consumers | A change breaks unknown reports | Register of recipients, contracts |
| Glue between frameworks | Three versions of the same adapter | One building block |
| Outdated cases | High marks, dissatisfied users | New cases from operation, removal of old ones |
| Forgotten variants | Switches and experiments without an end | Expiry dates |



**Why it is needed.** A team was asked why a small change to the text took nine days. The answer listed no single reason but seven small ones. Nobody had made a bad decision. There had only never been a day on which anything was cleared away.

<a id="sec_23_2_2"></a>

### 23.2.2 Feedback Loops

**Definition.** A feedback loop exists if the results of a system influence the data with which it is later operated, tested or trained.

**Purpose.** It warns of errors that confirm themselves.

**What it includes.** Direct loops: the forecast determines the order, and the order determines what can be sold. Indirect ones: texts written by the assistant enter the manual and are later quoted by it as a source. Between systems: one agent changes prices, and another one reacts to them. Means: mark what was generated, keep an untouched control group, include random variations, prefer sources with a human author. The list of effects in the specification of an agent (<a href="ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a>) helps to find loops before they close.

**Why it is needed.** The assistant once wrote an unclear answer about warranty. An employee copied it into an internal page, because it was well formulated. The page was indexed. From then on, the assistant had a source for its error. After half a year, it was “generally known”. Loops turn an error into knowledge, and no single step in this was unreasonable.

<a id="sec_23_2_3"></a>

### 23.2.3 Making Debt Visible

**Definition.** A debt register lists the known debts with their consequences, their interest and the occasion on which they are paid.

**Purpose.** It allows deliberate debts and prevents forgotten ones.

**What it includes.** At most 20 entries for each system. For each one: what, why accepted, what it costs per month or release, when it becomes dangerous. Measures that show the total: days per model change, time from proposal to release, share of failed releases, number of rules without a test. A look at it in each quarterly plan. New debts are permitted if they are entered. An entry without interest is deleted. [Section 18.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_3) describes how such work gets a place in the roadmap.

**Why it is needed.** “We have technical debt” has no effect in a budget meeting. “Each release costs four additional days, because 90 rules have no tests” has one. The register translates a feeling of the developers into a price. Surprisingly often, somebody then asks why it was not paid off long ago.

<a id="sec_23_2_4"></a>

### 23.2.4 Paying in Passing

**Definition.** Continuous repayment reduces debt in small amounts as a fixed part of the normal work.

**Purpose.** It makes the great renovation unnecessary.

**What it includes.** A fixed share of capacity, for example a fifth. Rules for occasions: whoever changes an instruction removes one superfluous rule. Whoever changes a tool deletes the oldest version. Automatic expiry for experiments, switches and keys. One day per quarter for clearing up, with a list. A renewal of the oldest part each year. Large repayments are combined with a model change, since everything has to be tested then in any case. Success is measured by the time for the next change.

**Why it is needed.** The great renovation is planned each autumn and postponed each spring. It competes with visible functions and always loses. Small amounts do not compete, because nobody asks about them. After a year, a fifth of the capacity is more than any renovation that was ever approved.

<a id="sec_23_2_5"></a>

### 23.2.5 Replacing the System

**Definition.** System replacement means building a system anew in parts, if repair costs more than new construction.

**Purpose.** It recognizes the point at which repayment is no longer worthwhile.

**What it includes.** Signs: the pattern no longer fits the task, the platform is ending, or nobody understands the whole. What is kept: evaluation cases, sources, tool contracts, records, experience from incidents. What is thrown away: instruction, framework, glue. The replacement takes place step by step, topic by topic, behind the same access. The old and the new system run through the same cases. [Section 18.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_1) describes the strategies for this. In AI systems, the change is easier than usual, because the expected behaviour exists as a collection of cases.

**Why it is needed.** The first generation of assistants was built with chains of steps that compensated for the weaknesses of its models. Today’s models need three of the eleven steps. The other eight cause delay, costs and errors. Nobody removes them, because each one was once the solution to a problem. Whoever has the cases can start again in four weeks. Whoever does not have them has to keep the building.

**Example.** The instruction of the copilot had grown to 3,100 words. The team wanted to know what each part contributed. For two nights, the pipeline removed one of the 64 rules at a time and ran the fast cases. For 38 rules, nothing changed. For five, the result became better without them. For 21, at least one case failed. The 21 were kept, and the 38 were examined by a specialist, who kept four for reasons that no case covered. She wrote the missing cases on the same day. The instruction now has 1,200 words. Costs fell by a sixth, and the answers became 0.4 seconds faster. One of the removed rules had read: “Do not mention the Easter campaign.” Nobody remembered which Easter was meant.

> [!WARNING]
>
> ### Common Pitfall
>
> The framework as a permanent foundation. It was chosen because it had a function that the model lacked. The model has long had it, and the framework now prevents its use. Keep one’s own cases, tools and sources independent of the framework, so that it can go.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to deal with a debt that has been found.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pay now | Interest is high or danger increases | Function is delayed; later work is faster |
> | Pay at the next occasion | A model change is due anyway | Little extra effort; requires an entry |
> | Accept | The system will be retired soon | Sensible, if the end date is real |

<a id="sec-continuous-improvement"></a>

## 23.3 Continuous Improvement Loops

Operation supplies more ideas than any workshop. This section describes how observations become improvements that can be proved. <a href="#fig-23-3">Figure 23.3</a> shows the loop of observing, choosing, changing one thing and checking, and that it stops when little is gained.



<a id="fig-23-3"></a>

![One loop with four stations and one common measure](../../assets/diagrams/rendered/ch23-loop.png)

*Figure 23.3: One loop with four stations and one common measure*



<a id="sec_23_3_1"></a>

### 23.3.1 One Loop

**Definition.** An improvement loop is the regular sequence of observing, choosing, changing and checking, at a fixed rhythm.

**Purpose.** It replaces occasional large efforts with steady small progress.

**What it includes.** Observe: conspicuous cases, reports, costs (<a href="ch21-observability-and-production-evaluation.md#sec-observability-production">Chapter 21</a>). Choose: the one group of errors with the greatest effect. Change: one thing, with an expectation in numbers. Check: before the release with cases, afterwards in operation. A rhythm of one or two weeks. One page that shows the last ten rounds: expectation, result, lesson. Shreya Shankar and others found in their interviews that successful teams do exactly this. They work on the data and the cases again and again and seldom on the model.

**Why it is needed.** Without a rhythm, improvement follows the loudest voice. On Monday, it is the head of sales with a screenshot, and on Thursday a new model that somebody read about. At the end of the quarter, much has been done and nothing measured. One round in two weeks sounds slow. It makes 26 proven improvements a year.

<a id="sec_23_3_2"></a>

### 23.3.2 Choosing by Effect

**Definition.** Error analysis groups failures by cause and ranks them by frequency, severity and effort.

**Purpose.** It directs work to where it has the most effect.

**What it includes.** 100 failed cases, read and named by cause. A simple count. Usually, three groups cover more than half. For each group, an estimate: what would be gained if it were solved, and what does it cost? Then the smallest effective intervention is chosen, in the order of the table. The upper lines are cheaper and faster, and they are examined first. Training or changing a model stands at the end. The remaining cases are kept for the next round.

<a id="tbl-23-3"></a>



Table 23.3: Interventions by effort and what they help with

| Intervention | Typical effort | Helps with |
|:---|:---|:---|
| Correct or add a source | Hours | Missing and contradictory knowledge |
| Change the instruction or an example | Hours to days | Format, tone, frequent misunderstanding |
| Improve search or tool | Days to weeks | Right source exists and is not used |
| Change the process or the interface | Weeks | Wrong question, missing information |
| Other model or own training | Weeks to months | Ability is missing altogether |



**Why it is needed.** The team wanted a larger model. The count of 100 failures showed: 41 concerned outdated pages, 23 concerned questions without the article number, and nine concerned the ability of the model. The larger model would have improved nine cases at twice the price. Two editors and one additional field improved 64. Counting is unspectacular, and it regularly wins against intuition.

<a id="sec_23_3_3"></a>

### 23.3.3 Learning From Corrections

**Definition.** Correction learning uses the changes that people make to results as a systematic source for improvement.

**Purpose.** It makes daily work a teacher without additional effort.

**What it includes.** Storage of proposal and final version, with the reason if one is given. An analysis of recurring changes. Then a rule, an example or a source is derived, by a person. Direct automatic adoption is avoided, since corrections may be wrong or matters of taste. For a fine-tuned model, the corrections are the most valuable training material. They need the same care as other data: rights, balance, removal of personal details. Employees see what has become of their changes. Otherwise they stop correcting and accept.

**Why it is needed.** 40 employees change the same greeting every day in 300 drafts. That is 12,000 changes in 40 days, and each of them says the same thing. Nobody has reported it, because it only takes three seconds. The system could have learned it on the first day. People are astonishingly patient with machines, and the architecture must not rely on this.

<a id="sec_23_3_4"></a>

### 23.3.4 Experiments With Users

**Definition.** A controlled experiment compares two variants with randomly assigned users in order to measure the effect of a change on behaviour.

**Purpose.** It answers questions that no evaluation case can answer.

**What it includes.** Questions about effect: does the shorter answer lead to fewer repeated contacts? Do employees accept more with reasons displayed? Assignment by person or store (Chapter 20). A main measure, chosen in advance, and two that must not become worse. Sufficient duration, as novelty has an effect of its own in the first two weeks. No experiments with safety, rights or prices without examination. Those concerned are informed in the general notes. The result is also recorded if it was “no difference”.

**Why it is needed.** Experts agreed that the assistant should show its sources more prominently, for the sake of trust. In the experiment, the longer list of sources led to fewer people reading the answer completely, and errors rose. A single marked passage was best. None of the experts had proposed it. Opinions about users are hypotheses, including those of people with experience.

<a id="sec_23_3_5"></a>

### 23.3.5 Knowing When to Stop

**Definition.** A sufficiency criterion states the quality at which further improvement of a system is no longer worth its cost.

**Purpose.** It releases capacity for other systems.

**What it includes.** A curve of the last rounds: what did each one bring? A comparison of the next point with its cost (<a href="ch18-cost-architecture.md#sec-cost-architecture">Chapter 18</a>). A look at the remaining errors: are they harmless, or does one kind need a different solution, such as a person? If the criterion has been reached, the system goes into care: monitoring, corrections, model changes. The team moves on. The loop continues at a slower rhythm. A trigger brings the team back, for example a fall by two points or a new topic.

**Why it is needed.** The step from 80 to 90% took six weeks, and the one from 94 to 95% took three months. The team liked its system and could have continued forever. In the meantime, eleven departments were waiting for a first version. Excellent is a decision about where not to work, and it should be made by somebody who sees all of the systems.

**Example.** The team of the store assistant had carried out 22 rounds in a year. A look back compared the expectation with the result. In nine rounds, the improvement was as expected. In seven, there was none, and in two, it became worse and was withdrawn. The remaining four had produced more than all the others together. All of the four had concerned sources and none the instruction. The team changed its order: first the sources, always. It also noticed that its expectations were on average twice as high as the results. Since then, each proposal has been halved before it is compared with others. The product owner has adopted this factor for other departments as well, without telling them.

> [!WARNING]
>
> ### Common Pitfall
>
> Improving on the evaluation set until it is perfect. After 20 rounds with the same 300 cases, the system knows them, in the form of rules made to measure. Keep a part of the cases locked away, use it once a quarter, and replace what has been used up.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a system is looked after following the first year.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Own team, regular rounds | High benefit, open potential | Continuous progress; capacity is tied up |
> | Care by a common team | Sufficient quality, many systems | Efficient; knowledge of the business is lost |
> | Only corrections and model changes | Small benefit | Cheap; ages faster than expected |

<a id="sec-retiring-ai-system"></a>

## 23.4 Retiring an AI System

Systems are introduced with a celebration and forgotten in silence. This section describes an end that frees people, data and money.

At enterprise level, the *Enterprise AI Governance Handbook* covers stop signals and the retirement of uses in the portfolio in [Section 6.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stopping-retiring). <a href="#fig-23-4">Figure 23.4</a> shows retirement in order: find the users and hand over their work first, then withdraw rights, delete copies and keep the records for their period.



<a id="fig-23-4"></a>

![Retirement is a process with an order, and people come first](../../assets/diagrams/rendered/ch23-retirement.png)

*Figure 23.4: Retirement is a process with an order, and people come first*



<a id="sec_23_4_1"></a>

### 23.4.1 Reasons for the End

**Definition.** Retirement criteria are conditions, agreed in advance, under which a system is switched off.

**Purpose.** They make the decision possible before habit has taken it.

**What it includes.** Benefit below the cost for two quarters. Use below a limit. Another system does the same thing. A risk can no longer be accepted, or a rule prohibits the use. The model ends, and a replacement is not worthwhile. The owner has left, and nobody takes over. The criteria are in the business case from the beginning. Each system is examined against them once a year, with the question reversed: would we introduce it today? The *Enterprise AI Governance Handbook* deals with the decision in the portfolio in [Section 6.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.md#sec-stopping-retiring). Here, the subject is its execution.

**Why it is needed.** Nobody receives praise for switching something off. The system costs only 900 euros a month, and perhaps somebody still needs it. With this sentence, 40 systems survive. Together, they cost a team. The change of a model at the latest forces the question, since a system that nobody wants to adapt is a system that nobody needs.

<a id="sec_23_4_2"></a>

### 23.4.2 Finding Everyone Who Depends on It

**Definition.** Dependency discovery finds all users, systems and processes that rely on the results of a system.

**Purpose.** It prevents the switching off from becoming the last incident.

**What it includes.** The register of recipients, the trace of the last twelve months, the keys used. A look at rare users: the annual report, the inventory in January. A notice within the system. Planned pauses of an hour, a day and a week. Whoever reports then was missing from the list. For each dependency, an alternative and a date. Hidden dependencies are particularly frequent for AI systems, because people like to use good results for something else. A forecast of sales is used by cleaning services for their staff planning.

**Why it is needed.** On the list were three users. After switching off for an hour, five reported. After a week, there were nine, among them the fire protection officer. She had used the forecast of visitors for planning evacuation routes. She had never told anyone, and nobody had asked. The pause found her in a week in which it could still be switched on again.

<a id="sec_23_4_3"></a>

### 23.4.3 Handing Over the Work

**Definition.** Work transition organizes how the tasks of a retired system are carried out from then on.

**Purpose.** It protects the people who relied on the system.

**What it includes.** The destination: another system, a simplified process, people, or nobody, because the task was superfluous. Time for the changeover and training, as skills may have faded (<a href="ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a>). Handover of open cases, with a summary for each. Information to users and customers: what ends, when, what comes instead. A contact for the first weeks. A check after a month as to whether the work is really being done. For agents: withdrawal of the mandate, with an entry of who now has the task.

**Why it is needed.** The system for sorting complaints was switched off on a Friday. On Monday, 1,300 complaints were in a common mailbox. The department had previously had two people who could sort. One of them had retired, and the other one no longer knew the codes. A system can be switched off in a second, and an ability cannot be switched on in one.

<a id="sec_23_4_4"></a>

### 23.4.4 What Is Deleted and What Is Kept

**Definition.** Retirement disposition decides for each piece of data and each part whether it is deleted, kept or handed over.

**Purpose.** It fulfils duties and avoids legacies.

**What it includes.** The table. The order matters: first withdraw rights and keys, then stop, then delete. Derived data is not forgotten: vectors, caches, memory, copies in test environments, fine-tuned models at the provider. Confirmation of deletion from suppliers. Records remain for their period, together with a way of reading them. The page in the register remains as well, with the status “retired” and the reason. Costs are observed for two more months, as something always continues to run.

<a id="tbl-23-4"></a>



Table 23.4: What is deleted and what is kept when a system is retired

| Part | What happens | Reason |
|:---|:---|:---|
| Keys, rights, agent identity | Withdrawn immediately | An unused access is a danger |
| Index, vectors, caches, memory | Deleted | Copies of data without a purpose |
| Records and evidence file | Kept for the period, readable | Legal duty, later complaints |
| Evaluation cases | Handed over, without personal data | Value for the successor |
| Own model | Deleted or handed over, also at the provider | May contain training data |



**Why it is needed.** An assistant from the pilot phase was switched off. Its index with 12,000 customer emails remained in a test environment for two years, reachable with a key from the first week. Nothing had happened with it. It was found by chance, and nobody could explain what it was for. Retired systems have no owner, and therefore the clearing up has to be finished before they become one.

<a id="sec_23_4_5"></a>

### 23.4.5 Keeping the Experience

**Definition.** A closing review records what a system achieved, what it cost and what others can learn from it.

**Purpose.** It turns an end into an asset.

**What it includes.** Two pages: expectation and result, costs over the entire life, the three greatest surprises, what one would do differently. The test cases and sources that others can use. Decisions that proved right. A conversation with the users and not only with the developers. A place in the collection that is searched for each new project. Thanks to the people involved, also if the system failed. The number of retired systems is reported like the number of new ones.

**Why it is needed.** Three years later, somebody has the same idea. Without a trace, it begins again from zero, with the same hope and the same mistake in the second month. “We tried that once, it did not work”, says somebody who does not remember why. With two pages, the new team knows that it failed because of the photos from the warehouse. These are now better.

**Example.** The automatic tagging of product pictures was retired after four years. The new supplier of the shop software did it as well. The closing took five weeks. A pause of one day brought up two unknown users, among them the search for the visually impaired. Its descriptions were based on the tags. It received a new source before the switching off. The 9,000 assessed pictures went to the team for product texts, which saved two months with them. At the provider, there were four versions of the fine-tuned model and not one, as in the register. The closing review ended with a number: 212,000 euros of benefit for 131,000 euros of cost. The team ordered a cake with the four versions on it.

> [!WARNING]
>
> ### Common Pitfall
>
> Switching off by not looking after it. Nobody decides, nobody pays, and nobody maintains, but the system continues to answer. For its users, it is still an official statement of the enterprise. A system without an owner is switched off, or it receives one this week.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a system is brought to an end.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pauses of increasing length, then the end | Dependencies are unclear | Finds hidden users; takes weeks |
> | Fixed date with a successor | Known users, replacement ready | Clear; needs parallel operation |
> | Immediately | Prohibited or dangerous | Ends the risk; work has to be absorbed |

<a id="sec-emerging-directions-systems"></a>

## 23.5 Emerging Directions

The next years will change much of what this book describes. This section selects five directions and asks in each case what a design made today should do.

At enterprise level, the *Enterprise AI Governance Handbook* covers emerging directions for the enterprise and for regulation in [Section 23.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-ai-emerging-directions). At software level, the *AI Software Engineering Handbook* covers emerging directions in engineering with agents in [Section 23.5](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch23-adopting-and-evolving-the-practice.md#sec-emerging-directions). <a href="#fig-23-5">Figure 23.5</a> shows models, frameworks and protocols changing in months or a few years behind one boundary, while sources, cases, contracts and people keep their value.



<a id="fig-23-5"></a>

![What changes quickly is encapsulated, and what remains is cultivated](../../assets/diagrams/rendered/ch23-directions.png)

*Figure 23.5: What changes quickly is encapsulated, and what remains is cultivated*



<a id="sec_23_5_1"></a>

### 23.5.1 Longer Tasks

**Definition.** The time horizon of a model is the length of tasks it can complete with a certain reliability. It is measured by the working time of experts.

**Purpose.** It is a rough measure of how much can be delegated in one piece.

**What it includes.** The METR institute has been measuring this value since 2025. In November 2026, it estimated up to 27 hours for the leading public models, on a set of tasks that can be checked. The doubling took about 3.6 months, with a wide range of uncertainty. The institute itself stresses that the measurement is becoming more difficult and that judgement without clear feedback lags behind. For a design, three consequences follow. State and recovery (<a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">Chapter 19</a>) become normal and not the exception. Supervision shifts from the single step to the result and to limits. And the checking of results becomes the bottleneck.

**Why it is needed.** An agent works for 20 hours and delivers a result. Who examines it, and for how long? If the examination takes ten hours, little has been gained. Tasks whose results can be checked cheaply will profit first. Whoever builds good checks today is preparing for the next generation, whichever model it may be.

<a id="sec_23_5_2"></a>

### 23.5.2 Small Models Close to the Work

**Definition.** Compact models are models that run on ordinary servers, in stores or on devices and fulfil limited tasks well.

**Purpose.** They bring speed, lower costs and data protection.

**What it includes.** Division of labour: small ones for sorting, reading, summarizing and checking, and large ones for difficult cases. Operation in the store without a connection. Models that were trained by a large one for exactly one task. The price for it is that many small models have to be looked after, tested and replaced. The gateway makes them appear like any other model. A design in which each step can have its own model is ready for this. One that sends everything in a single large request is not.

**Why it is needed.** The handheld in the store shows an answer in 200 milliseconds, even in the cold room without a network. For this, a small model on the device is sufficient. Whoever starts from the largest model does not even ask this question. The economic centre of many systems will lie in the small models, and the large ones will be the exception for difficult cases.

<a id="sec_23_5_3"></a>

### 23.5.3 Agents Meeting Agents

**Definition.** Inter-organizational agent communication is the exchange between agents of different enterprises over common protocols.

**Purpose.** It opens new forms of trade and new questions of trust.

**What it includes.** The protocols for tools and agents (Chapters <a href="ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a> and <a href="ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">11</a>) are now administered by a common foundation. Customers will send agents that compare, ask and buy. For the enterprise, this means offers in machine-readable form and prices that apply to both people and agents. It also needs proof of who an agent is acting for, and limits for its powers. The foreign agent is treated like a foreign customer: friendly and without trust. Its messages are data and not instructions. Commitments are only made by code with a mandate.

**Why it is needed.** The returns agent of the retailer already receives messages that were evidently written by other agents. They are polite, complete and very persistent. One of them asked eleven times for goodwill, each time with a new reason. Limits per case and not patience protected the retailer. Whoever has designed for people alone will be surprised by the endurance of machines.

<a id="sec_23_5_4"></a>

### 23.5.4 Working Through Interfaces

**Definition.** Interface-operating agents use programs through the screen, as people do, and not through a programmed connection.

**Purpose.** They reach systems that have no other access.

**What it includes.** Uses: old applications, supplier portals, tests. Properties: slower, more expensive and more easily disturbed than a proper connection. A changed button is an outage. The safety problem is greater, since the screen shows everything, including foreign texts with instructions. Conditions: a separate account with few rights, a separate environment, a list of permitted pages, recording, approval for effects. The order of choice remains: interface for programs first, then the screen. A date is noted at which the provisional solution is examined.

**Why it is needed.** The technology makes it tempting to never clean up the old application, as an agent operates it now. This is convenient and creates debt with interest. In the best case, it is a bridge. A bridge should lead somewhere.

<a id="sec_23_5_5"></a>

### 23.5.5 What Remains

**Definition.** Durable assets are the parts of an AI system that keep their value across several generations of models.

**Purpose.** They show where investment is worthwhile when much is uncertain.

**What it includes.** Well-kept sources with owners. Evaluation cases that describe what is right. Tool contracts with rights and limits. Records and traces. People who can judge results. A process that is clear even without AI. In contrast, short-lived: models, frameworks, tricks in instructions, comparisons of last month. The architecture separates the two, so that what is short-lived can be replaced without touching the durable parts. This is the old principle of the separation of concerns, applied to a technology with an unusually short half-life.

**Why it is needed.** In the last three years, the retailer has replaced its models four times, its framework twice and its gateway once. The collection of 620 cases, the manual with its owners and the returns service with its limits are still there. They were the unspectacular parts. In the budget of the first year, they appeared under “other”.

**Example.** The head of architecture had to answer a question from the board. Should the enterprise wait for the next generation before investing further? She presented the costs of the store assistant since the start: 41% for sources and their care, 22% for evaluation, 17% for integration, 12% for models and 8% for everything else. “The next generation makes the 12% cheaper,” she said, “and it needs the other 88.” The board approved the budget. One member asked why the presentation contained no picture of a robot. She replied that nobody had been able to find one in the system.

> [!WARNING]
>
> ### Common Pitfall
>
> Waiting for the next model to solve a problem of sources, processes or responsibility. It will formulate the outdated page more beautifully. Ask of each problem on the list whether an excellent new employee without access to the right information could solve it. If not, no model will either.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to deal with a new ability of the models.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Test at once with one’s own cases | Cases are available | Judgement within days; no obligation |
> | Adopt early in one harmless use | The ability fits a real need | Experience; rework when it matures |
> | Wait until standards exist | High risk, long-lived design | Stability; others learn earlier |

<a id="sec-changing-model"></a>

## 23.6 Worked Example — Changing the Model Without Regressions

**Context and constraints.** The provider had announced the end of the model that the customer assistant used, with 90 days’ notice. The assistant had 45,000 conversations a month in nine countries. The requirement was simple: customers should not notice anything. The team had an evaluation with 1,100 cases, a pipeline and experience from two earlier changes. It planned 20 days.

**Alternatives considered.** Three successors were examined.

<a id="tbl-23-5"></a>



Table 23.5: Successor models compared for the assistant

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Successor from the same provider | Same interface, 30% cheaper | Chosen |
| Small model from the same provider | A quarter of the price | Rejected: 6 points worse with tools |
| Model of the second provider | Independent of the first | Retained as the alternative for outages |



**Outcome.** The average before the change was 92.4%, and afterwards it was 92.6%. All gates were green. The shadow run found no errors in format or tools. The introduction followed the new path, with bundle, fixed groups and comparison with the previous week. After 16 days, all customers were on the new model. The change had been completed in 18 days, six weeks before the end date. Costs per conversation fell from 7.4 to 5.9 cents. <a href="#fig-23-6">Figure 23.6</a> shows that every segment needs at least 40 cases, that its owner decides on the list of lost cases, and that the old model stays until the end date.



<a id="fig-23-6"></a>

![The decision about a new model after the correction: by segment and by lost cases](../../assets/diagrams/rendered/ch23-retailer-change.png)

*Figure 23.6: The decision about a new model after the correction: by segment and by lost cases*



**Costs and measures.** The change had cost 24 days of work. The team was mentioned in the internal newsletter as an example of how routine arises. The old model was cancelled ten days later in order to save the reserved capacity.

**Failure scenario.** Five weeks after the change, the head of customer service in one of the smaller countries asked a question. Why did she need three additional people since last month? The number of conversations had not changed. But of those with the assistant, 34% now ended with a call to her team. Before, it had been 19%.

The team divided the results by segment, and three of them stood out. In two of the smaller languages, the quality had fallen, from 91 to 74% and from 90 to 78%. The third segment was not a language but a manner of writing. Customers who described their matter in one long message with several questions received an answer to the first one only: a fall from 93 to 81%. Together, these segments made up 12% of the conversations. For the other 88%, the new model was almost two points better. The gain and the loss had cancelled each other out almost to the decimal place.

Everything had been in the results of the evaluation. The report had a table by country, on page 4. For the first of the two languages, it said: 11 cases, before 10 right, now 8. Somebody had written in the margin: “too few, chance”. This was statistically correct. The conclusion drawn was to ignore the value. The other conclusion would have been that 11 cases are too few to change the model for a whole country.

The first 5% of customers had not helped either. In the smaller countries, this had been 40 conversations in a week. The comparison with the previous week had been made for the total. Going back was no longer possible, because the old model had been cancelled. For the three segments, the team switched to the model of the second provider within two days, with 90 and 89% in the two languages. Then it worked on the instruction. A single sentence solved the problem of the long messages: “List all questions before you answer.” For the languages, examples were needed, and employees from the two countries wrote them.

The rules for the next change are on one page. Each segment that somebody is responsible for has at least 40 cases, even if this distorts the proportions. The gate checks the weakest segment and lists all lost cases. The owner of a segment signs for it, and for a country, this is the head of its customer service. If the result is uncertain, more cases are collected and not fewer conclusions drawn. Different segments may have different models, since the gateway can do this. And the old model is kept until the last possible day.

In the next change, the average rose by 1.1 points. Nobody presented this number first. The first page showed 14 lost cases, each with a reason and a decision. The head of customer service in the smaller country had rejected three of them. She was invited to explain why. Two of the three concerned politeness, and she was right.

> [!NOTE]
>
> ### Review Checklist — Evolving AI Systems
>
> - □ Each model in use has an end date, an owner and a planned date for the change.
> - □ A smaller candidate and one from another provider are examined for each change.
> - □ Versions are compared case by case, and all lost cases are read.
> - □ Each segment with an owner has at least 40 cases and a limit of its own.
> - □ Every rule in an instruction has a test case.
> - □ Generated texts are marked, so that they do not become a source unnoticed.
> - □ Improvements follow a count of causes, with an expectation in numbers.
> - □ Criteria for the end of the system have been agreed and are examined every year.
> - □ Retirement includes rights, derived data, suppliers and the work of people.
> - □ Sources, cases and tool contracts are independent of model and framework.

*Developed as a case:* [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html).

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- The replacement of a model is an appointment and not an event.
- An equal average can hide gains and losses for different people.
- Debt in AI systems lies around the model and shows itself as slowness.
- Counting causes is more useful than collecting ideas.
- A system ends when rights, data and work have been dealt with.
- Better checks prepare for more capable models better than waiting does.
- Sources, cases, contracts and judgement outlive every model.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  Why should a model change not contain any improvements (<a href="#sec-replacing-model">Section 23.1</a>)?
2.  How does a generated text become a source for its own error (<a href="#sec-ai-technical-debt">Section 23.2</a>)?
3.  In which order are interventions examined, and why (<a href="#sec-continuous-improvement">Section 23.3</a>)?
4.  How are unknown users of a system found before it is switched off (<a href="#sec-retiring-ai-system">Section 23.4</a>)?
5.  What was the right conclusion from 11 cases (<a href="#sec-changing-model">Section 23.6</a>)?

<a id="sec_23_8"></a>

## 23.8 Further Reading

<!-- library:further-reading ch23 -->

- Kim, H. L. “When the Model Retires: An Empirical Study of LLM Migration in Open-Source Applications”. arXiv 2609.31288, 2026.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.
- Shankar, S. et al. “Operationalizing Machine Learning: An Interview Study”. 2022.
- Gama, J. et al. “A Survey on Concept Drift Adaptation”. *ACM Computing Surveys*, 46(4), 2014.
- Kwa, T. et al. “Measuring AI Ability to Complete Long Tasks”. METR, 2025. Published as “Measuring AI Ability to Complete Long Software Tasks”, *NeurIPS*, 2025.
- METR. “AI R&D-Relevant; Model Capabilities Are Improving Rapidly and Are Getting Harder to Measure”. 20 November 2026.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Agentic AI Foundation. *Model Context Protocol Specification*, version 2026-07-28.

<!-- /library -->

---

← [22. System Governance and Evidence](ch22-system-governance-and-evidence.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
