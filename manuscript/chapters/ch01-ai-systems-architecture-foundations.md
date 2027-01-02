← [The AI Systems Architect Role](../front-matter/ai-systems-architect-role.md) · [Contents](../../README.md) · [2. Framing the Problem and Requirements](ch02-framing-the-problem-and-requirements.md) →

<a id="sec-ai-systems-architecture-foundations"></a>

# 1. AI Systems Architecture Foundations

A demonstration of an AI function takes an afternoon. A person types a question, a model answers, and everyone in the room can imagine the finished product. Between that afternoon and a system that thousands of people rely on lies the subject of this book. The model in the demonstration will be one part among many. Something must find the right knowledge, limit what can be done and notice errors. The system must also bear a busy Saturday and explain itself to an auditor. This chapter describes what an AI system consists of. It shows how a component that answers with probabilities changes the design around it. It introduces the quality attributes that decide whether such a system is acceptable, and the lifecycle through which it passes. It closes with the views that make the design discussable, and with the scoping of an assistant for the employees of 220 stores.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A prototype has convinced its audience, and somebody now asks for an architecture.
> - The design documents show a model and a prompt, and nothing else.
> - Developers, data scientists and architects use the same words for different parts.
> - Testers ask for the expected result, and nobody can give one.
> - A team needs a common map before it divides the work.

> [!TIP]
>
> ### Key Takeaway
>
> Design the system and not the model. The model proposes, and the parts around it supply facts, set limits, check results and involve people. Treat every version of model, prompt, knowledge and tools together as one release, because together they produce the behaviour.

<a id="sec-what-ai-system-is-made-of"></a>

## 1.1 What an AI System Is Made Of

People who hear “AI system” usually think of the model. For the architect, the model is an important purchased part with unusual properties. This section draws the system around it, names its parts and decides where its boundary lies.

At software level, the *AI Software Engineering Handbook* covers software with models and software written by agents in [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch01-ai-software-engineering-foundations.md#sec-with-models-by-agents). <a href="#fig-1-1">Figure 1.1</a> shows the five parts inside the boundary of the AI system, the people and their work outside it but reaching it through interaction, and controls that run across all five parts rather than sitting in one of them. <a href="#sec_1_1_5">Section 1.1.5</a> explains why those people still belong inside the boundary of the design.



<a id="fig-1-1"></a>

![The parts of an AI system and the people who use it](../../assets/diagrams/rendered/ch01-parts.png)

*Figure 1.1: The parts of an AI system and the people who use it*



<a id="sec_1_1_1"></a>

### 1.1.1 The System Around the Model

**Definition.** An AI system is a system that infers from its input how to produce outputs such as predictions, content, recommendations or decisions. It consists of one or more models and of everything that makes their output useful and acceptable.

**Purpose.** The definition directs attention from the model to the whole for which somebody is responsible.

**What it includes.** Software that prepares the input and processes the output. Knowledge and data that the model did not learn. Interfaces to other systems. Checks, limits and records. The work of people who supervise, correct and maintain. A model is a file with parameters or a service of a provider. It becomes a system through its use for a purpose. The legal definition in the <span data-source="eu-regulation-2024-1689">AI Act</span> follows the same idea, and the *Enterprise AI Governance Handbook* explains its consequences in [Section 1.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch01-enterprise-ai-foundations.md#sec-ai-systems-models-agents). [Section 19.1 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_1) introduces the vocabulary at the level of a solution.

**Why it is needed.** Teams spend weeks on the choice of a model and an hour on what happens when it is wrong. In operation, the proportions are reversed. Most of the work, most of the cost and nearly all incidents belong to the parts around the model. Whoever designs only the model designs a small part of the result.

<a id="sec_1_1_2"></a>

### 1.1.2 Five Kinds of Parts

**Definition.** The parts of an AI system can be divided into interaction, orchestration, knowledge, models and tools. Controls run through all of them.

**Purpose.** The division gives every responsibility a place and shows which parts are missing.

**What it includes.** The table lists the five kinds and the controls. Controls are the sixth field, and they lie across the other five. Not every system needs all of them in a developed form. A forecast has hardly any interaction, and a classifier needs no tools. An empty field should be a decision and not an oversight.

<a id="tbl-1-1"></a>



Table 1.1: Five kinds of parts of an AI system and the architect’s question for each

| Kind | Task | Typical question of the architect |
|:---|:---|:---|
| Interaction | Receives input, shows results, obtains consent | How does a person notice an error? |
| Orchestration | Determines steps, assembles context, applies rules | Which decisions does code take, and which the model? |
| Knowledge and data | Supplies facts, examples and history | Who owns the source, and how old may it be? |
| Models | Infer, generate, classify, rank | Which quality is sufficient for this task? |
| Tools and core systems | Execute actions and return authoritative values | Which action can be undone? |
| Controls | Identity, evaluation, guardrails, traces, limits | Which rule holds even if the model fails? |



**Why it is needed.** Without a shared division, each specialist draws a different picture. Data scientists draw a pipeline, developers draw services and suppliers draw their product. The gaps lie between the pictures. A common map with six fields takes ten minutes and finds most of these gaps.

<a id="sec_1_1_3"></a>

### 1.1.3 Deterministic and Probabilistic Parts

**Definition.** A deterministic part gives the same result for the same input by following a rule. A probabilistic part gives a result that is likely to be suitable, based on learned patterns.

**Purpose.** The distinction decides which tasks belong in the model and which must stay in code.

**What it includes.** Calculations, permissions, limits, legal deadlines and money belong in deterministic parts. Understanding language, recognizing patterns, summarizing and wording belong in probabilistic ones. The boundary between them is an interface with a contract. A model may propose the amount of a refund. Code decides whether the amount is permitted and executes it. The table gives a first assignment for common tasks.

<a id="tbl-1-2"></a>



Table 1.2: First assignment of common tasks to deterministic and probabilistic parts

| Task | Deterministic part | Probabilistic part |
|:---|:---|:---|
| Refund for a late delivery | Entitlement, limit, booking | Understanding the complaint, wording the reply |
| Answer about an operating rule | Permissions, version of the rule | Finding and explaining the passage |
| Order proposal for fresh food | Pack sizes, budget, order deadline | Expected demand |
| Reading an invoice | Addition, tax rules, duplicates | Recognizing fields in any layout |



**Why it is needed.** A model that can do everything a little invites teams to give it everything. It then adds up columns of an invoice, and in one of three hundred cases the sum is wrong. Code would have been faster, cheaper and right each time. Each task moved from the model to a tested rule makes the system more reliable, and an ordinary test is enough to show it.

<a id="sec_1_1_4"></a>

### 1.1.4 Behaviour as a Configuration

**Definition.** The configuration of an AI system is the complete set of versions that together determine its behaviour. It comprises model, instructions, knowledge, tools, parameters and rules.

**Purpose.** It makes behaviour reproducible, comparable and reversible.

**What it includes.** Identifier and version of each model. Instructions and examples. The state of indexes and data. Descriptions of tools, since the model reads them. Parameters such as the number of retrieved passages. Rules and thresholds of the checks. The set of evaluation cases with which the combination was tested. Together they form a release with one number. <a href="ch20-deployment-and-release-architecture.md#sec-deployment-release">Chapter 20</a> describes how such a release is built and rolled back.

**Why it is needed.** In ordinary software, the code explains the behaviour. Here, a changed sentence in an instruction or a new document can change more than a thousand lines of code. “We changed nothing” is then a frequent and honest answer, and it is wrong. Somebody corrected a manual yesterday. Only a recorded configuration shows what was different.

<a id="sec_1_1_5"></a>

### 1.1.5 The Boundary and the People

**Definition.** The system boundary separates what the team designs and answers for from what it takes as given.

**Purpose.** It prevents important conditions for success from belonging to nobody.

**What it includes.** Three zones. Inside: everything the team can change and release. Outside with a contract: model providers, core systems, platform services. Outside without a contract but necessary: people who maintain sources, supervise answers or handle exceptions. The third zone must appear in the design as well, with tasks, time and skills. The work of these people is part of the function, even though it does not run on a server.

**Why it is needed.** Many designs end at the interface. The assistant is ready, but nobody has time to answer the cases that it hands over. The knowledge is indexed, but the employee who maintained the manual has changed department. Such systems do not fail on a particular day. They get a little worse each month, until people stop using them.

**Example.** The retailer reviewed four prototypes from different teams with the map of five parts. All four had a model, a prompt and a user interface. Two had no source with an owner. Three could not say which version had produced an answer from last week. None had a place for a rejected answer. The review took half a day, and it produced a list of 23 gaps. The teams closed nine of them within a week, since they only needed a decision.

> [!WARNING]
>
> ### Common Pitfall
>
> The system in the prompt. Rules, permissions, exceptions and calculations accumulate in the instructions to the model, because this is the fastest place to change something. After six months, the prompt has 4,000 words, and nobody dares to delete a sentence. Move every rule that can be expressed in code into code, and leave the model what only the model can do.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the parts of the system are obtained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Complete product with your configuration | Common task, little differentiation | Quick start; limits, tests and traces only as far as the product allows |
> | Platform services with your orchestration | Several AI systems in the enterprise | Shared controls; the team designs behaviour and depends on platform dates |
> | Self-assembled components | Special requirements for data, speed or quality | Full control; operation and maintenance stay with the team |

<a id="sec-probabilistic-components"></a>

## 1.2 How Probabilistic Components Change Design

Architects have always worked with unreliable parts, such as networks, disks and people. A model is unreliable in a new way. It rarely fails visibly, and its errors look like correct results. This section describes what follows for the design.

At software level, the *AI Software Engineering Handbook* covers sources of variation and designing code for it in [Section 2.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch02-how-models-and-coding-agents-behave.md#sec-nondeterminism-consequences). <a href="#fig-1-2">Figure 1.2</a> shows that sampling, retrieved context and changed versions each vary the answer, so the system checks every answer against a contract instead of trusting one run.



<a id="fig-1-2"></a>

![Three causes of variation lead to a distribution of answers](../../assets/diagrams/rendered/ch01-variation.png)

*Figure 1.2: Three causes of variation lead to a distribution of answers*



<a id="sec_1_2_1"></a>

### 1.2.1 Results as a Distribution

**Definition.** The result of a probabilistic component is described by a distribution over many cases and not by a single expected value.

**Purpose.** This view replaces the question “does it work?” with “how often, for which cases and how badly does it fail?”

**What it includes.** A sample of real cases instead of one example. Rates with an uncertainty range. Results by group of cases, since averages hide weak groups. The severity of errors next to their frequency. A comparison with today’s process, which also makes errors. For small samples, caution: with 50 cases, 90% correct can mean anything between about 79% and 96%.

**Why it is needed.** A meeting is convinced by three good answers and alarmed by one bad one. Both reactions are wrong for the same reason. An architect who thinks in distributions asks for 200 cases before discussing the model. That request ends many debates, since most of the opinions in the room concerned the same five examples.

<a id="sec_1_2_2"></a>

### 1.2.2 Three Causes of Variation

**Definition.** Answers to the same question vary because the model samples, because the context differs or because a part of the configuration has changed.

**Purpose.** Knowing the cause points to the suitable measure.

**What it includes.** The causes in the table. The first can be reduced through parameters but not always eliminated, even with settings that are meant to be deterministic. The second is often the largest. The third is the most surprising, because a provider may change something without the team noticing.

<a id="tbl-1-3"></a>



Table 1.3: Three causes of variation in answers and their measures

| Cause | Example | Measure |
|:---|:---|:---|
| Sampling | Two wordings of the same answer | Low randomness, fixed output structure |
| Context | A new document changes the retrieved passages | Versioned index, tests after changes |
| Configuration | A provider updates a model behind the same name | Fixed versions, comparison runs |



**Why it is needed.** “The AI is unpredictable” is a common complaint and a poor diagnosis. If answers differ because an index was rebuilt during the night, no change to the model will help. Teams that record context and versions with every answer can name the cause within minutes. All others discuss the character of the model.

<a id="sec_1_2_3"></a>

### 1.2.3 Contracts at the Edge of the Model

**Definition.** A contract at the edge of the model states the form and properties that an output must have before the system may use it.

**Purpose.** It protects deterministic parts from unexpected content.

**What it includes.** A structure with fields, types and permitted values. Checks of content: does the order number exist, is the date in the future, does the cited passage appear in the source? A defined reaction to a violation: repeat once, choose a simpler path, involve a person. A permitted way for the model to say that it does not know. Counting of violations as a measure. [Section 25.1 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-model-backed-components) shows how such contracts are implemented in a component.

**Why it is needed.** The output of a model is text from an untrusted source, even if it usually looks tidy. A system that passes it on unchecked works in all demonstrations. Then a customer writes a message with an inverted comma, a percentage or an instruction in it. A contract turns such surprises into a number on a dashboard.

<a id="sec_1_2_4"></a>

### 1.2.4 Errors That Look Right

**Definition.** A plausible error is an incorrect output that in form and tone cannot be distinguished from a correct one.

**Purpose.** The term explains why familiar signs of failure are missing and must be created by design.

**What it includes.** Invented details, confused cases, outdated facts, correct sentences about the wrong product. Ordinary software reports errors through exceptions, and here no exception occurs. Signs must be built: a citation that can be checked, a comparison with an authoritative value, a second independent path or a sample examined by people. Stated confidence of a model is a weak sign as long as it has not been compared with real results.

**Why it is needed.** People judge texts by their fluency. A hesitant employee with a correct answer is believed less than a system that is fluently wrong. Users therefore cannot serve as the only check. The design must offer them something to look at that is quicker to verify than the answer, such as the original sentence of the rule.

<a id="sec_1_2_5"></a>

### 1.2.5 Designing for Correction

**Definition.** Designing for correction means planning from the beginning how errors are noticed, corrected and used for improvement.

**Purpose.** It makes a system acceptable that will always contain some errors.

**What it includes.** Reversible actions before irreversible ones. Previews before execution. A short way for users to object. A place where objections arrive and are handled. A repair for people who were affected. The path from a confirmed error to a new test case. A limit above which the function is switched off. The effort for all this is estimated together with the function and not later.

**Why it is needed.** A rate of 97% sounds excellent. With 600,000 contacts a year, it means 18,000 errors. The number cannot be reduced to zero, so the architecture must have a place for them. Two systems with the same error rate can differ completely in their effect. In one, customers correct a misunderstanding with a tap. In the other, they write letters.

**Example.** The service copilot drafts replies for the agents of the contact centre. Its team measured how often they noticed wrong drafts. They caught two of three. The design was then changed in two places. Each draft now shows the two order facts on which it is based, directly beside the text. Amounts and dates are inserted by code and highlighted. The error rate of the model stayed at 3.1%. The share of wrong drafts that reached customers fell from about one in a hundred to one in four hundred. The improvement came entirely from the parts around the model.

> [!WARNING]
>
> ### Common Pitfall
>
> Repairing individual answers. A manager reports a strange answer, and a developer adds a sentence to the prompt that prevents exactly this one. Ten such repairs later, other answers have become worse, and nobody notices because nobody measured them. Collect the case, look for its cause, and change the configuration only with a run over all cases.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what happens when an output violates its contract.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Repeat with a hint about the error | Structural errors, enough time | Often successful; adds delay and cost, needs a limit |
> | Simpler deterministic path | A usable standard answer exists | Always available; less helpful for the user |
> | Hand over to a person | Serious consequences, few cases | Best quality; requires capacity and context |

<a id="sec-quality-attributes-ai"></a>

## 1.3 Quality Attributes of AI Systems

An architecture is judged by qualities such as speed, security and changeability. All of them remain valid for AI systems, and several are added. This section orders them, so that a team can choose the few that will decide its design. <a href="#fig-1-3">Figure 1.3</a> shows that a system is acceptable only when all four groups hold at once, so high task quality cannot make up for a leak or a missing way to stop it.



<a id="fig-1-3"></a>

![Four groups of qualities decide whether the system is acceptable](../../assets/diagrams/rendered/ch01-qualities.png)

*Figure 1.3: Four groups of qualities decide whether the system is acceptable*



<a id="sec_1_3_1"></a>

### 1.3.1 A Quality Model for AI Systems

**Definition.** A quality model lists the properties that can matter for a system and gives them shared names.

**Purpose.** It helps to discover requirements that nobody has expressed.

**What it includes.** <span data-source="iso-iec-25059">ISO/IEC 25059:2023</span> extends the familiar model of <span data-source="iso-iec-25010">ISO/IEC 25010</span> for AI. It adds functional adaptability, user controllability, transparency, robustness and intervenability to product quality. To quality in use, it adds the mitigation of societal and ethical risks. It also redefines functional correctness, because AI systems do not guarantee correct results in all observed circumstances. Its second edition (ISO/IEC FDIS 25059) was registered for formal approval in July 2026. For daily use, four groups are enough: task quality, safety with security and privacy, runtime behaviour, and control by people.

**Why it is needed.** Teams usually speak about the accuracy of answers and the cost of tokens. Lists such as this one raise the uncomfortable questions early. Can an operator intervene? What happens with unusual input? Does the system still fit when the task changes? A question asked in week two costs an hour, and the same question in week twenty costs a redesign.

<a id="sec_1_3_2"></a>

### 1.3.2 Task Quality

**Definition.** Task quality is the degree to which outputs fulfil the actual task for the intended users under real conditions.

**Purpose.** It states what “good” means before anyone optimizes.

**What it includes.** Correctness: is the content right? Completeness: is something important missing? Grounding: is it supported by the sources? Relevance: does it answer the question that was asked? Robustness: does it hold for typing errors, dialects, bad photos and unusual cases? Appropriate refusal: does it stay silent when it should? The weighting depends on the task. For a food allergy, completeness counts more than elegance. <a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a> shows how these properties are measured.

**Why it is needed.** “Quality” without further definition is filled by each participant with their own idea. The business means the solved problem, data science the score on a test set and marketing the tone. The disagreement becomes visible shortly before the release, when each side has evidence for its own version.

<a id="sec_1_3_3"></a>

### 1.3.3 Safety, Security and Privacy

**Definition.** This group covers protection against harm caused by the system, against attacks on it and against improper use of personal data.

**Purpose.** It sets limits that may not be exchanged for better average quality.

**What it includes.** Safety: advice or actions that can harm people, even without any attacker. Security: inputs that contain instructions, stolen data, misuse of tools. Privacy: personal data in prompts, logs, indexes and feedback. The three overlap but have different owners and different measures. An answer can be secure and still unsafe. The threats are described in [Section 20.1 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-threat-landscape), and Chapters <a href="ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> and <a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> of this book turn them into design.

**Why it is needed.** Averages do not help here. An assistant that answers 10,000 questions well and recommends mixing two cleaning products once has failed. Such requirements are formulated as limits and tested with special cases. They cannot be offset against speed, cost or friendliness, and the design must make this visible.

<a id="sec_1_3_4"></a>

### 1.3.4 Runtime Qualities

**Definition.** Runtime qualities describe how fast, how reliably and at what cost the system does its work under real load.

**Purpose.** They decide whether a good answer is also a usable one.

**What it includes.** Time to the first visible reaction and to the complete result. Throughput and quotas of the provider. Availability including all dependencies. Cost per successful task, not per call. Energy use, for which reliable figures are still rare. These qualities influence each other through one shared resource: the amount of text that the model reads and writes. More context can improve quality, and it makes each answer slower and more expensive.

**Why it is needed.** In the prototype, nobody pays and nobody waits in line. In operation, a chain of five model calls takes eleven seconds, and the customer has left after six. Such chains cannot be repaired with a faster server. The number of steps was an architectural decision, and it was made without a budget.

<a id="sec_1_3_5"></a>

### 1.3.5 Control by People

**Definition.** Controllability is the degree to which people can understand, influence, correct and stop the system.

**Purpose.** It keeps responsibility with those who bear it.

**What it includes.** For users: recognizing that it is AI, seeing the basis of an answer, correcting it and reaching a person. For operators: seeing what happens, changing limits, stopping a function without a release. For reviewers: reconstructing a case weeks later. Each of these abilities needs parts in the architecture, such as a stop switch, a trace or an interface for corrections. They cannot be added through a training course.

**Why it is needed.** Control is often promised in a document and missing in the system. “A person can always intervene” stands in the assessment, and the interface has no button for it. For uses with high risk, the law demands effective oversight. For all others, control is the condition under which users dare to rely on the system.

**Example.** At the beginning, the order assistant team listed 19 desired qualities, all marked “high”. A workshop asked for the three that would be defended if they conflicted. The answers were: no wrong refund above the limit, a first reaction within two seconds and a person within one minute on request. Several decisions followed directly. Refunds were moved into a service with fixed limits. The answer was streamed. A smaller model was chosen, although a larger one scored two points better.

> [!WARNING]
>
> ### Common Pitfall
>
> Accuracy as the only number. The report shows 93%, and everyone is satisfied. The remaining 7% are concentrated in complaints from customers with a disability, whose cases differ from the usual pattern. State at least one number for each of the four groups, and show the weakest group of cases beside the average.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which quality leads when qualities conflict.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Task quality leads | Expert work, few cases, time available | Larger models and more steps; higher cost and delay |
> | Runtime leads | Many simple cases, waiting customers | Small models, short context; difficult cases must be handed over |
> | Control leads | Actions with consequences, regulated area | Approvals and evidence; less automation |

<a id="sec-ai-system-lifecycle"></a>

## 1.4 The AI System Lifecycle

A software system is changed when its owners decide to change it. An AI system also changes when the world, the data or the provider changes. The lifecycle therefore has no quiet phase at the end. This section describes the stages and what connects them.

At enterprise level, the *Enterprise AI Governance Handbook* covers the enterprise lifecycle from idea to funded use and retirement in [Section 1.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-ai-lifecycle). It also covers experiments with stop criteria agreed before the start in [Section 5.5 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch05-use-case-discovery-and-intake.md#sec-experiments-stop-criteria). <a href="#fig-1-4">Figure 1.4</a> shows that the evaluation cases are not a stage of their own: they grow at every stage and connect framing with retirement.



<a id="fig-1-4"></a>

![Evaluation cases connect all stages of the lifecycle](../../assets/diagrams/rendered/ch01-lifecycle.png)

*Figure 1.4: Evaluation cases connect all stages of the lifecycle*



<a id="sec_1_4_1"></a>

### 1.4.1 The Stages

**Definition.** The lifecycle of an AI system comprises framing, exploring, building, releasing, operating, changing and retiring.

**Purpose.** It orders the work and shows which results a stage must deliver to the next.

**What it includes.** The stages in the table. <span data-source="iso-iec-5338">ISO/IEC 5338:2023</span> describes life cycle processes for AI systems and builds on the established standards for systems and software. It adds processes for data, knowledge and continuous validation. The stages are passed through several times, and each important change begins again with framing on a small scale.

<a id="tbl-1-4"></a>



Table 1.4: Stages of an AI system’s life: central question and result

| Stage | Central question | Result |
|:---|:---|:---|
| Frame | Which task, for whom, with which errors? | Goal, limits, first cases |
| Explore | Can it work, and with which pattern? | Evidence on real cases |
| Build | How does it become a system? | Tested configuration |
| Release | Is it good enough for real users? | Approval, staged start |
| Operate | Does it stay good? | Measures, confirmed errors |
| Change | What must be adapted? | New configuration with comparison |
| Retire | Is it still worth it? | Orderly end, data removed |



**Why it is needed.** Many plans know two stages, the project and the operation. Exploration then happens under the name of implementation and is late from the first day. Operation has a budget for servers, but none for new cases, new models or changed rules. A lifecycle with named stages gives this work a place in the plan.

<a id="sec_1_4_2"></a>

### 1.4.2 Exploration Before Commitment

**Definition.** Exploration is limited work with the purpose of finding out whether and how a task can be solved.

**Purpose.** It buys knowledge cheaply before an architecture is fixed.

**What it includes.** One question per experiment. A fixed duration, typically two to six weeks. Real cases, including difficult ones. The simplest possible technique, often a script. Criteria for success and for stopping, written down beforehand. The result is a report on evidence and not a product. Code from the exploration may be thrown away. The *Enterprise AI Governance Handbook* describes how such tests are financed and decided in [Section 5.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch05-use-case-discovery-and-intake.md#sec-experiments-stop-criteria).

**Why it is needed.** Uncertainty about feasibility cannot be removed by planning. A team that promises quality before the first test promises something that it does not know. On the other hand, exploration without an end becomes a hobby. The fixed end with a decision distinguishes it from a pilot that runs for two years because nobody wants to end it.

<a id="sec_1_4_3"></a>

### 1.4.3 Evaluation as the Connecting Thread

**Definition.** Evaluation cases accompany the system through all stages and grow with it.

**Purpose.** They hold the shared understanding of what the system is supposed to do.

**What it includes.** The first 20 cases arise during framing, from conversations with users. Exploration adds difficult ones. Building uses them with every change. The release sets thresholds. Operation supplies confirmed errors as new cases. A change is compared against all of them. At the end, they document what the system achieved. An owner in the business confirms the expected properties. <a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a> covers their architecture.

**Why it is needed.** Specifications describe the intention in sentences that everyone can interpret. A case is less elegant and leaves less room. “The assistant answers returns questions correctly” can be discussed for hours. A customer with a gift, without a receipt, on day 31, has a right answer or shows that a rule is missing.

<a id="sec_1_4_4"></a>

### 1.4.4 Releases Smaller Than the Vision

**Definition.** A staged release brings a limited version to a limited group before more functions or users follow.

**Purpose.** It restricts the consequences of errors that no test has found.

**What it includes.** Dimensions along which a system can grow: topics, users, languages, autonomy and channels. One dimension grows at a time, so that effects can be explained. A comparison with the group that does not yet use the system. Conditions for the next step. A path back. The first version should be useful and boring. Autonomy is the last dimension, since it requires the most evidence.

**Why it is needed.** Users ask questions that no developer would think of. The first hundred real conversations teach more than the thousand invented ones before. If they take place with 200 employees, the lessons are cheap. With two million customers on the first day, the same lessons are in the newspaper.

<a id="sec_1_4_5"></a>

### 1.4.5 Change From Outside

**Definition.** Change from outside comprises events that alter behaviour or suitability of the system without any action by the team.

**Purpose.** It explains why operation needs a permanent budget for engineering.

**What it includes.** Providers retire model versions, often with a notice of some months. Sources change. Customers behave differently, in particular when they learn how the system reacts. Laws and policies change. Attackers find new ways. For each event, the design determines who notices it, by which signal and how quickly a reaction is possible. Chapters <a href="ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a> and <a href="ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> describe drift and replacement.

**Why it is needed.** A system without changes to its code is considered stable. For AI systems, this is a deceptive comfort. The forecast was trained before the new competitor opened. The assistant quotes a rule that was valid in spring. Nothing has crashed, and the service level is met. Only a comparison with fresh cases shows that the system has aged.

**Example.** The retailer analysed all changes to its first five AI systems within a year. There were 212 changes. Only 61 were planned by the teams. In 84 cases a source had changed, in 38 a rule or a price and in 17 a model version. In 12 cases, users had found a new kind of question. On average, each system needed 1.4 people for care after the release. The original plans had assumed 0.3. The number has been part of every business case since then.

> [!WARNING]
>
> ### Common Pitfall
>
> The pilot that slowly becomes production. A test for one department receives a second department, then a customer channel. Nobody decides on a release, so nobody asks for limits, traces or an owner. Name the stage on the first page of the system, and let the platform enforce a user limit for everything that is still a test.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose along which dimension the first version is limited.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Few topics, all users | Clear demand for frequent questions | Broad benefit; users must understand what is missing |
> | Few users, all topics | Great variety, unknown questions | Fast learning; weak areas affect the first users |
> | Suggestions only, no actions | Consequences of errors unclear | Safe start; the largest benefit comes later |

<a id="sec-views-documentation"></a>

## 1.5 Views and Documentation

A design that exists only in the heads of its developers cannot be reviewed, handed over or defended. AI systems need the familiar views and a few additional ones. This section proposes a set that stays small enough to remain current.

At enterprise level, the *Enterprise AI Governance Handbook* covers the layers and building blocks of the enterprise reference architecture in [Section 15.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch15-enterprise-ai-reference-architecture.md#sec-layers-building-blocks). It also covers architecture reviews of AI systems and the questions that matter in [Section 20.2 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-reviews). <a href="#fig-1-5">Figure 1.5</a> shows that each reader’s question leads to one of six views, that decisions are recorded with their evidence, and that the system card summarizes them for everyone.



<a id="fig-1-5"></a>

![Six views, decisions with evidence and one card for everyone](../../assets/diagrams/rendered/ch01-views.png)

*Figure 1.5: Six views, decisions with evidence and one card for everyone*



<a id="sec_1_5_1"></a>

### 1.5.1 Six Views

**Definition.** A view shows the system from one perspective for certain readers and questions.

**Purpose.** It allows people with different interests to examine the same design.

**What it includes.** Three familiar views: context, components and operation. Three that carry particular weight for AI: data and knowledge, behaviour, and evaluation. Each view fits on a page and names its readers. The idea of selecting views by the questions of their readers is well established in software architecture, for example in *Software Architecture in Practice*. What is new is only the selection.

<a id="tbl-1-5"></a>



Table 1.5: Six views of an AI system and their first readers

| View | Shows | First readers |
|:---|:---|:---|
| Context | Users, neighbouring systems, providers, people | Business, governance |
| Components | Parts, interfaces, responsibilities | Developers |
| Data and knowledge | Sources, owners, flows, retention | Data protection, data owners |
| Behaviour | Steps of one request, limits, exceptions | Security, testers |
| Evaluation | Cases, measures, thresholds | Product owner, assurance |
| Operation | Environments, versions, alarms, fallback | Operations |



**Why it is needed.** A single large diagram tries to answer all questions and answers none. The data protection officer searches for personal data between load balancers. A reader who finds their question on the first page will read the second. The others can stay closed, and no one has missed anything.

<a id="sec_1_5_2"></a>

### 1.5.2 The Path of One Request

**Definition.** The behaviour view follows one request through all steps, with the data, decisions and possible errors of each step.

**Purpose.** It shows where the model decides and where code decides.

**What it includes.** A typical case and two difficult ones. For each step: input, part, output, time, cost, limit. A mark at every point where untrusted content enters. A mark at every point where something outside the system changes. The reaction to failure of each step. The path is drawn before the build and compared later with real traces.

**Why it is needed.** Component diagrams show that an assistant is connected to an order system. They do not show that the text of a customer influences which order is opened. Most problems of security, speed and cost become visible only on the path. A team that draws it for the first time usually finds a step that nobody had planned.

<a id="sec_1_5_3"></a>

### 1.5.3 Decision Records with Evidence

**Definition.** A decision record states the question, the options, the choice and its reasons. For AI systems, it also contains the evidence and an expiry condition.

**Purpose.** It makes decisions understandable and shows when they must be reopened.

**What it includes.** The usual fields of an architecture decision record. In addition: the evaluation run on which the choice is based, with date and versions. The difference between options with its uncertainty. The condition for a review, such as a price change, a new model or a date. The current status. Typical decisions concern pattern, model, retrieval method, limits of autonomy and hosting.

**Why it is needed.** “We chose this model because it was the best” is true for some weeks. Without the numbers, nobody can tell later whether the reason still applies. With them, a new team repeats the run in an afternoon and knows more. A decision with an expiry condition is not a sign of uncertainty. It is honest about the pace of the field.

<a id="sec_1_5_4"></a>

### 1.5.4 The System Card

**Definition.** A system card describes purpose, limits, quality and responsibilities of an AI system on one or two pages in plain language.

**Purpose.** It gives everyone outside the team a reliable first answer.

**What it includes.** What the system does and for whom. What it must not be used for. The most important measures with date and weakest group. Sources and models. Supervision and contact. Known weaknesses. The card is generated from the release as far as possible, so that versions and measures are correct. It grew out of the proposal for model cards, which describe a single model. <a href="ch22-system-governance-and-evidence.md#sec-system-governance-evidence">Chapter 22</a> shows the complete evidence for governance and regulation.

**Why it is needed.** Questions about AI systems arrive from all sides: works council, customers, audit, sales. If each one is answered individually, the answers differ. A public or internal card with a date ends most of these conversations with a link. It also disciplines the team, because known weaknesses must be written down.

<a id="sec_1_5_5"></a>

### 1.5.5 Documentation That Stays Current

**Definition.** Current documentation is kept in the same place and changed with the same procedure as the system itself.

**Purpose.** It prevents a second, more beautiful system from existing on paper.

**What it includes.** Text and diagrams in the repository. Generated parts: versions, measures, list of tools, list of sources. Hand-written parts: reasons, limits, risks. A check in the pipeline that a new tool or source also appears in the documentation. A review of the hand-written pages every six months. Deletion of everything that nobody has opened in a year.

**Why it is needed.** AI systems change weekly. A document of 60 pages is outdated after a month, and everyone knows it. Readers then trust none of the pages, including the 55 correct ones. Ten current pages are read. The rest can be derived from the code, the configuration and the traces.

**Example.** An external auditor asked the order assistant team how a customer’s message could influence a refund. The team showed the path of one request on a single page. Eleven steps were drawn, and two were marked in colour. In step four, the model reads the message. In step nine, the refund service checks entitlement and limit without using the message. The conversation had been planned for three hours. It ended after 40 minutes, and the auditor asked for a copy of the page as an example for others.

> [!WARNING]
>
> ### Common Pitfall
>
> The diagram with one box called “AI”. Around it are 30 carefully drawn systems, and inside it are all the open questions. Reviewers approve the drawing because the familiar part looks familiar. Draw the inside of the box first: sources, instructions, checks, limits and the way out when something fails.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much is documented.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | System card and path of one request | Minimal risk, small team | One day of work; sufficient for most reviews |
> | All six views and decision records | Several teams, elevated risk | Good basis for change and audit; needs an owner |
> | Complete technical documentation | High-risk use under the AI Act | Required by Article 11; plan it from the first day |

<a id="sec-scoping-store-assistant"></a>

## 1.6 Worked Example — Scoping the Store Knowledge Assistant

**Context and constraints.** The reference retailer operates 220 stores and has about 7,200 employees. Their operating rules fill 1,900 pages in four systems. Employees with a question call the regional office 5,200 times a month, with a median wait of eleven minutes. The portfolio had funded an assistant that answers such questions on the six shared handheld devices of a store. The introduction to the stores is told in [Section 8.6 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch08-workforce-skills-and-change.md#sec-rolling-out-store-assistant). This book follows the design. The team consisted of five people and had twelve weeks until the pilot. No personal log of employees was permitted, and answers had to be available in many languages.

**Alternatives considered.** The prototype of an enthusiastic developer already existed. It sent all manuals to a large model and answered remarkably well. The team compared three system boundaries.

<a id="tbl-1-6"></a>



Table 1.6: System boundaries compared for the store knowledge assistant

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Extend the prototype | Ready in three weeks | Rejected: no versions, no owners, 0.40 euros per question |
| Buy a search product with AI | Little own work | Rejected: no route to the product database, no control of languages |
| Own system on the shared platform | Gateway, evaluation and identity available | Chosen, with the rule owners inside the design |



**Outcome.** The architect drew the five kinds of parts on a wall and asked for an owner of each. After two hours, eleven cards had a name and six did not. The discussion about these six determined the scope.

<a id="tbl-1-7"></a>



Table 1.7: Scope decisions for the store knowledge assistant

| Question | Decision | Consequence for the design |
|:---|:---|:---|
| Which topics? | Returns, promotions, food safety, cash handling | 70% of calls, 640 pages instead of 1,900 |
| What about allergens? | Never answered from text | Tool that reads the product database |
| Who corrects a wrong rule? | The owner in the business, in the manual | No knowledge in the prompt |
| What if no rule exists? | Say so and offer the regional office | A list of missing rules every week |
| Which languages? | Answer in the language of the question | Rule also shown in the official language |
| What is recorded? | Question, sources, versions, store; no person | Deletion after 30 days |



The leading qualities were chosen in the same workshop: no dangerous statement on food safety, a visible source for each answer, and a first reaction within three seconds. <a href="#fig-1-6">Figure 1.6</a> shows that the boundary of the design drawn around the store assistant includes employees, rule owners and the regional office, and not only the software.



<a id="fig-1-6"></a>

![The design boundary of the store assistant includes people](../../assets/diagrams/rendered/ch01-retailer-scope.png)

*Figure 1.6: The design boundary of the store assistant includes people*



**Costs and measures.** Scoping took nine working days. The first configuration consisted of one model, two instructions, one index, one tool and 60 evaluation cases from recorded phone notes. It answered 71% of the cases correctly. This was less than the prototype had seemed to achieve. The prototype had never been measured, and with the same cases it reached 74% at twelve times the cost. The difference to the pilot’s threshold of 90% was now visible and could be divided into tasks.

**Failure scenario.** In the third week, a store reported that the assistant gave a return period of 30 days for opened headphones. The correct period was 14 days. A developer found the cause quickly: the manual was wrong. To help the store at once, the developer added a sentence to the instructions: “Opened headphones can be returned within 14 days.” The answer was correct from then on, and the store was grateful.

The team had found a fast way. Within five weeks, 31 such sentences had accumulated. Then the legal department changed the period for electronics in the manual, this time correctly. The assistant continued to give the old period, because the instruction was stronger than the source. It even cited the new manual page beside the old number. An employee in the pilot noticed the contradiction. About 40 customers had received wrong information, and nobody could say which of the 31 sentences were still true.

All 31 sentences were removed on one afternoon. Nineteen became corrections in the manuals, made by their owners. Seven had been superfluous. Five were real rules of behaviour and stayed in the instructions. The boundary was then made explicit: facts live in sources with an owner, and instructions describe only behaviour. A check in the pipeline now rejects instructions that contain numbers, periods or product names. Rule owners promised to answer corrections within one working day, and their time was included in the plan. The team had drawn these people into the diagram in the first week. It had not yet designed the way to them.

> [!NOTE]
>
> ### Review Checklist — AI Systems Architecture Foundations
>
> - □ The design shows interaction, orchestration, knowledge, models, tools and controls, each with an owner.
> - □ Calculations, permissions, limits and money are handled by code and not by the model.
> - □ Facts live in sources with owners, and instructions contain only behaviour.
> - □ Every answer can be traced to a complete configuration with versions.
> - □ Outputs of the model pass a contract check with a defined reaction to violations.
> - □ Users can verify an answer faster than they could find it themselves.
> - □ Three leading qualities are named, and the weakest group of cases is reported.
> - □ People who maintain, supervise and take over are part of the design and the budget.
> - □ The stage of the system is known, and a test cannot grow into production unnoticed.
> - □ The path of one request is drawn, with marks for untrusted input and external effects.

*Developed as a case:* [A reliable answer in the store](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/store-assistant/index.html).

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- An AI system consists of a model and of everything that makes its output useful and acceptable.
- Give the model what only a model can do, and leave rules, limits and money to code.
- Behaviour results from a configuration, so versions of all parts are released together.
- Errors look like correct results. Signs of error must be designed.
- Four groups of qualities matter: task quality, safety, runtime and control by people.
- Evaluation cases connect all stages, from the first conversation to the retirement.
- People who maintain knowledge belong inside the boundary of the design.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  Which tasks of a refund belong in deterministic parts, and which in probabilistic ones (Section 1.1)?
2.  Why do answers to the same question vary, and which measure fits each cause (<a href="#sec-probabilistic-components">Section 1.2</a>)?
3.  Why can requirements for safety not be offset against average quality (<a href="#sec-quality-attributes-ai">Section 1.3</a>)?
4.  Which kinds of change reach an AI system from outside, and who should notice them (<a href="#sec-ai-system-lifecycle">Section 1.4</a>)?
5.  Why was the sentence about headphones in the instructions harmful although it was correct (<a href="#sec-scoping-store-assistant">Section 1.6</a>)?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025.
- Bass, L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*. Addison-Wesley, 2025.
- Bass, L., Clements, P. and Kazman, R. *Software Architecture in Practice*, 4th ed. Addison-Wesley,
  2021. 
- Yan, E. et al. *What We Learned from a Year of Building with LLMs*. O’Reilly Radar, 2024.
- Amazon Web Services. *AWS Well-Architected Framework: Generative AI Lens*. 2025.
- Google Cloud. *Well-Architected Framework: AI and ML Perspective*. Google Cloud documentation.
- Microsoft. *Azure Well-Architected Framework: AI Workloads on Azure*. Microsoft Learn.
- ISO/IEC 5338:2023. *Information technology — Artificial intelligence — AI system life cycle processes*.
- ISO/IEC 25059:2023, *Software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Quality model for AI systems*.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.
- Mitchell, M. et al. “Model Cards for Model Reporting”. *Proceedings of the Conference on Fairness, Accountability, and Transparency (FAT\*)*, 2019.

<!-- /library -->

---

← [The AI Systems Architect Role](../front-matter/ai-systems-architect-role.md) · [Contents](../../README.md) · [2. Framing the Problem and Requirements](ch02-framing-the-problem-and-requirements.md) →
