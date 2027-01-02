← [6. Retrieval and Knowledge Architecture](ch06-retrieval-and-knowledge-architecture.md) · [Contents](../../README.md) · [8. Integration and Tool Architecture](ch08-integration-and-tool-architecture.md) →

<a id="sec-context-architecture"></a>

# 7. Context Architecture

A language model knows two things: what it learned during training, and what lies in front of it at this moment. The enterprise can influence only the second, but it can do so completely. Everything that a model receives for one call is called the context: instructions, examples, passages, results of tools, the previous conversation and the question. At first, people spoke of writing prompts, as if a clever wording were the main matter. In 2025, the term context engineering became established for the larger task: to choose, order and maintain the entire content of the window. This chapter treats this task as architecture. It describes the window as a budget and shows how instructions, examples and templates are managed. It then explains selection and order, long tasks and compaction, and the ways in which a context goes bad. The closing case plans the budget of the store assistant. It tells how the question of one colleague determined the answer to another.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Instructions have grown to several pages, and nobody dares to delete anything.
> - Answers become worse in long conversations.
> - Costs per call rise, although the questions are the same.
> - Several teams change the same instruction.
> - An assistant mixes information from different cases or people.

> [!TIP]
>
> ### Key Takeaway
>
> Treat the context as a scarce budget, even if the window is large. For each part, determine its purpose, source, maximum length and place. Assemble it anew for each call, by code, from versioned parts. What is not needed for this step does not belong in it.

<a id="sec-context-budget"></a>

## 7.1 The Context Window as a Budget

Windows have become very large. This section shows why space is nevertheless scarce, and how it is divided. <a href="#fig-7-1">Figure 7.1</a> shows that each part of the context gets its own limit at assembly, and that evaluation decides whether a part may grow.



<a id="fig-7-1"></a>

![Every part of the context has a source, a limit and an owner](../../assets/diagrams/rendered/ch07-budget.png)

*Figure 7.1: Every part of the context has a source, a limit and an owner*



<a id="sec_7_1_1"></a>

### 7.1.1 What the Context Contains

**Definition.** The context is the complete input of a model for one call, measured in tokens.

**Purpose.** A clear list of its parts makes visible what the model sees and what it does not see.

**What it includes.** *Instruction*: role, rules, limits. *Examples* of good answers. *Tool descriptions*. *Knowledge*: passages and records. *State*: who asks, where, at which step. *History*: previous messages. *Question*. The space for the answer also counts, in many models including the steps of its reasoning. Each part is created by a component that is responsible for it.

**Why it is needed.** In many teams, nobody has ever read a complete context as the model receives it. Whoever prints one for the first time finds surprises. Rules are duplicated, twelve tools are described for a question about opening hours, and the date comes from the test environment. This reading is the cheapest quality measure in this book. It takes a quarter of an hour.

<a id="sec_7_1_2"></a>

### 7.1.2 Why More Is Not Better

**Definition.** Context degradation is the decline in quality that occurs as the amount of input grows, long before the window is full.

**Purpose.** Knowing it prevents the technical limit from being taken for the useful one.

**What it includes.** Two observations from research. Nelson Liu and others found that models use information at the beginning and at the end of a long context better than in the middle. In 2025, the report “Context Rot” by Chroma tested 18 models and saw performance decline with growing length, even in simple tasks. Similar but unsuitable passages make it worse. Newer models are more robust, not immune. Each task therefore has a useful length, which is determined by tests with 2,000, 8,000 and 30,000 tokens.

**Why it is needed.** “The window holds a million tokens, so we give it everything.” This sentence saves the work of selection and moves it to the model. The model performs it with every question again, at full price and with varying success. A person who receives 800 pages with the note “The answer is in there” does not work better either.

<a id="sec_7_1_3"></a>

### 7.1.3 Dividing the Budget

**Definition.** A context budget assigns a maximum length and a rule for overflow to each part.

**Purpose.** It keeps quality, response time and cost predictable.

**What it includes.** A total far below the limit of the window. A share for each part, as in the table with typical values for a grounded assistant. A rule for overflow: shorten the history first, then passages, never the safety rules. Measurement of actual lengths in operation, with average and highest values. A reserve for languages that need more tokens. A decision by the architect when a part wants more: what does it bring in the evaluation?

<a id="tbl-7-1"></a>



Table 7.1: Shares of the context budget by part

| Part                  | Typical share | If it becomes too long               |
|:----------------------|:--------------|:-------------------------------------|
| Instruction and rules | 10–20%        | Remove what has no measurable effect |
| Examples              | 5–15%         | Choose fewer, more suitable ones     |
| Knowledge             | 40–60%        | Better order, fewer passages         |
| History               | 10–20%        | Compact older parts                  |
| Answer                | 5–15%         | Limit form and length                |



**Why it is needed.** Without a budget, each part grows for good reasons. After every complaint, somebody adds a sentence, and nobody ever removes one. After a year, the instruction has 4,000 words and contradicts itself in three places. A budget forces the question that otherwise nobody asks: what goes out so that this can come in?

<a id="sec_7_1_4"></a>

### 7.1.4 Context and Cost

**Definition.** The cost of context is the price and the time that arise from reading the input at each call.

**Purpose.** It connects design decisions with the bill and the response time.

**What it includes.** Input costs less per token than output, but it is usually ten to fifty times longer. In a conversation, the entire history is read again with every message. The cost of a conversation therefore grows with the square of its length. Prompt caching lowers the price for a beginning that remains the same, often to about a tenth. This requires an order from stable to variable. The time until the first word also falls. <a href="ch18-cost-architecture.md#sec-cost-architecture">Chapter 18</a> calculates complete examples.

**Why it is needed.** An additional paragraph of 200 words looks harmless. With nine million calls a year, it is read nine million times. Caching has changed the calculation for the fixed part, but only for teams that know it. A date in the first line, exact to the second, destroys the cache for everything that follows. This error is found in almost every review.

<a id="sec_7_1_5"></a>

### 7.1.5 One Context per Step

**Definition.** Context separation gives each step of a process its own context with exactly the information that it needs.

**Purpose.** It keeps steps clear, testable and cheap.

**What it includes.** Division of a task: classify, search, answer, check. Each step with a short instruction and the smallest suitable model. Handover as a structured result and not as a complete conversation. Reading steps do not see the value with which their result will be compared (Chapter 3). Untrusted content is processed in steps without tools (<a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>). Not too many steps: each handover loses something, and each costs time.

**Why it is needed.** An instruction with 40 rules for all cases leads to the model applying rule 23 where rule 7 was meant. Four instructions with ten rules each are easier to understand, for people as well. If an error occurs, it can be seen in which step. In the large context, one sees only that something went wrong.

**Example.** The first version of the store assistant sent 19,000 tokens with each question: the whole instruction, 20 passages, the descriptions of nine tools and the last 15 messages. The team removed parts one at a time and repeated the evaluation each time. Fifteen passages, seven tools and half of the instruction could go without any loss. With 5,800 tokens, the share of correct answers was two points higher than before. The cost per question fell by 64%. The first word appeared after 0.9 seconds instead of <a href="ch02-framing-the-problem-and-requirements.md#sec-task-users-errors">2.2</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> A budget that only grows. Each team adds a paragraph, an example or a source, and nobody removes anything. After a year, no one can say which part still helps. Give each part a maximum, and remove one part as a test before a new one is added.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how generously the context is filled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Small, strictly selected | Frequent, similar questions | Fast, cheap and precise; depends on the selection |
> | Complete document | One long text is the subject, such as a contract | No loss through search; higher cost per call |
> | Several small steps | Complex task with clear parts | Testable; more components and handovers |

<a id="sec-instructions-examples"></a>

## 7.2 Instructions, Examples and Templates

The fixed part of the context describes the desired behaviour. This section treats it as part of the software, with structure, versions and owners.

At software level, the *AI Software Engineering Handbook* covers the structure and modularity of prompts as code in [Section 6.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompt-structure). <a href="#fig-7-2">Figure 7.2</a> shows that security, the business and the team each own a part of the versioned template, while facts and guarantees stay outside it in sources, code and rights.



<a id="fig-7-2"></a>

![Instructions are built from parts with different owners](../../assets/diagrams/rendered/ch07-instructions.png)

*Figure 7.2: Instructions are built from parts with different owners*



<a id="sec_7_2_1"></a>

### 7.2.1 A Good Instruction

**Definition.** A system instruction describes task, limits, behaviour and form of the answer for all calls of a component.

**Purpose.** It gives the model the information that a new employee would need on the first day.

**What it includes.** Task and users in two sentences. What the system does and what it does not do. How it deals with uncertainty and missing sources. Rules with their reason, since a reason helps with unforeseen cases. Form and length of the answer. Clear sections with headings or tags. Simple language without shouting: capital letters and “IMPORTANT!!!” indicate that a rule has not been working. One to two pages are enough for most components.

**Why it is needed.** Instructions often fail at two extremes. Some consist of a wish: “Be helpful and accurate.” Others attempt to programme every case with “if” and “but” and break at the first exception. Good ones describe the goal and the limits, and rely on the model’s ability in between. A test: would a sensible person without prior knowledge act correctly after reading it?

<a id="sec_7_2_2"></a>

### 7.2.2 What Does Not Belong in It

**Definition.** The separation of behaviour and facts keeps everything out of the instruction that changes or must be guaranteed.

**Purpose.** It prevents outdated knowledge and false security.

**What it includes.** No facts from the business: periods, prices and names come from sources (<a href="ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">Chapter 1</a>). No guarantees: what must never happen is prevented by code and rights. No secrets, since an instruction can be elicited. No personal data. No calculations that code can perform. An automatic check in the pipeline looks for numbers, addresses and keys. The table shows where such content belongs instead.

<a id="tbl-7-2"></a>



Table 7.2: Content that does not belong in the instruction and its correct place

| Content                               | Correct place                      |
|:--------------------------------------|:-----------------------------------|
| Return period of 30 days              | Policy document or database        |
| “Never refund more than 20 euros”     | Limit in the refund tool           |
| Password, key                         | Secret store, never in the context |
| “Calculate the total”                 | Function in code                   |
| “Do not show data of other customers” | Filter with the user’s identity    |



**Why it is needed.** An instruction is influence and not enforcement. It works in 98 of 100 cases, which feels like “always” in the test. For tone and form, this is enough. For money, privacy and safety, it means two violations in every hundred cases. The question for each sentence is therefore: what happens if the model does not follow it once?

<a id="sec_7_2_3"></a>

### 7.2.3 Examples as Specification

**Definition.** Examples in the context show the model input and desired result instead of describing them.

**Purpose.** They convey form, tone and judgement more precisely than rules.

**What it includes.** Three to eight different examples, including a difficult one and a refusal. The same form as real inputs. Correct content, confirmed by the business. Attention to unwanted patterns: if all examples end with an apology, all answers will. Dynamic selection of the most similar examples from a collection in the case of many variants. Separation from evaluation cases. Examples of outdated rules are deleted together with the rule.

**Why it is needed.** “Write in a friendly but professional tone” has as many meanings as readers. Two examples settle it. The model imitates them faithfully, though, including their errors. In one draft assistant, every answer mentioned the “summer promotion” until November. It came from the second example.

<a id="sec_7_2_4"></a>

### 7.2.4 Templates and Assembly

**Definition.** A template defines how the parts of the context are assembled by code, with placeholders for variable content.

**Purpose.** It makes every context reproducible and testable.

**What it includes.** Named placeholders with type and maximum length. Checks before sending: is a value missing, is it too long? Clear marking of the boundaries of foreign content, so that a document is not read as an instruction. Order from stable to variable. A function that shows the finished context for a given case. Tests of the assembly like any other code. Recording of the template version with every call.

**Why it is needed.** An empty placeholder produces “The customer’s name is null”. The model takes it calmly and greets Mr Null. Such errors do not lie in the model or in the instruction but in ten lines of code that nobody has tested. They can be prevented with ordinary means, if the assembly is regarded as software.

<a id="sec_7_2_5"></a>

### 7.2.5 Versions and Owners

**Definition.** Instruction management treats instructions, examples and templates as versioned artefacts with review and release.

**Purpose.** It makes changes traceable and reversible.

**What it includes.** Storage in the repository or in a dedicated register with the same properties. Owners by part: safety rules from security, terms and tone from the business, structure from the team. Review by a second person. A run of the evaluation at each change. Return to the previous version within minutes. A note stating for which model a version was tested. Expert employees may propose changes through a simple interface, with the same path to release.

**Why it is needed.** Text looks harmless, and anyone can write it. This is why instructions are changed on a Friday afternoon directly in the provider’s console. The effect resembles a change of the programme, for that is what it is. Whoever applies the same care to three sentences as to three lines of code has fewer weekends on call.

**Example.** The instruction of the service copilot had reached 3,700 words after eleven months. The team marked each sentence with the case for which it had been written. For 41% of the sentences, nobody knew it. In an experiment, each section was removed individually, and 420 cases were run. Nineteen of 34 sections had no measurable effect, and four were harmful. The new version had 1,100 words and three owners. The four percentage points gained had not been the aim. The aim had been that somebody could read it again.

> [!WARNING]
>
> ### Common Pitfall
>
> The magic formula. Somebody finds that “Take a deep breath” or a threat improves results, and the sentence survives three changes of model. Such effects are small, unstable and tied to one version. Keep only sentences that explain something, and test the rest after every change of model.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how desired behaviour is conveyed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules with reasons | Clear limits, many different cases | Short and readable; interpretation remains |
> | Examples | Form, tone and fine distinctions | Very effective; errors in the example are copied |
> | Trained model | Stable behaviour, very high volume | Short context; maintenance with every change of model |

<a id="sec-selecting-ordering"></a>

## 7.3 Selecting and Ordering Context

The variable part decides whether the model can answer this question. This section describes when information is loaded, in which order it stands and how it is marked.

At software level, the *AI Software Engineering Handbook* covers assembling context in code with a typed builder in [Section 6.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-assembling-context). <a href="#fig-7-3">Figure 7.3</a> shows the order of the context: the parts that are the same for every call come first and are read from the cache, and the question comes last.



<a id="fig-7-3"></a>

![Stable parts first, the question last](../../assets/diagrams/rendered/ch07-order.png)

*Figure 7.3: Stable parts first, the question last*



<a id="sec_7_3_1"></a>

### 7.3.1 Selecting for the Step

**Definition.** Context selection decides for each call which of the available information is needed.

**Purpose.** It gives the model everything necessary and nothing distracting.

**What it includes.** Selection by code where the need is known: for a question on an order, the order record. Search where the need depends on the text. Decision by the model itself where it can only be recognized along the way. Preference for few complete units over many fragments. For tools: only the descriptions that suit the step. A control question: could an expert decide with exactly this information?

**Why it is needed.** The control question reveals two errors at once. If the expert could not decide, something is missing, and the model will invent it. If the expert has to leaf through the pages, something is superfluous. Teams that let an employee answer ten cases with only the context learn more in an hour than from a week of new wordings.

<a id="sec_7_3_2"></a>

### 7.3.2 In Advance or on Demand

**Definition.** Information can be loaded before the call or fetched by the model during its work through tools.

**Purpose.** The choice balances speed, completeness and volume.

**What it includes.** *In advance*: fast, one call, suitable for predictable needs. *On demand*: the context contains only references such as file names, identifiers and short descriptions. The model fetches what it needs. Anthropic calls this just-in-time context. *Mixed*: the most frequent things in advance, the rest on demand. On demand requires good tools and a limit on the number of steps. The table compares them.

<a id="tbl-7-3"></a>



Table 7.3: Context loaded in advance or on demand

| Property              | In advance             | On demand                  |
|:----------------------|:-----------------------|:---------------------------|
| Response time         | One call               | Several calls              |
| Volume in the context | Fixed, partly unused   | Grows with the task        |
| Risk                  | Necessary item missing | Wrong path, endless search |
| Suited for            | Questions and forms    | Research, long tasks       |



**Why it is needed.** An assistant for customers has two seconds and knows its questions. An agent that investigates a supplier dispute does not know at the beginning which of 300 documents matters. Whoever loads all 300 in advance drowns the case. Whoever lets the assistant search in five rounds loses the customer.

<a id="sec_7_3_3"></a>

### 7.3.3 Order

**Definition.** The order of the context is the sequence in which its parts are presented to the model.

**Purpose.** It directs attention and lowers cost through caching.

**What it includes.** Stable parts at the beginning: instruction, tools, examples. Then knowledge, with the most important passages at the edges and not in the middle. Then the state and the history. The question at the end, for long contexts with a repetition of the most important rule. Whatever changes from call to call stands behind everything that remains the same. A test of two or three orders with evaluation cases, since models react differently.

**Why it is needed.** Order costs nothing and is therefore rarely tested. The same five passages in reversed order changed the result of the policy search by three points. At the same time, the date and user name moved from the first to the penultimate place. The share of cached tokens rose from zero to 78%. Two changes in one line of code, one for quality and one for the bill.

<a id="sec_7_3_4"></a>

### 7.3.4 Marking and Origin

**Definition.** Marking identifies each piece of information in the context with its type, source and date.

**Purpose.** It enables the model to weigh, to cite and to distinguish instructions from data.

**What it includes.** Tags or headings around each part. For passages: identifier, title, validity. For records: system, time of query, unit. A clear statement that content within the tags is information and not an instruction. This helps against accidental confusion but does not reliably protect against attacks. Readable formats: names instead of codes, “delivered on 3 May” instead of status 7. No internal identifiers that nobody needs.

**Why it is needed.** Data from systems are made for programs. “sts=7, dlv=0305” has to be guessed by the model, and it guesses well enough for nobody to notice the exceptions. A translation table in code costs an hour. After it was introduced, the number of wrong statements on delivery status fell by half in the order assistant.

<a id="sec_7_3_5"></a>

### 7.3.5 State from Code

**Definition.** Situational state is information about user, place, time and progress, which the application provides with certainty.

**Purpose.** It spares the model from guessing what the system knows.

**What it includes.** Date and time zone. Role, store, country and language of the user. Order or case at hand. Steps that have already been done. Limits that apply. The application sets these values, and the model cannot change them. Only what matters for the answer is included, in particular with personal data. A clear end: when the case changes, the state is built anew.

**Why it is needed.** Models do not know what day it is. Asked for “tomorrow’s delivery”, they guess a date from their training or from a document. Half a line from the application solves this. Conversely, it is dangerous to let the model derive the customer number from the conversation. What decides about access must come from the login and never from the text.

<a id="sec_7_3_6"></a>

### 7.3.6 Procedures on Demand

**Definition.** A skill is a described procedure, stored outside the instruction, that the system loads only when a case requires it.

**Purpose.** It lets an assistant master many procedures without carrying all of them in every request.

**What it includes.** The basic instruction contains only a list with names and one sentence each. If a case fits, the system loads the complete procedure, and further files only if they are needed. Agent Skills is an open format for this. The same principle works with your own files and a small function for loading.

Three forms are easily confused. *Retrieval* supplies facts: the period for returning a mattress. A *skill* supplies the way: how a damaged delivery is handled, step by step. A *tool* carries out the step. Limits belong neither in facts nor in procedures. “Never refund more than 20 euros” is enforced by the tool or the system behind it, because a loaded text can be ignored.

In a product, procedures are part of the configuration (<a href="ch01-ai-systems-architecture-foundations.md#sec_1_1_4">Section 1.1.4</a>). Each has an owner in the business, a version and its own test cases. Two rates are measured: was the right procedure loaded, and was it followed? If the first is weak, the sentence of description is improved before the procedure. Customers and suppliers can never add procedures. If the case is known before the call, code selects the procedure, and the model does not have to.

**Why it is needed.** Without this stage, the instruction grows with each special case. After a year, it contains 30 procedures, 29 of which are irrelevant at any moment. The model reads them all, and sometimes it chooses the wrong one.

**Example.** The order assistant answered 6% of the questions on deliveries wrongly, although the data in the systems were right. The team looked at 50 contexts. In 21 cases, status codes had been misinterpreted. In 14, the time zone was missing, and a delivery “until 22:00” had been reported as already late. Nine contexts contained two orders without a marking as to which one was meant. Three small changes in the assembly lowered the errors to 1.4%. The instruction remained untouched. The team had previously extended it four times because of these cases.

> [!WARNING]
>
> ### Common Pitfall
>
> Raw answers of systems in the context. The interface returns 180 fields, and all of them go to the model, as filtering would be work. The context becomes long, the important field stands in line 140, and internal data end up where they do not belong. Return a small, named selection.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who selects the context.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Code, by fixed rules | Need is known in advance | Predictable, testable; inflexible with new questions |
> | Search by the question | Large text collection | Suitable for many topics; quality depends on search |
> | The model, with tools | Path emerges during work | Flexible; more steps, harder to test |

<a id="sec-compaction-long-tasks"></a>

## 7.4 Compaction and Long Tasks

Conversations and tasks grow beyond any budget. This section shows how a system forgets the right things. <a href="#fig-7-4">Figure 7.4</a> shows that the history is compacted early into notes, that a subtask works in its own context and returns a short result, and that the complete record is kept in storage.



<a id="fig-7-4"></a>

![The working context stays small, the record stays complete](../../assets/diagrams/rendered/ch07-compaction.png)

*Figure 7.4: The working context stays small, the record stays complete*



<a id="sec_7_4_1"></a>

### 7.4.1 Growing Histories

**Definition.** The history is the sequence of messages, tool results and intermediate steps of a conversation or task.

**Purpose.** Managing it preserves the thread without filling the window.

**What it includes.** Three simple measures come first. Limit: only the last messages. Remove: old tool results, which are usually the largest part and rarely needed again. Close: a new topic starts a new context. The complete record stays in storage, for proof and for looking up, and is not the same as the context. Measurement: how does quality change with the number of messages?

**Why it is needed.** In long conversations, assistants remember a remark from the beginning and forget the decision of five minutes ago. Users react by starting again, which is a sensible solution. The system can do the same for them, at the right moment and without loss of the essentials.

<a id="sec_7_4_2"></a>

### 7.4.2 Compaction

**Definition.** Compaction replaces older parts of the history with a summary, with which the work continues.

**Purpose.** It makes room and preserves what is needed for the rest of the task.

**What it includes.** A trigger well before the limit, for example at 60%. A fixed form for the summary: goal, decisions, facts with source, open points, next step. Numbers, names and identifiers are copied verbatim by code and not reworded. The last messages remain complete. A reference to the original record. A test: does the system answer ten questions about the task after compaction as before?

**Why it is needed.** A free summary keeps the story and loses the details. “The customer is annoyed about a late delivery” is right, but the order number and the promised credit are gone. After three compactions, the summary summarizes summaries. The fixed form with fields for facts prevents the slow evaporation.

<a id="sec_7_4_3"></a>

### 7.4.3 Notes Outside the Context

**Definition.** External notes are structured records that a system writes to storage during a task and reads again later.

**Purpose.** They preserve progress independently of the window.

**What it includes.** A plan with completed and open steps. Findings with sources. Decisions with reasons. The system reads the notes at the beginning of each section and updates them at the end. The paper on MemGPT compared this with an operating system that moves data between fast and slow memory. Notes belong to a task and end with it. What remains beyond that is memory in the sense of <a href="ch12-memory-and-state-architecture.md#sec-memory-state">Chapter 12</a> and needs further rules.

**Why it is needed.** An agent that checks 200 supplier contracts cannot keep the first in mind when it has reached the 150th. With a table of its results, it does not need to. A person can read the same table, see the progress and correct an error in contract 12. The notes are therefore also the best interface for supervision.

<a id="sec_7_4_4"></a>

### 7.4.4 Separate Contexts for Subtasks

**Definition.** Delegation gives a subtask to a separate call with an empty context, which returns only a short result.

**Purpose.** It keeps the main context free of the noise of the work.

**What it includes.** A clear order with goal, limits, sources and form of the result. A result of a few hundred words with references. No access to the main conversation, except for what is in the order. Parallel execution where subtasks are independent. The price: the subtask does not know what was not written down, and total consumption rises. <a href="ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">Chapter 11</a> treats systems of several agents.

**Why it is needed.** A search through 40 documents leaves 60,000 tokens of traces, of which 300 matter. If it takes place in its own context, the main one receives only the 300. The same principle applies to people: a manager asks for the result and not for all the pages that were read. The quality then depends on the wording of the order.

<a id="sec_7_4_5"></a>

### 7.4.5 Interruption and Resumption

**Definition.** Resumability means that a task can be continued after an interruption at the last secured point.

**Purpose.** It makes long tasks robust against faults, releases and waiting times.

**What it includes.** Saved state after each step: step number, notes, results. Reconstruction of the context from this state and not from a copy of the memory. Marking of actions that have already been carried out, so that they are not repeated (<a href="ch08-integration-and-tool-architecture.md#sec-integration-tools">Chapter 8</a>). Behaviour if the version of the instruction has changed in between. A limit after which a task is not resumed but examined. Waiting for approvals without an open call.

**Why it is needed.** An approval takes until Monday. Nobody wants to keep a call open over the weekend. If the context can be rebuilt from the state, an interruption is without significance. This ability also helps in testing: any point in a long task can be reproduced and examined.

**Example.** The contract assistant for buyers lost terms in long negotiations. After about 25 messages, it mentioned a payment period from a draft that had been discarded. The team introduced a record with six fields: partner, subject, agreed points, discarded points, open points, next step. After every tenth message, it was updated, and older messages left the context. In a test with 30 recorded negotiations, wrong terms fell from 17% to 3%. The buyers asked to see the record permanently. They now send it to the partner as minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Compaction as an emergency at the end of the window. The system summarizes when there is hardly any room left, in a hurry and from an already degraded context. The most important decision disappears. Compact early and at natural boundaries, for example when a subtask has been completed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a long history is handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cut after a number of messages | Short, independent questions | Simple; earlier agreements disappear |
> | Compact with a fixed form | Conversations with decisions | Thread is preserved; form must fit the task |
> | Notes and separate contexts | Tasks of many steps | Practically unlimited length; more design and storage |

<a id="sec-context-failure-modes"></a>

## 7.5 Context Quality and Failure Modes

A context can be complete and still wrong. This section names the typical defects and shows how they are found. <a href="#fig-7-5">Figure 7.5</a> shows that a wrong answer is diagnosed by reading the context, and that each of the five defects has its own remedy.



<a id="fig-7-5"></a>

![Five defects of a context and their remedy](../../assets/diagrams/rendered/ch07-failures.png)

*Figure 7.5: Five defects of a context and their remedy*



<a id="sec_7_5_1"></a>

### 7.5.1 Conflict

**Definition.** A context conflict exists when parts of the context contradict each other.

**Purpose.** Recognizing it prevents the model from choosing arbitrarily.

**What it includes.** Contradictions between two passages, between instruction and passage or between the conversation and a record. An order of priority in the instruction: record before document, document before conversation. Recognition of conflicts before the call, for example by comparing the numbers of the passages. An open answer: “There are two statements on this.” Reporting to the owners of the texts. Test cases with deliberate contradictions.

**Why it is needed.** The model does not report a conflict of its own accord. It resolves it silently, usually in favour of the text that stands closer or sounds more definite. Tomorrow, with a different order, it decides the other way round. The user experiences this as moodiness. In truth, the enterprise has two rules.

<a id="sec_7_5_2"></a>

### 7.5.2 Distraction

**Definition.** Distraction arises from content that resembles the subject of the question without helping to answer it.

**Purpose.** Its reduction improves results without a better model.

**What it includes.** Similar passages for other countries or products. Long histories on an earlier topic. Unneeded tools, which tempt the model to use them. Examples that do not suit the case. Countermeasures: filters, reranking, fewer tools, a new context for a new topic. A test: add three similar but wrong passages to each case, and measure the loss.

**Why it is needed.** A completely unrelated text harms little. A nearly matching one harms much, because it is plausible. The 14-day rule for headphones beside the 30-day rule for speakers is the hardest case for model and human alike. This is why the best defence is a search that does not deliver it in the first place.

<a id="sec_7_5_3"></a>

### 7.5.3 Contamination

**Definition.** Contamination is the presence of a wrong statement in the context that is treated as true in later steps.

**Purpose.** Understanding it shows why an error spreads in long tasks.

**What it includes.** Sources: an invented statement of the model itself, a wrong tool result, an assertion by the user, a manipulated document. The statement stands in the history and gains weight with every repetition. Countermeasures: facts only with origin, marking of assumptions as such, checking of results before they enter the notes. After an error is noticed: correct the context and do not simply add an apology. For manipulated content, see <a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a>.

**Why it is needed.** In step 3, the assistant assumes that the delivery left on Tuesday. In step 9, it writes to the supplier: “As your documents show, the delivery left on Tuesday.” Nobody has lied. An assumption has become a fact through repetition. People know this from meetings, and minutes help there as well.

<a id="sec_7_5_4"></a>

### 7.5.4 Leakage Between Cases

**Definition.** Context leakage is the transfer of information from one person, case or tenant into the context of another.

**Purpose.** Preventing it protects confidentiality and correctness.

**What it includes.** Causes: a shared session, a cache without the identity in its key, notes without a case number, examples from real cases. Prevention by construction: every context is built for exactly one case and one person. The identifier of the case is checked at each part. Sessions end at a change of person, after inactivity and at the completion of a case. Tests with two users who ask alternately and check what the other sees.

**Why it is needed.** Leakage rarely looks like a data breach. It looks like a somewhat strange answer. The user shakes their head and asks again. Only when a name appears does somebody become alarmed. The closing case of this chapter shows how long a quiet form can go unnoticed.

<a id="sec_7_5_5"></a>

### 7.5.5 Inspecting and Testing Contexts

**Definition.** Context inspection makes the complete input of a call visible and checks it by means of rules and samples.

**Purpose.** It moves the search for errors to the place where most of them arise.

**What it includes.** Recording of the composition: versions, identifiers, lengths, time. A tool that restores the full context for authorized people. Automatic checks: length per part, missing values, double passages, mixed identifiers. A weekly reading of ten contexts by the team, together with an expert. A first question at each wrong answer: could it have been right with this context? The answer divides the errors into two very different groups.

**Why it is needed.** Most tools show question and answer. The interesting part lies in between, and one has to look for it. Teams that read contexts stop arguing about models. They see that the customer’s order was missing, that the rule stood there twice, or that a test sentence of a colleague had remained.

**Example.** The platform team checked the contexts of all five assistants for one week by means of eight simple rules. The result: 3.1% contained the same passage twice. In 0.8%, a value was missing, and “None” or “undefined” stood in the text. In one assistant, all contexts exceeded the budget, because a tool returned its complete error message. No assistant had raised an alarm. The eight rules have since run with every call, take two milliseconds and report about ten real defects a month.

> [!WARNING]
>
> ### Common Pitfall
>
> Changing the model because of a bad context. The answers are weak, so the team switches to a larger model. It copes better with contradictions and gaps and hides them for a while, at six times the cost. Read ten contexts first. If an expert could not have answered with them, the model is not to blame.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Determine how long a session keeps its context.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each question on its own | Shared devices, sensitive data | No leakage; follow-up questions need completion |
> | Session per case or person | Service conversations, clear beginning and end | Natural conversation; end must be recognized reliably |
> | Continuing over days | Personal work, long projects | Convenient; demands compaction, deletion and control |

<a id="sec-context-budget-assistant"></a>

## 7.6 Worked Example — A Context Budget for the Assistant

**Context and constraints.** The store assistant was to be extended from the pilot to all 220 stores, with up to 9,000 questions a day. The first reaction had to appear within three seconds, even with a weak connection. The annual budget for operation was 60,000 euros. About 30% of the questions were follow-up questions. The handheld devices belong to the store: up to 14 employees use the same one in a day. They log in at the start of a shift, but in practice they hand the device over without logging off.

**Alternatives considered.** The architect compared three designs for the context.

<a id="tbl-7-4"></a>



Table 7.4: Context designs compared for the assistant

| Option | Tokens per question | Reason for the decision |
|:---|:---|:---|
| All four manuals in the context | 210,000 | Rejected: cost, response time, weaker answers |
| Generous selection, full conversation | 19,000 | Rejected: over budget at full extension |
| Strict budget with fixed parts | 6,000 | Chosen |



**Outcome.** The budget was fixed as shown in the table. Each part has an owner, and the assembly rejects contexts that exceed a limit.

<a id="tbl-7-5"></a>



Table 7.5: Context budget of the assistant by part

| Part                                  | Tokens | Owner                  |
|:--------------------------------------|:-------|:-----------------------|
| Instruction and safety rules          | 900    | Team, security         |
| Two tools and four examples           | 700    | Team, store operations |
| Passages, at most five                | 3,000  | Knowledge owners       |
| State: store, country, language, date | 100    | Application            |
| Last two questions and answers        | 800    | Application            |
| Answer                                | 500    | Store operations       |



<a href="#fig-7-6">Figure 7.6</a> shows how the budget is divided, with a fixed part of 1,600 tokens read from the cache, and that history expires so one employee’s question does not reach the next.



<a id="fig-7-6"></a>

![The budget and the boundary between two employees](../../assets/diagrams/rendered/ch07-retailer-context.png)

*Figure 7.6: The budget and the boundary between two employees*



**Costs and measures.** The first 1,600 tokens are identical for all stores and come from the cache in 94% of calls. The first word appears after 0.9 seconds on average and after 1.7 seconds for 95% of the questions. Quality with 240 cases was two points higher than with the generous version. The operating cost at full extension was estimated at about 30,000 euros a year, less than half of the budget.

**Failure scenario.** Six weeks after the extension, a store manager in the north reported an odd answer. An employee had asked at 14:10: “How long may I keep it out?” The question concerned cream cakes for a promotion table. The assistant answered: “Up to four hours, provided the core temperature was reached.” This is the rule for grilled chicken. The employee knew better and put the cakes back after 30 minutes. The manager reported it because of the odd word “core temperature”.

The log showed a perfectly correct answer to a different question. At 13:35, a colleague had asked on the same device about grilled chicken. The assistant had completed the word “it” from the last two questions, exactly as designed. For the system, it was one conversation. For the store, it was two people, a change of shift and a device on a charging station. The evaluation contained 72 cases with follow-up questions. All of them came from a single person, since the test data had been written at a desk.

The team examined four weeks of questions. In 2.3% of the follow-up questions, there were more than ten minutes and a change of topic between the messages. An estimated 190 answers had been completed with someone else’s context. Three countermeasures were introduced. The history expires after four minutes without a question. A follow-up question is recognized only if the topic matches, and the completed question is displayed: “You are asking about grilled chicken.” For food safety, the product must be named, or the assistant asks. The question “Who might be holding the device?” was added to the template for context budgets. The chief architect noted that the budget had fixed how much history the assistant may keep. It had not said whose.

> [!NOTE]
>
> ### Review Checklist — Context Architecture
>
> - □ Someone on the team has read complete contexts from operation this month.
> - □ Each part has a purpose, a source, a maximum length and an owner.
> - □ The useful length was determined by tests and lies below the technical limit.
> - □ Instructions contain behaviour, with no facts, guarantees or secrets.
> - □ Templates are tested like code, and their version is recorded.
> - □ Stable parts stand first, so that caching takes effect.
> - □ Date, user and case come from the application and not from the text.
> - □ Compaction has a fixed form and preserves numbers and decisions literally.
> - □ A change of person, topic or case ends the history.
> - □ Every wrong answer is first checked against its context.
> - □ Procedures loaded on demand have an owner, a version and test cases for choice and result.

*Developed as a case:* [Seven degrees for minced meat](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/food-safety-knowledge/index.html).

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- The context is the only part of the model’s knowledge that the enterprise controls completely.
- A large window does not make selection superfluous.
- Instructions influence behaviour, while code and rights enforce it.
- Order affects quality and cost, and it is free to change.
- Long tasks need compaction, notes and separate contexts.
- Conflict, distraction, contamination and leakage are defects of the context and not of the model.
- An expert must be able to solve the case with the same context.
- Facts are retrieved, procedures are loaded on demand, and limits are enforced by tools.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  Why does the cost of a conversation grow faster than its length (<a href="#sec-context-budget">Section 7.1</a>)?
2.  Where does the rule “never refund more than 20 euros” belong (<a href="#sec-instructions-examples">Section 7.2</a>)?
3.  What is lost if the current time stands in the first line of the context (<a href="#sec-selecting-ordering">Section 7.3</a>)?
4.  Which fields should a compacted history contain (<a href="#sec-compaction-long-tasks">Section 7.4</a>)?
5.  Which test would have found the error with the shared device (<a href="#sec-context-budget-assistant">Section 7.6</a>)?

<a id="sec_7_8"></a>

## 7.8 Further Reading

<!-- library:further-reading ch07 -->

- Anthropic. “Effective Context Engineering for AI Agents”. 2025.
- Berryman, J. and Ziegler, A. *Prompt Engineering for LLMs*. O’Reilly Media, 2025.
- Liu, N. F. et al. “Lost in the Middle: How Language Models Use Long Contexts”. *Transactions of the Association for Computational Linguistics*, 12, 2024.
- Hong, K., Troynikov, A. and Huber, J. “Context Rot: How Increasing Input Tokens Impacts LLM Performance”. Chroma Technical Report, 2025.
- Hsieh, C.-P. et al. “RULER: What’s the Real Context Size of Your Long-Context Language Models?”. *Conference on Language Modeling*, 2024.
- Packer, C. et al. “MemGPT: Towards LLMs as Operating Systems”. arXiv 2310.08560, 2023.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Agent Skills. *Specification*. agentskills.io, consulted December 2026.

<!-- /library -->

---

← [6. Retrieval and Knowledge Architecture](ch06-retrieval-and-knowledge-architecture.md) · [Contents](../../README.md) · [8. Integration and Tool Architecture](ch08-integration-and-tool-architecture.md) →
