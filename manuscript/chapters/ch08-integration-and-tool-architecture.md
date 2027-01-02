← [7. Context Architecture](ch07-context-architecture.md) · [Contents](../../README.md) · [9. Predictive ML Solutions](ch09-predictive-ml-solutions.md) →

<a id="sec-integration-tools"></a>

# 8. Integration and Tool Architecture

A model on its own can only write text. It becomes useful to an enterprise when it can read an order, check a stock level or start a return. The connection to systems is made by tools: functions that the model may ask for and that the application carries out. This sounds like ordinary integration, and most of it is. The patterns that Gregor Hohpe and Bobby Woolf collected in 2003 still apply. One thing is new. The caller is not a program whose behaviour is known but a model that reads a description and decides for itself. It may choose the wrong tool, invent a parameter or repeat a call because it became impatient. Interfaces must be built for such a caller. This chapter covers tools as interfaces and the <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span>, gateways and registries, access to systems of record, and events and repetition. The closing case connects the order and stock systems and shows what a timeout of eight seconds can cost.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An assistant is to read data from systems or trigger actions in them.
> - Several teams are connecting the same systems in their own ways.
> - Suppliers offer ready-made connections through a protocol.
> - The model often chooses the wrong tool or fills in wrong values.
> - An action was carried out twice or not at all.

> [!TIP]
>
> ### Key Takeaway
>
> Build few tools with clear purposes, and design them for a caller that errs. Rights, limits and the prevention of double execution belong in the tool or behind it. Use the standard protocol for the connection, a gateway for control and the existing interfaces for the truth.

<a id="sec-tools-interfaces"></a>

## 8.1 Tools as System Interfaces

A tool is an interface whose documentation is read at runtime. This section shows how it is designed so that a model uses it correctly.

At software level, the *AI Software Engineering Handbook* covers designing tools for models in [Section 7.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch07-structured-output-tools-and-contracts.md#sec-designing-tools).

<a href="#fig-8-1">Figure 8.1</a> shows that the model only proposes a call, and that the application checks tool, values, rights and approval before anything is executed.



<a id="fig-8-1"></a>

![The model proposes, the application checks and executes](../../assets/diagrams/rendered/ch08-tool-call.png)

*Figure 8.1: The model proposes, the application checks and executes*



<a id="sec_8_1_1"></a>

### 8.1.1 How a Tool Call Works

**Definition.** A tool call is a structured proposal of the model to execute a named function with certain parameters.

**Purpose.** Understanding the sequence shows where control is possible.

**What it includes.** The application gives the model a list of tools with descriptions. The model answers either with text or with a call. The application checks this proposal, executes it and returns the result to the context. The model continues. It never touches a system itself. Between proposal and execution, there is a point at which code decides: is the tool allowed, are the values valid, does the user have the right, is approval necessary?

**Why it is needed.** People say “The model accesses the database.” This picture leads to wrong architectures, as it sounds as if the model had to be trusted. In truth, it writes a slip of paper with a wish, and the application is the counter. All protection stands at this counter. Whoever leaves it out has not given the model power but has given up their own.

<a id="sec_8_1_2"></a>

### 8.1.2 Scoping Tools

**Definition.** The scope of a tool determines which task it covers and how much it does in one call.

**Purpose.** It makes the choice easy for the model and the effect manageable for the enterprise.

**What it includes.** Tools along tasks and not along existing interfaces: “find order of the customer” instead of three calls for customer, list and details. Reading separate from writing. A small number: up to about ten per step are usually distinguished well. Beyond that, they are grouped or found by search. Clear differences: if a person hesitates between two tools, the model will as well. No universal tool with a parameter “action”.

<a id="tbl-8-1"></a>



Table 8.1: Cuts of tools and their assessment

| Cut | Example | Assessment |
|:---|:---|:---|
| Too fine | `get_customer`, `get_order_ids`, `get_order` | Many steps, many chances for error |
| Too coarse | `order_service(action, data)` | Effects unclear, rights hard to limit |
| Task-oriented | `find_customer_orders(period)` | One decision, one result |
| Writing, narrow | `create_return(order_line, reason)` | Effect and limit are obvious |



**Why it is needed.** The simplest path converts all 120 operations of an interface into 120 tools. The model then reads 60,000 tokens of descriptions before it answers “Good morning”. In tests by Anthropic, loading tools through a search instead of all at once saved about 85% of these tokens. The hit rate rose at the same time. The better way is not to have most of them at all.

<a id="sec_8_1_3"></a>

### 8.1.3 Names, Descriptions and Parameters

**Definition.** The description of a tool is the text from which the model learns when and how to use it.

**Purpose.** It is the most effective means of improving the correct use.

**What it includes.** A name that says what happens. Two to four sentences: what the tool does, when it is used and when it is not. Parameters with unambiguous names, types, permitted values and an example. As few mandatory parameters as possible. Values that the application knows, such as the customer number, are not parameters at all. Wording as for a new colleague who does not know the internal abbreviations. Tests with evaluation cases, because a changed half-sentence can shift the choice.

**Why it is needed.** The parameter was called `date`, and the model entered the order date instead of the delivery date. With `delivery_date_from`, the error disappeared. For programs, such names are a question of taste, as a developer reads the manual once. The model reads the description anew at each call and has nothing else.

<a id="sec_8_1_4"></a>

### 8.1.4 Results and Errors

**Definition.** The answer of a tool is the information with which the model continues to work, including in the event of an error.

**Purpose.** It keeps the context small and helps the model to correct itself.

**What it includes.** Only the fields needed, with readable values. Limits on length and a note if there is more: “12 of 48 results, narrow the period”. Error messages that say what to do: “Order not found. Check whether the number has nine digits.” No internal details or traces. Distinction between three cases: wrong input, not permitted, system unavailable. For “unavailable”, the instruction to say so and not to guess. For writing tools, a clear statement of what has happened.

**Why it is needed.** On “Error 500”, a model reacts like an impatient person: it tries again, five times. On “The stock system is not reachable, inform the user”, it does the right thing. An error message is an instruction to the model. It should therefore be written as carefully as the system instruction.

<a id="sec_8_1_5"></a>

### 8.1.5 Testing Tools

**Definition.** Tool evaluation measures whether a model chooses the right tool, fills in the parameters correctly and handles the result properly.

**Purpose.** It finds errors in the interface that a unit test cannot see.

**What it includes.** Cases with the expected tool and the expected parameters. Cases without a tool, in which the model should simply answer. Ambiguous cases, in which it should ask. Simulated errors and empty results. Measures: correct choice, correct parameters, number of calls, unnecessary calls. A test environment with artificial data for writing tools. The conventional tests of the function remain. Both together are part of the release.

**Why it is needed.** The function is perfect, and all unit tests are green. The model never uses it, since its description resembles that of another tool. This error lies between the parts, where neither the developers of the interface nor those of the assistant look. Thirty cases reveal it in ten minutes.

<a id="sec_8_1_6"></a>

### 8.1.6 Tools Called from a Program

**Definition.** With programmatic tool calling, the model writes a short program that calls several tools and returns only the result.

**Purpose.** It saves tokens and time when many calls or large results are needed for a small answer.

**What it includes.** In the usual way, each result travels through the model, even if it only sums up numbers. In a program, a loop asks 40 stores for their stock, and three lines come back. The program runs in an isolated environment with limits for time, memory and network. The *AI Software Engineering Handbook* describes it in [Section 8.3](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch08-agent-runtime-design.md#sec-sandboxes-permissions).

<a id="tbl-8-2"></a>



Table 8.2: When tools are called from a program

| Situation | Choice |
|:---|:---|
| Many similar calls, or large results of which little is needed | Program |
| Each step depends on a judgement about the last one | Single calls |
| One call with a small result | Single call |
| Actions that need approval | Single call, with the approval in the tool |



The saving depends on the task and must be measured. One provider reports 38% fewer input tokens in a test with 75 tools, with the same accuracy. For traffic with 10 to 49 tools, it names 20 to 40%. These are its own figures.

Three rules keep the control. Each call from the program passes the same gateway, with the same rights and effect limits as a direct one (<a href="#sec_8_3_4">Section 8.3.4</a>). A setting that asks the model to call a tool only from a program is guidance and not a barrier. Results from outside are data and are never executed. The program and its calls are recorded, since otherwise only the last line can be seen.

**Why it is needed.** An assistant compares the prices of 300 articles and reads 300 results. It pays for every line, and it miscalculates in line 212. A program adds up line 212 as reliably as line 1. If its logic is wrong, however, it is wrong 300 times. A test with ten articles shows this first.

**Example.** The first version of the order assistant had 23 tools, generated from the interface description of the order system. The right tool was chosen in 71% of cases, and an answer took 4.1 calls on average. The team examined 100 conversations and found six tasks. It built six tools for them, all of which read or prepare. The customer number disappeared from all parameters. The right tool was then chosen in 97% of cases, and 1.4 calls were sufficient. The descriptions shrank from 14,000 to 1,100 tokens. The order system itself remained unchanged.

> [!WARNING]
>
> ### Common Pitfall
>
> The existing interface as a tool. An interface was built for programs that call it exactly as intended. A generator turns it into tools in a minute, including deletion and 14 optional parameters. Start with the tasks of the assistant, and write a thin layer that offers exactly these.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the model obtains its tools.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Few fixed tools | Clear task, external users | Predictable, small context, easy to test |
> | Search for tools as required | Dozens of tools, general assistant | Scales; the search can miss the right one |
> | Writing and running code | Large data, many combined calls | Powerful and economical; needs a secured environment |

<a id="sec-mcp"></a>

## 8.2 The Model Context Protocol

If each application connects each system in its own way, many connections arise. This section describes the standard that has established itself for this purpose, and its limits.

At software level, the *AI Software Engineering Handbook* covers the structure, identity and operation of an MCP server in [Section 7.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch07-structured-output-tools-and-contracts.md#sec-building-mcp-servers). <a href="#fig-8-2">Figure 8.2</a> shows three assistants reaching three servers through one protocol, with each server owned by the function that owns its system.



<a id="fig-8-2"></a>

![One protocol between many applications and many systems](../../assets/diagrams/rendered/ch08-mcp.png)

*Figure 8.2: One protocol between many applications and many systems*



<a id="sec_8_2_1"></a>

### 8.2.1 What the Protocol Provides

**Definition.** The <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> (MCP) is an open standard with which AI applications discover and use tools, data and templates of servers.

**Purpose.** It replaces individual connections with one interface that all sides understand.

**What it includes.** A *server* offers capabilities. A *client* in the application uses them. Servers offer *tools*, which the model calls, *resources*, which are read, and *prompts*, which people select. A description of the input with a schema. Local connection on the same computer or remote connection through HTTP. Anthropic introduced the protocol in 2024. It is now maintained by the Agentic AI Foundation under the Linux Foundation, with the participation of many providers.

**Why it is needed.** Five assistants and eight systems result in up to 40 connections, each with its own errors. With a common protocol, there are 13 parts. The real gain comes later: a new assistant finds the tools of the enterprise ready-made. A new system is available to all assistants at once. Exactly this ease also demands control (<a href="#sec-gateways-registries">Section 8.3</a>).

<a id="sec_8_2_2"></a>

### 8.2.2 The Stateless Version

**Definition.** Since the version of 28 July 2026, every request in the protocol stands on its own, without a preceding handshake and without a session.

**Purpose.** Knowing this change prevents new servers from being built on an outdated basis.

**What it includes.** Each request carries the version and the capabilities of the client. Servers that need state issue their own identifiers, which are passed as ordinary parameters. Requests can therefore be distributed to any server instance and can be cached. Lists of tools carry a period of validity. If a server needs further information, it returns a corresponding result, and the client repeats the request with the answer. Long-running tasks are an official extension. Some older functions are deprecated, with a minimum period of twelve months before removal.

**Why it is needed.** Earlier versions kept a session, which made operation behind load balancers laborious. Anyone who follows an instruction from 2025 today builds exactly that. A standard that develops so quickly calls for two habits. The version is recorded in the register of servers, and a library absorbs the changes instead of your own code.

<a id="sec_8_2_3"></a>

### 8.2.3 In-House Servers

**Definition.** An in-house MCP server offers the capabilities of an internal system to the AI applications of the enterprise.

**Purpose.** It makes access reusable and leaves responsibility with the owner of the system.

**What it includes.** One server per business area, such as orders or products, built and operated by its owner. Few tasks instead of a copy of the interface. The same rules as for any interface: login, rights, limits, logs, versions. Tools with separate rights for reading and writing. Tests with models, as described above. A published description with examples. Advance notice of changes, since the tool list of others depends on them.

**Why it is needed.** If the team of the assistant builds the connection to the order system, its assumptions about orders become part of it. The next team does this again, slightly differently. The owner of the system knows that status 7 does not always mean “delivered”. This knowledge belongs in the server once and not in each assistant.

<a id="sec_8_2_4"></a>

### 8.2.4 Servers from Others

**Definition.** Third-party servers are MCP servers from suppliers or from the public that are connected to the enterprise’s applications.

**Purpose.** They provide functions quickly and bring foreign code and foreign texts into the system.

**What it includes.** Examination before use: who operates it, which data flow there, which rights does it demand? The descriptions of the tools are read by the model and can contain instructions. They are therefore untrusted. Fixing of the version and comparison with every change: a description may have been altered since the examination. Preference for servers operated by the supplier itself. Isolation of local servers. An approved list. <a href="ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">Chapter 16</a> treats attacks through this path, and [Section 20.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents) describes the protection against them.

**Why it is needed.** Installing a server takes a line of configuration. It then runs with the rights of the user and speaks to the model in every conversation. In effect, it is a new supplier who sits at the table. The enterprise examines suppliers for less. The ease of connection is the reason why the examination must be easy as well: an approved list that is up to date.

<a id="sec_8_2_5"></a>

### 8.2.5 When the Protocol Is Not Needed

**Definition.** Direct integration connects a tool within the application, without a separate protocol server.

**Purpose.** It avoids effort where nobody else will use the connection.

**What it includes.** Criteria: only one application uses the tool. The function belongs to the application itself. Response time matters down to the millisecond. The call is determined by code and not by the model. In all these cases, an ordinary function or an ordinary interface is sufficient. Later conversion is easy if the tool has a clear scope. The table shows the comparison.

<a id="tbl-8-3"></a>



Table 8.3: Direct function and MCP server compared

| Criterion | Direct function | MCP server |
|:---|:---|:---|
| Users | One application | Several applications or tools of others |
| Owner | Team of the application | Owner of the system |
| Release | Together with the application | Independent |
| Additional time | None | Usually 10–50 milliseconds |
| Control | In the application | Common, through a gateway |



**Why it is needed.** A standard tempts people to use it everywhere. For a function that rounds a price, it means a network connection, a login and a deployment. The question “Who else needs this?” is enough for the decision. If the answer is “perhaps, some day”, the function stays where it is.

<a id="sec_8_2_6"></a>

### 8.2.6 Functions for Agents of Others

**Definition.** A public agent interface offers selected functions to agents that belong to customers or other enterprises.

**Purpose.** It lets such agents do what is allowed, without guessing from pictures of a page.

**What it includes.** An agent of a customer can already read the shop like a person. It misreads buttons, and the shop cannot tell what it intends. Two ways offer it functions. A public tool server is one. The other is a page that describes its own functions to the agent in the browser. <span data-source="wmlcg-2026-webmcp">WebMCP</span>, a proposal by a community group at the W3C, takes this way. In December 2026, it is a draft and not a standard. A trial is reasonable, and a dependency is not.

The rules are the same on both ways. The first functions only read: search, availability, opening hours. Whatever changes something needs the login of the customer and a confirmation on a page of the enterprise. The functions call the same services as the website and never a shortcut. Limits per signed-in customer, per address and in total protect the systems. <a href="#sec_8_4_2">Section 8.4.2</a> explains how they are calculated. Descriptions contain no internal information, since competitors read them too. Prices and conditions are the same as for people.

The interface believes nothing that the caller says about itself. A name in a request is a claim and not an identity. The *Enterprise AI Governance Handbook* covers purchases by such agents in [Section 19.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-agent-interoperability). <a href="ch11-multi-agent-systems-and-protocols.md#sec-agent-communication">Section 11.3</a> treats messages between agents of different enterprises.

Several protocols describe parts of a purchase by an agent. In December 2026, none covered all of them, and several overlapped. They are listed by the question they answer.

<a id="tbl-8-4"></a>



Table 8.4: Market examples of protocols for agents of others (December 2026)

| Question | Protocol | Sponsor and state |
|:---|:---|:---|
| Which products, which basket, which checkout? | <span data-source="agentic-commerce-protocol">Agentic Commerce Protocol</span> (ACP) | OpenAI and Stripe, September 2025 |
| Which products, which basket, which checkout? | <span data-source="universal-commerce-protocol-2026">Universal Commerce Protocol</span> (UCP) | Google with retail partners, January 2026 |
| What did the person permit? | <span data-source="agent-payments-protocol-ap2">Agent Payments Protocol (AP2)</span> | Google, September 2025; given to the FIDO Alliance in April 2026 |
| Who is the calling agent? | <span data-source="visa-2025-trusted-agent-protocol">Trusted Agent Protocol</span>; Mastercard Agent Pay | Visa with Cloudflare, October 2025; Mastercard, April 2025 |
| How is a machine paid? | <span data-source="coinbase-2025-x402">x402</span>; <span data-source="tempo-2026-machine-payments-protocol">Machine Payments Protocol</span> | Coinbase, May 2025, governed by the x402 Foundation of the Linux Foundation since July 2026; Tempo and Stripe, March 2026 |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Checkout protocols let an assistant read the catalogue and place an order with the merchant’s own system. Permission protocols carry a signed proof of what the person allowed, such as an amount and a period. Agent identity schemes let a website recognize that a request comes from a known agent and not from an unknown bot. Payment protocols let software pay per request. A retailer does not need all of them. It starts with the checkout protocol used by the assistants its customers actually use, keeps its own limits and confirmations (above), and treats the others as options to watch.

**Why it is needed.** The agents come whether they are invited or not. Without an interface, they fill in the form with a wrong date, and customer service talks to a person who has never seen the form. With one, the shop at least decides what can be done.

**Example.** The retailer decided on the protocol for four areas: orders, products and stock, customers, and supplier documents. Each area built its server with two people in three to six weeks. The third assistant that used the order server needed two days for the connection instead of five weeks. For calculations within an assistant, the teams kept using ordinary functions. After the change to the stateless version, the order server was moved in four days. The sessions that had caused two faults in the spring disappeared.

> [!WARNING]
>
> ### Common Pitfall
>
> Confusing the protocol with security. “We use MCP, so access is regulated.” The protocol describes how to log in and how to call. It does not decide who may do what and whether a value makes sense. This remains the task of server, gateway and system.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a system is offered to AI applications.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct function | One user, close connection | Fast and simple; no reuse |
> | In-house MCP server | Several applications, clear owner | Reusable and controllable; one more service to run |
> | Server of a supplier | Standard software, limited data | Quickly available; examination and dependence |

<a id="sec-gateways-registries"></a>

## 8.3 Gateways and Tool Registries

As soon as several assistants use several servers, somebody needs an overview. This section describes the central place for access, rules and knowledge about tools.

At enterprise level, the *Enterprise AI Governance Handbook* covers the model gateway, the model catalogue and routing as a platform service in [Section 16.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways). <a href="#fig-8-3">Figure 8.3</a> shows the tool gateway between applications and servers, which checks identity, permission and quantity and writes one log entry with one identifier.



<a id="fig-8-3"></a>

![A gateway knows who is calling, what is allowed and what happened](../../assets/diagrams/rendered/ch08-gateway.png)

*Figure 8.3: A gateway knows who is calling, what is allowed and what happened*



<a id="sec_8_3_1"></a>

### 8.3.1 The Tool Gateway

**Definition.** A tool gateway is a component through which all tool calls of AI applications pass.

**Purpose.** It enforces common rules without building them into each application.

**What it includes.** Login of the application and forwarding of the user’s identity. Permitted tools per application. Limits for number, value and time. Logging with parameters and result, in a form without unnecessary personal data. Switching off a tool for everyone within a minute. Masking of fields. It resembles the model gateway, which the *Enterprise AI Governance Handbook* describes in [Section 16.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways), and is often the same platform, but it answers a different question. Business rules do not belong here but in the system.

**Why it is needed.** On a Thursday, the product team notices that a tool returns wrong prices. Which assistants use it, and how can it be switched off? Without a gateway, this means seven telephone calls. With one, it is a switch. The second benefit appears later, when somebody asks what the assistants really did last month.

<a id="sec_8_3_2"></a>

### 8.3.2 The Tool Register

**Definition.** A tool register lists all approved tools with owner, version, effect, data class and users.

**Purpose.** It makes tools findable and responsibility visible.

**What it includes.** For each tool: name, description, server, owner, reading or writing, highest effect, confidentiality, version of the protocol and the last examination. Which assistants use it. Status: test, approved, deprecated. Connection to the enterprise’s inventory of AI uses. Applications read the permitted tools from here, so that the register does not become outdated. The *Enterprise AI Governance Handbook* describes the governance of agents that is built on it in [Section 19.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-agent-registry-identity).

**Why it is needed.** Without a register, the same connection is built three times, and the worst version survives. More important is the reverse question. If the order server is changed, who is affected? A list that is maintained by hand answers with last year’s state. A register from which the applications start is always right.

<a id="sec_8_3_3"></a>

### 8.3.3 Identity Through All Layers

**Definition.** Identity propagation passes on who is acting, through application, gateway and tool to the system.

**Purpose.** It ensures that an assistant can never do more than the person for whom it works.

**What it includes.** Two identities in each call: the application and the person. The effective right is the intersection of the two. Short-lived tokens issued for one target only. No passing on of the user’s token to third parties. For processes without a person, a separate identity with narrow rights. The identity comes from the login and never from the model’s parameters. [Section 9.5 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-ai-agent-identity) covers identity for AI agents.

**Why it is needed.** An assistant with a technical account sees all customers. Whether it shows only the right one then depends on the instruction. With the customer’s identity in the call, the system returns only that customer’s orders, even if the model asks for another number. The error becomes an empty result instead of an incident.

<a id="sec_8_3_4"></a>

### 8.3.4 Limits and Effects

**Definition.** Effect limits restrict how much a tool may cause per call, per case and per period.

**Purpose.** They keep the damage of an error small, whatever its cause.

**What it includes.** Classification by effect: read, prepare, change reversibly, change irreversibly. For each class, limits and an approval rule. Amount per call, sum per customer and day, sum over all cases per hour. The last limit protects against errors that repeat themselves in a thousand cases. Preparation instead of execution where a person is supposed to decide. Checks in the system itself and not only in the gateway. <a href="ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a> treats approvals.

<a id="tbl-8-5"></a>



Table 8.5: Effects of tools and their typical protection

| Effect | Example | Typical protection |
|:---|:---|:---|
| Read | Order status | Identity, selection of fields |
| Prepare | Draft of a return | None beyond the identity |
| Reversible change | Change of a delivery slot | Limit per case, message to the user |
| Irreversible change | Payment, dispatch, e-mail outside | Amount limit, approval, total limit |



**Why it is needed.** A person who errs does so once and notices it. An assistant errs with the same calm 400 times in an hour. The limit per case does not help, as each case is small. Only the limit on the total notices that something is happening that has never happened before.

<a id="sec_8_3_5"></a>

### 8.3.5 Logging Calls

**Definition.** Tool logging records for each call who caused it, with which parameters, on what basis and with what result.

**Purpose.** It makes effects explainable and errors reversible.

**What it includes.** An identifier that connects conversation, model call, tool call and transaction in the system. The current version of the <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> describes how the trace of a distributed system is passed along. Parameters and results without passwords and with masked personal data. Approvals with name and time. Storage separate from the application and unchangeable for writing tools. Evaluations: failed calls, unusual quantities, tools that are never used.

**Why it is needed.** “Why was this order cancelled?” The system says: by the technical user “assistant”. The conversation log says: the customer was satisfied. Only a common identifier connects the two and shows that the model had confused two order lines. Without it, the search ends with assumptions.

**Example.** The retailer placed the four servers behind the existing gateway. The introduction took five weeks. In the first month, the logs showed three surprises. An assistant in the test environment called the real customer server 300 times a day. A tool for changing addresses had not been used once and was removed. The supplier assistant repeatedly asked for documents of other suppliers and received empty results, because the identity had been passed on. The last finding had been a harmless error in the instruction. With a technical account, it would have been a reportable incident.

> [!WARNING]
>
> ### Common Pitfall
>
> A gateway that wants to know everything. After a year, the gateway contains rules for returns, discounts and opening hours, because it was convenient. Now each change of a business rule needs the platform team. Let the gateway check identity, permission and quantity. The decision about whether a return is justified belongs to the returns system.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Determine where a rule for tools is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the system of record | Business rules, amounts, final rights | Applies to everyone; changes take longer |
> | In the gateway | Permitted tools, quantities, switching off | Uniform and fast; does not know the business |
> | In the application | Order of steps, dialogue, display | Close to the user; can be circumvented |

<a id="sec-systems-of-record"></a>

## 8.4 Reaching Systems of Record

The most important data lie in systems that are older than the AI application and more important. This section shows how they are used without endangering them.

At enterprise level, the *Enterprise AI Governance Handbook* covers the integration of AI with the enterprise landscape in [Section 15.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch15-enterprise-ai-reference-architecture.md#sec-integration-landscape). <a href="#fig-8-4">Figure 8.4</a> shows that reads come from a copy or a cache with a time stamp, while writes pass through the official service in four steps.



<a id="fig-8-4"></a>

![Protection for the system, reliability for the assistant](../../assets/diagrams/rendered/ch08-records.png)

*Figure 8.4: Protection for the system, reliability for the assistant*



<a id="sec_8_4_1"></a>

### 8.4.1 Through the Front Door

**Definition.** Access through official interfaces uses the services that the owner of a system provides, instead of its database or screens.

**Purpose.** It preserves the rules and checks of the system.

**What it includes.** Use of existing services, extended if necessary by the owner. For reading, a published copy or view if the load is too high. For writing, always the service with its checks. No direct access to tables. Where no interface exists: a small layer, as with other legacy systems. [Section 10.6 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch10-integration-architecture.md#sec_10_6) covers their connection. The operation of screens by a model is a last resort, slow and fragile, for systems without any alternative (<a href="#sec_8_4_6">Section 8.4.6</a>).

**Why it is needed.** Direct access to the database saves three weeks. It bypasses the check that a cancelled order cannot be returned, for this rule lives in the service. The model does not know it, and the developer of the assistant did not either. Six months later, there are returns for orders that never existed.

<a id="sec_8_4_2"></a>

### 8.4.2 Load and Protection

**Definition.** Load protection limits the demands that AI applications place on a system and makes them predictable.

**Purpose.** It prevents an assistant from slowing down the checkout.

**What it includes.** An estimate: conversations per hour at peak, times calls per conversation. Limits per application at the gateway. Caching for data that change slowly. Priority for the existing processes. Time limits and a circuit breaker, which stops calls after repeated failures so that a weak system can recover. A load test before each extension. Attention to agents: a loop generates more requests in a minute than a person does in a week.

**Why it is needed.** The order system was built for 200 employees who look up 30 orders an hour. Suddenly 50,000 customers ask on Black Friday, each with three calls. The owner of the system learns about it when it stops. The estimate would have taken a quarter of an hour, and a conversation with the owner another one.

<a id="sec_8_4_3"></a>

### 8.4.3 Consistency and Time of Data

**Definition.** Data age states how old a value is when it is used for an answer or an action.

**Purpose.** It prevents correct statements about a past state.

**What it includes.** The time of the value in every result. A classification: which statements tolerate minutes, which do not? Reading from a copy for information, checking at the source immediately before an action. The action states the assumption on which it is based: “cancel, if the status is still *open*”. If the state has changed, the system refuses, and the assistant explains it. Wording for users: “According to the state at 14:05”.

**Why it is needed.** The customer hears “in stock”, drives to the store and stands in front of an empty shelf. The statement was correct at four in the morning. In a conversation, this problem is greater than on a page, because the customer relies on a promise. In the case of actions, minutes pass between reading and doing, in which the warehouse continues to work.

<a id="sec_8_4_4"></a>

### 8.4.4 When a System Is Missing

**Definition.** Behaviour in the event of failure determines what the assistant says and does if a tool does not respond.

**Purpose.** It keeps the assistant honest and useful, even with gaps.

**What it includes.** For each tool, a determined substitute: an older value with date, a partial answer, a hand-over or a refusal. A clear signal to the model that the information is missing. Recognition of a longer fault, so that not every customer waits for eight seconds. Tests by deliberately switching off each tool. Measurement of how often the assistant answers although it had no data. This value should be zero.

**Why it is needed.** A model without data does not fall silent. It writes “Your order is on its way”, since this is the most probable sentence in this situation. In classical software, a missing system produces an error page, which is annoying and honest. Here, honesty must be built. The test costs an hour per tool, and it finds something almost every time.

<a id="sec_8_4_5"></a>

### 8.4.5 Writing with Care

**Definition.** Safe writing connects a proposal of the model with checks, confirmation and proof before a system is changed.

**Purpose.** It makes sure that exactly what was intended is done once.

**What it includes.** Four steps. *Prepare*: the tool calculates the effect and returns a summary. *Confirm*: the user or an employee sees order, article, amount. *Execute*: with an identifier that prevents a second execution. *Prove*: the system returns a number, and only then does the assistant report success. The summary comes from the system and not from the model. For small reversible actions, the second step may be omitted.

**Why it is needed.** “I have cancelled your order” is a sentence that a model can also say without having done it. This happens rarely and destroys trust completely. If the message of success is only possible with a number from the system, code can check it. The user sees the number as well and can refer to it.

<a id="sec_8_4_6"></a>

### 8.4.6 Operating a Screen

**Definition.** An agent that operates a screen reads the user interface of an application and acts through mouse, keyboard or browser, as a person would.

**Purpose.** It reaches systems that offer no usable interface for programs.

**What it includes.** This is the last choice in an order. First comes an official interface, then a file or an event, then a fixed script for the user interface. The agent is considered only if the screens change so much that a script breaks. It is slower than an interface, since each step needs an image and a call of the model. It can also hit the wrong field. Providers recommend it for tasks where speed is not critical, such as collecting information or testing.

What the agent sees is foreign content. A web page, an e-mail or an image can contain instructions to it. In the OS-Harm benchmark of 2025, one of the models examined followed simple planted instructions in about 20% of cases. Newer models may do better, and none is immune. Protection therefore lies in the environment:

<a id="tbl-8-6"></a>



Table 8.6: Measures for an agent that operates a screen

| Measure | Effect |
|:---|:---|
| Separate machine or container for each task | An error stays inside |
| Account of its own with few rights | No access through a person’s login |
| List of permitted addresses | Data can leave only to these addresses |
| Confirmation outside the page | Purchases, payments and consent stay with people |
| Check of the result in the target system | A click is not yet a booking |



Recordings of the screen help in the analysis, and they contain personal data. They receive the same protection as logs (<a href="ch16-security-and-privacy-by-design.md#sec-protecting-data">Section 16.4</a>). The terms of use of other people’s websites are examined beforehand.

**Why it is needed.** The supplier portal has no interface, and its pages change every few weeks. Somebody copies 200 lines from it every morning. An agent can take this over, if code compares number and total of the lines. It also hides the missing interface so well that nobody asks for it any more. An end date in the decision record keeps the question alive.

**Example.** Before the assistant for returns was connected, the owner of the order system calculated the load. At the peak, 400 conversations an hour with 1.4 calls were expected, in addition to 6,000 requests an hour from employees. The system could handle 7,000. However, a test with real conversations showed that 9% of customers asked for the status several times a minute. A cache of 30 seconds for the status removed a third of the requests. The limit at the gateway was set to 800 an hour. In December, it was reached twice, and customers were told that the status was from a few minutes ago.

> [!WARNING]
>
> ### Common Pitfall
>
> Success without proof. The tool returns “OK” as soon as the request has been accepted, and the assistant announces that everything has been done. Later, the processing fails, and nobody tells the customer. Distinguish between “accepted” and “done” in the result, and let the assistant use exactly these words.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how current data reach the assistant.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct query to the system | Few requests, exact current state | Always right; load and dependence |
> | Copy for reading | High load, tolerates minutes | Fast and decoupled; state must be named |
> | Short cache | Repeated questions on the same matter | Strong relief; must contain the identity in the key |

<a id="sec-events-idempotency"></a>

## 8.5 Events, Asynchrony and Idempotency

Not everything happens within a conversation. This section treats actions that take time, are repeated or fail halfway.

At software level, the *AI Software Engineering Handbook* covers idempotency keys, limited repetition and compensation in code in [Section 8.4](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch08-agent-runtime-design.md#sec-retries-idempotency). <a href="#fig-8-5">Figure 8.5</a> shows that every intention gets one identifier, so a repeated request returns the stored result instead of acting twice.



<a id="fig-8-5"></a>

![A repeated request finds the first result](../../assets/diagrams/rendered/ch08-idempotency.png)

*Figure 8.5: A repeated request finds the first result*



<a id="sec_8_5_1"></a>

### 8.5.1 Timeouts and What They Mean

**Definition.** A timeout is the decision to stop waiting for an answer, without knowing whether the action has been carried out.

**Purpose.** Understanding this uncertainty is the basis of all safe repetitions.

**What it includes.** Three possible situations: the request never arrived, it was carried out and the answer was lost, or it is still running. The caller cannot distinguish them. Time limits that are coordinated along the chain: the outer one is longer than the inner one. For reading, repetition is harmless. For writing, first ask or repeat with an identifier. The message to the model must say “unknown” and not “failed”.

**Why it is needed.** “Timeout, please try again” has been read by everyone who has ever paid twice. Programs that were written carefully treat this case. A model reads “failed” and does what sounds sensible: it tries again. The error lies in the word. The system did not know the result and claimed to know it.

<a id="sec_8_5_2"></a>

### 8.5.2 Idempotency

**Definition.** An operation is idempotent if carrying it out several times has the same effect as carrying it out once.

**Purpose.** It makes repetition safe, whoever repeats it.

**What it includes.** An identifier for the intention, created once and sent with every attempt. The system stores it with the result and returns this result for a repetition. The identifier comes from the application, derived from case, action and object. It never comes from the model, which would invent a new one each time. A period of storage. In addition, business rules: never more units returned than delivered, and at most one open return per order line. [Section 10.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch10-integration-architecture.md#sec_10_3) explains the principle in distributed systems.

**Why it is needed.** With AI, there are more repeaters than before: the network, the library, the gateway, the model and the user, who writes “Hello? Did it work?” Each of them means well. It is hopeless to prevent all repetitions. It is simple to make them harmless, provided the system recognizes the intention.

<a id="sec_8_5_3"></a>

### 8.5.3 Long-Running Actions

**Definition.** Asynchronous processing separates the acceptance of an order from its completion.

**Purpose.** It enables actions that last longer than a conversation can wait.

**What it includes.** Immediate return of an order number. Status: accepted, running, waiting for approval, done, failed. Query of the status by the model or, better, notification through an event. For the <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span>, an extension for tasks with exactly this pattern. The conversation may end; the result reaches the user by another way. A maximum duration, after which somebody looks. The state is held by the system and not by the context of the model.

**Why it is needed.** Approval by an employee takes 20 minutes, a comparison of 300 contracts takes an hour. If the model waits, it blocks a connection and loses everything when it breaks. A model that asks every five seconds “Finished yet?” consumes a small fortune. An order number is an old invention, and it fits here perfectly.

<a id="sec_8_5_4"></a>

### 8.5.4 Events as Triggers

**Definition.** Event-driven AI starts a model when something has happened, instead of when a person asks.

**Purpose.** It integrates AI functions into existing processes without a conversation.

**What it includes.** Events such as “delivery note received” or “delivery delayed”. A queue that absorbs peaks, since model calls are slow. Processing several times is possible and must do no harm. Order is not guaranteed. Failed messages go to a separate queue that somebody looks at. Limits for the number and cost per hour. Protection against circles: an event triggers an agent, whose action produces the same event. [Section 10.4 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch10-integration-architecture.md#sec_10_4) treats ordering and recovery.

**Why it is needed.** Much of the retailer’s AI work has no conversation. Models read delivery notes, summarize calls and forecast demand. For this, a queue is much better suited than an assistant. The greatest danger lies in the circle. An e-mail assistant answered an automatic reply, which was again answered automatically. Overnight, 6,400 messages arose, politely worded throughout.

<a id="sec_8_5_5"></a>

### 8.5.5 Compensation Instead of Transactions

**Definition.** Compensation reverses the completed steps of a process by opposite actions if a later step fails.

**Purpose.** It keeps several systems consistent without a common transaction.

**What it includes.** For each writing tool, the opposite action: cancel, credit, release. A process in code that knows the order and the state, and not the model. For irreversible steps: do them last. If compensation fails: a case for a person with all details. The model may explain and propose. The execution of the reversal belongs to a reliable process. The table shows the division.

<a id="tbl-8-7"></a>



Table 8.7: Division of a compensation between model and code

| Task                             | Model | Code |
|:---------------------------------|:------|:-----|
| Understand the request           | Yes   | No   |
| Propose the action               | Yes   | No   |
| Order and repetition of steps    | No    | Yes  |
| Reverse in the event of an error | No    | Yes  |
| Explain the result               | Yes   | No   |



**Why it is needed.** The return is registered, the label is printed, and the credit fails. A model that is supposed to “sort this out” improvises, each time in a different way. In this situation, nobody wants creativity. Process engines have solved this task for 20 years. The model is the friendly voice in front of them.

**Example.** The call summaries were switched from immediate processing to a queue. Previously, a delay at the provider had blocked the telephone system for 40 seconds, twice in a month. Now each ended call creates an event, and the summary is available within three minutes on average. During an outage of the provider of 50 minutes, 160 calls accumulated and were processed within seven minutes afterwards. Two were processed twice. Because the identifier of the call served as the key, there was nevertheless only one summary per call.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting the model not to repeat. The instruction says “Never call the refund tool twice”, and it works for months. Then the network library repeats the call, without the model knowing about it. Protection against repetition belongs in the system that has the effect. It is the only place that sees all attempts.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how an action is carried out from a conversation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Immediately, with an answer | Takes less than two seconds | Simple dialogue; the unknown result must be handled |
> | Order with number and notification | Takes minutes or needs approval | Robust; the user must be reached later |
> | Through a process engine | Several systems, reversal needed | Reliable and traceable; more components |

<a id="sec-connecting-order-stock"></a>

## 8.6 Worked Example — Connecting Order and Stock Systems

**Context and constraints.** The order assistant was to be extended from information to actions: create a return, send a label and change a delivery slot. Two systems were involved. The order system is 14 years old and has a stable service interface. The stock system is new, delivers events and updates its values every few minutes. The assistant was not allowed to exceed the refund limit of 20 euros without an employee. The peak was expected in the week after Christmas, with four times the usual number of returns.

**Alternatives considered.** Three forms of connection were compared.

<a id="tbl-8-8"></a>



Table 8.8: Forms of connection compared for order and stock systems

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Generated tools from both interfaces | Ready in a week | Rejected: 41 tools, deletion possible |
| Assistant only prepares, employees execute | Very safe | Rejected: no relief during the peak |
| Two servers with seven tools behind the gateway | Limited effects, reusable | Chosen |



**Outcome.** The order server offers three reading and three writing tools, and the stock server offers one reading tool. The table shows the tools with their protection.

<a id="tbl-8-9"></a>



Table 8.9: Tools of the order assistant with their effect and protection

| Tool | Effect | Protection |
|:---|:---|:---|
| Find orders, delivery, return status | Read | Identity of the customer |
| Check availability | Read | Time of the value in the result |
| Change delivery slot | Reversible | Only before loading, status is checked again |
| Create return with label | Reversible | One open return per order line |
| Refund up to 20 euros | Irreversible | Limit per payment, totals per day and hour |



<a href="#fig-8-6">Figure 8.6</a> shows the seven tools split between two servers behind one gateway, and that any refund above 20 euros goes to an employee.



<a id="fig-8-6"></a>

![Seven tools, two servers and one place for control](../../assets/diagrams/rendered/ch08-retailer-connection.png)

*Figure 8.6: Seven tools, two servers and one place for control*



**Costs and measures.** Construction took nine weeks for four people. In the first two months, the assistant created 38,000 returns. The right tool was chosen in 97% of cases. The average time until a label was sent fell from eleven hours to two minutes. The two servers are now used by three further applications.

**Failure scenario.** On 28 December, the order system became slow. Creating a return took between six and eleven seconds instead of one. The gateway waited for eight seconds and then returned an error: “Request failed: timeout.” The assistant did what its instruction demanded. It apologized and tried again. Often, the second attempt also took longer than eight seconds. After the third, it handed over to an employee, who created the return by hand.

In the order system, all these attempts had arrived and been processed. For 1,140 order lines, there were two to four returns, each with its own label. Customers received several e-mails with different labels, and many asked which one was valid. The return centre expected 2,900 parcels that would never arrive. In 212 cases, the automatic credit for the postage was paid several times. The amounts were small, 1,050 euros in total. The 3,400 additional contacts in the busiest week of the year were not.

The rule “one per order line” had been agreed. It stood in the description of the tool: “Do not create a second return for the same order line.” The model had read this and complied, since as far as it knew, no return existed. The review found three errors in three places. The gateway had called an unknown result a failure. The assistant repeated without asking about the status first. The order system had no protection, because employees had never pressed the button twice within ten seconds.

The repair took six days. Each intention now carries an identifier formed from the case, the action and the order line. The order system itself refuses a second open return for the same line, whoever asks, and returns the existing one with its number. A timeout is reported as “result unknown, check the status”. Tests before each release include slowness and not only failure. The architect added a line to the guidelines for tools that has often been quoted since: “A rule that must never be broken must not be written only for a reader.”

> [!NOTE]
>
> ### Review Checklist — Integration and Tool Architecture
>
> - □ Tools follow the tasks of the assistant, not the existing interface.
> - □ Names, parameters and error messages were tested with a model.
> - □ Values that the application knows are not parameters of the model.
> - □ Every tool has an owner, a class of effect and an entry in the register.
> - □ The identity of the person reaches the system of record.
> - □ Limits apply per case and to the total of all cases.
> - □ Third-party servers are examined, fixed to a version and approved.
> - □ Every writing operation recognizes a repetition.
> - □ A timeout is treated as an unknown result.
> - □ Failure and slowness of each tool have been tested.
> - □ Agents that operate a screen have an isolated environment, an account of their own and an end date.
> - □ Programs that call tools pass the same gateway, rights and limits as single calls.
> - □ Functions for agents of others begin with reading, and a change needs login and confirmation.

*Developed as a case:* [A limit is not a format](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/returns-agent/index.html).

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- The model proposes a call, and the application decides whether to execute it.
- A few task-oriented tools are better than a complete interface.
- Descriptions and error messages are instructions to the model.
- The <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> unifies connections, and it does not replace rights or checks.
- Identity, limits and logs belong in a common gateway, business rules in the system.
- Without data, a model answers anyway, unless its absence is made explicit.
- Repetition cannot be prevented, but it can be made harmless.
- An agent that operates a screen is the last choice, in an isolated environment and with an end date.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  At which point of a tool call can the enterprise exercise control (<a href="#sec-tools-interfaces">Section 8.1</a>)?
2.  What changed for servers with the stateless version of the protocol (<a href="#sec-mcp">Section 8.2</a>)?
3.  Why is a limit per case not sufficient (<a href="#sec-gateways-registries">Section 8.3</a>)?
4.  Which four steps make a writing action safe (<a href="#sec-systems-of-record">Section 8.4</a>)?
5.  Which three errors together produced the duplicate returns (<a href="#sec-connecting-order-stock">Section 8.6</a>)?

<a id="sec_8_8"></a>

## 8.8 Further Reading

<!-- library:further-reading ch08 -->

- Hohpe, G. and Woolf, B. *Enterprise Integration Patterns*. Addison-Wesley, 2003.
- Agentic AI Foundation. *Model Context Protocol Specification*, version 2026-07-28.
- Anthropic. “Writing Effective Tools for Agents — with Agents”. 2025.
- Anthropic. “Introducing Advanced Tool Use on the Claude Developer Platform”. 2025.
- Schick, T. et al. “Toolformer: Language Models Can Teach Themselves to Use Tools”. *Advances in Neural Information Processing Systems 36*, 2023.
- Newman, S. *Building Microservices*, 2nd ed. O’Reilly Media, 2021.
- Nygard, M. T. *Release It! Design and Deploy Production-Ready Software*. Pragmatic Bookshelf, 2nd edition, 2018.
- W3C. *Trace Context*. W3C Recommendation, 2021.
- Anthropic. “Computer use tool”. Claude documentation, consulted December 2026.
- Kuntz, T. et al. “OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents”. arXiv 2506.14866, 2025.
- Anthropic. “Programmatic tool calling”. Claude Platform documentation, 2026.
- Jones, A. and Kelly, C. “Code Execution with MCP: Building More Efficient Agents”. Anthropic Engineering, 4 November 2025.
- Web Machine Learning Community Group. *WebMCP*. Draft Community Group Report, December 2026.

<!-- /library -->

---

← [7. Context Architecture](ch07-context-architecture.md) · [Contents](../../README.md) · [9. Predictive ML Solutions](ch09-predictive-ml-solutions.md) →
