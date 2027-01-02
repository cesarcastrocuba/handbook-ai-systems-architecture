← [20. Deployment and Release Architecture](ch20-deployment-and-release-architecture.md) · [Contents](../../README.md) · [22. System Governance and Evidence](ch22-system-governance-and-evidence.md) →

<a id="sec-observability-production"></a>

# 21. Observability and Production Evaluation

“Why did it say that?” is the most frequent question in the operation of AI systems. An ordinary log answers it with “request received, response sent, 1.8 seconds”. This is as useful as the time of death without a diagnosis. Observability means being able to ask questions of a running system that nobody thought of beforehand, and to receive an answer without changing the program. This chapter describes the trace of a request through all the steps and the common language for it. It shows how quality is evaluated in operation and how signals become a diagnosis. It then deals with incidents and with what remains of them. The closing case follows a team that searched for a cause for six days. It suspected the model, the instruction and the users. The cause was a green message.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Errors in answers can be seen but not explained.
> - Logs contain times and status codes and not what the model saw.
> - Quality is measured before the release and never afterwards.
> - Alarms are frequent and are ignored.
> - The same kind of incident is happening for the second time.

> [!TIP]
>
> ### Key Takeaway
>
> Record what the model saw, what it was allowed to do and which versions were involved, for each step of each case. Examine a sample every day with the eyes of the user. And ask not only what is in the trace but also what should have been there.

<a id="sec-ai-traces"></a>

## 21.1 Traces for AI Systems

The trace is the memory of a system about its own work. This section states what it has to contain so that it explains and does not only prove that something happened.

At enterprise level, the *Enterprise AI Governance Handbook* covers a shared evaluation service and observation in operation in [Section 16.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-evaluation-observability). At software level, the *AI Software Engineering Handbook* covers what each call records and traces across steps in code in [Section 9.5](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.md#sec-observability-in-code). <a href="#fig-21-1">Figure 21.1</a> shows one trace from request to effect, in which every step records what it received, what it passed on and what was cut.



<a id="fig-21-1"></a>

![One trace with nested steps, from the question to the effect](../../assets/diagrams/rendered/ch21-trace.png)

*Figure 21.1: One trace with nested steps, from the question to the effect*



<a id="sec_21_1_1"></a>

### 21.1.1 What a Trace Is

**Definition.** A trace is the connected record of all steps that belong to one request or one case, with their order, duration and results.

**Purpose.** It makes it possible to follow a result back to its cause.

**What it includes.** One identifier for the whole, passed on through all services. A nested step for each action: search, model call, tool, check, handover. For each step, beginning, duration, status and the fields of the next section. For conversations, a second identifier connects the turns, and for agents a third one connects the runs of a case. [Section 14.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_1) describes the construction of telemetry in general. In AI systems, the trace is more important than the other two kinds. Metrics say that something is wrong, and logs report single events. Only the trace shows the path.

**Why it is needed.** A wrong answer has at least six possible origins. The question may have been understood wrongly, the passage not found, the wrong one chosen or the right one ignored. A tool may have reported nonsense, or a check changed the text. Without the trace, the search begins with opinions. With it, one looks at the steps from the top, and in most cases the fourth click shows the point at which right became wrong.

<a id="sec_21_1_2"></a>

### 21.1.2 Which Fields Explain

**Definition.** Explanatory fields are the data in a step that are necessary for understanding a result later.

**Purpose.** They separate a useful trace from a voluminous one.

**What it includes.** The table for the four most important kinds of step. In every step, the number of the release bundle (<a href="ch20-deployment-and-release-architecture.md#sec-deployment-release">Chapter 20</a>). The passages are stored by identifier and version and not as a full text, if they can be retrieved. The reason why something was *not* done belongs to it as well: which rule stopped a call, and which passages were just below the limit? A test: a person who does not know the case explains a wrong answer from the trace alone within ten minutes.

<a id="tbl-21-1"></a>



Table 21.1: Trace fields that explain each step

| Step | Fields that explain | Often missing |
|:---|:---|:---|
| Search | Question as sent, passages with values, filter | Size and version of the index |
| Model call | Bundle, tokens, reason for the end | What was cut off for lack of space |
| Tool | Parameters, result, identifier, rights | Difference between empty and failed |
| Check | Rule, value, decision | Cases in which the check did not run |



**Why it is needed.** Tracing tools record what is easy to record. The result is thousands of lines with times and token counts. After the first incident, it becomes clear that the only field needed is missing. The right-hand column of the table was created in this way, one line per incident. It is cheaper to adopt it than to repeat the experiences.

<a id="sec_21_1_3"></a>

### 21.1.3 Contents and Personal Data

**Definition.** Content capture is the storage of questions, answers and tool results in the trace.

**Purpose.** It enables explanation and creates a new collection of sensitive data.

**What it includes.** A decision for each use: no contents, contents with personal details removed, or complete contents in a protected place. A separation: the trace holds the structure and a reference, and the contents are in a store with stricter rights and a shorter period. At the retailer, traces are kept for 90 days (<a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>). Access only with a reason that is recorded. Deletion on request finds the contents by customer. Secrets and payment data are removed before writing. Employees are informed about what is recorded, and works councils are involved where the law requires it.

**Why it is needed.** The trace is the place where everything flows together: question, customer data, internal documents, results from five systems. For an attacker, it is the most rewarding target. For developers, it is the most convenient tool, and everyone wants access. If this tension is not resolved by design, it is resolved by habit. Then 60 people can read what customers write about their illnesses.

<a id="sec_21_1_4"></a>

### 21.1.4 Complete or as a Sample

**Definition.** Trace sampling determines for which share of requests the full details are kept.

**Purpose.** It limits costs without losing the interesting cases.

**What it includes.** A decision at the end and not at the beginning, as only then is it known whether a case was interesting. Kept completely: errors, long runs, refusals, high costs, complaints, actions with an effect, new versions. Of the rest, a random share, for example 10%. The basic fields without contents are kept for all, since totals and evidence depend on them. A calculation of the volume: 9,000 questions with 40 kilobytes each are 360 megabytes a day. For text, sampling is often unnecessary. For images and speech, it is not.

**Why it is needed.** A fixed share of 5% is a setting copied from web services. The complaint that arrives on Thursday has a probability of 95% of not being in it. The team then explains to the customer that unfortunately nothing was recorded. The volume of text is smaller than most people think. It should be calculated before anything is thrown away.

<a id="sec_21_1_5"></a>

### 21.1.5 Traces of Agents

**Definition.** An agent trace records goals, decisions, actions and handovers of a run over its entire duration.

**Purpose.** It makes behaviour visible that only appears over many steps.

**What it includes.** The goal and the limits at the beginning. For each step, the chosen action and the alternatives, as far as they are known. The state before and after. Consumption against the budget. Interruptions and continuations, with the same case number. Handovers to other agents and people, with what was passed on. The reasons a model states are recorded as text and not as truth. They may have been written after the decision. A summary view: a run with 30 steps is shown as a line with its turning points. Patterns across many runs: loops, detours, abandoned paths.

**Why it is needed.** A single step of an agent is almost always reasonable. The nonsense lies in the sequence. It asks for the stock, then for the delivery date, then for the stock again, 14 times. In the list of steps, 14 correct calls can be seen. In the summary view, there is a circle. People find in seconds what is invisible in a table with 14 rows.

**Example.** A customer complained that the assistant had promised her delivery on Saturday. The trace contained the tool’s answer: “delivery window 5 to 7 June”. The assistant had written: “Saturday, 7 June, at the latest”. Everything seemed to be correct, and yet nothing arrived. An additional field had been recorded, the raw answer of the carrier’s system. It ended with “subject to confirmation”. The tool had cut this part off, because it stood in a field for remarks. The trace of the tool alone would have shown a correct answer. The team now records, for all tools, what was received and what was passed on. The difference between the two has explained nine incidents since then.

> [!WARNING]
>
> ### Common Pitfall
>
> Tracing as an afterthought. It is added after the first serious incident, by the team that caused it, for the step at which it happened. The next incident happens at another step. The trace belongs in the first prototype. There, it also shortens development, as every developer asks the same question as the customer.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what is recorded of the contents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Structure and identifiers only | Sensitive topics, strict protection | Little risk; many questions remain open |
> | Contents without personal details | Regular case | Good explanations; removal is never complete |
> | Complete contents, protected | Actions with effects, duty of proof | Full reconstruction; high protection and short periods |

<a id="sec-telemetry-standards"></a>

## 21.2 Telemetry Standards

If each system records in its own way, an incident across three systems cannot be followed. This section describes the common language and its present state. <a href="#fig-21-2">Figure 21.2</a> shows own and purchased systems reporting 25 stable fields in an open format, so operation, evaluation, costs and security can change their tools.



<a id="fig-21-2"></a>

![Systems speak one language, and the evaluation tools can be replaced](../../assets/diagrams/rendered/ch21-standard.png)

*Figure 21.2: Systems speak one language, and the evaluation tools can be replaced*



<a id="sec_21_2_1"></a>

### 21.2.1 Why a Common Language

**Definition.** A telemetry convention fixes the names and meanings of the fields that all systems record.

**Purpose.** It makes traces comparable and tools replaceable.

**What it includes.** Uniform names for model, provider, tokens, tool, agent and error. Uniform transfer of the identifier between services. A neutral transport, so that systems do not have to know where the data ends up. OpenTelemetry has established itself for this in general software. Many frameworks and gateways supply data in this form without additional work. An enterprise adds a few names of its own: use, bundle, case, class of risk. The list is short, documented and checked during registration.

**Why it is needed.** In one system the field is called “model”, in the second “llm_name” and in the third “engine”. The question “Which applications use the model that ends in March?” becomes a project. With a common name, it is a query. The advantage only becomes visible with the third system, and by then the names of the first two have been set.

<a id="sec_21_2_2"></a>

### 21.2.2 The State of the Conventions

**Definition.** The semantic conventions for generative AI are the part of OpenTelemetry that describes model calls, agents and tools.

**Purpose.** They are the obvious basis if their maturity is taken into account.

**What it includes.** Described steps for model calls, embeddings, search, memory, tool calls, agents and the protocols between them. Measures for tokens and duration, and an event for the result of an evaluation. In June 2026, the conventions moved into a repository of their own. A first separate version, 0.1.0, followed in November 2026, with numerous changes. At the end of 2026, all fields for generative AI still have the status “Development”. They may therefore still change. Contents are not recorded by default, since they often contain personal data.

**Why it is needed.** Two mistakes are frequent. The first waits until everything is stable and invents its own names in the meantime. The second adopts everything and has to rewrite all its queries after the next version. In between lies a simple way. The conventions are used, the version is noted, and a thin layer translates them into the names on which one’s own reports depend.

<a id="sec_21_2_3"></a>

### 21.2.3 A Layer of One’s Own

**Definition.** A telemetry adapter is the one place at which external field names are translated into the stable names of the enterprise.

**Purpose.** It limits the consequences of changing conventions.

**What it includes.** About 25 fields on which reports, alarms and costs depend. A translation for each source, with a test. Fields that are unknown pass through and are not lost. A version number of the enterprise’s own list. The place is the collector and not the application, so that no team has to do anything if a name changes. For applications without support, a small library that sets the fields. A weekly check of which systems are not supplying mandatory fields.

**Why it is needed.** After an update of a framework, the field for the tokens had a new name. The dashboard for costs showed zero, and nobody was worried, because low costs are pleasant. The alarm “costs per case” remained silent for three weeks. With an adapter, a missing mandatory field is an error on the first day. The value “zero” and the value “missing” have to be different things.

<a id="sec_21_2_4"></a>

### 21.2.4 Connecting Quality to Traces

**Definition.** An evaluation event is the assessment of a result, attached to the trace of the case in which it arose.

**Purpose.** It connects the question “how good?” with the question “why?”.

**What it includes.** Each assessment by a judge, person, rule or user carries the identifier of the trace. It names the criterion, the value, the assessor and its version. Later facts are added as well: the customer called again, the return was corrected, the forecast was wrong. Thus a query becomes possible: show the assessments below the limit by index version, language and tool. The events are supplied late, sometimes weeks later. The store has to be able to deal with this. The standard conventions provide an event for this purpose.

**Why it is needed.** In many enterprises, quality is in a spreadsheet and the traces are in a tool. The spreadsheet says that 8% are bad. The tool shows that everything has run. No one can combine the two, as the case number is missing in the spreadsheet. With the connection, the first diagnosis takes minutes: of the 8%, three quarters come from one source.

<a id="sec_21_2_5"></a>

### 21.2.5 Tools for Evaluation

**Definition.** An observability platform stores traces and allows searching, comparing and assessing them.

**Purpose.** It makes the recorded data usable for people.

**What it includes.** Requirements in order of importance: free search over any field, view of a single case, comparison of two versions, assessment by specialists, export. Specialized products for AI offer more for the last tasks, and general ones more for operation. Both can be supplied from the same data stream. Costs depend on volume and should be calculated with contents. For the location of the data, the same rules apply as for the model (<a href="ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">Chapter 4</a>). A trial with ten real incidents says more than a list of functions. Charity Majors and others have described the criterion: can new questions be asked without new code?

<a id="tbl-21-2"></a>



Table 21.2: Market examples of tools for tracing and evaluation (December 2026)

| Kind | Examples | Note |
|:---|:---|:---|
| Common format | <span data-source="opentelemetry-semantic-conventions-generative">OpenTelemetry semantic conventions for generative AI</span> | Status Development; names may still change (<a href="#sec_21_2_2">Section 21.2.2</a>) |
| Specialized, open source | <span data-product="arize-phoenix">Arize Phoenix</span>, <span data-product="langfuse">Langfuse</span>, <span data-product="mlflow">MLflow</span>, <span data-product="openlit">OpenLIT</span> | Can run in your own environment |
| Specialized, as a service | <span data-product="datadog-llm-observability">Datadog LLM Observability</span>, <span data-product="langsmith">LangSmith</span>, <span data-product="weights-biases-weave">Weights & Biases Weave</span> | Search, comparison and assessment of cases |
| Of a cloud platform | Evaluation and tracing in Amazon Bedrock, <span data-product="gemini-enterprise-agent-platform">Gemini Enterprise Agent Platform</span> and Microsoft Foundry | Close to the models of that cloud |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The common format comes first, because it keeps the other choices open: data recorded in OpenTelemetry form can be sent to several of the tools at once. Open-source tools can run where the data must stay. Services offer the richest functions for searching and assessing cases, and they receive contents that may include personal data (<a href="#sec_21_1_3">Section 21.1.3</a>). Cloud tools are close to the models of that cloud and weaker across clouds. The test with ten real incidents, described above, decides between them better than a list of functions.

**Why it is needed.** A tool is often chosen for its beautiful dashboard. In the incident, however, nobody is looking for a dashboard. The question is: “All cases since Tuesday, in which passage X was found, tool Y was not called, and the customer called again”. Tools that can answer this without a new development shorten the search from days to minutes.

**Example.** The retailer had three tools for traces: one in the gateway, one from the agent framework and one from the supplier of the copilot. An incident went through all three. A customer had received two contradictory statements. The three identifiers were different, and the clocks differed by up to 40 seconds. Two people compared times for a whole afternoon. After that, one rule was introduced: the identifier is created at the entrance and passed on by everyone. The supplier of the copilot needed five months until it was able to do so. In the next contract, the rule was a condition for payment. The supplier after that one needed a week.

> [!WARNING]
>
> ### Common Pitfall
>
> Recording everything and finding nothing. Data worth 4,000 euros a month flows into a tool that two people know how to use. Begin with the ten questions that were asked in the last incidents. Whoever cannot answer them with the tool does not need more data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the basis for telemetry.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open conventions with an adapter | Several systems and suppliers | Replaceable; care for changing versions |
> | Format of a platform | One system, small team | Quick start; hard to change later |
> | Own format | Strict special requirements | Full control; nobody else supplies it |

<a id="sec-online-evaluation"></a>

## 21.3 Online Evaluation and Feedback

The evaluation before the release examines yesterday’s questions. This section describes how the quality of today’s answers is determined.

At software level, the *AI Software Engineering Handbook* covers turning an error into a test case in code in [Section 9.5.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_5_4). <a href="#fig-21-3">Figure 21.3</a> shows four sources of judgement, rules on all cases, a judge on a sample, 60 cases a week read by people and behaviour on all cases, written onto the trace.



<a id="fig-21-3"></a>

![Four sources of judgement about running operation](../../assets/diagrams/rendered/ch21-online.png)

*Figure 21.3: Four sources of judgement about running operation*



<a id="sec_21_3_1"></a>

### 21.3.1 Assessing Real Cases

**Definition.** Online evaluation is the continuous assessment of real results in operation.

**Purpose.** It shows whether the system is good for the people who use it today.

**What it includes.** The four sources of the table. The criteria are the same as before the release (<a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>), so that the values can be compared. The judge examines a sample shortly after the case, and serious ones immediately. People assess a small part of it and at the same time check the judge. The composition of the sample is by chance, with additions for rare topics. The assessment does not delay the answer. Its costs are planned: assessing a tenth with a judge usually costs a few percent of the operation.

<a id="tbl-21-3"></a>



Table 21.3: Sources of assessment for real cases

| Source | Strength | Weakness |
|:---|:---|:---|
| Rules in code, for all cases | Complete, cheap | Only what can be checked |
| Judge, for a sample | Close to quality | Preferences of its own |
| People, for a few | Reliable, notice new things | Expensive, slow |
| Behaviour of users, for all | Real effect | Ambiguous |



**Why it is needed.** Before the release, the value was 93%. After four months, the report still contains 93%, as nobody has measured since. The questions have changed, the prices, two suppliers. The number describes a system that no longer exists. It has become a fact because it was repeated so often.

<a id="sec_21_3_2"></a>

### 21.3.2 Signals From Behaviour

**Definition.** Implicit feedback is the reaction of users from which quality can be inferred without asking them.

**Purpose.** It exists for every case and not only for the few in which somebody presses a button.

**What it includes.** Repeating the question in other words. Asking for a person. Another contact within seven days on the same matter. Copying, changing or discarding a draft. Correcting a proposed order. Leaving in the middle. For each signal, a check against assessed cases: does it really show poor quality? Some mislead. Leaving can mean that the question was answered. For drafts, the share of changed words is one of the best measures. The signals serve for searching and for comparisons, and not as a target for people.

**Why it is needed.** Buttons with thumbs are used by a small minority, and rather by annoyed and enthusiastic people. The silent majority also gives an opinion, by its behaviour. If 14% call again within a week, no satisfied thumb is worth anything. The signal is late and honest.

<a id="sec_21_3_3"></a>

### 21.3.3 Feedback That Is Answered

**Definition.** Explicit feedback is a report by users about a result, including what happens to it afterwards.

**Purpose.** It provides knowledge that is in no other source.

**What it includes.** One simple path in the place where the error is seen, with the case number attached automatically. A few reasons to choose from and an optional sentence. Special attention to specialists in the enterprise: one report from an experienced store manager is worth more than 50 thumbs. A person who sorts the reports every day. An answer to the reporter: accepted, corrected, or why not. Good reports become test cases. The number of reports is not a measure of quality. If it falls, people may have given up.

**Why it is needed.** In the first month, employees report everything. In the third, they report nothing any more, since nothing ever came back. The team presents the falling curve as progress. Two sentences of reply per report keep the most valuable source open. The retailer publishes a short list every Friday: “What you reported, and what we did”.

<a id="sec_21_3_4"></a>

### 21.3.4 Reading Cases

**Definition.** Case reading is the regular, unhurried inspection of complete traces by the people responsible for the system.

**Purpose.** It finds errors for which there is no category yet.

**What it includes.** 60 cases a week, an hour, two or three people from different professions. A mix of random cases, conspicuous ones and one topic of the week. Notes in free words first and categories afterwards. The categories are counted, and the most frequent one becomes work. Shreya Shankar and others showed in 2024 that criteria arise and change only while people assess results. The work therefore cannot be delegated completely to a judge. The product owner takes part, at least once a month.

**Why it is needed.** All dashboards show answers to known questions. That customers call the assistant by a name, apologize to it or enter their neighbour’s order number was on no dashboard. It was in case 17. An hour of reading a week is the cheapest instrument in this book. It is also the first to be cancelled when time is short.

<a id="sec_21_3_5"></a>

### 21.3.5 From Observation to Test Case

**Definition.** The evaluation loop turns a real failure into a permanent case of the regression set.

**Purpose.** It ensures that the same error does not come back unnoticed.

**What it includes.** Selection: serious, frequent or typical. Removal of personal details. A reference answer or criterion from a specialist. Classification by topic, language and kind of error. Admission within a week. Removal of cases that no longer distinguish anything, so that the set does not grow without limit. A figure: how many production errors would have been found by the current set? It is estimated once a quarter from the latest incidents. At the retailer it rose from a third to four fifths within a year.

**Why it is needed.** Errors are corrected, and the correction is lost with the next change of the instruction. Without a test, nobody notices. The set grows with reality and gradually becomes the most precise description of what the system is expected to do. After two years, it is worth more than the instruction, because it survives each change of model.

**Example.** In the weekly reading, a store manager noticed a strange case. The assistant had been asked: “How long can I keep the roll?” The answer dealt with the shelf life of bread rolls. The employee worked in the textile department and meant a roll of fabric for a customer. The judge had given full marks: well founded, precise, friendly. A search for the question with the department as a filter found 130 similar cases in the last quarter. In all of them, a word had two meanings. The department of the person asking was in the login the whole time. It is now passed on to the search. The manager who found this had come only because a colleague was ill.

> [!WARNING]
>
> ### Common Pitfall
>
> Making the signal the target. The team is measured by the share of positive thumbs. Shortly after, the button appears only after successful cases. The share rises to 96%. Signals for finding errors must not at the same time be the marks for the people who are supposed to find them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how much of the operation is assessed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All cases by rules, a sample by judge | Regular case | Good balance; the judge needs care |
> | All cases by judge | Few cases, high importance | Complete; costs, and a feeling of false certainty |
> | People only, few cases | Beginning, delicate topics | Deep insight; small declines remain invisible |

<a id="sec-dashboards-alerts-triage"></a>

## 21.4 Dashboards, Alerts and Triage

Data becomes useful when somebody reacts. This section describes who sees what, when somebody is woken, and how the search begins.

At enterprise level, the *Enterprise AI Governance Handbook* covers risk and control indicators for the board in [Section 22.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch22-metrics-and-board-reporting.md#sec-risk-control-indicators). <a href="#fig-21-4">Figure 21.4</a> shows the six questions in the order that isolates the failing component, starting with whether the passage exists at all.



<a id="fig-21-4"></a>

![Six questions lead from the symptom to the component](../../assets/diagrams/rendered/ch21-triage.png)

*Figure 21.4: Six questions lead from the symptom to the component*



<a id="sec_21_4_1"></a>

### 21.4.1 A View for Each Reader

**Definition.** A dashboard is the selection of values that a certain reader needs for a certain decision.

**Purpose.** It avoids both the empty and the overcrowded wall.

**What it includes.** Three views. For operation: errors, times, queues, costs, now and for the last hours. For the team: quality by topic, conspicuous cases, versions, open reports, for the week. For the person responsible for the business: benefit, contacts, complaints, costs per solved case, for the month. Each value has a definition, an owner and a reference value. From each number, a click leads to the cases behind it. Averages are always accompanied by the weakest segment. A date shows how old the value is.

**Why it is needed.** A dashboard with 40 curves is a decoration for visitors. Nobody can say which of them must not fall. If the question “What do you do if this number is red?” has no answer, the number is removed. In this way, 40 usually become nine, and people begin to look at them.

<a id="sec_21_4_2"></a>

### 21.4.2 Alarms With a Reaction

**Definition.** An alert is a message that demands an immediate action from a certain person.

**Purpose.** It directs scarce attention to the moment at which it changes something.

**What it includes.** An alarm only for effects on users, damage or a rapidly shrinking error budget (<a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">Chapter 19</a>). Everything else goes into the daily list. For each alarm: what is happening, for whom, since when, first action, link to the cases. For quality, slower alarms, as samples need time. The person who receives it can do something: switch off a topic, go back, limit an agent. Each alarm is assessed afterwards: was it necessary? An alarm that has been unnecessary three times is changed or removed.

**Why it is needed.** A team receives 70 messages a day and has created a rule in its mail program that moves them. The seventy-first concerned the agent that was creating refunds in a loop. All the data had been there. The alarm had been sounded on time. Too many alarms are not an excess of caution. They have the same effect as none.

<a id="sec_21_4_3"></a>

### 21.4.3 The First Ten Minutes

**Definition.** Triage is the quick classification of a report by severity, scope and responsible component.

**Purpose.** It ends damage and starts the search in the right place.

**What it includes.** Six questions in a fixed order, as in the table. The answer to each of them is one query. In parallel: does something have to be switched off now? A person leads, another one searches, and in serious cases a third one informs. The time of the first occurrence is the most valuable fact. It is compared with the list of all changes, including nightly jobs and external ones. Assumptions are written down as assumptions.

<a id="tbl-21-4"></a>



Table 21.4: Questions for the first ten minutes of an incident

| Question | Answer and where to look |
|:---|:---|
| Is it one case or many? | Many: scope and switch first |
| Did anything change just before the beginning? | The change, including index, tools and provider |
| Does the right passage exist in the index? | No: building of the index and source |
| Was the passage found and given to the model? | No: search, filter, order, space |
| Did the model use it correctly? | No: instruction, model, contradictions |
| Did the result reach the user unchanged? | No: guardrails, display, cache |



**Why it is needed.** Without an order, everyone begins with their own speciality. The specialist for instructions changes the instruction, the one for models tests another model, and both find something, because something can always be improved. After three days, there are two improvements and the same error. The table is dull, and it finds the component in 20 minutes in most cases.

<a id="sec_21_4_4"></a>

### 21.4.4 What Is Missing

**Definition.** Absence monitoring recognizes that something expected did not happen.

**Purpose.** It covers failures that leave no trace, since a trace only contains what took place.

**What it includes.** Expected numbers: documents in the index, cases per hour, checks per case, assessments per day, runs per night. Comparison of what should be with what is, for example sources in the manual against sources in the index. Age of the last success for each regular task. The question for each check: when did it last find anything? A guardrail that has not intervened for four weeks is either unnecessary or broken. A planted case shows which (<a href="ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">Chapter 15</a>). The monitoring itself is monitored by a simple signal from outside.

**Why it is needed.** Dashboards show what happens, and silence looks like peace. The evaluation job had not run for 16 days, and the curve continued with the last value as a straight line. Straight lines are the most suspicious thing on a dashboard. Reality is never that calm.

<a id="sec_21_4_5"></a>

### 21.4.5 Security in the Same Data

**Definition.** Security monitoring for AI systems uses the traces in order to recognize attacks and misuse.

**Purpose.** It avoids a second recording and connects two teams.

**What it includes.** Signals for the security department: attempts at manipulation, unusual tool calls, access to many customers, sudden costs, planted markers in outputs. Forwarding of selected events and not of all contents. Agreed responsibility: who switches an agent off at night? Common exercises. The same case number in both tools. [Chapter 21 of the *Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-detection-response-ai) describes how a security department detects and handles incidents with AI. For this chapter, it is enough that the data is supplied in a form in which it can be used there.

**Why it is needed.** The operations team saw higher costs and looked for a loop. The security department saw an unusual login and closed the report, since no customer data had been retrieved. Both were looking at the same event: a stolen key was being used to run foreign requests through the enterprise’s model access. One common number would have brought the two together on the first day.

**Example.** On a Sunday evening, the person on call received an alarm: 9% of the answers of the copilot had been empty since 18:40. She went through the six questions. Many cases, only for German-speaking customers. No release. But in the list of changes, there was an entry from the provider’s status page at 18:30: maintenance of the region. The passages were there and had been found. The model had ended its answer after a few words, with the reason “content filter”. The changed filter of the provider reacted to a harmless German word in the greeting. She switched German to the second model at 18:58 and wrote to the provider. In the morning, the review had only one question. Why had the list contained the provider’s maintenance at all? Because of an incident in March.

> [!WARNING]
>
> ### Common Pitfall
>
> Looking only at bad cases. Everyone reads the 50 failures and finds that 40 of them contain a long question. The cause seems to be clear. Nobody looked at the good cases, in which long questions are just as frequent. For each suspicion, compare with a sample of successful cases.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who is on call for the quality of an AI system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The team that builds it | Critical, changes often | Fast diagnosis; burden outside working hours |
> | Central operation with instructions | Many similar systems | Around the clock; only known failures are solved |
> | Office hours, with automatic switching off | Internal support, low risk | Cheap; the system is sometimes unavailable |

<a id="sec-incidents-learning"></a>

## 21.5 Incidents and Learning

An incident costs money in any case. This section describes how the enterprise gets something for it.

At enterprise level, the *Enterprise AI Governance Handbook* covers AI incidents and their reporting to authorities in [Section 21.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch21-assurance-audit-and-certification.md#sec-post-market-monitoring). <a href="#fig-21-5">Figure 21.5</a> shows that an incident is first limited and its affected cases found, and that the review ends in a change to other systems and the standard.



<a id="fig-21-5"></a>

![From the report to the change that prevents the next incident](../../assets/diagrams/rendered/ch21-learning.png)

*Figure 21.5: From the report to the change that prevents the next incident*



<a id="sec_21_5_1"></a>

### 21.5.1 What Counts as an Incident

**Definition.** An AI incident is an event in which the results, actions or absence of a system cause damage or almost cause it.

**Purpose.** A clear definition ensures that wrong answers are reported and not only failures.

**What it includes.** Classes by effect, as in the rest of the enterprise, with examples from AI. Wrong statements on which many people relied. Disadvantage for a group. Disclosure of foreign data. Actions without a mandate. Near misses are included, since they cost nothing. Certain incidents have to be reported by law. For high-risk systems, the <span data-source="eu-regulation-2024-1689">AI Act</span> provides for periods of between 2 and 15 days, according to severity. The *Enterprise AI Governance Handbook* deals with these duties and their dates in [Section 21.5.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch21-assurance-audit-and-certification.md#sec_21_5_3). The procedure is the same as for other incidents (compare [Section 14.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_3)), and only the questions differ.

**Why it is needed.** “The system was available the whole time, so this was not an incident”, somebody said. By then, 1,140 customers had received wrong information. If the definition only knows outages, wrong answers become “improvements” in a list with 200 others. The definition decides whether anyone looks.

<a id="sec_21_5_2"></a>

### 21.5.2 Limiting First

**Definition.** Containment is the immediate action that stops further damage without the cause being known.

**Purpose.** It separates the urgent from the interesting.

**What it includes.** The means prepared in earlier chapters: switch off a topic, take back the version, reduce the limits of an agent, require approval, change to the simple mode. A decision within minutes by the person on call. Preservation of evidence before anything is changed: traces, state, versions. For agents, everything that is still running is stopped as well. A first message to those affected in the enterprise, with what is known and what is not. The clock of the reporting duties begins to run here, and somebody watches it.

**Why it is needed.** The most interesting part of an incident is the riddle. Experts are drawn to it like moths. In the meantime, the system continues to give wrong answers, about 40 an hour. One person in the room has the sole task of asking whether it is still happening.

<a id="sec_21_5_3"></a>

### 21.5.3 Finding All Those Affected

**Definition.** Impact assessment determines from the traces which people and records were affected by an incident.

**Purpose.** It makes complete correction possible.

**What it includes.** A query with the feature of the failure: version, passage, period, tool. A check of a sample to see whether the query finds too many or too few. Classification by consequence: nothing happened, inconvenience, money, danger. A measure for each class, from a correction to a call. The results of the correction are recorded. A second look at effects in other systems: orders, memory, reports, training data. The number of those affected is only stated when it has been counted.

**Why it is needed.** An estimate at the start tends to be the number of complaints. Experience shows that a small share of those affected complain. The others lose money or trust in silence. With a trace that contains versions and passages, the complete list is a query. This is perhaps the strongest argument for explanatory fields.

<a id="sec_21_5_4"></a>

### 21.5.4 Asking for Conditions

**Definition.** A blameless review examines which conditions made an incident possible and why it was discovered at this time and not earlier.

**Purpose.** It produces changes to the system and not to the self-confidence of a person.

**What it includes.** A meeting within a week, with everyone involved. A timeline from the traces and not from memory. Three questions: why did it happen, why was it not noticed earlier, and why was the damage as large as it was? The model “hallucinated” is not an accepted cause. It describes a property that was known. The cause is the missing check. At most five measures, with names and dates. One of them improves discovery. A page that others can read. [Section 14.5 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_14_5) and the book *Detection and Incident Response* describe the method in detail.

**Why it is needed.** After an incident with a model, there is a convenient culprit who cannot object. “The AI made a mistake” ends the conversation. The same incident happens again, in another system, with another model. The question of discovery is the most productive one. The error itself was often a coincidence, and the 19 days until somebody noticed it were not.

<a id="sec_21_5_5"></a>

### 21.5.5 Passing On What Was Learned

**Definition.** Organizational learning transfers the result of an incident to all systems to which it applies.

**Purpose.** It lets an enterprise pay for each lesson only once.

**What it includes.** Every measure is sorted: only for this system, for all of the kind, or for the platform. The second and third lead to new test cases in the common set or a new line in the failure catalogue (<a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">Chapter 19</a>). Others change a building block or a standard. A short collection of incidents, written as stories and searchable. Every new design is compared with it. A look at public collections of AI incidents, since others also pay. Once a year, an evaluation: which kinds have become rarer, and which have not?

**Why it is needed.** The returns team learned in March that an empty tool answer has to be treated differently from an error. The supplier team learned it in September, and the store team in February. Each review was excellent. Nobody had the task of carrying the result across the corridor. A building block that contains the correction needs no corridor.

**Example.** After an incident with wrong prices for bundles, the review produced four measures. The fourth was: “Check all other uses for the same assumption.” The assumption was that each article has one price. The product owner found this exaggerated but agreed to two days. In the register of uses, seven systems used the price service. Five handled bundles correctly. The newsletter texts did not, and they were due to go out to 400,000 customers on Thursday. The sixth and seventh cases were corrected on Wednesday. Since then, the fourth measure has been a mandatory field in the form. It is the one that has prevented most damage, and it appears in no statistics, because nothing happened.

> [!WARNING]
>
> ### Common Pitfall
>
> The measure “raise awareness”. The review ends with training and a reminder to be careful. Neither changes the system in which careful people made the mistake. Accept as a measure only what still works if everybody is tired.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose which incidents are examined in depth.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All above a level of damage | Regular case | Fair; near misses are lost |
> | Serious ones and selected near misses | Mature team | Most learning per hour; selection needs judgement |
> | All of them | Few incidents, new system | Fast learning; soon becomes routine paper |

<a id="sec-cause-of-wrong-answers"></a>

## 21.6 Worked Example — Finding the Cause of Wrong Answers

**Context and constraints.** The store assistant answered 9,000 questions a day in 220 stores. It had grown to twelve topics with 5,200 passages. Quality was at 94%, traces had been recorded from the beginning, and the dashboard had nine values. The operations team consisted of four people. On a Monday, two store managers reported strange answers about warranty for electrical devices. The answers sounded right and quoted a page. It was the page for another group of devices.

**Alternatives considered.** The team discussed three ways of searching.

<a id="tbl-21-5"></a>



Table 21.5: Ways of searching for the cause of wrong answers compared

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Follow the first suspicion | Quick if correct | Chosen on Monday, and regretted |
| Switch off the topic and search in peace | Ends the damage | Only done on Thursday |
| Questions in a fixed order | Reliable | Introduced afterwards |



**Outcome.** On Monday, the model was suspected, as the provider had announced a new version. The team checked: the version was fixed and unchanged. On Tuesday, the instruction was suspected. It was made stricter, and the answers became shorter and remained wrong. On Wednesday, somebody claimed that the store employees were using the wrong terms. On Thursday, a fifth store reported, and the topic was switched off. By then, seven values on the dashboard were green, and two were slightly lower than usual. <a href="#fig-21-6">Figure 21.6</a> shows that every rebuild of the 5,200 passages counts what was added and skipped, and that a difference of more than 1% keeps the old index.



<a id="fig-21-6"></a>

![The search after the correction: the first question is whether the passage exists](../../assets/diagrams/rendered/ch21-retailer-cause.png)

*Figure 21.6: The search after the correction: the first question is whether the passage exists*



**Costs and measures.** The search had cost 19 days of work by Friday. The traces were complete. For each wrong answer, there were the question, the five passages found, the model and the answer. All the steps were marked as successful.

**Failure scenario.** On Saturday, a developer looked at one trace for the tenth time and changed her question. She no longer asked why this passage had been found. She asked where the right one was. The page on the warranty for washing machines was in the manual, with the correct date. In the index, it was missing. She counted. The index contained 3,380 passages. There should have been 5,200.

The cause had been twelve days old when the first report came in. On a Wednesday night, the index had been rebuilt because of a new vector model. The provider for the vectors had a limit per hour. After 3,380 passages, it rejected further requests. The job had been written so that it skips a passage in the event of an error and continues. A single broken document should not stop everything. It skipped 1,820 passages, one after the other. At the end, it reported: “Rebuild completed, 0 fatal errors”. The new index went into operation automatically.

The missing passages were not distributed by chance. The documents were processed in the order in which the topics had been added. “Warranty” and the other new topics came last. The assistant did not refuse to answer, because for a question about washing machines, there was still something similar: the page about hand tools. The share of refusals had risen from 6 to 8%. This was one of the two values that were slightly unusual. The fixed questions had also reported a decline, from 30 of 30 to 27 of 30. The threshold for an alarm was 26.

In the seventeen days until the repair, about 2,700 answers had been affected, since most of the missing topics were seldom asked about. In 31 cases, a customer had been refused a free repair or granted one wrongly. All of them were found in the traces and corrected, at a cost of 5,800 euros. The review noted that the trace had contained everything that had happened. It had not contained what had not happened.

The changes were small. The job counts sources and passages before and after, and with a deviation of more than 1%, the new index is not used. “Skipped” is an error of its own, with a number. Each search step in the trace states the version of the index and its size. For each page of the manual, a question is generated from its heading every night, and the page has to be found. The alarm for the fixed questions reacts to two losses. The six questions of triage hang on the wall, and the third one is: does the right passage exist in the index?

In the following spring, 90 passages disappeared after a change of rights in the manual. The nightly check reported it at 04:10. The person on call went back to the previous index at 07:30 and found the cause at 08:20, before the first store opened. In the morning meeting, the matter took one minute. Nobody ordered a dinner this time.

> [!NOTE]
>
> ### Review Checklist — Observability and Production Evaluation
>
> - □ One identifier connects all the steps of a case across all systems.
> - □ Each step states the bundle, and each search the version and size of the index.
> - □ A person who does not know the case can explain an error from the trace in ten minutes.
> - □ Contents are protected more strictly than the structure and are deleted earlier.
> - □ Reports depend on names of the enterprise and not directly on changing conventions.
> - □ A daily sample of real cases is assessed with the same criteria as before the release.
> - □ Somebody reads complete cases every week, together with a specialist.
> - □ Each alarm names a person, a first action and the cases behind it.
> - □ It is monitored that expected things happen, including the monitoring itself.
> - □ Every incident leads to a test case and to a look at other systems.

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- A trace explains if it contains what the model saw, with all versions.
- Common names make questions across several systems possible.
- Quality in operation is measured with the same criteria as before the release.
- Reading complete cases finds what no dashboard is looking for.
- An alarm without a possible action is noise.
- What did not happen has to be counted, since no trace reports it.
- An incident has only been used when other systems have changed too.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  Which fields of a search step are missing in most traces (<a href="#sec-ai-traces">Section 21.1</a>)?
2.  How can conventions be used that are still changing (<a href="#sec-telemetry-standards">Section 21.2</a>)?
3.  When does a signal from user behaviour mislead (<a href="#sec-online-evaluation">Section 21.3</a>)?
4.  Why does the order of the questions in triage matter (<a href="#sec-dashboards-alerts-triage">Section 21.4</a>)?
5.  Why did a complete trace not reveal the cause for six days (<a href="#sec-cause-of-wrong-answers">Section 21.6</a>)?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- Beyer, B. et al. *Site Reliability Engineering*, 2nd ed. O’Reilly, 2026.
- Majors, C. et al. *Observability Engineering*, 2nd ed. O’Reilly, 2026.
- OpenTelemetry. *Semantic Conventions for Generative AI Systems*. Cloud Native Computing Foundation, in development.
- Shankar, S. et al. “Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences”. *UIST*, 2024.
- Shankar, S. et al. “Operationalizing Machine Learning: An Interview Study”. 2022.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Article 73.
- OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications for 2026*. 2025.

<!-- /library -->

---

← [20. Deployment and Release Architecture](ch20-deployment-and-release-architecture.md) · [Contents](../../README.md) · [22. System Governance and Evidence](ch22-system-governance-and-evidence.md) →
