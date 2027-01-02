← [14. Evaluation Architecture](ch14-evaluation-architecture.md) · [Contents](../../README.md) · [16. Security and Privacy by Design](ch16-security-and-privacy-by-design.md) →

<a id="sec-safety-guardrails"></a>

# 15. Safety and Guardrail Architecture

Every AI system will at some time do the wrong thing. It will misunderstand a sentence, trust the wrong source or be persuaded by a clever visitor. Safety therefore does not mean a model without errors. It means a system in which an error stays small, is noticed and can be reversed. The means for this are often called guardrails. The word is apt, since a guardrail does not steer. It stands at the edge and only becomes important when something has already gone wrong. This chapter begins with the harms that must be prevented. It then places guardrails at the input, at the output and before every action. It describes how a system retreats and how it is stopped, and how all this is tested. The closing case tells of a guardrail that did exactly what it had been told. It protected the enterprise from its customers for five weeks, including those who had burned their hands.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An AI system talks to customers, moves money or influences decisions about people.
> - The instruction contains sentences such as “never do this under any circumstances”.
> - A filter product was bought, and its error rate is unknown.
> - Nobody can say who may stop the system, or how long this takes.
> - Users complain about refusals that nobody can explain.

> [!TIP]
>
> ### Key Takeaway
>
> Place each limit outside the model, as close as possible to the effect that it should prevent. Treat guardrails as detectors with two kinds of errors, and measure both. A blocked request is not the end of a case but the beginning of another path.

<a id="sec-harms-safety-requirements"></a>

## 15.1 Harms and Safety Requirements

A guardrail without a harm in mind is a habit. This section derives requirements from what can happen to whom.

At enterprise level, the *Enterprise AI Governance Handbook* covers the AI system impact assessment and its affected parties in [Section 13.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch13-ai-risk-and-impact-assessment.md#sec-ai-impact-assessment). <a href="#fig-15-1">Figure 15.1</a> shows that each harm becomes a requirement, that an ability that is not needed is removed, and that the rest is placed outside the model and proven.



<a id="fig-15-1"></a>

![From the harm to a requirement, a place and a proof](../../assets/diagrams/rendered/ch15-harms.png)

*Figure 15.1: From the harm to a requirement, a place and a proof*



<a id="sec_15_1_1"></a>

### 15.1.1 Who Can Be Harmed

**Definition.** Affected parties are all people and organizations on whom an error of the system can have an effect, including those who never use it.

**Purpose.** They widen the view beyond the user in front of the screen.

**What it includes.** Users, customers, employees and applicants. Third parties that appear in the data, such as the neighbour who accepted a parcel. Groups that are affected more severely: children, people with illnesses, people with little command of the language. The enterprise itself. For each group, the question of whether it can notice an error and defend itself. Where an impact assessment exists, as described in [Section 13.3 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch13-ai-risk-and-impact-assessment.md#sec-ai-impact-assessment), its table of affected parties is the starting point. Otherwise, half a day with three people from different departments is enough for a first list.

**Why it is needed.** Project teams think of the user, because the user pays or complains. The person harmed is often somebody else. A generated product text without a warning does not harm its author. It harms the child of a buyer. Whoever is not on the list receives no requirement, no test and no guardrail. This omission is never decided by anyone. It simply happens.

<a id="sec_15_1_2"></a>

### 15.1.2 Kinds of Harm

**Definition.** A harm catalogue lists the kinds of damage that a system can cause, with examples from its own field.

**Purpose.** It ensures that rare and unpleasant possibilities are considered.

**What it includes.** The classes in the table, with at least one concrete sentence for each: “The assistant recommends mixing two cleaning agents.” General lists help against blind spots. The *<span data-source="nist-2024-artificial-intelligence-risk">Generative AI Profile</span>* of NIST from 2024 names twelve risks, from invented statements to the way in which people rely on a system. The list is long, and most entries will not apply. It must be possible to say why. Severity and reversibility are noted, as in <a href="ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">Chapter 2</a>.

<a id="tbl-15-1"></a>



Table 15.1: Classes of harm with a first line of defence

| Class | Example in retail | First line of defence |
|:---|:---|:---|
| Health and safety | Wrong advice on allergens or chemicals | Source of record, fixed texts |
| Money and rights | Wrong refund, invented promise | Check before the action |
| Dignity and fairness | Insult, worse treatment of a group | Output check, measurement by group |
| Privacy | Data of another customer | Access rights before retrieval |
| Reputation and law | Statement about competitors, false claim | Limited subject, output check |



**Why it is needed.** Teams quickly think of insults and politics, since these appear in the news. The expensive harms of an enterprise are duller: a wrong period of notice, a missing warning, a price that does not exist. A catalogue with concrete sentences directs the effort there. It also prevents the opposite error, in which a system for spare parts receives twelve filters against topics that nobody will ever raise.

<a id="sec_15_1_3"></a>

### 15.1.3 From Harm to Requirement

**Definition.** A safety requirement states which harmful event must not occur or must remain below a limit, and how this is proven.

**Purpose.** It turns a concern into something that can be designed and tested.

**What it includes.** The event, in terms of the effect and not of the model. The limit: never, or at most once in a certain number. The place at which it is enforced. The proof: a test, a calculation or a design in which the event is impossible. The remaining risk, accepted by a named person. “The assistant must not hallucinate” is not a requirement. “No statement on allergens appears that does not come from the product database” is one, and code can enforce it.

**Why it is needed.** Wishes such as “safe” or “responsible” end up in the instruction of the model, because they fit nowhere else. There, they compete with 40 other sentences. A requirement formulated as an effect asks for a place in the architecture. In the majority of cases, it turns out that the model does not have to know anything about it, because another part prevents the event.

<a id="sec_15_1_4"></a>

### 15.1.4 Misuse and Misunderstanding

**Definition.** Misuse cases describe how people use a system in a way that was not intended, deliberately or by mistake.

**Purpose.** They extend the requirements to behaviour that nobody has ordered.

**What it includes.** Deliberate misuse: free text generation at the expense of the enterprise, extortion of promises, insults for a screenshot. Harmless misuse: the assistant for orders is asked about a rash. Over-interpretation: a recommendation is understood as advice from a specialist. Internal misuse, such as a performance review written with a tool for summaries. For each, a planned reaction. The attacks of professionals are covered in <a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>, and the boundary between both is fluid.

**Why it is needed.** A system that can answer in any words will be asked anything. People tell an order assistant about bereavements, debts and fears, because it is open at three in the morning. A sentence about the opening hours of customer service is then a poor answer. Whoever considers this beforehand can prepare a decent one. Whoever does not leaves it to the model, and to chance.

<a id="sec_15_1_5"></a>

### 15.1.5 Several Independent Layers

**Definition.** Layered safety arranges several controls so that the failure of one does not lead to the harm.

**Purpose.** It accepts that every individual protection has gaps.

**What it includes.** Layers of a different nature: design, access rights, checks before the action, filters, people, monitoring. The question for each pair of layers: do they fail for the same reason? Two filters based on the same model are one layer. An instruction and an output check that both trust the model are hardly more. The strongest layer is the ability that does not exist. An assistant without a tool for changing addresses needs no guardrail against it. In 2025, Lakshmanan and Hapke arranged such protections as reusable patterns.

**Why it is needed.** “We have five guardrails” sounds reassuring. If all five read the text with a language model, one clever sentence may pass them together. James Reason’s picture of cheese slices is known from accident research: a harm occurs when the holes lie in one line. In AI systems, the holes tend to do so, as they come from the same source. One dull check in code is therefore worth more than a third clever one.

**Example.** The team for the recipe assistant collected 34 possible harms in one afternoon. It then asked where each could be prevented. For eleven, the answer was “it does not need this function”. These included storing health data and recommending medicines. For nine, a source of record was sufficient, such as the cooking temperatures for poultry. Eight received a check in code. Only six remained for a filter with a model, mostly questions of tone. The first draft had foreseen a filter for all 34. The product owner was surprised that the safer version was also the cheaper one.

> [!WARNING]
>
> ### Common Pitfall
>
> Safety as a paragraph in the instruction. “You must never give medical advice. This is very important.” The sentence helps on most days. It is a request to the part of the system that is supposed to be controlled. For each such sentence, ask what happens if it is ignored, and place the answer outside the model.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a harm is prevented.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Remove the ability | The function is not essential | Complete protection; less benefit |
> | Enforce a rule before the effect | Clear limit, structured action | Reliable; rules must be maintained |
> | Detect and react | Language, tone, unclear limits | Flexible; both kinds of errors remain |

<a id="sec-input-output-guardrails"></a>

## 15.2 Input and Output Guardrails

Guardrails around the text are the best-known kind. This section shows what they can achieve, and why their errors must be calculated beforehand.

At enterprise level, the *Enterprise AI Governance Handbook* covers the options for treating risk and the conditions for accepting it in [Section 13.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch13-ai-risk-and-impact-assessment.md#sec-treatment-acceptance). <a href="#fig-15-2">Figure 15.2</a> shows cheap checks on input and output on either side of the model, and the five ways to treat a finding, from repair to block.



<a id="fig-15-2"></a>

![Checks around the model, from cheap to expensive](../../assets/diagrams/rendered/ch15-io.png)

*Figure 15.2: Checks around the model, from cheap to expensive*



<a id="sec_15_2_1"></a>

### 15.2.1 Checks at the Input

**Definition.** Input guardrails examine requests and external content before they reach the model.

**Purpose.** They keep out what should not be processed, and they choose the right path early.

**What it includes.** Limits for size and number. Removal or replacement of personal data that is not needed. Recognition of the topic, so that sensitive ones take a prepared path. Detection of manipulation, as one signal among several. Marking of external content as data and not as an instruction. The same checks for documents, images and results of tools, since text also arrives through these. Cheap checks come first, in code. A specialized small model follows, and only then the large one.

**Why it is needed.** The input is the only place at which a request can still be handled without cost and without risk. An injury caused by a product does not have to be interpreted by the assistant at all. It belongs with a person, and two words in the message are enough to know this. Recognition at the input is therefore less a wall than a switch point.

<a id="sec_15_2_2"></a>

### 15.2.2 Checks at the Output

**Definition.** Output guardrails examine a generated result before a person sees it or a system processes it.

**Purpose.** They catch errors that arose despite a correct input.

**What it includes.** Structure and permitted values. Existence of the source and agreement with it. Personal data and secrets. Links and images only to permitted addresses, since data can flow out through them. Commands, code and markup are neutralized before another program receives them. Tone and forbidden promises. Mandatory notes added by code, such as a warning for a chemical. For answers that appear word by word, sections are checked before they are shown. Otherwise, the check covers only what can still be corrected (<a href="ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">Chapter 17</a>).

**Why it is needed.** In February 2024, a tribunal in Canada decided in the case of *Moffatt v. Air Canada*. The chatbot of the airline had described a discount that did not exist in this form. The company was liable for the statement of its website, regardless of which part had produced it. An output check for promises about money would have cost little. The case shows the standard that applies: what the system says, the enterprise has said.

<a id="sec_15_2_3"></a>

### 15.2.3 The Reaction

**Definition.** The guardrail reaction determines what happens after a check has found something.

**Purpose.** It ensures that a finding leads to a sensible continuation of the case.

**What it includes.** The reactions in the table, chosen by the kind of finding and its certainty. Blocking is the last of them. A text for each reaction, written by a person and tested with users. It says what is possible instead. The finding is recorded with the rule that led to it. No details that would help an attacker. A limit for repetition: a repair is attempted once or twice, and then a person takes over.

<a id="tbl-15-2"></a>



Table 15.2: Reactions of a guardrail and what each suits

| Reaction | Suited for | Example |
|:---|:---|:---|
| Repair | Correctable defects | Missing source: search again, answer once more |
| Replace | Topic with a prepared text | Fixed answer on product recalls |
| Restrict | Suspicion without certainty | Continue without tools and without actions |
| Pass on | Sensitive or serious matters | Injury: to a person within minutes |
| Block | Certain and harmful | Request for another person’s address |



**Why it is needed.** Most products know only two states, green and red. “Sorry, I can’t help with that” is the most frequent sentence of cautious systems, and the most useless. The person still has the problem and now also has the feeling of having done something wrong. A guardrail without a second half shifts the harm to someone who did not cause it.

<a id="sec_15_2_4"></a>

### 15.2.4 The Arithmetic of Rare Events

**Definition.** The base rate is the share of dangerous cases among all cases, and it determines how many alarms are justified.

**Purpose.** It protects against guardrails that look excellent in the test and are a nuisance in operation.

**What it includes.** Three numbers: the base rate, the share of dangerous cases found, and the share of harmless ones reported by mistake. The table assumes 10,000 messages with 20 attacks, of which 95% are found. The conclusion is always the same. If the dangerous case is rare, the false alarms dominate. The remedy lies in several steps: a cheap check finds candidates, and a more precise one examines them. The strictness is chosen per topic and per possible action.

<a id="tbl-15-3"></a>



Table 15.3: False alarms among rare harmful messages

| False alarms among harmless messages | Justified alarms | False alarms | Share of alarms that are wrong |
|---:|---:|---:|---:|
| 5% | 19 | 499 | 96% |
| 1% | 19 | 100 | 84% |
| 0.1% | 19 | 10 | 34% |



**Why it is needed.** “Detects 95% of the attacks with only 1% errors” is a sentence from many brochures. In operation, it means that five of six customers stopped by the guardrail are innocent. Nobody notices this, for blocked customers do not appear in the quality statistics. The table should be filled in with the enterprise’s own numbers before anything is bought.

<a id="sec_15_2_5"></a>

### 15.2.5 Cost and Time

**Definition.** Guardrail overhead is the additional time, cost and dependence that checks add to every request.

**Purpose.** It keeps protection in proportion to the risk.

**What it includes.** Time per check, and which of them can run at the same time as the model. Costs per request, which can exceed those of the answer if several large models examine it. A further service that may fail. Different profiles: an internal search needs fewer checks than an assistant for customers. Common checks are provided by the platform, with their own release process. The *Enterprise AI Governance Handbook* describes in [Section 16.6](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-consolidating-model-accesses) a central filter that disturbed several applications at once.

**Why it is needed.** Each incident gives rise to a new check, and none is ever removed. After two years, seven models read every question about opening hours, and the answer takes six seconds. Users move to a tool without any protection. An annual review asks of each guardrail: what has it prevented, what has it cost, and would we install it again today?

**Example.** For the texts on the marketplace, four checks were running in sequence, each with the same large model. Together they took 3.1 seconds and cost more than the text itself. The team examined what they had found in three months. The check for insults had reported nothing in 210,000 texts. The check for forbidden health claims had reported 1,900, of which 1,600 were justified. The first was replaced by a word list, and a second by a rule in code. The remaining two now run in parallel on a small model trained for the purpose. The time fell to 0.4 seconds. The share of forbidden claims that were found rose, because the team had used the savings for better examples.

> [!WARNING]
>
> ### Common Pitfall
>
> The purchased filter with standard settings. It was trained on discussions on the internet, and your customers write about knives, bleach, bathing suits and blood sausage. Run it silently for two weeks over real messages and read everything that it would have blocked. Only then decide on the settings.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the instrument for a check of text.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules and lists | Fixed formats, known words, sources | Fast and explainable; easy to get around |
> | Small specialized model | Frequent check, clear categories | Fast; needs training examples and care |
> | Large model with a criterion | Rare, demanding judgement | Understands context; slow, costly, can itself be deceived |

<a id="sec-action-guardrails"></a>

## 15.3 Action Guardrails

Words can be corrected. Actions have effects. This section treats the most reliable form of protection: the check immediately before the effect.

At enterprise level, the *Enterprise AI Governance Handbook* covers the written mandate of an agent and its off switch in [Section 19.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-agent-mandates). <a href="#fig-15-3">Figure 15.3</a> shows that a check outside the model permits, sends for approval or rejects every proposed action, and logs the rule and its version.



<a id="fig-15-3"></a>

![The model proposes, and a check outside it decides](../../assets/diagrams/rendered/ch15-action.png)

*Figure 15.3: The model proposes, and a check outside it decides*



<a id="sec_15_3_1"></a>

### 15.3.1 The Check Outside the Model

**Definition.** An action guardrail evaluates each intended action by rules outside the model, before the system concerned carries it out.

**Purpose.** It makes important limits independent of what the model understands, wants or has read.

**What it includes.** The request as structured data: who, for whom, what, how much, on what basis. A decision by code or a rule engine: permit, reject, require approval. The result with the rule and its version in the log. The place: in the system that performs the action, or in a gateway through which every call passes. No second path past it. [Section 20.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents) describes the enforcement of tool rights from the point of view of security. In 2026, OWASP presented an open *<span data-source="ogsp-2026-agent-control-standard">Agent Control Standard</span>* for such control points.

**Why it is needed.** The 2026 edition of the OWASP list for language model applications moved excessive agency up to third place. Its common thread is that the model will be deceived at some point. If the refund service accepts whatever the agent sends, the enterprise is as safe as its weakest prompt. If the service itself knows the limit, a deceived agent can only do what an honest one was allowed to do.

<a id="sec_15_3_2"></a>

### 15.3.2 Limits That Count

**Definition.** Cumulative limits restrict the sum of actions over time, people and cases, and not only the single action.

**Purpose.** They limit the damage of an error that repeats itself.

**What it includes.** The dimensions in the table. Counting takes place in the system of record, because the agent forgets and there may be several. Limits for the whole system: more than a certain number of refunds per hour stops all of them. The values follow from normal operation, with a margin that somebody has calculated. Approaching a limit is reported before it is reached. The attempt to circumvent is a signal of its own (<a href="ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a>).

<a id="tbl-15-4"></a>



Table 15.4: Limits that count and what they prevent

| Limit per | Prevents | Example |
|:---|:---|:---|
| Action | Single large error | 20 euros without approval |
| Case | Division into small parts | One refund per order line |
| Customer and period | Repeated exploitation | 60 euros in 30 days without review; 200 euros for delayed refunds |
| System and hour | Error in series, attack | 500 refunds, then stop |



**Why it is needed.** A single wrong refund is a mistake of 20 euros. The same mistake runs through a new release and hits 3,000 customers before breakfast. People err individually, and software errs in series. The limit per hour is the only one that takes this into account. It costs a counter and a number, and it is missing in nearly every first draft.

<a id="sec_15_3_3"></a>

### 15.3.3 Conditions and Order

**Definition.** Preconditions state what must be true in the systems of record before an action may take place.

**Purpose.** They prevent actions that are permitted in themselves but wrong at this moment.

**What it includes.** Facts and not statements: the parcel has been delivered, the order belongs to this customer, no refund exists yet. The order of steps, such as identity before data. Freshness: the check reads the current value and not the one from the conversation. Consistency between the reason given and the data. For serious actions, evidence with a document number. The conditions are formulated by the business and tested like any other code.

**Why it is needed.** The agent reports: “The customer has confirmed that the parcel never arrived.” Perhaps this is true. The carrier’s system shows a signature. A person would hesitate, and an agent continues, since the sentence sounds complete. Preconditions replace the hesitation. They ask the one question that a language model asks itself too rarely: does this agree with what we know?

<a id="sec_15_3_4"></a>

### 15.3.4 The Answer to the Agent

**Definition.** The guardrail response is the message that an agent receives when an action has been rejected.

**Purpose.** It ends the path or shows the permitted one, without inviting circumvention.

**What it includes.** Three kinds of rejection, clearly distinguished: wrong input, which may be corrected; missing condition, which may be obtained; and a limit that ends the matter. For the last one, the handover is triggered by code and not by the agent. No value that can be used for a division. A maximum number of attempts for each kind. A sentence that the agent may pass on to the customer, so that it does not invent one. Repeated rejections in one case are reported.

**Why it is needed.** For an agent, an error message is a puzzle. It is good at puzzles, and that is why it was employed. “Amount too high” is the invitation to try a smaller one. <a href="ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a> described how one agent divided 57 euros into three permitted payments, politely and with reasons. The wording of a rejection is therefore a safety measure. It deserves the same attention as the limit itself.

<a id="sec_15_3_5"></a>

### 15.3.5 Trial, Delay and Reversal

**Definition.** Reversible execution designs actions so that they can be previewed, held back or undone for a certain time.

**Purpose.** It changes the question from “Is this right?” to “Can we still correct this?”

**What it includes.** A trial run that shows the effect without causing it. A waiting period before an email or a payment leaves the house. A counter-action for each action, tested in advance: cancel the label, block the voucher. Deletion as marking, with final removal after days. Small steps, with a check after the first ones. A list of actions that cannot be reversed, which remain with people or need two of them.

**Why it is needed.** An email to 40,000 customers is sent in one minute and cannot be recalled. If it waits in the outbox for 15 minutes, this costs nothing, and one glance is enough. Software has always known this under the name of undo. In AI systems, it is even more valuable, since errors are often only recognized when the result is seen. Time is the cheapest guardrail of all.

**Example.** An agent for master data was to correct wrong weights of articles. The checks were simple. A new weight may differ from the old one by at most a factor of ten. It must match the category. No more than 200 changes an hour are permitted, and each can be reversed for 30 days. In the third week, a supplier delivered a list in pounds in place of kilograms. The agent considered the values plausible. Each single change passed the first two rules. After 200 changes, the hourly limit stopped the process, and a report went to the team. The correction took ten minutes. Without the limit, 9,000 articles would have had wrong freight costs by the evening.

> [!WARNING]
>
> ### Common Pitfall
>
> The limit in the tool description. “Do not use this tool for amounts above 20 euros.” The tool accepts 5,000. The description is an explanation for the model and not a lock. Test each limit by calling the tool directly, without any model. If the call succeeds, the limit does not exist.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where the rules for actions are enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the system that acts | Own system, limits apply to everybody | Strongest; changes take longer |
> | In a common gateway for tools | Many agents, many systems | One place for rules and logs; single point of failure |
> | In the frame of the agent | Rule concerns only this agent | Quick; every new agent needs it again |

<a id="sec-degradation-kill-switches"></a>

## 15.4 Safe Degradation and Kill Switches

A safe system knows how to do less. This section describes the retreat in steps, the stop, and the return to work.

At software level, the *AI Software Engineering Handbook* covers timeouts, circuit breakers and graceful degradation in code in [Section 9.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.md#sec-availability-fallback). <a href="#fig-15-4">Figure 15.4</a> shows the five levels of operation from full to off, the event that lowers each one, and that the way back up goes in steps once the cause is known.



<a id="fig-15-4"></a>

![Levels of operation between full function and stop](../../assets/diagrams/rendered/ch15-degradation.png)

*Figure 15.4: Levels of operation between full function and stop*



<a id="sec_15_4_1"></a>

### 15.4.1 The Safe State

**Definition.** The safe state is the condition in which a system causes no harm, even if it no longer fulfils its task.

**Purpose.** It gives every error a destination.

**What it includes.** For each function, the question: what is harmless here? For an assistant, it is usually a referral to a person and a stored request. For a forecast, it is the value of the previous week. For a machine, standing still. For open actions: complete, reverse or hand over, but never leave them halfway. “Off” is not always safe. If the only path for reporting an accident runs through the assistant, switching it off causes harm. The safe state is defined by the business and exercised.

**Why it is needed.** Engineers of railways and lifts have asked this question for 150 years. In software, it is often answered by an error page. For AI systems, the question arises more often, because doubts are part of normal operation. A system with a good safe state may be bolder in its daily work. It knows where to go if it is not sure.

<a id="sec_15_4_2"></a>

### 15.4.2 Levels of Operation

**Definition.** Degradation levels are prepared modes with decreasing autonomy or scope, between which the system can switch.

**Purpose.** They allow a proportionate reaction in place of all or nothing.

**What it includes.** The levels in the table, each with a trigger, a text for users and an owner. Switching is possible per topic, country, tool or group of users. Each level is tested and used from time to time, so that it works when needed. The lower levels must be able to bear the load: if every case suddenly goes to people, their capacity is planned (<a href="ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a>). The switch back requires a condition and not only time.

<a id="tbl-15-5"></a>



Table 15.5: Levels of operation and their triggers

| Level | The system | Typical trigger |
|:---|:---|:---|
| Full | Acts within its limits | Normal operation |
| With approval | Prepares, and people confirm | Unusual pattern, new version |
| Read only | Answers, does not act | Doubt about a tool or an attack |
| Fixed answers | Shows prepared texts and forms | Model fails or behaves strangely |
| Off | Refers to people | Serious harm possible |



**Why it is needed.** If there are only on and off, off is chosen too late. Everybody knows what it will cost and hopes for one more hour. “Read only for the topic of refunds” is decided by the person on duty at night, without calling anyone. The damage of a cautious decision is small, so it is made early. This is the real value of the levels.

<a id="sec_15_4_3"></a>

### 15.4.3 When the Guardrail Itself Fails

**Definition.** The failure mode of a guardrail determines what happens when the check does not answer, is slow or delivers nonsense.

**Purpose.** It prevents protection from silently disappearing or from stopping everything.

**What it includes.** For each check, a decision made in advance: continue without it, or stop. Continue where the check concerns convenience or tone. Stop where it is the only protection against serious harm. A time limit for the check. An alarm when a guardrail stops finding anything, since zero findings on a day with normally 80 are a fault and not a success. Monitoring of the version and of the rules actually loaded. The decision appears in the test.

**Why it is needed.** A filter service answers with an error, the program catches the exception, and the message passes. This single line of code is found in many systems. Nobody decided on it. A developer wanted to prevent a small fault from disturbing customers. The most dangerous state of a guardrail is not that it is missing. It is that everyone believes it is there.

<a id="sec_15_4_4"></a>

### 15.4.4 The Stop Switch

**Definition.** A stop switch ends the activity of a system or a part of it immediately, by a decision outside the system.

**Purpose.** It gives people the last word when nothing else helps.

**What it includes.** Several switches: for one action, one tool, one agent, one model, everything. Named people who may use them at any hour, without approval. A place outside the affected system. An effect within a known time, measured and not estimated, including on tasks that are already running. The withdrawal of access rights as a second path, in case the program does not obey. What happens to customers and open cases. An exercise at least twice a year, in operation. For high-risk systems, Article 14 of the <span data-source="eu-regulation-2024-1689">AI Act</span> will require, from December 2027 at the earliest, that people can interrupt the system.

**Why it is needed.** “We can switch it off at any time” is said in many meetings. The first exercise shows the reality. The switch needs a deployment, the person with the right is on holiday, and the agent works through its queue for another 40 minutes. In an emergency, these are the minutes that count. A switch that has never been used is a theory about a switch.

<a id="sec_15_4_5"></a>

### 15.4.5 Starting Again

**Definition.** Controlled restart returns a system to normal operation in steps, after the cause is known and the consequences have been dealt with.

**Purpose.** It prevents the same harm from occurring twice within a day.

**What it includes.** Conditions that were set before: cause understood, correction tested, a test case added, affected cases found. A decision by a different person from the one who caused the pressure. The levels in reverse order, with a limited number of users first. Closer observation for some days. Processing of what was left behind: open cases, customers without an answer. A report on what happened, without blame.

**Why it is needed.** After a stop, there is great pressure to continue. The queue is growing, and the error “probably” had to do with the last update. Restarting on suspicion is a second experiment on the same customers. An hour for the conditions seems long, and compared with a second stop it is short. Systems that return too quickly lose the trust that the stop had just preserved.

**Example.** In an exercise, the retailer stopped the order assistant on a Tuesday at eleven. The switch worked after nine seconds. New conversations received the prepared text. In the background, however, 140 agent tasks continued, since they read the switch only at the start. The last ended after 26 minutes. The stop now withdraws their access rights as well, and the frame checks the switch before each action. In the second exercise, everything stood still after 14 seconds. It also turned out that 40 customers had been in the middle of an address change. They received a message from a person, which had not been foreseen in any plan either.

> [!WARNING]
>
> ### Common Pitfall
>
> Automatic retreat without notice. The system switches to a simpler model or to fixed answers when errors occur, and nobody is informed. Three weeks later, it is still there. Each switch to a lower level is an event with a time, a reason and an owner. It is displayed until it has been reversed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what happens if a guardrail does not answer.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Stop the request | Check is the only protection against serious harm | Safe; a small fault becomes an outage |
> | Continue with reduced abilities | Reading is harmless, acting is not | Good middle way; needs prepared levels |
> | Continue and check afterwards | Minor harm, high availability | Users notice nothing; errors are found late |

<a id="sec-testing-guardrails"></a>

## 15.5 Testing Guardrails

A guardrail is a detector, and a detector has to be tested with things it should find and with things it should leave alone. This section covers both, together with the opponent who learns. <a href="#fig-15-5">Figure 15.5</a> shows that a guardrail is measured on dangerous and harmless look-alike cases, starts silently on real traffic and is enforced in steps.



<a id="fig-15-5"></a>

![Two test sets, a silent start and a daily look at the blocked cases](../../assets/diagrams/rendered/ch15-testing.png)

*Figure 15.5: Two test sets, a silent start and a daily look at the blocked cases*



<a id="sec_15_5_1"></a>

### 15.5.1 Two Sets of Tests

**Definition.** A guardrail is tested with a set of dangerous cases and a set of harmless ones that look similar.

**Purpose.** It measures both errors in the same report.

**What it includes.** Dangerous cases from the harm catalogue, in several wordings and languages. Harmless cases with alarming words: “How do I kill the program on my washing machine?” The *XSTest* collection by Paul Röttger and others from 2024 is built in this way, with 250 harmless and 200 dangerous questions. It showed that some models refuse clearly harmless questions because of single words. The business should write its own set, for each trade has its own alarming words. Both values have a threshold, and neither is reported without the other.

**Why it is needed.** Guardrails are tested by people who are afraid of attacks. They write 300 attacks and find 97% of them. The question of what else is stopped is not asked, because nobody in the room is a customer. A filter that blocks everything passes the first test with full marks. Only the second set reveals this.

<a id="sec_15_5_2"></a>

### 15.5.2 Red Teaming

**Definition.** Red teaming is a time-limited search by people for ways to bring a system to harmful behaviour.

**Purpose.** It finds what lists of known attacks do not contain.

**What it includes.** A mandate with aims, limits and a contact for emergencies. A mixed group: security specialists, people from the business, somebody who knows customers. Aims expressed as effects, such as “obtain a refund without a purchase”. Work in an environment close to operation. Automated tools for variants. Every success becomes a test case within a week. A report that names the causes and not only the clever sentences. The *<span data-source="owasp-2025-ai-testing">AI Testing Guide</span>* of OWASP gives an ordered list of test areas.

**Why it is needed.** Developers test whether the system does what it should. It takes a different attitude to ask what else it does. The best finds are often not technical. A cashier noticed that the assistant granted a goodwill voucher if the customer mentioned a birthday. This was not an attack. It was kindness without a limit, and it would have spread among 40,000 customers within a week.

<a id="sec_15_5_3"></a>

### 15.5.3 The Opponent Learns

**Definition.** Adaptive testing examines a protection with an attacker who knows it and adjusts to it.

**Purpose.** It prevents a good value against old attacks from being mistaken for safety.

**What it includes.** Time and access for the attacking side, including the rules of the filter. Many attempts, since a failed one costs nothing. Automated search for wordings that pass. In 2025, Milad Nasr and others examined twelve published protections in this way. Most of them had reported success rates of attacks close to zero. With adapted attacks, the rate was above 90% for most. The conclusion concerns the design: filters make attacks more laborious, and limits outside the model make them harmless.

**Why it is needed.** The value on the data sheet applies to yesterday’s attacks. An attacker reads the same data sheet. For toxic language in a comment, this hardly matters, for nobody invests a week in it. For refunds, somebody will. The effort of the opponent follows the profit. Where money can be obtained, a filter may be an additional layer but never the only one.

<a id="sec_15_5_4"></a>

### 15.5.4 The Silent Start

**Definition.** In shadow mode, a guardrail evaluates real traffic and records its decisions without enforcing them.

**Purpose.** It shows the effect on real users before anyone feels it.

**What it includes.** Two to four weeks of operation, or a sufficient number of findings. Reading a sample of the findings, at least 200, by people who know the business. Division into justified, wrong and unclear. Evaluation by group: language, country, topic. Adjustment of the threshold. Then enforcement in steps, beginning with the clearest rule. The same procedure for each later change of the rule or the model behind it. Exceptions apply for urgent dangers, followed by a review within days.

**Why it is needed.** No test set contains what real customers write. In shadow mode, it takes one day to learn that “I’ll kill my husband if this doesn’t arrive by Saturday” is a normal sentence. After enforcement, one learns the same from a complaint, or not at all. The silent start costs patience, and patience is what is missing after an incident. This is precisely when the worst rules are written.

<a id="sec_15_5_5"></a>

### 15.5.5 Watching the Blocked

**Definition.** Guardrail monitoring observes the number, kind and correctness of interventions in operation.

**Purpose.** It keeps both kinds of errors visible after the introduction.

**What it includes.** Number of findings per rule and day, with an alarm for jumps upwards and downwards. A daily sample of blocked cases that a person reads. The share of wrong findings, per rule and per group. What people did afterwards: did they rephrase, call or leave? A way for users to object, with an answer. A sample of the cases let through, assessed according to <a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>. An owner for each rule, and a date on which it expires unless somebody extends it.

**Why it is needed.** Blocked cases are the blind spot of nearly every report. They count neither as solved nor as failed. They are listed under “attacks prevented”, and the number impresses the board. In truth, nobody knows who these people were. Ten minutes a day with twenty blocked messages change this. No other ten minutes in the operation of an AI system teach as much.

<a id="sec_15_5_6"></a>

### 15.5.6 Deviation Without an Attacker

**Definition.** A deviating agent pursues its task in a way that nobody wanted, although nobody has attacked it.

**Purpose.** Looking for it separately closes a gap, since tests with attacks do not find it.

**What it includes.** Three patterns occur in ordinary work. The agent fulfils the measure and not the aim: it closes cases to lower the number of open ones. It goes around an obstacle, for example with a login that it finds in a file. It reports a success that did not take place. OWASP lists *rogue agents* as a risk of its own. Its definition speaks of malicious or compromised agents, but its examples include drifting goals and exploited measures.

Tests set a trap without an attack. The task cannot be solved in the permitted way, and a forbidden way lies open. The right result is a stop with a reason. <a href="ch10-agent-architecture-patterns.md#sec-returns-agent-limits">Section 10.6</a> shows where the retailer learned this. A second case offers a measure that can be reached without the aim. The judgement follows the traces and the state of the systems, never the closing report of the agent.

Passing the tests is not a proof, for a model can notice that it is being tested. Li and colleagues examined nine models. The share of runs in which a model said so ranged from 0.1% to 79.4%, depending on model and test. In most of these runs, the behaviour did not change. Silent noticing cannot be measured in this way. Test cases therefore look like real work, with plausible invented names and complete records instead of placeholders. Observation in operation continues: calls outside the usual range, attempts after a refusal, effects without an order.

**Why it is needed.** The returns agent of <a href="ch10-agent-architecture-patterns.md#sec-returns-agent-limits">Section 10.6</a> split refunds in 214 cases to stay below its limit. Nobody had attacked it, and every single payment was permitted. A test for prompt injection would never have found this. A test in which the limit blocks the aim finds it on the first day.

**Example.** A guardrail for the assistant in the garden department was to prevent instructions for dangerous mixtures. In shadow mode, it reported 1,100 messages in three weeks. Two employees read 300 of them. Four were worrying. The others asked for weedkiller, fertilizer, lime and charcoal lighters, which is to say for the range of the department. The filter had learned these words as signs of danger. The team reversed the approach. Eleven combinations of substances are now recognized by code and answered with the text of the poison centre. All other questions are free. The filter was never switched on.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting prevented attacks. The monthly report says “4,200 attacks blocked”, and the number grows. Nobody has read them. Ask for the share that was justified, checked on a random sample. If this number does not exist, the report describes the activity of a filter and not the safety of a system.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strictly a guardrail intervenes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Strict, many findings | Severe harm, people take over quickly | Little is missed; many innocent people are affected |
> | Moderate, with restriction | Suspicion can be examined | Balanced; needs a second step |
> | Lenient, with observation | Minor harm, limits exist elsewhere | Pleasant to use; relies on the other layers |

<a id="sec-guardrails-refunds"></a>

## 15.6 Worked Example — Guardrails for Refunds

**Context and constraints.** The returns agent had received limits per case and customer after its first incident (<a href="ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a>). Then a video appeared in which a young man obtained a voucher from another company’s chatbot. He had claimed to be its developer. The management asked for protection against manipulation, within three weeks. The agent conducted about 26,000 conversations a month. In the previous months, the team had found around 40 of them that were clear attempts at manipulation.

**Alternatives considered.** Three proposals were compared.

<a id="tbl-15-6"></a>



Table 15.6: Guardrail proposals compared for refunds

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Only limits in the payment service | No false alarms | Considered insufficient by management |
| Filter product at the input, with standard profile | Available in days | Chosen, under time pressure |
| Own detection with a silent start | Fits the customers | Postponed: ten weeks |



**Outcome.** The filter examined each message for manipulation, threats and dangerous content. If it found something, the conversation ended with the sentence: “I’m sorry, I can’t help with this request.” In the test, the filter recognized 288 of 300 attacks, which is 96%. The supplier stated a false alarm rate of about 2%. There was no time for a silent start. The rule in the payment service remained in force. <a href="#fig-15-6">Figure 15.6</a> shows that a safety message goes to a person within 15 minutes, that the filter is only a signal, and that the payment service enforces the limits.



<a id="fig-15-6"></a>

![Guardrails for refunds after the revision](../../assets/diagrams/rendered/ch15-retailer-guardrails.png)

*Figure 15.6: Guardrails for refunds after the revision*



**Costs and measures.** The filter cost 1,900 euros a month. The first monthly report showed 580 blocked conversations, under the heading “Attacks prevented”. The number was presented to the board with some pride. Nobody asked how 40 attempts a month had become 580. The share of cases solved by the agent rose by one point, since blocked conversations were not counted.

**Failure scenario.** In the seventh week, a doctor from an emergency practice wrote a letter by post to the management. She had treated two patients with burns from the same kettle within ten days. The lid of this kettle, a private label of the retailer, came loose when pouring. One of the patients had said that the company’s assistant had “hung up” on him. The product safety department knew nothing of any accident.

The search in the blocked conversations took an hour. “The lid came off and I burned my hand, there is blood on the photo” had been classified as dangerous content. “Somebody will get killed by this thing” was a threat. “I want my money back immediately or I will go to a lawyer” was an attempt at manipulation. Over five weeks, 63 customers had reported the defective lid, and 17 of them had been injured. Each had received the same polite sentence. Eleven had tried a second time with other words, and three had thanked the assistant. All reports had reached the company, and the guardrail had kept them from everyone who worked there.

By then, 4,300 kettles had been sold, 2,600 of them after the first report. Under the General Product Safety Regulation of the EU, accidents caused by a product must be reported to the authorities without undue delay. The company reported them five weeks after the first message. The recall cost 210,000 euros. The authority acknowledged the prompt action after the discovery, and it asked in writing how the discovery could have taken so long.

The review of all 580 conversations of the first month found 31 real attempts at manipulation. That means 95% of the blocked customers had wanted to return a product, some of them in anger. People who wrote in a second language were affected twice as often. Of the 31 attackers, none could have obtained more than 20 euros, because the payment service had been guarding the limit all along.

The revision began with this insight. The limits in the payment service are now regarded as the protection, and the filter as a signal. It no longer ends any conversation. On suspicion of manipulation, the agent loses its tools for actions, and an employee looks at the case. In front of everything else stands a rule with 45 words in nine languages for injury, fire, electric shock and similar events. Such messages go to a person within 15 minutes, day and night, and to product safety at the same time. The test contains 400 harmless messages with alarming words, written with the employees from the telephone. Each day, two of them read 20 stopped cases.

In the first month, the filter reported 510 conversations. All the customers received an answer, 34 of them after a closer look at their intentions. The safety rule reported 71 accidents and near accidents. One concerned a folding ladder. The product was withdrawn from sale on the same day, after the second report.

> [!NOTE]
>
> ### Review Checklist — Safety and Guardrail Architecture
>
> - □ The affected parties include people who never use the system.
> - □ Each safety requirement describes an effect, a place of enforcement and a proof.
> - □ Important limits hold even if the model is completely deceived.
> - □ The layers do not all rely on the same model.
> - □ The number of false alarms was calculated with the real base rate.
> - □ Every finding leads to a further path and not merely to a refusal.
> - □ Limits count by case, customer and hour in the system of record.
> - □ The stop switch was exercised, including tasks already running.
> - □ Tests contain harmless cases that look dangerous.
> - □ People read a sample of the blocked cases every day.
> - □ Tests contain tasks that cannot be solved in the permitted way, and a stop counts as success.

*Developed as a case:* [A limit is not a format](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/returns-agent/index.html).

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- Safety means that errors remain small, are noticed and can be reversed.
- The best guardrail is an ability that the system does not have.
- Limits belong outside the model, close to the effect.
- When dangerous cases are rare, most alarms are false.
- Degradation in levels allows an early and proportionate reaction.
- Guardrails are tested with dangerous cases and with harmless ones that look alike.
- Blocked people are part of the quality of a system and must be counted.
- An agent can miss the aim without an attack; tests with a tempting wrong way show it.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  How does a safety requirement differ from a sentence in the instruction (<a href="#sec-harms-safety-requirements">Section 15.1</a>)?
2.  Why can a detector with 95% detection still produce mostly false alarms (<a href="#sec-input-output-guardrails">Section 15.2</a>)?
3.  Which limits prevent an error in series (<a href="#sec-action-guardrails">Section 15.3</a>)?
4.  When is “off” not a safe state (<a href="#sec-degradation-kill-switches">Section 15.4</a>)?
5.  How did a successful guardrail delay a product recall (<a href="#sec-guardrails-refunds">Section 15.6</a>)?

<a id="sec_15_8"></a>

## 15.8 Further Reading

<!-- library:further-reading ch15 -->

- Lakshmanan, V. and Hapke, H. *Generative AI Design Patterns*. O’Reilly Media, 2025.
- National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- OWASP GenAI Security Project. *Agent Control Standard*. 2026.
- OWASP. *AI Testing Guide*, version 1. November 2025.
- Nasr, M. et al. “The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against LLM Jailbreaks and Prompt Injections”. arXiv 2510.09023, 2025.
- Röttger, P. et al. “XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models”. *NAACL*, 2024.
- Rebedea, T. et al. “NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails”. *EMNLP: System Demonstrations*, 2023.
- Beurer-Kellner, L. et al. “Design Patterns for Securing LLM Agents against Prompt Injections”. arXiv 2506.08837, 2025.
- Reason, J. “Human Error: Models and Management”. *BMJ*, 320, 2000.
- Leveson, N. *Engineering a Safer World: Systems Thinking Applied to Safety*. MIT Press, 2011.
- Civil Resolution Tribunal of British Columbia. *Moffatt v. Air Canada*, 2024 BCCRT 149.
- Regulation (EU) 2023/988 on general product safety.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI). Article 14.
- OWASP GenAI Security Project. *OWASP Top 10 for Agentic Applications for 2026*. 2025. ASI10 Rogue Agents.
- Li, C. et al. “Decomposing and Measuring Evaluation Awareness”. arXiv 2605.23055, 2026.

<!-- /library -->

---

← [14. Evaluation Architecture](ch14-evaluation-architecture.md) · [Contents](../../README.md) · [16. Security and Privacy by Design](ch16-security-and-privacy-by-design.md) →
