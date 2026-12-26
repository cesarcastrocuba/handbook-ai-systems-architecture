← [Appendix A — Worked AI System Cases on the Reference Scenario](appendix-a-worked-ai-system-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — AI System Artifact Schemas

The schemas in this appendix describe what each artifact of an AI system should contain and how to recognize a good one. They are lists of sections and not a mandate to fill them all. An internal helper with little risk needs the requirement sheet, 50 cases and a system card. An agent that spends money needs nearly everything.

**Using a schema.** Keep the artifacts in the repository of the system, beside the code. Give each an owner, a version and a review date. Store each fact once and link to it. Where a pipeline knows a fact, let the pipeline write it (<a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_1_3">Section 22.1.3</a>).

**Who writes what.** The table shows the artifacts in the order in which a system meets them.

<a id="tbl-b-1"></a>



Table B.1: Artifacts of an AI system

| Artifact | Written by | Needed for | Schema |
|:---|:---|:---|:---|
| Goal and requirement sheet | Business owner with the architect | Every system | B.1 |
| Architecture description | AI systems architect | Every system | B.2 |
| Decision record with evidence | Architect | Choice of pattern, model, authority | B.3 |
| Source contract | Source owner with the data engineer | Every source | B.4 |
| Context budget | Architect with the developers | Every step with a model | B.5 |
| Tool description | Owner of the system behind the tool | Every tool | B.6 |
| Agent specification | Architect with the business owner | Every agent | B.7 |
| Evaluation plan | Architect with the assessors | Every system | B.8 |
| Threat and harm model | Architect with security and business | Systems with effects or external content | B.9 |
| Release bundle | Delivery pipeline | Every release | B.10 |
| Model card and system card | Pipeline and architect | Every system | B.11 |
| Incident review | Team, with a neutral moderator | Incidents and near misses | B.12 |



<a id="sec_b_1"></a>

## B.1 Goal and Requirement Sheet

The sheet turns a use case into something that can be fulfilled or missed (<a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">Chapter 2</a>).

<a id="tbl-b-2"></a>



Table B.2: Schema for a goal and requirement sheet

| Section | What to write | Quality check |
|:---|:---|:---|
| Goal | For whom which task improves, and how this is recognized | Contains no technology |
| Process today | Duration, cost, quality and errors | Measured on real cases, not estimated |
| Non-goals | Tasks, users and situations that are not served | Somebody was disappointed by one of them |
| Groups | Topics, languages and people with their own thresholds | The weakest group is named |
| Error costs | Kinds of errors with their consequence | The most expensive one has a limit |
| Thresholds | Rate per group, with number of cases | Signed by the business owner |
| Limits | What must never happen | Checked without a model |
| Runtime | Time, cost per case, availability | In the unit of the user |
| Decision rule | Which result leads to release, improvement or stop | Written before the test |
| Assumptions | Open statements with an owner and a date | The riskiest one is tested first |



<a id="sec_b_2"></a>

## B.2 Architecture Description

The first six sections are the views of <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-views-documentation">Section 1.5</a>. Budgets, decisions and risks complete them. Ten pages are usually enough.

<a id="tbl-b-3"></a>



Table B.3: Schema for an architecture description

| Section | What to write | Quality check |
|:---|:---|:---|
| Context | Users, neighbouring systems, sources, boundary | Every arrow has an owner |
| Components | Interaction, orchestration, knowledge, models, tools, controls | Probabilistic parts are marked |
| Data and knowledge | Sources, owners, derived data, periods | Deletion reaches every copy |
| Behaviour | The path of one request, with limits, errors and exceptions | Shows what happens when a step fails |
| Evaluation | Cases, measures, thresholds per group | The weakest group is visible |
| Operation | Environments, versions, regions, alarms, fallback | Common causes of failure are visible |
| Budgets | Time, cost and errors, distributed over the steps | Shares add up to the whole |
| Decisions | Links to the decision records | Rejected options are named |
| Risks and debts | Known weaknesses with an owner | At least three are listed |



<a id="sec_b_3"></a>

## B.3 Decision Record with Evidence

A decision on an AI system ages faster than others (<a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec_1_5_3">Section 1.5.3</a>).

<a id="tbl-b-4"></a>



Table B.4: Schema for a decision record with evidence

| Section | What to write | Quality check |
|:---|:---|:---|
| Question | One question, with its context | Can be answered in one sentence |
| Options | Two to four, including the simplest | One has no AI or no agent |
| Evidence | Results on your own cases, with range and cost | Links to a run that can be repeated |
| Decision and reasons | The choice and what counted most | Explains the loser as well |
| Consequences | What becomes harder or must be watched | Includes a cost |
| Expiry | Date or event that reopens the question | An event that somebody will notice |



<a id="sec_b_4"></a>

## B.4 Source Contract

The contract connects a source owner with the systems that use the source (Sections <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-sources-ownership">5.1</a> and <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-permissions-freshness-citations">6.5</a>).

<a id="tbl-b-5"></a>



Table B.5: Schema for a source contract

| Section | What to write | Quality check |
|:---|:---|:---|
| Source and owner | System or collection, with a named person | The person knows about it |
| Role | Knowledge, training, evaluation or operation | One role per copy |
| Authority | For which questions this source counts | Conflicts with other sources are decided |
| Content and form | Fields, documents, languages, identifiers | An example is attached |
| Freshness | Maximum age and time to effect in the answers | Measured, not promised |
| Permitted use | Purposes, systems and acts | Quoting is decided separately |
| Persons | Personal data, period, deletion path | Deletion has been tried |
| Changes | Notice period and contact | The last change followed it |
| Checks | Number of records, required fields, plausibility | A failed check stops the flow |



<a id="sec_b_5"></a>

## B.5 Context Budget

The budget fixes what a model sees in one step (<a href="../chapters/ch07-context-architecture.md#sec_7_1_3">Section 7.1.3</a>). Write one per step.

<a id="tbl-b-6"></a>



Table B.6: Schema for a context budget

| Section | What to write | Quality check |
|:---|:---|:---|
| Step and model | The step for which the budget applies | One step, one budget |
| Parts and lengths | Instruction, examples, sources, state, history, question | Sum stays below the chosen maximum |
| Order | Sequence, with the stable parts first | The identical beginning is reused |
| Selection rule | How the content of each part is chosen | Nothing enters “in case it helps” |
| Overflow rule | What is shortened or dropped first | Limits are never dropped |
| Marking | Type, source and date of each piece | Foreign content is recognizable |
| Expiry | When history and state end | Fits the device and the situation |
| Inspection | Who reads complete contexts, and how often | Twenty were read last month |



<a id="sec_b_6"></a>

## B.6 Tool Description

A tool has two readers: the model and the owner of the system behind it (<a href="../chapters/ch08-integration-and-tool-architecture.md#sec-tools-interfaces">Section 8.1</a>).

<a id="tbl-b-7"></a>



Table B.7: Schema for a tool description

| Section | What to write | Quality check |
|:---|:---|:---|
| Name and task | A verb and an object, one task | A new colleague would choose it correctly |
| When to use it, when not | Conditions and the neighbouring tool | Confusions from tests are named |
| Parameters | Few, with types, permitted values and an example | Identity is not a parameter |
| Result | A small, named selection | Distinguishes done, accepted, refused, unknown |
| Effect | Reads, writes, reversible, amount | Limits are enforced in the system |
| Repetition | Identifier of the action and behaviour on a second call | Tested with an aborted call |
| Owner and version | Team, contact, version of the definition | A change is a release |
| Test cases | Right choice, wrong choice, error, refusal | At least five of each |



<a id="sec_b_7"></a>

## B.7 Agent Specification

The specification says what an agent may decide on its own (<a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a>). The enterprise mandate, described in [Section 19.3.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec_19_3_1) of the *Enterprise AI Governance Handbook*, grants the authority that is used here.

<a id="tbl-b-8"></a>



Table B.8: Schema for an agent specification

| Section | What to write | Quality check |
|:---|:---|:---|
| Goal and end | Task, success criterion, reasons to stop | Success is checked outside the agent |
| Why an agent | The workflow that was compared, with results | The third column justifies its cost |
| Actions | List with a level of authority for each | No level for the agent as a whole |
| Limits | Per action, case, person, day and system | Tested by direct calls |
| Budget | Steps, time and money for the whole case | Includes repetitions and subagents |
| Memory and state | What is kept, where and for how long | Each field serves a named decision |
| Identity | Own identity, principal, duration of rights | Rights end with the task |
| Supervision | Points, minutes per case, planted errors | The number of people is sufficient |
| Handover | Conditions and content of the package | The receiving side has confirmed it |
| Effects on others | What other systems and agents read afterwards | Neighbours are named |
| Stop | Who can stop it, how fast, what happens to open cases | Practised in the last year |



<a id="sec_b_8"></a>

## B.8 Evaluation Plan

The plan connects each risk with a proof (<a href="../chapters/ch14-evaluation-architecture.md#sec_14_1_5">Section 14.1.5</a>).

<a id="tbl-b-9"></a>



Table B.9: Schema for an evaluation plan

| Section | What to write | Quality check |
|:---|:---|:---|
| Risks and questions | What must be shown, from requirements and harm model | Each limit appears |
| Dataset | Origin, number, groups, languages, age | Protected share is not known to developers |
| Expected results | Properties, with the person who confirmed them | No single sample answer for free text |
| Methods | Code, model judge or people, for each property | The cheapest reliable one is used |
| Calibration | Agreement of judge and people, known tendencies | Checked again after each change |
| Runs | Repetitions, noise, cost and duration | A difference is compared with the noise |
| Gates | Thresholds, number of permitted losses, who decides | Blocking and reporting are separate |
| Operation | Sample, segments, fixed questions, reading of cases | A person and a weekday are named |
| Care | Adding, retiring, reviewing | A case has an owner |



<a id="sec_b_9"></a>

## B.9 Threat and Harm Model

One table can hold both, since the affected people and the channels overlap (Sections <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-harms-safety-requirements">15.1</a> and 16.1).

<a id="tbl-b-10"></a>



Table B.10: Schema for a threat and harm model

| Section | What to write | Quality check |
|:---|:---|:---|
| Assets and people | What and who can be harmed, including non-users | Employees and bystanders appear |
| Channels | Each path for content, and who can write there | Pictures, file names and tools are included |
| Effects | Everything that the system can cause | Reading by others is an effect |
| Scenarios | Cause, path, effect, person | Reads as a story of three sentences |
| Rating | Damage and effort for the attacker | Rare and severe is treated separately |
| Measures | Remove, separate, limit, check, observe | The first idea is not a filter |
| Remaining risk | What stays, and who has accepted it | A person, not a department |
| Tests | Attack and harmless cases for each measure | Both sets exist |
| Trigger | Changes that reopen the model | A new tool is one of them |



<a id="sec_b_10"></a>

## B.10 Release Bundle

The bundle is created by the pipeline. People only read it (<a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_2_2">Section 20.2.2</a>).

<a id="tbl-b-11"></a>



Table B.11: Schema for a release bundle

| Section | What to write | Quality check |
|:---|:---|:---|
| Number and date | One number for everything | Appears in each trace |
| Parts | Model, instruction, index, tools, rules, code, with exact versions | The words “latest” and “current” do not occur |
| Changes | What differs from the previous bundle | One reason for each change |
| Results | Evaluation per group, lost and won cases | Of this bundle and not of its parts |
| Approval | Who released it, on which basis | Fits the kind of change |
| Steps | Shares, duration, stop conditions | A person reads each step |
| Way back | Previous bundle, irreversible effects, running cases | Practised, with the time needed |



<a id="sec_b_11"></a>

## B.11 Model Card and System Card

The model card is about a component, often from a supplier. The system card is about what users meet (<a href="../chapters/ch22-system-governance-and-evidence.md#sec-model-system-cards">Section 22.2</a>). Each fits on two pages.

<a id="tbl-b-12"></a>



Table B.12: Schema for a model card and a system card

| Section | Model card | System card | Quality check |
|:---|:---|:---|:---|
| Purpose | Intended use and exclusions | Task, users, non-goals | Exclusions are concrete |
| Version | Exact name, date, end of support | Bundle number and date | As large as the title |
| Content | Training data as far as known, languages | Sources, tools, model used | Unknown is written as unknown |
| Results | By group, with method | By group, from release and operation | The weakest group is shown |
| Limits | Known weaknesses | What it does badly, in plain words | A user would understand it |
| Control | Conditions of use | Supervision, stop, way to a person | The way has been tried |
| Contact | Provider and internal owner | Business owner and support | A named role |



<a id="sec_b_12"></a>

## B.12 Incident Review

The review searches for conditions and not for a culprit (<a href="../chapters/ch21-observability-and-production-evaluation.md#sec-incidents-learning">Section 21.5</a>).

<a id="tbl-b-13"></a>



Table B.13: Schema for an incident review

| Section | What to write | Quality check |
|:---|:---|:---|
| Summary | What happened to whom, in three sentences | Begins with the people affected |
| Timeline | First effect, first signal, limitation, cause | The time until discovery is visible |
| Extent | Cases found through the traces | Says how it was counted |
| Conditions | What made it possible, what delayed discovery | Contains no name of a person |
| What worked | Protections that limited the damage | At least one |
| Measures | Changes to the system, with owner and date | Work even if everybody is tired |
| Cases | New entries of the regression set | Present before the correction |
| Transfer | Other systems with the same condition | Somebody has asked them |



<a id="sec_b_13"></a>

## B.13 A Completed Example

The following excerpt shows the specification of the returns agent of the reference retailer after all corrections of this book (<a href="appendix-a-worked-ai-system-cases.md#sec_a_3">Appendix A.3</a>).

<a id="tbl-b-14"></a>



Table B.14: Agent specification of the returns agent, excerpt

| Section | Entry |
|:---|:---|
| Goal and end | Decide on returns outside the simple path; finished when the system of record confirms the state |
| Why an agent | A workflow solves 82% of returns; the rest needs a varying number of questions and queries |
| Actions | Create a return and label: alone. Refund up to 20 euros: alone. 20 to 150 euros: after four hours, with objection. Above 150 euros or contradictory: a person |
| Limits | Without review, 60 euros per customer in 30 days; delayed refunds, 200 euros; stop of all refunds at 500 an hour; enforced in the payment service |
| Budget | 60 cents for one case, across all runs |
| Memory and state | State of the case, 30 days after completion; no memory about the person |
| Identity | Own identity, with the customer as principal; rights end with the case |
| Supervision | About 140 cases a week, at most 20 an hour; five planted errors a week |
| Handover | Facts with source, photo, open question; reports of danger within 15 minutes |
| Effects on others | Stock, accounting, quality statistics |
| Stop | Head of customer operations or operator on duty; also on running tasks; open cases go to people |
| Channels | 14, of which the photograph is read by a separate model without tools |



The excerpt has twelve rows, and seven of them were written or changed after a failure. An empty schema cannot prevent this. It can make sure that the next team does not have to begin with the same failures.

---

← [Appendix A — Worked AI System Cases on the Reference Scenario](appendix-a-worked-ai-system-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
