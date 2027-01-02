← [12. Memory and State Architecture](ch12-memory-and-state-architecture.md) · [Contents](../../README.md) · [14. Evaluation Architecture](ch14-evaluation-architecture.md) →

<a id="sec-human-ai-interaction"></a>

# 13. Human-AI Interaction Design

An AI system is only as good as the cooperation it makes possible. A correct answer that nobody believes has no value. A wrong answer that everybody believes has a negative one. Between the two lies the work of design: which form the system takes, how it shows its limits, when it asks and how it hands over. Architects often leave this to the end, or to others. Yet the interface decides which data must be available, how long a step may take and where a person can still intervene. This chapter begins with the forms of interaction. It then deals with trust that matches the quality of the system, and with oversight that is more than a button. It describes the handover between system and person, and the duties of disclosure and accessibility. The closing case concerns the approvals of the returns agent. It shows how eleven careful people learned in four months to decide in four seconds.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - “A person approves it” is the most important safeguard of a design.
> - Users either ignore the system or accept everything it says.
> - Customers have to repeat their story after being passed to an employee.
> - A chat window is planned because the technology suggests one.
> - The system must also work for people with disabilities and for those who do not want AI.

> [!TIP]
>
> ### Key Takeaway
>
> Design the person’s task with the same care as the model’s. Ask people rarely, show them evidence and not conclusions, and give them time and the right to say no. Then measure whether they find the errors. Oversight without this measurement is an assumption.

<a id="sec-interaction-patterns"></a>

## 13.1 Interaction Patterns

The chat window has become the symbol of AI. It is one form among several, and often not the best one. This section compares the forms and their basic rules. <a href="#fig-13-1">Figure 13.1</a> shows that how often, how clear and how serious the task is decides between five forms of interaction, and that every form lets the person correct, undo and report.



<a id="fig-13-1"></a>

![The task decides the form of interaction](../../assets/diagrams/rendered/ch13-patterns.png)

*Figure 13.1: The task decides the form of interaction*



<a id="sec_13_1_1"></a>

### 13.1.1 Forms of Interaction

**Definition.** An interaction pattern describes how people and an AI system take turns: who begins, who sees what, and who decides.

**Purpose.** It connects the task with a form that suits it.

**What it includes.** The five forms in the table. They can be combined, as when a queue contains proposals that open a conversation. The criteria are the frequency of the task, the clarity of the wish, the attention available and the consequences of an error. For each form, one question must be answered: what does the person do if the system is wrong? Existing tools come first. A proposal within the familiar screen is used more than a brilliant assistant in a separate window.

<a id="tbl-13-1"></a>



Table 13.1: Forms of interaction and what each suits

| Form | The person | Suited for |
|:---|:---|:---|
| Conversation | Asks, refines, asks again | Open questions, unclear wishes |
| Suggestion in place | Accepts, changes, ignores | Writing, coding, filling in |
| Prepared form | Checks fields and sends | Frequent tasks with a known result |
| Queue of cases | Works through proposals | Review, approval, exceptions |
| Work in the background | Receives results or reports | Long tasks, monitoring |



**Why it is needed.** The form is usually chosen by the product that was bought. The assistant can converse, so employees must converse. A store employee with a crate in both hands does not want to write a sentence. The person wants to scan a label and see a number. The table takes five minutes, and it often saves a project from building the wrong thing well.

<a id="sec_13_1_2"></a>

### 13.1.2 When Conversation Helps

**Definition.** A conversational interface lets people state their wish in their own words, in writing or by speaking.

**Purpose.** It gives access to functions that would be hard to find or describe in a menu.

**What it includes.** Advantages: no training, any wording, questions in return. Disadvantages: an empty field that does not say what is possible, slow for frequent tasks, results that are hard to compare. A good middle way combines both. The conversation understands the wish, and the result appears as a table, a map or a form with buttons. Speech needs its own design: short answers, a repetition of numbers, an interruption at any time. [Section 19.5 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_5) places these choices within the governance of AI.

**Why it is needed.** “Move my delivery to Thursday” is one sentence in a conversation and seven clicks in a menu. “Show me all orders of the last year” is the reverse. A conversation that reads out a table of twelve rows has misunderstood its strength. The question is not whether people like to talk to machines. It is which step becomes shorter because of it.

<a id="sec_13_1_3"></a>

### 13.1.3 Showing What Is Possible

**Definition.** Capability disclosure shows people at the right moment what the system can do, how well it does it and what it cannot do.

**Purpose.** It creates correct expectations before the first disappointment.

**What it includes.** Three to five real examples instead of an empty field. A clear limit: “I can help with orders and deliveries, not with invoices.” Hints about quality where it varies. The state of the knowledge: “Prices as of this morning.” An honest answer at the limit, with a way forward. Saleema Amershi and others published 18 guidelines for human-AI interaction in 2019. The first two are easily neglected: make clear what the system can do, and how well it can do it.

**Why it is needed.** People test a new assistant with two or three questions. If these lie outside its field, it is considered useless for a long time. If they succeed by chance, it is considered omniscient. Both opinions are formed in one minute and last for months. The first screen is therefore the cheapest place to influence trust.

<a id="sec_13_1_4"></a>

### 13.1.4 Waiting and Progress

**Definition.** Progress design shows what is happening during longer processing, how long it will take and whether an intervention is possible.

**Purpose.** It makes waiting tolerable and early correction possible.

**What it includes.** Under a second: no display is needed. Up to about ten seconds: a sign of activity, or an answer that appears word by word. Longer: named steps, such as “reading three contracts”. Very long: work in the background with a message at the end. A stop button that really stops. Interim results from which a wrong direction can be recognized. No invented steps for entertainment. <a href="ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">Chapter 17</a> treats the time itself.

**Why it is needed.** An agent works for four minutes on the wrong customer. If it shows the name in the first step, somebody notices after five seconds. If it shows a turning circle, everybody waits until the end. Progress is not decoration. It is the cheapest form of supervision, as people look at it voluntarily.

<a id="sec_13_1_5"></a>

### 13.1.5 Correcting and Undoing

**Definition.** Correction paths let people change, reject or reverse a result with little effort.

**Purpose.** They limit the damage of errors and give feedback for improvement.

**What it includes.** Editing instead of only accepting or rejecting. Partial acceptance: three of five proposals. Undo for actions, with a visible period. A way to report an error in one step, at the place where it occurred. A reaction to the report, at least to the person who sent it. The corrections are recorded together with the original, for they are the best test cases that exist (<a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>). The effort for correcting must not exceed the effort for accepting.

**Why it is needed.** A model will always make errors, so a design without correction is a design for a system that does not exist. The proportion of effort is decisive. If acceptance takes one click and rejection takes a form with a reason, people accept. They do not do this out of conviction. They do it at five in the afternoon.

<a id="sec_13_1_6"></a>

### 13.1.6 Speaking in Real Time

**Definition.** A voice assistant holds a spoken conversation, in which listening, answering and interrupting follow the rhythm of people.

**Purpose.** It serves people who cannot or do not wish to type.

**What it includes.** There are two designs. In a *chain*, one model turns speech into text, a second one answers, and a third one speaks. In a *direct* design, one model hears and speaks.

<a id="tbl-13-2"></a>



Table 13.2: Chained and direct speech models compared

| Question | Chain | Direct model |
|:---|:---|:---|
| Checks before the answer | Possible on the text | Harder; mostly alongside or afterwards |
| Record of the conversation | Arises on the way | Must be created separately |
| Tone and interruptions | Are partly lost | Are heard better |
| Changing one part | Simple | Only as a whole |



If rights or obligations are concerned, the chain has one advantage: its answer can be examined before it is spoken. This does not protect against a misheard amount. For amounts, both designs need repetition, confirmation and a check against the system. Your own recordings decide between them.

Time is the hardest requirement. In a study of ten languages, people answered yes/no questions after about 0.2 seconds on average. Machines are far from this. Popoca Moran and colleagues measured three systems in 2026, in Spanish and with a simulated caller. The median time to an answer was between 2.4 and 3.1 seconds, and a call to a tool added about one second. All three missed the target of under one second in <a href="ch17-performance-latency-and-capacity.md#sec_17_1_1">Section 17.1.1</a>. The manufacturers’ own figures were lower than what the listener experienced. Time is therefore measured at the ear, as in <a href="ch17-performance-latency-and-capacity.md#sec-latency-budgets">Section 17.1</a>. A short sentence such as “I am looking that up” bridges a tool call honestly.

Understanding needs tests of its own: names, numbers, dialects, noise. In the same study, the error rate on amounts was about 13% for the two chains and 3% for the direct model. The recordings came from one speaker, so the figures show a direction and not a general rate. Amounts, dates and order numbers are therefore repeated and confirmed. “Aha” is not consent. Binding steps need a clear yes to a question that names the step, or a confirmation by message. The caller hears at the beginning that a machine is speaking (<a href="#sec_13_5_1">Section 13.5.1</a>), and “a person, please” works at any time. Recordings need a legal basis and a period for deletion.

**Why it is needed.** In writing, a pause of three seconds is quick. On the telephone, the customer says “Hello?”, and the assistant takes this for the answer.

<a id="sec_13_1_7"></a>

### 13.1.7 Controls Inside the Conversation

**Definition.** An embedded interface shows a small form, table or picture within the conversation, and people can operate it there.

**Purpose.** It takes over where sentences are a poor means of choosing, comparing or confirming.

**What it includes.** Suitable cases: choosing a date, comparing three products, confirming an address, following a delivery on a map. Everything that needs one word stays text. The control and the conversation share one state. If a person changes the date in the form, the assistant knows it in the next sentence.

The control comes either from the application itself or from a connected tool server. The extension *<span data-source="model-context-protocol-2026-mcp-apps">MCP Apps</span>* describes the second way. The server delivers a small page, and the host shows it in a closed frame without access to the rest. Each tool call goes through the host, which decides which tools the page may use. The host also limits the outside addresses from which the page may load content. Support differs between hosts, so every control needs a text version.

Four rules apply. The person can see who offers the control. Buttons say what they do, with the amount. Whatever has an effect is confirmed and checked by the system, as with any other call (<a href="#sec_13_3_2">Section 13.3.2</a>). The control works with a keyboard and a screen reader (<a href="#sec_13_5_3">Section 13.5.3</a>).

**Why it is needed.** “The 14th, no, the Thursday after that, if possible in the morning” is a sentence for a calendar. Three rounds of questions produce a date, and it is the wrong week. A page from a stranger inside a trusted conversation, however, inherits this trust. This is why the frame is closed and the sender visible.

**Example.** The first version of the store assistant was a chat window. Employees typed 11 words on average, with one thumb, standing. After six weeks, the team evaluated the questions. Four topics accounted for 70% of them. For these, it built four large buttons, each followed by scanning a product. The conversation remained for everything else. The median time to an answer fell from 34 seconds to 9. The number of questions rose by half. The model had not been changed at all. The most grateful comment came from a colleague with large hands: “Now I hit the right key.”

> [!WARNING]
>
> ### Common Pitfall
>
> Chat as the default. Every function receives a conversation, as the demonstration was impressive. In daily work, employees write the same sentence forty times. Watch five users for an hour before you decide. If the wish is always the same, it deserves a button.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where users meet the system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Within the existing application | Known task, frequent use | High use, little training; depends on the application |
> | Separate assistant | Many sources, open questions | Free design; must be sought out, context is missing |
> | In the background with results | Long or regular tasks | Relieves people; errors are noticed late |

<a id="sec-calibrating-trust"></a>

## 13.2 Calibrating Trust

People should rely on a system exactly as much as it deserves. This section shows how design supports this balance and how it can be measured. <a href="#fig-13-2">Figure 13.2</a> shows that the person’s behaviour is compared with the true quality, and that trusting too much or too little changes the presentation, not the person.



<a id="fig-13-2"></a>

![Trust should follow quality, not impression](../../assets/diagrams/rendered/ch13-trust.png)

*Figure 13.2: Trust should follow quality, not impression*



<a id="sec_13_2_1"></a>

### 13.2.1 Appropriate Reliance

**Definition.** Appropriate reliance means that people follow the system when it is right and do not follow it when it is wrong.

**Purpose.** It replaces the aim of “more trust” with one that can be verified.

**What it includes.** Two errors: too much reliance and too little. Raja Parasuraman and Victor Riley called them misuse and disuse of automation in 1997. John Lee and Katrina See described in 2004 how trust should match the capabilities of a system. Trust arises from experience, appearance and what colleagues say. It is slow to build, and it falls quickly after a visible error. It also differs by task: the same system may deserve trust for deliveries and none for allergens.

**Why it is needed.** Projects like to report acceptance. “92% of the proposals were accepted.” This number is only good if 92% were right. If 80% were right, it describes a problem. The aim is not that people believe the system. The aim is that they can tell when to believe it.

<a id="sec_13_2_2"></a>

### 13.2.2 Expressing Uncertainty

**Definition.** Uncertainty communication shows people how reliable a particular result is, in a form on which they can act.

**Purpose.** It directs attention to the places where it is needed.

**What it includes.** Signals from measurement: agreement of sources, results of rules, values of a calibrated model. Few levels with a meaning: “confirmed by the order system”, “derived from the description”, “not found”. Highlighting of uncertain fields instead of one value for the whole. No percentages without calibration (<a href="ch09-predictive-ml-solutions.md#sec-predictive-ml">Chapter 9</a>). Language models sound equally certain in every case, so their own statement about their certainty is a weak signal. An instruction for action beside every level.

**Why it is needed.** “Confidence 87%” looks scientific and helps nobody. What should the employee do at 87, and what at 84? “Weight could not be read, please check” is a clear task. If everything is marked as uncertain, the marking is ignored. An honest system is certain about most things and says precisely where it is not.

<a id="sec_13_2_3"></a>

### 13.2.3 Reasons and Sources

**Definition.** A useful explanation gives people what they need to verify a result in their situation.

**Purpose.** It enables checking and does not merely persuade.

**What it includes.** The passage in the source, opened at the right place. The data that were used, with their date. The rule that applied. What would have led to another result. The depth depends on the reader: one line for the customer, evidence for the employee, the trace for the investigation. The text in which a model describes its own reasoning is not evidence. It was generated like any other text and may differ from what led to the result.

**Why it is needed.** Explanations have a side effect. They sound reasonable, and people check less. Studies have found that explanations can raise agreement with wrong advice as well as with right advice. A link that can be checked in three seconds is better than a paragraph that convinces. The test of an explanation is simple: do users recognize more errors with it than without it?

<a id="sec_13_2_4"></a>

### 13.2.4 Thinking First

**Definition.** Cognitive forcing is a design that makes people form their own judgement before they see or adopt the proposal of a system.

**Purpose.** It keeps attention awake where errors are serious.

**What it includes.** Own assessment first, then the proposal. Showing the proposal only on request or after a short delay. A question about one critical detail: “Which date is on the label?” Two options with their differences instead of one recommendation. In 2021, Zana Buçinca and others showed that such measures reduce excessive reliance better than explanations. Users liked them less. They therefore belong only at points where an error is expensive.

**Why it is needed.** Whoever sees an answer first can no longer think without it. The proposal becomes the starting point, and the examination becomes a search for confirmation. For a list of birthday greetings, this does not matter. For the assessment of an applicant or a safety report, it does. A little friction at the right place is a feature, even if it lowers the satisfaction score.

<a id="sec_13_2_5"></a>

### 13.2.5 Measuring Reliance

**Definition.** Reliance measurement compares the behaviour of people with the actual quality of the proposals.

**Purpose.** It shows whether trust and quality match.

**What it includes.** The four cases in the table, obtained from a sample with a known truth. The quality of the team of person and system, compared with each alone. Time per decision. Differences between beginners and experienced people. A repetition after some months, since habits change. The measurement concerns the design and not individuals. Employee representatives should be involved before it begins, and results are evaluated by group.

<a id="tbl-13-3"></a>



Table 13.3: Reliance measured against the system’s correctness

|                       | System was right    | System was wrong  |
|:----------------------|:--------------------|:------------------|
| Person followed       | Good cooperation    | Too much reliance |
| Person did not follow | Too little reliance | Good supervision  |



**Why it is needed.** It is commonly assumed that person plus system is better than either. This is often not the case. People overrule correct proposals and accept wrong ones, and the result may be worse than the system alone. Only the table reveals this. The two fields that nobody reports, too much and too little reliance, are the interesting ones.

**Example.** The planners of fresh goods at head office could overrule the proposed quantities, and they did so in 18% of the cases. Their changes were less successful than those of the store managers in <a href="ch09-predictive-ml-solutions.md#sec-predictive-ml">Chapter 9</a>, who knew local events. The team examined 1,000 of these changes. In 41%, the change improved the result, mostly before local festivals and in bad weather. In 59%, it made the result worse. The changes were not forbidden. Instead, the screen now asks for one of five reasons and shows what the planner’s last ten changes with this reason had achieved. After three months, planners changed only 9% of the quantities. Of these changes, 68% were improvements. Nobody had been told to trust the system more. They had been shown when they knew better.

> [!WARNING]
>
> ### Common Pitfall
>
> Trust as a campaign. Use is low, so posters, training and a friendly name are to increase acceptance. Perhaps the employees are right. First measure the quality for their cases, then the reasons for rejection. A system that earns trust needs little advertising, and one that does not should not receive any.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a proposal is presented.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Result with source | Quick checks, moderate consequences | Fast; is checked less with time |
> | Result with marked doubts | Quality varies within one result | Directs attention; needs reliable signals |
> | Own judgement first | Serious, rare decisions | Fewer adopted errors; slower and less popular |

<a id="sec-oversight-approval-points"></a>

## 13.3 Oversight and Approval Points

“Human in the loop” stands in nearly every concept. This section turns the phrase into a task that a person can actually fulfil.

At enterprise level, the *Enterprise AI Governance Handbook* covers the forms and conditions of human oversight that works in [Section 14.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch14-responsible-ai-policies-and-controls.md#sec-human-oversight-works). At software level, the *AI Software Engineering Handbook* covers the proposal-and-approval pattern in a component in [Section 5.5.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch05-model-backed-components-and-boundaries.md#sec_5_5_3). <a href="#fig-13-3">Figure 13.3</a> shows that consequence, reversibility and number choose the form of oversight, and that planted errors test whether any of them works.



<a id="fig-13-3"></a>

![Four forms of oversight, chosen by consequence and number](../../assets/diagrams/rendered/ch13-oversight.png)

*Figure 13.3: Four forms of oversight, chosen by consequence and number*



<a id="sec_13_3_1"></a>

### 13.3.1 Choosing the Point

**Definition.** An oversight point is a place in the sequence at which a person can influence the result with information, time and authority.

**Purpose.** It places human attention where it has the greatest effect.

**What it includes.** The four forms in the table. Criteria: severity, reversibility, number of cases, recognizability of an error. An approval only makes sense if the person can recognize the error with the available information. Otherwise, a rule or a second system is needed at this point. For high-risk systems, Article 14 of the <span data-source="eu-regulation-2024-1689">AI Act</span> requires oversight by people who understand the limits of the system. They must be able to disregard its output and to stop it. This applies from 2 December 2027 at the earliest. The article names the tendency to rely automatically on the output explicitly.

<a id="tbl-13-4"></a>



Table 13.4: Points of human involvement and what each suits

| Form | How it works | Suited for |
|:---|:---|:---|
| Approval before | Nothing happens without consent | Few, serious, irreversible cases |
| Delay with objection | Happens unless somebody stops it | Medium consequences, reversible for a time |
| Sample afterwards | A share is examined later | Many small, reversible cases |
| Alarm on measures | A person comes when values change | Large numbers, statistical errors |



**Why it is needed.** Approval is the most expensive form and is chosen most often, because it feels safe. With ten cases a day it works. With 600, it becomes a ritual. The other three forms are not weaker. For many small cases, a sample with consequences finds more errors than an approval of all, since somebody really looks.

<a id="sec_13_3_2"></a>

### 13.3.2 The Approval Request

**Definition.** An approval request presents a planned action so that a person can make a well-founded decision in a short time.

**Purpose.** It makes consent an examination and not a formality.

**What it includes.** What will happen, in one sentence with amount and recipient. Why, with the original evidence and not only the conclusion. What is unusual about this case. What cannot be reversed. Equal effort for consent and refusal, and no button selected in advance. Further possibilities: change, ask, pass on. A rule for silence: nothing happens, or a deputy takes over. The action carried out is exactly the one that was shown, down to the last parameter. [Section 20.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents) covers the technical side of confirmations.

**Why it is needed.** “The agent wants to execute *update_record*. Allow?” No one can answer this question, so everyone says yes. An approval request is a small piece of editorial work. Whoever writes it must know what a sensible person would look for. If that cannot be said, the approval has no content, and the risk remains with the enterprise.

<a id="sec_13_3_3"></a>

### 13.3.3 Load and Habituation

**Definition.** Approval fatigue is the decline in attention when people have to confirm many similar requests that are almost always correct.

**Purpose.** Knowing it prevents a safeguard from existing only on paper.

**What it includes.** Causes: too many requests, few errors, time pressure, no feedback. Signs: a rate of consent close to 100%, a few seconds per case, series of confirmations. Anthropic reported in March 2026 that users of its coding agent accepted 93% of the permission prompts. It named the fatigue as a reason for a different design. Countermeasures: fewer requests through better limits, grouping of similar cases, an upper limit per hour, alternation of tasks. An appeal to be careful is not among them.

**Why it is needed.** The hundredth request looks like the ninety-nine before it. The brain is efficient and stops reading. This is not a weakness of character. It happens to pilots, radiologists and administrators alike. If a design depends on a person remaining alert against the evidence of their own experience, the design is at fault and not the person.

<a id="sec_13_3_4"></a>

### 13.3.4 Keeping the Ability

**Definition.** Skill retention keeps people able to assess and to take over the work that a system does on ordinary days.

**Purpose.** It ensures that supervision and fallback do not become empty words.

**What it includes.** Regular work without the system, for example one day a month. Cases that go directly to people. Exercises for an outage. Training with difficult and wrong examples. Time for beginners to learn the basics before they supervise. Lisanne Bainbridge described the irony in 1983: automation leaves people the difficult cases, and takes away the practice they would need for them. Forty years later, this applies to texts, analyses and code as well.

**Why it is needed.** A person who has not processed a return for a year can no longer recognize that one is odd. The person approves, because there is no feeling for what is normal. New colleagues never acquire it. The loss does not appear in any measure, until one day the system is down and nobody remembers how the work was done.

<a id="sec_13_3_5"></a>

### 13.3.5 Proving Oversight

**Definition.** Oversight evidence is measured proof that the people responsible recognize errors and intervene.

**Purpose.** It distinguishes effective oversight from documented presence.

**What it includes.** Planted errors in ongoing operation: known wrong cases, announced in general and not individually. The share that is found. Time per decision and its distribution. The rate of refusals and changes. Conversations about missed cases without blame. Consequences for the design if the share is too low. A minimum value, below which the action falls back to a lower level of autonomy. Self-assessment does not count. In a study of 2026, people who missed a hidden defect in the work of a coding agent were mostly highly confident.

**Why it is needed.** Oversight is a control like any other, and controls are tested. No one would install a smoke detector and never press the button. In the same study, checks were often general, such as running an example again. They could not have found the defect. The question is not whether people look. It is whether what they do can find this kind of error.

**Example.** Employees checked the texts that the assistant had written for customers with complaints. For two weeks, the team planted 40 errors among 2,600 texts: wrong amounts, a promise too much, a confused name. The employees found 63%. Wrong names were found nearly always, and wrong amounts only in one third of the cases. The reason was visible on the screen. The amount in the order stood on a different tab. The team placed both amounts side by side and let code mark differences. The share rose to 90%. Nobody had been trained. The error had been impossible to see, and now it was possible.

> [!WARNING]
>
> ### Common Pitfall
>
> The person as a liability shield. The model is not reliable enough, so “a human checks everything”. The person receives 400 cases a day, no evidence and the responsibility. Calculate the minutes per case before you write the sentence. If they are not enough, choose a smaller purpose or a different form of control.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the oversight for an action of an agent.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Approval of each case | At most a few dozen a day per person | Strong if there is time; breaks down with volume |
> | Delay with a right to object | Effect can be held back for hours | Attention for the unusual; needs good selection of cases |
> | Limits, samples and alarms | Large numbers, small amounts | Scales; damage up to the limit is accepted |

<a id="sec-handover-people-systems"></a>

## 13.4 Handover Between People and Systems

No system solves everything. The quality of the transition decides how the whole is judged. This section describes the reasons, the content and the way back. <a href="#fig-13-4">Figure 13.4</a> shows the five triggers for a handover, the package built from the state, and that the system continues only after the person has accepted and decided.



<a id="fig-13-4"></a>

![A handover is complete when the receiver has accepted it](../../assets/diagrams/rendered/ch13-handover.png)

*Figure 13.4: A handover is complete when the receiver has accepted it*



<a id="sec_13_4_1"></a>

### 13.4.1 When to Hand Over

**Definition.** Handover criteria determine in which situations a case passes from the system to a person.

**Purpose.** They make the transition predictable and not a last resort.

**What it includes.** The reasons in the table, each with a signal and a deadline. The wish for a person is always sufficient, at the first request and without persuasion. Rules in code for topics that never belong to the system, such as threats, accidents or bereavement. A limit for attempts: after two unsuccessful ones, the case goes on. The threshold is adjusted with data. Handing over too early costs time, and handing over too late costs customers.

<a id="tbl-13-5"></a>



Table 13.5: Reasons and signals for handing over to a person

| Reason      | Signal                        | Example                        |
|:------------|:------------------------------|:-------------------------------|
| Wish        | Person asks for a human       | “I want to speak to someone”   |
| Topic       | Rule or classification        | Injury caused by a product     |
| Limit       | Mandate does not suffice      | Refund above the limit         |
| Doubt       | Contradictory or missing data | Two orders fit the description |
| No progress | Repetition, two attempts      | Same question a third time     |



**Why it is needed.** Without criteria, the model decides whether it gives up. Models rarely give up. They try again politely, a fourth and a fifth time. What looks like patience is the most frequent complaint about such systems. A good assistant knows its limits, and a good architecture does not rely on this and counts to two.

<a id="sec_13_4_2"></a>

### 13.4.2 What Is Handed Over

**Definition.** The handover package contains everything that the receiving person needs in order to continue without asking again.

**Purpose.** It protects customers from repetition and employees from searching.

**What it includes.** Identity and whether it has been verified. The matter in one sentence. What has been done and what has been promised. The open question. The evidence. The mood, if it matters, as a fact: “third contact in two days”. Generated from state (<a href="ch12-memory-and-state-architecture.md#sec-memory-state">Chapter 12</a>), with links to the originals. On one screen, in fixed order. What the system has not checked is stated as well. The complete conversation is available but not required reading.

**Why it is needed.** “How may I help you?” is the wrong first sentence after ten minutes with an assistant. The person has explained everything, and nobody listened. A package with six lines allows a different sentence: “I see that the lamp arrived broken and that you need it by Saturday.” The customer notices the difference immediately and forgives the assistant.

<a id="sec_13_4_3"></a>

### 13.4.3 The Receiving Side

**Definition.** Receiving capacity comprises the people, times and skills that are available for the cases handed over.

**Purpose.** It ensures that somebody is standing behind the door.

**What it includes.** Planning of quantities: the share of handovers times the volume, by hour. Skills, since the remaining cases are more difficult than the average before. More time per case, and correspondingly adjusted targets. An honest statement outside service hours: when will somebody answer, and through which channel? A priority for urgent cases. A stop for new promises when the queue is full. The load on people who now only receive difficult and angry cases.

**Why it is needed.** The business case calculates that the assistant solves 60%, and the team is reduced by 60%. The remaining 40% take twice as long, for the simple cases are gone. The queue grows, and customers hear music for 20 minutes. The system is then regarded as a failure, although it did exactly what was promised.

<a id="sec_13_4_4"></a>

### 13.4.4 The Way Back

**Definition.** The return path lets a system continue after a person has decided or completed a step.

**Purpose.** It limits human work to what only people can do.

**What it includes.** A decision in fields and not only as a note, so that code can continue. The system carries out what was decided and informs the customer. It does not discuss the decision again. The person can also keep the case. A clear display of who is in charge at the moment. A deadline: without a decision, the case goes to a deputy, and the customer receives an interim message. The reasons for the decision are collected as material for rules and tests.

**Why it is needed.** Many designs know only one direction. The employee decides in ten seconds that the refund is justified, and then spends six minutes entering it into three systems. The assistant could do this. Conversely, a case can fall into a gap when both believe that the other has it. Exactly one party must be in charge at every moment, and everyone must be able to see which.

<a id="sec_13_4_5"></a>

### 13.4.5 Responsibility at the Boundary

**Definition.** Responsibility allocation determines who answers for a result to which both a system and a person have contributed.

**Purpose.** It prevents blame from landing with whoever touched the case last.

**What it includes.** For each decision: who owns the rule, who owns the system, who decides on the individual case? A person answers for what could be recognized and influenced. The owner of the process answers for the design, including the time available. Records show what the person saw at the time. Madeleine Clare Elish described in 2019 how people at the end of an automated chain absorb the blame like the crumple zone of a car. A report by Data & Society of July 2026 applies this to agents and demands shared oversight by builders and operators.

**Why it is needed.** After an error, the record states: “Approved by M. K., 14:32:07.” Formally, the case is closed. In truth, M. K. had four seconds, no photo and 80 further cases. If responsibility falls on such a person, nothing changes in the design, and good people leave the team. An investigation should therefore always ask what the screen showed.

**Example.** In its first months, the order assistant handed over 19% of its conversations. Employees received the history, 31 messages on average, and read it for two minutes while the customer waited. The team replaced it with a package of six lines from the stored state. It also changed the sequence: the customer is asked whether a call within the hour is suitable. The time per case fell from 9.5 to 6 minutes. The share of customers who had to explain their matter again fell from 58% to 7%. A further finding was unexpected. In 14% of the handovers, the employee only pressed one button to approve. These cases now return to the assistant, which completes them.

> [!WARNING]
>
> ### Common Pitfall
>
> The hidden exit. The way to a person exists, but it appears only after the fourth attempt and in small print. The share of automated cases rises, and so does the number of those who give up. Measure repeated contacts and terminations as well, and show the way to a person from the beginning.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a case reaches a person.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Directly, during the conversation | Urgent, emotional, person is waiting | Best experience; requires staff at every hour |
> | Callback at an agreed time | Most service cases | Plannable; the promise must be kept |
> | Case in a queue with a message | Not urgent, examination necessary | Efficient; status must remain visible |

<a id="sec-disclosure-accessibility"></a>

## 13.5 Disclosure and Accessibility

People have a right to know with whom they are dealing, and to be able to use what is offered. This section connects the legal duties with good design.

At enterprise level, the *Enterprise AI Governance Handbook* covers the duty to tell people that it is AI and to mark content in [Section 14.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch14-responsible-ai-policies-and-controls.md#sec-transparency-marking). <a href="#fig-13-5">Figure 13.5</a> shows that the person is told at first contact, sees the origin of each contribution and always has another way to reach the goal.



<a id="fig-13-5"></a>

![Disclosure, access and an alternative belong together](../../assets/diagrams/rendered/ch13-disclosure.png)

*Figure 13.5: Disclosure, access and an alternative belong together*



<a id="sec_13_5_1"></a>

### 13.5.1 Saying That It Is an AI

**Definition.** Interaction disclosure informs people that they are dealing with an AI system and not with a person.

**Purpose.** It allows them to judge statements correctly and to choose another way.

**What it includes.** Article 50 of the <span data-source="eu-regulation-2024-1689">AI Act</span> has required this since 2 August 2026, unless it is obvious from the circumstances. The information is given at the latest at the first contact, clearly and accessibly. In practice: a name that does not sound like a colleague, a sentence at the beginning and a permanent sign. On the telephone, it is spoken. When a person takes over, this is said as well. The question “Are you a human?” always receives a true answer, ensured by a test. [Section 14.3 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch14-responsible-ai-policies-and-controls.md#sec-transparency-marking) describes the duty and [Section 11.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline) its legal background.

**Why it is needed.** Customers do not mind an assistant. They mind having been deceived. A name, a photograph and “I am typing …” save no time and cost trust as soon as the deception is noticed. Openness also has a practical advantage. People formulate their wishes more clearly to a machine and expect less small talk.

<a id="sec_13_5_2"></a>

### 13.5.2 Showing the Part Played by AI

**Definition.** Contribution disclosure shows which part of a content or decision comes from an AI system.

**Purpose.** It lets readers and those affected assess the result and ask questions.

**What it includes.** Internally: a sign on proposals, summaries and automatically filled fields, which disappears only after a check. Externally: a notice on synthetic images, sound and video, and machine-readable marking by the provider. For decisions: that a system was involved, on which data, and how one can object. Article 86 of the <span data-source="eu-regulation-2024-1689">AI Act</span> gives people affected by certain high-risk decisions a right to an explanation. The information must be generated during operation, for it cannot be reconstructed afterwards.

**Why it is needed.** A summary is copied into a report, the report into a presentation. In the end, a machine’s guess stands before the board as a fact. The sign would have prevented this, had it not been lost at the first copy. The origin is an attribute of the data, like the date. It must be passed on by the architecture, as people do not think of it.

<a id="sec_13_5_3"></a>

### 13.5.3 Accessible by Design

**Definition.** Accessibility means that people with disabilities can perceive, understand and operate a system equally well.

**Purpose.** It excludes nobody and improves use for all.

**What it includes.** The Web Content Accessibility Guidelines (<span data-source="w3c-2023-web-content-accessibility">WCAG</span>) 2.2, level AA, as the basis. The <span data-source="eu-directive-2019-882">European Accessibility Act</span> has applied since June 2025, for online shops among others. The European standard <span data-source="etsi-2026-en-301-549">EN 301 549</span>, version 4.1.1 of September 2026, refers to WCAG 2.2. Its citation in the Official Journal was still pending in December 2026. Particular to AI interfaces: text that appears gradually must not overwhelm a screen reader. New messages are announced. Time limits can be extended. Every spoken function can be used in writing, and vice versa. Unusual pronunciation and spelling belong in the evaluation. Generated content also needs alternative texts and a structure.

**Why it is needed.** A good assistant can be a great relief for people with disabilities. It reads aloud, describes pictures and replaces a complicated form. A bad one is a new wall, for speech recognition that does not understand somebody who stutters excludes this person completely. The average in the evaluation does not show this. A test with five affected people shows it in one morning.

<a id="sec_13_5_4"></a>

### 13.5.4 Tone and Influence

**Definition.** Tone guidelines determine how a system speaks and which means of influence it may not use.

**Purpose.** They protect the dignity and the freedom of decision of the users.

**What it includes.** Plain language, short sentences, no jargon. Apologies only with a consequence. No feigned feelings, no “I am sad that you are leaving”. No pressure by scarcity, and no concealment of an alternative. Agreement is not kindness: the system contradicts when something is wrong. Article 5 of the <span data-source="eu-regulation-2024-1689">AI Act</span> prohibits manipulative techniques that cause considerable harm. The enterprise’s own limit should lie far below this. Special care with children, and with people in distress. Rules are tested with examples like any other requirement.

**Why it is needed.** Models are trained on approval and tend to please. A customer says that the product is surely suitable for a baby, and the assistant agrees in a friendly manner. In sales, politeness and truth sometimes have different interests. The rule has to be written before the situation occurs, because afterwards the turnover speaks for the wrong side.

<a id="sec_13_5_5"></a>

### 13.5.5 Another Way

**Definition.** An alternative path gives people the possibility of reaching their goal without the AI system.

**Purpose.** It preserves choice and keeps the enterprise able to act.

**What it includes.** A telephone number, a form or a counter, with reasonable effort. The same rights and prices in every channel. Employees can work without the assistant if they have good reasons. The alternative is the same as the fallback in an outage (<a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">Chapter 19</a>), so it is kept alive by regular use. The reasons for choosing it are asked and evaluated. Tests with people who are not part of the project: older customers, new employees, people with another first language.

**Why it is needed.** Some people cannot use an assistant, and some do not want to. Others have a case for which it was not made. If the only door is closed to them, they are lost as customers or come back as a complaint. The alternative is not a concession to the past. It is a sensor: whoever takes it shows where the system fails.

**Example.** Before the launch of the customer assistant, the retailer invited nine people for a morning, four of them with a disability. A blind customer heard the answer three times, since each new word made the screen reader begin again. An older customer did not find the way to a person, although it was “clearly visible”, as a grey symbol. A man who stutters was interrupted by the voice version after every pause. The team corrected 14 points in three weeks. The answer is now announced once, when it is complete. The way to a person is a button with words. The pause for speaking can be set from one to six seconds, and a third of all customers use the longer setting.

<a id="sec_13_5_6"></a>

### 13.5.6 Marking Generated Content

**Definition.** Content marking attaches to a generated image, sound, video or text a sign of its origin that a machine can read, and that survives as much handling as possible.

**Purpose.** It lets others recognize generated content, and it lets the enterprise recognize what others send to it.

**What it includes.** Three techniques work together. *Signed metadata* records who made the content and with which tool. The <span data-source="ccpa-2026-c2pa-technical-specification">C2PA</span> specification of the Coalition for Content Provenance and Authenticity defines such manifests, called Content Credentials; version 2.5 appeared in October 2026. *Watermarks* hide a signal in the pixels, the sound or the choice of words. *Fingerprints* store a hash of the content with the provider, so that a copy can be looked up later. Metadata is exact but is often removed when a file is uploaded or converted. A watermark survives more, and cropping, compression or rewording weaken it. Watermarks in text are the weakest.

Article 50(2) of the <span data-source="eu-regulation-2024-1689">AI Act</span> requires providers of generative systems to mark output in a machine-readable way. <a href="#sec_13_5_2">Section 13.5.2</a> shows the notice for people, and the *Enterprise AI Governance Handbook* gives the dates in [Section 11.1.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec_11_1_4). The architecture has two directions. Outgoing: marking happens in the service that generates, not in each application, and it is tested after the usual processing steps. Incoming: a missing mark proves nothing, because marks are lost or never applied. A present mark is a clue, and a suspicious case still goes to a person.

<a id="tbl-13-6"></a>



Table 13.6: Market examples of marking generated content (December 2026)

| Technique | Examples | What to check |
|:---|:---|:---|
| Signed metadata | C2PA Content Credentials; IPTC digital source type | Whether the publishing chain keeps the manifest |
| Watermark for images and video | <span data-product="google-synthid">Google SynthID</span>; <span data-product="meta-video-seal">Meta Video Seal</span> (open source); <span data-product="trustmark">TrustMark</span> (open source) | Robustness after cropping and compression |
| Watermark for text | <span data-product="synthid-text">SynthID Text</span> (open source) | Strength falls with short or edited text |
| Detection services | Offers of the model providers and of specialized firms | Error rates on your own material |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Why it is needed.** Customers can now produce a convincing photo of a broken product in seconds. Marketing publishes generated images every week. Without marking, the enterprise cannot meet its duty for the first and cannot defend itself against the second. With marking alone, it believes it can, and a stripped file passes as genuine.

**Example.** The returns assistant received about 2,100 photos of damaged goods a month. A review of one month found 14 photos with a provider’s watermark and 3 with Content Credentials naming an image generator. All 17 cases went to people, and 11 were confirmed as fraud. Two weeks later, the same customers sent screenshots of generated images, without any mark. The team kept the check, and it added order history and delivery data as the main evidence. The mark had become one clue among several, which was its proper place.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating “no mark” as “genuine”. Most tools apply no mark, and the common processing removes many. Use a found mark to raise attention, never a missing one to lower it.

> [!WARNING]
>
> ### Common Pitfall
>
> Disclosure in the terms of use. Somewhere on page 14, it says that automated systems may be used. This fulfils no duty and informs nobody. Put the notice where the conversation begins, in one sentence that a child understands, and say at once what the other way is.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the presence of AI is made visible.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Notice at the start and permanent sign | Conversation with customers | Clear and simple; must exist in every channel |
> | Mark on each contribution | Documents, proposals, mixed work | Precise; must survive copying and export |
> | Explanation on request | Decisions about people | Depth where needed; data must be stored in advance |

<a id="sec-approvals-returns-agent"></a>

## 13.6 Worked Example — Approvals for the Returns Agent

**Context and constraints.** After the incident with the divided refunds (<a href="ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a>), every refund above 20 euros needed the consent of an employee. This concerned about 620 cases a week. Eleven employees of customer service took on the task beside their other work. The legal department had made a condition: a person decides. Customers were to receive an answer on the same day. The team had six weeks and wanted to use the existing case system.

**Alternatives considered.** Three forms were compared in a workshop with the employees.

<a id="tbl-13-7"></a>



Table 13.7: Forms of approval compared for the returns agent

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Employee examines the case from the beginning | Independent judgement | Rejected: 8 minutes per case, no relief |
| Second model approves | Fast, any number | Rejected: no person decides |
| Summary with approval button | About one minute per case | Chosen |



**Outcome.** Each request showed the customer, the amount, a summary of three sentences and a line of green ticks: order found, photo checked, policy applied. One click on “Approve” was sufficient. A refusal required a reason with at least 20 characters. The queue displayed the number of open cases and the average time. <a href="#fig-13-6">Figure 13.6</a> shows that sorting the 620 weekly refunds by amount and evidence left about 140 for a person, who then took 41 seconds and found 17 of 20 planted errors instead of 3.



<a id="fig-13-6"></a>

![Approvals before and after the redesign](../../assets/diagrams/rendered/ch13-retailer-approvals.png)

*Figure 13.6: Approvals before and after the redesign*



**Costs and measures.** The introduction cost 38,000 euros. Customers received their answer after three hours on average. In the first week, employees took 52 seconds per case and refused 6%. In the fourth month, they took four seconds and refused 0.6%. The report to the board interpreted this as progress: the agent had improved, and the employees had become faster. The audit file noted “100% human decision”.

**Failure scenario.** An employee returned from three weeks of holiday and opened the queue. The third case concerned a coffee machine with a broken lid. She opened the photo, which hardly anybody did any more, as it required two further clicks. It showed a pair of children’s shoes. The next photo belonged to a different case as well. Six weeks earlier, a carrier had changed the numbering of its pictures. Since then, the tool had returned a wrong photo for some parcels. The agent had looked at each one, found a “damaged item” and set a green tick.

The search found 288 refunds with a wrong photo, 24,900 euros in total. All of them had been approved. In 191 cases, the refund turned out to be justified all the same. In 97 cases, worth 8,300 euros, it was not. The records contained the names of eight employees. The first reaction in the management meeting was a reminder to be more careful. The head of customer service then asked everyone in the room to work through 30 cases from the queue. Two of the 30 were wrong. Nobody in the room found both, and the fastest participant had been the chief financial officer.

After this, the question was no longer who had made mistakes. The screen had shown conclusions in place of evidence. Saying yes had cost one click, and saying no a composition. The display of the average time had set a pace that nobody had ordered. And 99 of 100 requests had been correct, so that reading had never been worthwhile.

The redesign began with the number. Refunds between 20 and 150 euros with consistent evidence are now carried out after four hours, unless somebody objects. One in twenty of them is examined afterwards. Only cases above 150 euros, with contradictions or with an unusual pattern still need consent, about 140 a week. These show the photo beside the product picture and the customer’s words beside the policy. Both answers are the same size and one click away. An hour contains at most 20 approvals. Every week, five wrong cases are planted, and the team discusses the results on Fridays.

The median time is now 41 seconds. Employees refuse 7% and change a further 9%. Of 20 planted errors in the first month, they found 17. With the old screen, it had been three. Code now compares the product in the photo with the order, so that this particular error no longer reaches a person. The legal department agreed after it had seen both figures. The lawyer remarked that the old solution had fulfilled the condition word for word. A person had decided every case. It had only been forgotten that deciding takes time.

> [!NOTE]
>
> ### Review Checklist — Human-AI Interaction Design
>
> - □ The form of interaction was chosen by observing the task and not by the product.
> - □ The first screen shows examples and limits.
> - □ Correcting costs no more effort than accepting.
> - □ Reliance was measured with cases in which the system was wrong.
> - □ Each oversight point has a form that suits its number of cases.
> - □ Approval requests show evidence, and consent and refusal need the same effort.
> - □ Planted errors show whether the people responsible find them.
> - □ Every handover contains a package from stored state, and somebody accepts it.
> - □ People learn at the first contact that they are dealing with an AI.
> - □ People with disabilities tested the system, and another way exists.
> - □ Voice assistants are measured at the ear, repeat amounts and give way to a person at once.
> - □ Controls in the conversation show their sender, have a text version and work without a mouse.

*Developed as a case:* [A limit is not a format](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/returns-agent/index.html).

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- A chat window is one form among several, and frequent tasks deserve a shorter one.
- The aim is not more trust but trust that matches quality.
- Explanations help if they make checking easier, and harm if they only persuade.
- Approval works for few cases, while samples, delays and alarms work for many.
- Consent close to 100% within seconds is a warning and not a success.
- A handover needs a package, a receiver and a way back.
- Openness, accessibility and an alternative are requirements for the architecture.
- In spoken conversation, waiting time and misheard numbers decide, so both are measured and confirmed.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  For which tasks is a conversation the wrong form (<a href="#sec-interaction-patterns">Section 13.1</a>)?
2.  Why is a high acceptance rate not a sign of quality (<a href="#sec-calibrating-trust">Section 13.2</a>)?
3.  How can oversight be proven (<a href="#sec-oversight-approval-points">Section 13.3</a>)?
4.  What belongs in a handover package (<a href="#sec-handover-people-systems">Section 13.4</a>)?
5.  Why did eight employees approve refunds with a wrong photo (<a href="#sec-approvals-returns-agent">Section 13.6</a>)?

<a id="sec_13_8"></a>

## 13.8 Further Reading

<!-- library:further-reading ch13 -->

- Coalition for Content Provenance and Authenticity. *C2PA Technical Specification*, version 2.5. October 2026.
- Amershi, S. et al. “Guidelines for Human-AI Interaction”. *CHI Conference on Human Factors in Computing Systems*, 2019.
- Google PAIR. *People + AI Guidebook*.
- Parasuraman, R. and Riley, V. “Humans and Automation: Use, Misuse, Disuse, Abuse”. *Human Factors*, 39(2), 1997.
- Lee, J. D. and See, K. A. “Trust in Automation: Designing for Appropriate Reliance”. *Human Factors*, 46(1), 2004.
- Bainbridge, L. “Ironies of Automation”. *Automatica*, 19(6), 1983.
- Buçinca, Z., Malaya, M. B. and Gajos, K. Z. “To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making”. *Proceedings of the ACM on Human-Computer Interaction*, 5(CSCW1), 2021.
- Dissanayake, D. et al. “Looks Fine to Me: Understanding Oversight in Agentic Interactions”. arXiv 2610.27801, 2026.
- Passi, S. and Singh, R. *The Oversight Fallacy: Why AI Agents Require More than Humans-in-the-Loop*. Data & Society, 2026.
- Elish, M. C. “Moral Crumple Zones: Cautionary Tales in Human-Robot Interaction”. *Engaging Science, Technology, and Society*, 5, 2019.
- Anthropic. “Claude Code Auto Mode”. March 2026.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Articles 5, 14, 50 and 86.
- W3C. *Web Content Accessibility Guidelines (WCAG) 2.2*. 2023.
- ETSI, CEN and CENELEC. *EN 301 549 V4.1.1: Accessibility Requirements for ICT Products and Services*. 2026.
- OpenAI. “Voice agents”. API documentation, consulted December 2026.
- Popoca Moran, J. et al. “Latency, Speech Recognition and Turn-Taking in Voice Agents for Spanish Phone Negotiation: An Externally Measured Comparison of Pipecat, LiveKit and GPT-Live”. arXiv 2611.19118, 2026.
- Stivers, T. et al. “Universals and Cultural Variation in Turn-Taking in Conversation”. *PNAS* 106(26), 2009.
- Model Context Protocol. “MCP Apps”. Extension documentation, 2026.

<!-- /library -->

---

← [12. Memory and State Architecture](ch12-memory-and-state-architecture.md) · [Contents](../../README.md) · [14. Evaluation Architecture](ch14-evaluation-architecture.md) →
