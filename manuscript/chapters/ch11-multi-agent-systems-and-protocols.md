← [10. Agent Architecture Patterns](ch10-agent-architecture-patterns.md) · [Contents](../../README.md) · [12. Memory and State Architecture](ch12-memory-and-state-architecture.md) →

<a id="sec-multi-agent"></a>

# 11. Multi-Agent Systems and Protocols

If one agent is good, several could be better. The idea is attractive because it resembles an organization: a manager, a researcher, a writer, a reviewer. Experience is more sober. Mert Cemri and others examined more than 1,600 traces of systems with several agents. They found 14 typical failures, most of which arise in design and cooperation and not in the model. A large comparison by Yubin Kim and others showed gains of up to 81% for tasks that can be divided. For tasks with dependent steps, it showed losses of 39% to 70%. Several agents are therefore a tool for certain tasks. This chapter names the good reasons and the bad ones. It describes topologies, communication and protocols, shared state and the typical ways of failing. The closing case compares one agent with four for the questions of suppliers. It shows how an assumption became a fact because four colleagues passed it on politely.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A design contains several agents with roles such as “planner” and “critic”.
> - One agent has too many tools or too much context.
> - Agents of different departments or enterprises are to work together.
> - Costs multiply, and the result hardly improves.
> - Nobody can say which agent caused an error.

> [!TIP]
>
> ### Key Takeaway
>
> Start with one agent, and divide it only for a measured reason: parallel work, separate rights or separate ownership. Let agents exchange results with evidence instead of conversations. Give the overall result one owner, and check it against something outside the group.

<a id="sec-reasons-several-agents"></a>

## 11.1 Reasons to Use Several Agents

Dividing costs coordination. This section examines which reasons justify this price. <a href="#fig-11-1">Figure 11.1</a> shows that one measured agent comes first, that four good reasons can justify dividing it, and that every division has a price in tokens, transitions and coordination.



<a id="fig-11-1"></a>

![Good reasons for dividing and the price](../../assets/diagrams/rendered/ch11-reasons.png)

*Figure 11.1: Good reasons for dividing and the price*



<a id="sec_11_1_1"></a>

### 11.1.1 Parallel Work

**Definition.** Parallelization lets several agents work on independent parts of a task at the same time.

**Purpose.** It shortens the duration and widens the search.

**What it includes.** Tasks with parts that do not need each other: 20 suppliers, 12 markets, five hypotheses. A division with clear boundaries, so that nobody does the same work twice. Collection of the results by one place. A limit on the number of simultaneous agents, because of cost and the load on systems. Anthropic reported a gain of 90% over one agent for its research system. It also reported about 15 times as many tokens as in a normal conversation.

**Why it is needed.** Parallel work is the strongest reason, as it is easy to verify. If a task takes ten minutes instead of 90 and the quality is the same, the gain is obvious. The test is equally simple: could ten people do these parts in ten rooms, without telephoning? If they would call each other constantly, the parts are not independent.

<a id="sec_11_1_2"></a>

### 11.1.2 Separate Contexts

**Definition.** Context isolation gives a subtask its own window, so that its details do not burden the rest.

**Purpose.** It keeps every context small and to the point.

**What it includes.** Subtasks with much reading and a short result. A different instruction or a different model for each. The main agent sees only the result with references (<a href="ch07-context-architecture.md#sec-context-architecture">Chapter 7</a>). This is often a function call to another agent and not yet a “system of agents”. The loss: nuances that the subtask did not report. Before dividing, simpler means should be tried: compaction, fewer tools, better search.

**Why it is needed.** An agent with 30 tools and 100,000 tokens of history becomes inattentive. Two agents with 15 tools each do better. An agent with eight suitable tools and a short history would perhaps have done as well. The division sometimes repairs a context that nobody had tidied up. This works, at five times the price.

<a id="sec_11_1_3"></a>

### 11.1.3 Separate Rights

**Definition.** Privilege separation assigns capabilities that would be dangerous together to different agents.

**Purpose.** It limits what a deceived or erring agent can cause.

**What it includes.** The agent that reads foreign content has no tools with effects. The agent that acts receives only checked, structured information. Different identities and data areas. Between the two, code checks the form and the permitted values. Free text does not pass, since it can carry instructions. <a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a> treats this pattern as a defence against injection.

**Why it is needed.** This reason applies even if the division achieves no better quality. A single agent that reads e-mails from strangers and can make payments is dangerous, however clever it is. Two agents with a narrow hatch between them are much less so. A deceived reader can then pass on a wrong value but not a command. Here, the cost of coordination buys security, and that is a comparison that the enterprise knows from other areas.

<a id="sec_11_1_4"></a>

### 11.1.4 Separate Ownership

**Definition.** Organizational separation arises when parts of a task belong to different teams, suppliers or enterprises.

**Purpose.** It lets each side develop, operate and answer for its own agent.

**What it includes.** The logistics agent belongs to logistics, the finance agent to finance. A stable interface between them, such as for services. Different speeds and models. Contracts on quality, availability and data. A protocol for agents of different origin (<a href="#sec-agent-communication">Section 11.3</a>). The question of whether an agent is needed on the other side at all: often a tool is sufficient, whose inside nobody needs to know.

**Why it is needed.** An agent for the entire enterprise would need the rules of all departments. Every change would need the consent of all owners. This has already failed with software. The boundaries between agents should therefore follow the same lines as those between domains. Conway’s observation, that systems resemble the organizations that build them, applies here as well.

<a id="sec_11_1_5"></a>

### 11.1.5 Weak Reasons

**Definition.** Weak reasons for division are ideas that sound convincing and do not improve results.

**Purpose.** Knowing them saves complexity.

**What it includes.** *Role play*: “You are the critic, you are the optimist” with the same model and the same information. *Imitation of an organization chart*. *A review by a colleague* that does not know more than the author. *Future extensibility*. *It looks impressive*. In contrast to these, a reviewer with other information, other tools or a hard criterion is useful. A test decides: one agent with the same total budget against the group. Many groups lose this comparison.

<a id="tbl-11-1"></a>



Table 11.1: Reasons for several agents and their assessment

| Reason             | Verifiable by                    | Assessment   |
|:-------------------|:---------------------------------|:-------------|
| Parallel parts     | Duration with equal quality      | Strong       |
| Separate rights    | Threat model                     | Strong       |
| Separate ownership | Organization                     | Strong       |
| Smaller context    | Comparison with a tidied context | Medium       |
| Roles and debates  | Comparison with equal budget     | Usually weak |



**Why it is needed.** Demonstrations of discussing agents are entertaining. One proposes, another criticizes, a third mediates. The result is often what the first would have written after a second look, for a sixth of the cost. A group of people contributes different experiences. A group of the same model contributes one experience several times.

**Example.** For monitoring market prices, the retailer had built a system with five roles. A test compared it with one agent that had the same budget and a list of steps. The single agent was right in 86% of cases, and the group in 84%. The group needed 3.4 times as many tokens. A third variant was then tested: one agent distributes 40 products among eight identical workers, each with its own context. It was right in 90% of cases and took six minutes instead of 41. The roles were abolished, and the parallel work remained.

> [!WARNING]
>
> ### Common Pitfall
>
> Starting with the organization chart. The first drawing shows seven agents with titles, before anyone knows what one alone can do. Build one agent and measure where it fails. Divide at this place, and keep the division only if the measurement confirms it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a task is divided among several agents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One agent | Dependent steps, shared context | Simplest, cheapest; limited by window and time |
> | One agent with subtasks | Much reading, parallel parts | Good balance; one place remains responsible |
> | Several independent agents | Different owners or rights | Clear boundaries; protocol, contracts and monitoring needed |

<a id="sec-orchestration-topologies"></a>

## 11.2 Orchestration Topologies

Whoever divides has to decide who talks to whom. This section compares the usual arrangements.

At software level, the *AI Software Engineering Handbook* covers specialized agent roles in development workflows in [Section 20.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch20-multi-agent-development-workflows.md#sec-specialized-roles). <a href="#fig-11-2">Figure 11.2</a> shows the four arrangements with the case each suits, and that an orchestrator with workers is the recommended start.



<a id="fig-11-2"></a>

![Four arrangements, one of them recommended as the beginning](../../assets/diagrams/rendered/ch11-topologies.png)

*Figure 11.2: Four arrangements, one of them recommended as the beginning*



<a id="sec_11_2_1"></a>

### 11.2.1 Orchestrator and Workers

**Definition.** In this topology, a central agent divides the task, assigns subtasks and assembles the results.

**Purpose.** It keeps overview and responsibility in one place.

**What it includes.** A strong model for the orchestrator, often smaller ones for the workers. Assignments with goal, limits, sources, form and budget. Workers do not talk to each other. The orchestrator checks completeness and contradictions, and can assign again. Limits on the number of workers and rounds. In the comparison by Kim and others, central coordination limited the amplification of errors to about four times, compared with 17 times for independent agents.

**Why it is needed.** This arrangement is the best starting point for most tasks. Its weakness is the assignment. “Research supplier X” leads to eight workers finding the same web page. A good assignment has six lines and reads like one to an external service provider, who knows nothing of the background.

<a id="sec_11_2_2"></a>

### 11.2.2 Sequence and Handover

**Definition.** In a sequential topology, one agent passes the task on to the next, together with the state so far.

**Purpose.** It lets specialists work one after the other on a case.

**What it includes.** *Sequence*: fixed order, similar to a workflow. *Handover*: an agent decides who continues, for example from general service to returns. The receiver takes over completely, and the giver is finished. A handover record with fixed fields. Protection against ping-pong: at most two handovers, then a person. The user notices nothing or is told clearly, and does not have to repeat anything.

**Why it is needed.** Everyone knows the hotline on which one explains the matter for the third time. Agents can reproduce this experience perfectly. The quality of a handover depends on the record and not on the conversation. What is not in the record is lost, and what is wrong in it is accepted as true.

<a id="sec_11_2_3"></a>

### 11.2.3 Voting and Contest

**Definition.** In this topology, several agents work independently on the same task, and a rule selects or combines the results.

**Purpose.** It increases reliability in cases that are difficult and important.

**What it includes.** Independence as a condition: different models, sources or approaches; the same model three times often errs three times in the same way. Rules: majority, best according to a hard criterion, or report a deviation. Disagreement as a signal for a person. Number of voices: three is usually enough. Cost grows in proportion. Suited for extraction of important values, code with tests and classification of serious cases.

**Why it is needed.** In the reading of invoices, two different models with a comparison brought more than one better model. If both read the same amount, it was right in 99.7% of cases. If not, an employee looked. The gain lies less in the vote than in the knowledge of where one should be uncertain.

<a id="sec_11_2_4"></a>

### 11.2.4 Hierarchies and Networks

**Definition.** Hierarchies have several levels of orchestrators, and in networks each agent talks to any other.

**Purpose.** They promise to handle very large or open tasks.

**What it includes.** Hierarchies for tasks with natural levels, such as country, region, store. Each level condenses and thereby loses detail. Networks for simulations and research. In enterprise processes, they are rare for good reasons: nobody is responsible, the end is unclear, and the number of messages grows with the square of the participants. If a common board is used instead of messages, control becomes simpler (<a href="#sec-shared-state">Section 11.4</a>). The table compares the topologies.

<a id="tbl-11-2"></a>



Table 11.2: Topologies of agent groups compared

| Topology | Strength | Weakness |
|:---|:---|:---|
| Orchestrator and workers | Overview, parallel | Quality of the assignment |
| Sequence, handover | Specialists, clear order | Loss at each transition |
| Voting | Reliability, recognizes doubt | Multiplied cost |
| Hierarchy | Very large tasks | Detail is lost between levels |
| Network | Open exploration | No end, no responsibility |



**Why it is needed.** Frameworks offer networks as easily as chains. In a trial, six agents exchanged 900 messages in one night on the subject of delivery times. The conversation was polite and factual, and the task had been solved after the 14th message. Nobody had been given the right to end it.

<a id="sec_11_2_5"></a>

### 11.2.5 Orchestration in Code

**Definition.** Deterministic orchestration leaves division, order and assembly to code, while the agents carry out the parts.

**Purpose.** It combines parallel work with predictability.

**What it includes.** Code reads the list of 340 contracts and starts one agent for each package. It waits, counts, repeats failed ones and assembles a table. The model decides only within its part. Budgets and limits are simple. The division must be known in advance. If it is not, a model proposes it, and code carries it out. An ordinary process engine or queue is sufficient; no agent framework is needed.

**Why it is needed.** The orchestrator is the most expensive agent, and it often performs a task that a loop could do. “Do this for each of these 340” is not a question of intelligence. If a model does the counting, it gets to 212 (<a href="ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a>). Code gets to 340 every time.

<a id="sec_11_2_6"></a>

### 11.2.6 One Product or Several

**Definition.** The place of orchestration determines whether agents are directed within one product or by a layer above several products.

**Purpose.** It decides how much convenience the enterprise accepts in return for dependence.

**What it includes.** Within one product, agents share state, rights, tracing and a console. This works at once, and it ends at the boundary of the product. A layer of your own calls the agents of several providers through protocols or interfaces. It knows the process, and each agent knows only its task. A third form is a contract between equals: each product directs its own agents, and they hand over complete tasks (<a href="#sec_11_3_2">Section 11.3.2</a>).

<a id="tbl-11-3"></a>



Table 11.3: Agents within one product or an own layer above several

| Question | Within one product | Own layer above several |
|:---|:---|:---|
| First result | Days | Weeks |
| State of the process | In the product | In your own system |
| Trace of a task | Complete inside, absent outside | Continuous if all parts pass on the identifier; steps inside a foreign agent stay hidden |
| Rights | Of the platform | To be translated for each provider |
| Change of an agent | Within the offer | By adapter and evaluation |
| Failure | If the product fails, everything stands still | If an agent fails, one part is missing; if your layer fails, everything stands still |



Your own layer needs the same availability and on-call service as the process that it directs. A few decisions keep the way open. The state of a business process never lies only in an agent product. It lies in a process engine or a record of its own (<a href="#sec_11_4_1">Section 11.4.1</a>). Assignments and results have a schema. Each agent stands behind an adapter with a time limit, a budget and a substitute. The common identifier is demanded in the contract. OpenTelemetry is working on common names for the steps of agents. At the end of 2026, they were not yet stable, so your own layer translates them.

Several orchestrators in one process are a warning sign. If two products each believe that they are directing, both repeat a failed step. One place decides on order, repetition and end.

Frameworks and platforms for orchestration fall into three groups. A framework is a library in your own code. A platform runs agents as a service. A product contains agents for one area, such as a service desk.

<a id="tbl-11-4"></a>



Table 11.4: Market examples of agent frameworks and platforms (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Framework, open source | <span data-product="google-agent-development-kit">Agent Development Kit</span> (Google), <span data-product="crewai">CrewAI</span>, <span data-product="langgraph">LangGraph</span>, <span data-product="llamaindex-workflows">LlamaIndex Workflows</span>, <span data-product="microsoft-agent-framework">Microsoft Agent Framework</span> (successor of AutoGen and Semantic Kernel), <span data-product="openai-agents-sdk">OpenAI Agents SDK</span>, <span data-product="strands-agents">Strands Agents</span> (AWS) | Model of the flow (graph, roles, handover), state, support for MCP and A2A |
| Agent platform of a cloud | <span data-product="google-agent-engine">Agent Runtime in Gemini Enterprise Agent Platform</span> (formerly Agent Engine), <span data-product="amazon-bedrock-agentcore">Amazon Bedrock AgentCore</span>, <span data-product="microsoft-foundry-agent-service">Foundry Agent Service</span> | Identity, memory, tracing and limits as a service |
| Coordinator of agent teams | <span data-product="paperclip">Paperclip</span> (open source) and similar | Roles, reporting lines, budgets and approvals above agents from several suppliers |
| Agents inside business software | Agents of service-desk, CRM and ERP suppliers | Strong inside the product, weak at its boundary |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

A framework gives most control: the flow is code, it is tested like code, and it runs where the team decides. A cloud agent platform adds identity, memory and tracing as managed services, with dependence on that cloud. Agents inside business software are fastest where the work stays in that product. Coordinators of agent teams sit above coding and business agents of several suppliers. They assign work along an organization chart, count costs against budgets and stop work for approval. The rules of this section apply to all four: one place decides on order, repetition and end, and the state of the business process lives outside any single agent product. The libraries below the frameworks, such as LangChain, whose agents run on LangGraph, are compared in the *AI Software Engineering Handbook* ([Section 8.1](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch08-agent-runtime-design.md#sec-agent-loop-code)).

**Why it is needed.** Each provider shows a drawing with its own product in the middle and the others around it. The drawings are all correct, and they cannot all be built at the same time.

**Example.** For the weekly report on 60 competitors, the team first used an orchestrator. In three of ten runs, it forgot between two and seven competitors. In others, it started two workers for the same one. The list then moved to code, which starts 60 workers and accepts a result only in the prescribed form. An agent writes the summary at the end from the 60 rows. Completeness rose to 100%, and the cost fell by 45%. The orchestrator is missed by nobody except the slide that had shown it.

> [!WARNING]
>
> ### Common Pitfall
>
> The short assignment. The orchestrator writes “Check the delivery terms” and assumes that the worker knows which, for whom and why. The worker assumes something. Prescribe a form for assignments, with goal, limits, known facts, open questions and expected result, and let code check that no field is empty.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who coordinates.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Code | Division is known | Complete, cheap, testable; rigid |
> | Central agent | Division emerges from the task | Flexible; assignment and completeness must be checked |
> | Agents among themselves | Exploration without a fixed goal | Surprising results; unsuitable for obligations |

<a id="sec-agent-communication"></a>

## 11.3 Agent-to-Agent Communication

When agents of different origin cooperate, they need a common language. This section describes messages, protocols and the trust between the parties.

At enterprise level, the *Enterprise AI Governance Handbook* covers the interoperability standards for agents in [Section 19.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-agent-interoperability). <a href="#fig-11-3">Figure 11.3</a> shows that the own agent treats the other agent as an opaque service, and checks its result against internal data within a mandate and a contract.



<a id="fig-11-3"></a>

![An agent as a service with a card, tasks and results](../../assets/diagrams/rendered/ch11-a2a.png)

*Figure 11.3: An agent as a service with a card, tasks and results*



<a id="sec_11_3_1"></a>

### 11.3.1 Messages with Structure

**Definition.** A structured message between agents contains defined fields for task, facts, evidence, assumptions and expected answer.

**Purpose.** It makes communication verifiable and prevents misunderstandings.

**What it includes.** Task and context in brief. Facts with their source. Assumptions, marked as such. Open questions. Form and deadline of the answer. Identifiers of case and sender. A schema that code checks before delivery. Free text only as an explanation. For results: status, content, evidence, certainty and what was not examined. The table shows the difference between statements that must not be confused.

<a id="tbl-11-5"></a>



Table 11.5: Kinds of statements in messages between agents

| Kind of statement | Example | May be used for |
|:---|:---|:---|
| Observed fact | “Delivery note 4471 shows 340 cartons” with source | Decisions |
| Derived result | “The difference is 12 cartons” with calculation | Decisions, after a check |
| Assumption | “Probably a partial delivery” | Further search only |
| Statement of a third party | “The supplier says it was delivered” | Mention, not proof |



**Why it is needed.** In a conversation between people, a tone of voice signals doubt. In a text from a model, everything sounds equally certain. The next agent reads “The delivery was partial” and builds on it. The word “assumption” in a field of its own is a crude means and an effective one.

<a id="sec_11_3_2"></a>

### 11.3.2 The Agent2Agent Protocol

**Definition.** <span data-source="agentic-ai-foundation-2026-agent2agent-a2a-protocol">Agent2Agent</span> (A2A) is an open protocol with which agents of different origin discover each other, assign tasks and exchange results.

**Purpose.** It allows cooperation without knowledge of the other’s inner structure.

**What it includes.** An *agent card* at a known address describes identity, abilities, interfaces and login. A *task* has an identifier, a history and a state, such as working, input required, completed, failed or rejected. *Messages* consist of parts with text, data or files. *Artifacts* are the results. Version 1.0 was published in 2026, and the protocol belongs to the Agentic AI Foundation, as does the <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span>. The other agent remains opaque: one sees the state and not the tools.

**Why it is needed.** Between enterprises, nobody will give the other access to their tools. They will accept tasks and deliver results, as they always have. The protocol transfers this relationship to agents. It regulates the form and not the trust, the price or the liability. These belong in a contract, before the first task is assigned.

<a id="sec_11_3_3"></a>

### 11.3.3 Tool or Agent?

**Definition.** The choice of interface determines whether an ability is offered as a tool with a fixed input or as an agent with a task.

**Purpose.** It keeps simple things simple.

**What it includes.** A tool if input and output are clear and the answer comes quickly: stock, price, status. An agent if the task is open, takes time, requires queries or if the other side decides for itself how to proceed. The <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> connects an agent with tools and data, and A2A connects agents with each other. Both can be used together. In cases of doubt, choose the tool: it is easier to test, cheaper and more predictable.

**Why it is needed.** “Our stock agent” that answers the question about the stock of an article is a database query with a personality. It costs 200 times as much and occasionally replies with a counter-question. An agent on the other side is worth its price only if something has to be decided there.

<a id="sec_11_3_4"></a>

### 11.3.4 Trust Between Agents

**Definition.** Inter-agent trust regulates which statements and requests of another agent are accepted, and on what basis.

**Purpose.** It prevents an agent from being taken over by a deceived or foreign colleague.

**What it includes.** Login of every agent with its own identity. Messages of other agents are data, like any foreign content, and not instructions. An agent cannot pass on more rights than it has itself. The identity of the original user is carried along. An agent must not carry out requests that this user may not make. For partners: examination, contract, limits, list of approved agents. Checks of results against internal data. [Section 20.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents) covers the security of agent protocols.

**Why it is needed.** In a group of agents, the weakest decides. If the one that reads e-mails is deceived, it sends its colleagues a friendly, false request. They trust it, for it belongs to the same enterprise. This is precisely how fraud among people works. The remedy is the same: the identity of the sender does not prove the content.

<a id="sec_11_3_5"></a>

### 11.3.5 Agents of Other Enterprises

**Definition.** Cross-organization agent cooperation lets the enterprise’s agent work with that of a customer, supplier or platform.

**Purpose.** It automates coordination across the boundaries of the enterprise, with controlled obligations.

**What it includes.** A clear limit on what the enterprise’s agent may promise. Prices, quantities and dates only within a mandate, with confirmation above it. A record of the exchange that both sides can prove. Disclosure that a machine is acting. Treatment of disputes: which text applies? A path to a person. Protection of confidential data in the messages. A gradual start, with information first and obligations later.

**Why it is needed.** A supplier’s agent asks at 03:12 whether a delivery may be postponed until Thursday. The retailer’s agent agrees, politely and quickly. On Wednesday, there is a promotion. Who made this decision? For electronic declarations, many legal systems assign them to the enterprise in whose name the system acts. The mandate must therefore be clear before the first conversation.

**Example.** The retailer connected its supplier agent with those of two large suppliers through A2A. In the first phase, only questions about status were permitted. In the third week, one supplier’s agent asked for sales figures “for better planning”. The retailer’s agent refused, since the field was not in its mandate, and reported the question. The purchasing department found it reasonable and agreed on the exchange of weekly figures in the contract. In the second phase, dates could be postponed by one day. The retailer’s system checks each postponement against the promotion calendar before it is confirmed.

> [!WARNING]
>
> ### Common Pitfall
>
> Passing on whole conversations. An agent sends its colleague the entire history “for context”, 30,000 tokens with personal data, errors and abandoned ideas. The colleague cannot distinguish what applies. Send a record with fixed fields, and keep the history accessible for queries.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Determine how two agents are connected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One as a tool of the other | Same owner, short tasks | Simple; close coupling |
> | Common state, managed by code | Same team, several workers | Traceable; schema needs maintenance |
> | Agent protocol | Different owners or enterprises | Open and loosely coupled; identity, contract and monitoring |

<a id="sec-shared-state"></a>

## 11.4 Shared State and Coordination

Several agents working on the same matter need a common view. This section shows how it is created without them disturbing each other. <a href="#fig-11-4">Figure 11.4</a> shows the agents writing to one common record that code checks, so a person sees one page instead of many conversations.



<a id="fig-11-4"></a>

![A common record instead of many conversations](../../assets/diagrams/rendered/ch11-state.png)

*Figure 11.4: A common record instead of many conversations*



<a id="sec_11_4_1"></a>

### 11.4.1 A Common Record

**Definition.** A shared record is a structured store in which all agents of a task read and enter findings.

**Purpose.** It replaces messages between all with one place that everyone knows.

**What it includes.** Fields for goal, facts, assumptions, open points, results and status. Each entry with author, time and evidence. Rules on who may write what. A history of changes. Code that checks entries. Each agent reads only the part that it needs. The record outlives the agents and serves for supervision, resumption and explanation. The idea is old and known in research as a blackboard system.

**Why it is needed.** If four agents talk to each other, there are four versions of the case. After ten messages, nobody knows which applies. With a common record, there is one version, and a contradiction becomes visible in one place. For a person who intervenes, it is a readable page instead of a pile of conversations.

<a id="sec_11_4_2"></a>

### 11.4.2 Conflicts When Writing

**Definition.** A write conflict arises when two agents change the same thing at the same time or on the basis of an outdated state.

**Purpose.** Avoiding it protects results and systems.

**What it includes.** Assignment: each field, file or record has one writer at a time. Checking of the state when writing: “change, if the version is still 7”. Separate working copies that are merged at the end by one place. Locks with an expiry. Effects in external systems only through one agent or through code. For parallel reading, no rules are needed. The principles are those of distributed systems ([Section 9.4 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_4)).

**Why it is needed.** Agent A corrects the delivery date, agent B the quantity. Both read the record, and both write it back completely. The last one wins, and one correction has vanished. In software, developers learn this in the first year. In systems of agents, it is rediscovered, because “they do communicate, after all”.

<a id="sec_11_4_3"></a>

### 11.4.3 Dividing Work Without Gaps

**Definition.** Work allocation determines which agent handles which part, so that everything is done exactly once.

**Purpose.** It prevents gaps, duplicates and waiting.

**What it includes.** A complete list of the parts, created before the start. For each part: assigned, in progress, done, checked. An agent takes a part, and it returns to the list after a deadline. The sum is compared at the end. For open tasks: boundaries by topic, source or period, and a check for overlaps. A stop when the goal has been achieved, even if parts are still open. Code manages the list.

**Why it is needed.** “I thought you were doing it” is the most frequent sentence in the review of failed projects. For agents, it applies literally. In one test, three of eight workers had examined the same subsidiary, and nobody had looked at the parent company. The final report did not mention the gap, as no worker could know it.

<a id="sec_11_4_4"></a>

### 11.4.4 Common Budget

**Definition.** A group budget limits the total consumption of all agents of a task and its distribution.

**Purpose.** It keeps the multiplication under control.

**What it includes.** A total per task, from which each assignment receives a part. Prohibition or limit for agents that start further agents: maximum depth and number. Return of unused parts. A warning at 70% and an orderly conclusion at 100%. Measurement per task and not per agent, since that is what the business pays for. Limits on load for the common tools: eight agents ask eight times as often.

**Why it is needed.** An agent may start helpers, and the helpers may do so as well. With a branching of five and a depth of four, this makes 625 agents on the lowest level and 780 in total. This happened in a test environment on a Sunday, and it cost 2,300 euros before the monthly limit took effect. Each individual agent had remained within its budget.

<a id="sec_11_4_5"></a>

### 11.4.5 Tracing Across Agents

**Definition.** Distributed tracing connects the steps of all agents and tools of a task into one representation.

**Purpose.** It shows where time, cost and errors arise.

**What it includes.** A common identifier for the task, passed along in every message, also through the protocols. For each step, the triggering one. A representation as a tree: who started whom, with what assignment and what result? The origin of each statement in the final result back to the first observation. Across enterprise boundaries, at least identifier and time. <a href="ch21-observability-and-production-evaluation.md#sec-observability-production">Chapter 21</a> deals with observability as a whole.

**Why it is needed.** The final report contains a wrong number. Four agents touched it, and each one refers to the previous one. Without a common trace, the search takes a day. With one, a person sees within minutes that the second agent had taken an example from the instruction for a fact.

**Example.** The agents for new product listings originally exchanged messages. For one product, up to 60 messages arose, and 7% of the listings contained contradictory information, such as two weights. The team replaced the messages with a record of 40 fields with one responsible agent for each field. Contradictions fell to 0.4%. The number of tokens per product fell by 62%. The assortment managers were given a view of the record and began to fill in missing fields themselves. This had not been planned, and it became the most popular function.

> [!WARNING]
>
> ### Common Pitfall
>
> Agreement as proof. Four agents confirm the same result, and the team feels safe. All four have read the same entry in the common record. Count sources and not voices. A result is confirmed when a second, independent observation supports it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how agents share knowledge about a task.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Only through assignments and results | Independent parts | Clean, minimal; no mutual learning |
> | Common record with rules | Several contributions to one case | One version of the truth; schema and responsibilities |
> | Direct messages | Two agents, short coordination | Quickly built; confusing from the third agent on |

<a id="sec-multi-agent-failures"></a>

## 11.5 Failure Modes of Multi-Agent Systems

Groups fail differently from individuals. This section names the typical ways and their countermeasures.

At enterprise level, the *Enterprise AI Governance Handbook* covers the supervision of a population of agents in [Section 19.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-agent-population). <a href="#fig-11-5">Figure 11.5</a> shows that failures come from design, cooperation or verification and grow at each transition, and that the remedy is fewer transitions with evidence and one owner.



<a id="fig-11-5"></a>

![Three origins of failure and one common remedy](../../assets/diagrams/rendered/ch11-failures.png)

*Figure 11.5: Three origins of failure and one common remedy*



<a id="sec_11_5_1"></a>

### 11.5.1 Design, Cooperation, Verification

**Definition.** The MAST taxonomy divides failures of multi-agent systems into system design, inter-agent misalignment and task verification.

**Purpose.** It directs the search for causes to the right place.

**What it includes.** *Design*: unclear roles, repeated steps, no condition for ending. *Cooperation*: information is withheld, a query is not asked, an agent ignores the contribution of another or leaves its task. *Verification*: too early an end, missing or superficial checks. Cemri and others derived 14 such patterns from traces, with high agreement among the assessors. Use: classify your failed cases weekly by these three groups and work on the largest.

**Why it is needed.** The usual reaction to a failure is a better model. The study shows that many of the patterns would also occur with a perfect model. A team of excellent people can fail in the same way because of a bad organization. Two of the three groups concern organization, and the architect is responsible for it.

<a id="sec_11_5_2"></a>

### 11.5.2 Errors That Multiply

**Definition.** Error amplification is the growth of an error as it passes through several agents that each trust the previous one.

**Purpose.** Understanding it justifies checks between the agents.

**What it includes.** Mechanism: an uncertain statement becomes shorter at each transition and loses its restriction. The calculation from <a href="ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a> applies here as well: four agents with 95% each yield 81%. Countermeasures: evidence instead of assertion, checks at transitions, access of the receiver to the original source, as few transitions as possible. Central coordination dampens the effect. A test: insert a deliberate error at the first agent and see who notices it.

**Why it is needed.** The game of whispers amuses children because the sentence is unrecognizable at the end. In a chain of agents, it remains perfectly formulated, which makes it worse. Nobody laughs, because nobody notices. The test with the planted error is the most honest measurement of whether the chain checks or merely passes on.

<a id="sec_11_5_3"></a>

### 11.5.3 Loops and Deadlocks

**Definition.** Loops arise when agents answer each other endlessly, and deadlocks when they wait for each other.

**Purpose.** Recognizing them keeps groups able to finish.

**What it includes.** Politeness loops: “Thank you” and “You’re welcome”. Review loops: the critic always finds something. Handover loops: “This is a question for returns.” Deadlocks: both wait for confirmation. Countermeasures in the frame: maximum number of rounds, recognition of repeated content, deadlines for every wait, a defined decision-maker. After the limit: use the best result so far, or a person. Loops through the outside world, such as two agents that react to each other’s prices, need a view of effects.

**Why it is needed.** The *Enterprise AI Governance Handbook* describes a price agent and an order agent that drove each other ([Section 19.6](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-first-store-agents)). Each was right on its own, and the shelves were full. Such loops do not appear in any trace of a single agent. They become visible only when somebody looks at the common effect and asks who else acts on the same quantity.

<a id="sec_11_5_4"></a>

### 11.5.4 Diffused Responsibility

**Definition.** Diffusion of responsibility means that no agent and no person answers for the overall result.

**Purpose.** Naming it leads to one owner for the whole.

**What it includes.** One agent or one piece of code that assembles and checks the final result against the original task. One person who is responsible for the system, even if the parts belong to others. For each check, a clear content: “Checks whether every number has a source”, not “Checks the quality”. No check that all others rely on without it knowing. Agreements between owners on what each part guarantees. An error in the interface belongs to both until it is clarified.

**Why it is needed.** The writer trusts that the reviewer will find errors. The reviewer trusts that the writer has worked carefully, and pays attention to style. This is known from human organizations, and models have learned from our texts. A second pair of eyes helps only if it knows what to look for and that nobody else will look.

<a id="sec_11_5_5"></a>

### 11.5.5 Evaluating Groups

**Definition.** The evaluation of a multi-agent system measures the overall result, the individual agents and their transitions.

**Purpose.** It shows whether the group is worth its cost and where it loses.

**What it includes.** Overall: success, duration, cost, compared with one agent with an equal budget. Individually: each agent with its own cases. Transitions: is the record complete, and are assumptions marked? Robustness: one agent fails, answers late or wrongly. A repeated run, since groups vary more. Changes: a new version of one agent requires a test of the whole. The table shows a compact set of measures.

<a id="tbl-11-6"></a>



Table 11.6: Measures for evaluating agent groups

| Level      | Measure                                               |
|:-----------|:------------------------------------------------------|
| Overall    | Share solved, cost per solved case, against one agent |
| Agent      | Quality for its task                                  |
| Transition | Share of statements with evidence                     |
| Robustness | Share of planted errors that were noticed             |



**Why it is needed.** Every agent has its test, all are green, and the system fails. The errors lie in between, where no team is responsible. The measure for transitions is the least usual and the most useful. If only 60% of the statements in handover records have evidence, one need not search any further.

**Example.** The team of the listing agents planted 50 errors in the first step: wrong units, exchanged sizes, invented certificates. The chain of four agents noticed nine. An additional “quality agent” at the end raised this to 14. The team then gave each agent access to the original data sheet and demanded a quotation for each value. Now 43 errors were noticed. The quality agent was switched off. The five errors that it had added were all contained in the 43, and it had cost a quarter of the budget.

> [!WARNING]
>
> ### Common Pitfall
>
> A further agent as a solution. The group makes errors, so it receives a supervisor. The supervisor makes errors, so it receives a rule. After three rounds, there are eight agents and the same errors, more expensive and better hidden. Remove one agent and measure. Often the result improves.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Determine where a group’s work is checked.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At every transition, by code | Structured results | Errors stop early; schema and rules needed |
> | At the end, by a model with other information | Texts and analyses | Sees the whole; finds causes with difficulty |
> | At the end, by a person | High consequences, few cases | Most reliable; needs evidence that can be followed quickly |

<a id="sec-one-or-four-agents"></a>

## 11.6 Worked Example — One Agent or Four for Supplier Queries

**Context and constraints.** The retailer has about 3,100 suppliers. They send 1,400 queries a week: Where is my payment? Why was the invoice shortened? When will the delivery slot be confirmed? Is my certificate still valid? Eleven employees answer them, in 2.4 days on average. The answers are spread over accounting, logistics, purchasing and quality. A project was to answer half of the queries automatically, with a decision by an employee before every answer that concerns money.

**Alternatives considered.** A supplier of software proposed four specialized agents with a coordinator. The architect had this variant compared with two others, with 400 real queries.

<a id="tbl-11-7"></a>



Table 11.7: One agent or four compared for supplier queries

| Option | Correct | Cost per query | Median duration |
|:---|:---|:---|:---|
| One agent with 14 tools | 79% | 9 cents | 40 seconds |
| Four specialists and a coordinator | 83% | 41 cents | 95 seconds |
| Routing, then one agent with 4–5 tools | 88% | 7 cents | 22 seconds |



**Outcome.** The third variant was chosen. A small model assigns the query to one of four areas. The agent then receives the instruction and the tools of this area. For the 12% of queries that concern several areas, code starts two or three in parallel. An agent then writes the common answer from their structured results. Each area owns its instruction, tools and cases. <a href="#fig-11-6">Figure 11.6</a> shows that 88% of the 1,400 weekly queries go to one agent, while 12% are split by code between agents, with money matters released by an employee.



<a id="fig-11-6"></a>

![Routing for the normal case, parallel work for the exception](../../assets/diagrams/rendered/ch11-retailer-suppliers.png)

*Figure 11.6: Routing for the normal case, parallel work for the exception*



**Costs and measures.** After four months, 58% of the queries are answered without processing by an employee, apart from a release for money matters. The response time fell from 2.4 days to three hours, and to four minutes for automatic answers. Operation costs 420 euros a month. Four employees now deal with recurring causes, such as unclear terms of payment.

**Failure scenario.** Before this comparison, the variant with four specialists had been in trial operation for six weeks, with 90 suppliers. In the fifth week, a dairy called. It had received a message that its invoice would be reduced by 4,200 euros, because the delivery of 12 March had not been refrigerated correctly. The dairy was outraged, and it had a temperature record that showed the opposite.

The reconstruction took two days, since each agent had its own log. The supplier had asked why a payment was missing. The accounting agent saw the block “quality” on the invoice. It asked the coordinator: “Is there a quality problem with the delivery of 12 March?” The coordinator passed on to the logistics agent: “Please check the quality problem with the delivery of 12 March.” The question mark had disappeared. The logistics agent found no temperature record in its system, as this supplier sent it by e-mail. It wrote: “No proof of refrigeration found for the delivery.” The quality agent received this and concluded: “Refrigeration chain not proven; reduction according to guideline 7 is 15%.” The coordinator formulated the message. It contained a precise amount, a guideline and a date. Each of the four had worked correctly with what it had received. The block had been set by mistake two weeks earlier, for a different supplier with a similar number.

Eleven further messages with the same pattern were found, and two had already led to reductions. The purchasing director apologized to the suppliers personally. The review counted the transitions: four handovers, and at each one, a restriction had been lost. The new design has as few transitions as possible. Results distinguish between “found”, “not found” and “disproved”. An assumption cannot be entered in the field for facts, because this field requires the identifier of a document. Every message with a financial disadvantage for a supplier is released by an employee who sees the evidence. In the training for the teams, the four messages are read aloud, one after the other. After the third one, people usually begin to laugh. After the fourth, they stop.

> [!NOTE]
>
> ### Review Checklist — Multi-Agent Systems and Protocols
>
> - □ The group was compared with one agent with an equal budget.
> - □ Every division has a reason: parallel work, rights, ownership or context.
> - □ Known divisions and lists are managed by code.
> - □ Assignments and results have a form, and code checks it.
> - □ Facts, derived results and assumptions stand in separate fields.
> - □ Messages of other agents are treated as data and not as instructions.
> - □ Every record and every external effect has one writer.
> - □ Budget, depth and number of agents are limited for the whole task.
> - □ One place checks the overall result against the original task.
> - □ Planted errors were used to test whether the chain notices them.
> - □ One place directs each process, and its state lies outside the agent products.

*Developed as a case:* [A limit is not a format](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/returns-agent/index.html).

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- Several agents help with parallel parts and harm with dependent steps.
- Separate rights and separate ownership are good reasons, role play is not.
- An orchestrator with workers is the best starting point, and code is often the best orchestrator.
- A2A connects agents with each other, and MCP connects agents with tools.
- Transitions lose restrictions, so evidence must travel with the statement.
- A common record is better than many conversations.
- Four voices that have read the same thing are one voice.
- One place directs a process, and its state must not lie only in the product of a provider.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  Which test shows whether parts of a task are independent (<a href="#sec-reasons-several-agents">Section 11.1</a>)?
2.  When should code instead of an agent coordinate (<a href="#sec-orchestration-topologies">Section 11.2</a>)?
3.  When is a tool sufficient, and when is an agent needed on the other side (<a href="#sec-agent-communication">Section 11.3</a>)?
4.  How does a common record prevent lost corrections (<a href="#sec-shared-state">Section 11.4</a>)?
5.  At which transition did the question become a statement (<a href="#sec-one-or-four-agents">Section 11.6</a>)?

<a id="sec_11_8"></a>

## 11.8 Further Reading

<!-- library:further-reading ch11 -->

- Cemri, M. et al. “Why Do Multi-Agent LLM Systems Fail?”. *Advances in Neural Information Processing Systems 38*, 2025.
- Kim, Y. et al. “Towards a Science of Scaling Agent Systems”. arXiv 2512.08296, 2025.
- Anthropic. “How We Built Our Multi-Agent Research System”. 2025.
- Agentic AI Foundation. *Agent2Agent (A2A) Protocol*, version 1.0. 2026.
- Wu, Q. et al. “AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation”. arXiv 2308.08155, 2023.
- Albada, M. *Building Applications with AI Agents*. O’Reilly Media, 2025.
- Conway, M. “How Do Committees Invent?”. *Datamation*, 14(4), 1968.
- Wooldridge, M. *An Introduction to MultiAgent Systems*, 2nd ed. Wiley, 2009.
- OpenTelemetry. “Semantic Conventions for GenAI agent and framework spans”. Consulted December
  2026. 

<!-- /library -->

---

← [10. Agent Architecture Patterns](ch10-agent-architecture-patterns.md) · [Contents](../../README.md) · [12. Memory and State Architecture](ch12-memory-and-state-architecture.md) →
