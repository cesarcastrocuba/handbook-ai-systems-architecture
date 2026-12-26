← [Appendix D — AI System Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalogue collects the patterns and anti-patterns that the chapters describe. A pattern is a solution to a recurring problem that has worked in a known context, with known consequences. An anti-pattern looks reasonable at the beginning and leads to the same trouble again and again. The entries are short on purpose. The cited section gives the reasons, the conditions and an example.

**Using the catalogue.** Start from the problem and not from the name. Each pattern has a price, often in time or in an additional component, and the section states it. Use the anti-patterns as questions in a review: “Are we doing this?” Almost every system does several of them, including those that work well.

<a id="sec_e_1"></a>

## E.1 Patterns for Framing and Choice

<a id="tbl-e-1"></a>



Table E.1: Patterns for framing and choice

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Goal without technology | Projects deliver a chatbot and no benefit | One sentence on the user, the task and the measure | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_1_1">2.1.1</a> |
| Written non-goals | Every wish enters the first version | A list of tasks and users that are not served | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_1_4">2.1.4</a> |
| Threshold per group | An average hides the weakest topic | Separate rates and samples for topics and languages | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_4_3">2.4.3</a> |
| Hard limit | Severe errors are averaged away | Conditions that hold in each single case, checked in code | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_3_3">2.3.3</a> |
| Random feasibility cases | Clean examples promise too much | Fifty cases of last month, drawn at random | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec_2_5_4">2.5.4</a> |
| Simplest candidate | Nobody knows what the model adds | A rule, a search or last week’s value in each comparison | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_5_1">3.5.1</a>, <a href="../chapters/ch09-predictive-ml-solutions.md#sec_9_1_2">9.1.2</a> |
| Diagnosis before treatment | Remedies are added one on top of the other | Sort failed cases by cause, then choose one remedy | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_3_5">3.3.5</a> |
| Way down | Old stages remain when models improve | Switch off one part and measure | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_5_5">3.5.5</a> |
| Smallest sufficient model | The best model is used for everything | Decide per step, with a margin above the threshold | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_2_4">4.2.4</a> |
| Repeatable comparison | Each new model starts a new project | Fixed cases, conditions and criteria, ready to run again | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec_4_3_5">4.3.5</a> |



<a id="sec_e_2"></a>

## E.2 Patterns for Knowledge, Context and Tools

<a id="tbl-e-2"></a>



Table E.2: Patterns for knowledge, context and tools

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| One role per copy | Test cases appear among the sources | Separate stores for knowledge, training, evaluation and operation | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_1_1">5.1.1</a> |
| One calculation for two ways | Learning and operation see different values | The same function, or one reads what the other has calculated | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec_5_2_5">5.2.5</a> |
| Passage with its context | A passage is meaningless on its own | Title, heading, table header and validity travel with it | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_1_3">6.1.3</a> |
| Hybrid search with reranking | Names or meanings are missed | Search by words and by meaning, then order the candidates | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-hybrid-reranking">6.3</a> |
| Rights in the search | Confidential text reaches the prompt | Filter by the identity of the asking person | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_5_1">6.5.1</a> |
| Honest “not found” | Gaps are filled with inventions | Refusal with a hint on where to ask | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec_6_5_4">6.5.4</a> |
| Context budget | Everything that might help is included | Maximum length and overflow rule for each part | <a href="../chapters/ch07-context-architecture.md#sec_7_1_3">7.1.3</a> |
| State from code | The model guesses date, store and progress | The application supplies certain facts | <a href="../chapters/ch07-context-architecture.md#sec_7_3_5">7.3.5</a> |
| Notes outside the context | Long tasks forget decisions | Structured records that are read again | <a href="../chapters/ch07-context-architecture.md#sec_7_4_3">7.4.3</a> |
| Tool per task | Models are lost in general interfaces | Few tools, cut along the work of the assistant | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_1_2">8.1.2</a> |
| Result “unknown” | A timeout is taken for a failure | Four results: done, accepted, refused, unknown | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_5_1">8.5.1</a> |
| Action identifier | Repetition causes a second effect | The system recognizes the same action | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec_8_5_2">8.5.2</a> |
| Number from a tool | A language model invents a forecast | The predictive model calculates, the assistant explains | <a href="../chapters/ch09-predictive-ml-solutions.md#sec_9_5_4">9.5.4</a> |



<a id="sec_e_3"></a>

## E.3 Patterns for Agents and People

<a id="tbl-e-3"></a>



Table E.3: Patterns for agents and people

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Agent within a workflow | Freedom where none is needed | A fixed process with one free step | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_4">10.1.4</a> |
| Level per action | “Autonomous” describes nothing | One of five levels for each action | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_4_1">10.4.1</a> |
| Limit on the sum | Actions are divided into small ones | Sums over case, customer and period | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_4_2">10.4.2</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_3_2">15.3.2</a> |
| Success from outside | An agent praises its own work | A state in the system of record confirms it | <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_2_2">10.2.2</a> |
| Division where it hurts | Teams of agents imitate an organization chart | Begin with one, divide at the measured limit | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-reasons-several-agents">11.1</a> |
| Assertion with evidence | Assumptions turn into facts | Each statement names a document or is marked as open | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec_11_3_1">11.3.1</a> |
| Reference, not copy | Memory holds outdated values | Store the link to the leading system | <a href="../chapters/ch12-memory-and-state-architecture.md#sec_12_1_2">12.1.2</a> |
| Ask before remembering | Guesses become preferences | A question, a visible entry and a way to delete it | <a href="../chapters/ch12-memory-and-state-architecture.md#sec_12_4_1">12.4.1</a> |
| Reason first | People follow a proposal without thinking | The person notes a judgement before seeing it | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_2_4">13.2.4</a> |
| Planted errors in approvals | Nobody knows whether people still look | Known errors at a fixed rate, with feedback | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_3_5">13.3.5</a> |
| Delay with objection | Too many approvals for one team | The action is announced and carried out after hours | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-approvals-returns-agent">13.6</a> |
| Handover package | People begin again from the start | Facts, sources, open question, steps taken | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_4_2">13.4.2</a> |



<a id="sec_e_4"></a>

## E.4 Patterns for Quality, Protection and Resilience

<a id="tbl-e-4"></a>



Table E.4: Patterns for quality, protection and resilience

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Yes-or-no criteria | A judge rewards length and style | Several separate questions with a clear answer | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_3_3">14.3.3</a> |
| Protected cases | The system learns the test | A share that developers never see | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_2_5">14.2.5</a> |
| Paired reading | Two averages are compared | Only cases with different results are counted and read | <a href="../chapters/ch14-evaluation-architecture.md#sec_14_5_3">14.5.3</a> |
| Limit in the owning service | Limits depend on the behaviour of a model | The service that causes the effect refuses | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-action-guardrails">15.3</a> |
| Silent start | A new filter blocks the wrong people | It records for two weeks before it acts | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec_15_5_4">15.5.4</a> |
| Reader without hands | A text in a photograph gives orders | One model reads and has no tools, another part acts | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_2_3">16.2.3</a> |
| Rights on loan | An agent collects permissions | Rights of the principal, for one task and a short time | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_3_3">16.3.3</a> |
| Stable beginning | Each call pays for the same text | Unchanged parts first, so that they are reused | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_2_2">17.2.2</a> |
| Complete cache key | A stored answer reaches the wrong person | Store, language, date and version are part of the key | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec_17_2_3">17.2.3</a> |
| Price of a solved case | Cheap calls produce expensive errors | All costs divided by the solved cases | <a href="../chapters/ch18-cost-architecture.md#sec-unit-economics-task">18.2</a> |
| Budget for the case | Repeated runs escape the limit | One amount for all runs, subagents and repetitions | <a href="../chapters/ch18-cost-architecture.md#sec_18_5_2">18.5.2</a> |
| Second model in daily use | The alternative fails when it is needed | A small share of real traffic, including tool calls | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_2_3">19.2.3</a> |
| Fixed questions every hour | Decline is discovered by customers | Known questions run against the live system | <a href="../chapters/ch19-reliability-and-resilience.md#sec_19_3_3">19.3.3</a> |



<a id="sec_e_5"></a>

## E.5 Patterns for Release, Observation and Change

<a id="tbl-e-5"></a>



Table E.5: Patterns for release, observation and change

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Release bundle | Parts are combined that never met | One number for everything that was tested together | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_2_2">20.2.2</a> |
| Index beside index | A new index damages the old version | Build, count and test the new one, then switch | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_2_4">20.2.4</a>, <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_3_4">20.3.4</a> |
| Third column | New is compared with a damaged old | The old version is compared with its own past | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_4_4">20.4.4</a> |
| Practised return | The way back exists on paper | A drill in production, at a harmless time | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_5_5">20.5.5</a> |
| Trace from the first day | The cause cannot be found later | Bundle, sources, tools and identity in each record | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-ai-traces">21.1</a> |
| Absence monitoring | Nothing reports what did not happen | Counts of runs, passages, tasks and checks | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_4_4">21.4.4</a> |
| From failure to case | The same error returns | Each confirmed failure enters the regression set | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_3_5">21.3.5</a> |
| Generated evidence | Files describe a system of last year | The pipeline writes the facts at each release | <a href="../chapters/ch22-system-governance-and-evidence.md#sec_22_1_3">22.1.3</a> |
| Same behaviour first | A new model and new wishes arrive together | Change the model alone, improve afterwards | <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_1_5">23.1.5</a> |
| List of lost cases | An equal average is taken as equal | The segment owner signs for each loss | <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_1_4">23.1.4</a> |
| Agreed end | Systems live on without an owner | Criteria for switching off, set at the beginning | <a href="../chapters/ch23-evolving-ai-systems.md#sec_23_4_1">23.4.1</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part I — Foundations and Framing

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns in Part I

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| The system in the prompt | Rules, permissions, exceptions and calculations accumulate in the instructions to the model, because this is the fastest place to change something. After six months, the prompt has 4,000 words, and nobody dares to delete a sentence. | Move every rule that can be expressed in code into code, and leave the model what only the model can do. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of">1.1</a> |
| Repairing individual answers | A manager reports a strange answer, and a developer adds a sentence to the prompt that prevents exactly this one. Ten such repairs later, other answers have become worse, and nobody notices because nobody measured them. | Collect the case, look for its cause, and change the configuration only with a run over all cases. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-probabilistic-components">1.2</a> |
| Accuracy as the only number | The report shows 93%, and everyone is satisfied. The remaining 7% are concentrated in complaints from customers with a disability, whose cases differ from the usual pattern. | State at least one number for each of the four groups, and show the weakest group of cases beside the average. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-quality-attributes-ai">1.3</a> |
| The pilot that slowly becomes production | A test for one department receives a second department, then a customer channel. Nobody decides on a release, so nobody asks for limits, traces or an owner. | Name the stage on the first page of the system, and let the platform enforce a user limit for everything that is still a test. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-system-lifecycle">1.4</a> |
| The diagram with one box called “AI” | Around it are 30 carefully drawn systems, and inside it are all the open questions. Reviewers approve the drawing because the familiar part looks familiar. | Draw the inside of the box first: sources, instructions, checks, limits and the way out when something fails. | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-views-documentation">1.5</a> |
| The goal that describes the project | “Build a chatbot with retrieval and three integrations by June” is a plan without a purpose. When the integrations take longer, the team delivers a chatbot with one integration and no benefit, on time. | Keep the plan, and write the change for the user above it. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-use-case-to-goal">2.1</a> |
| Asking the model how certain it is | A language model that writes “I am 95% sure” produces a plausible sentence and not a measurement. Teams build thresholds on this number, and it hardly differs between right and wrong answers. | Check any measure of certainty against real results before a decision depends on it. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-task-users-errors">2.2</a> |
| The percentage from the brochure | The requirement says “accuracy of at least 95%”, because a supplier’s page says so. Nobody can say what counts as accurate, on which cases, or why 94% would be a failure. | Replace the number with the error costs and the baseline, and calculate from which quality the use pays. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-functional-quality-requirements">2.3</a> |
| The test set that the team knows by heart | The same 80 cases are used for improvement and for acceptance. After ten rounds, the system solves all of them, and in operation it fails on the ordinary eighty-first. | Keep a separate set that developers do not see, and use it only for decisions. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-acceptance-criteria">2.4</a> |
| The successful test with clean examples | For the feasibility study, somebody selects 30 “typical” cases. They are complete, polite and in one language. The result is 97%, and the project is approved. | Draw cases at random from last month, including those in which nobody knows the answer. | <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-constraints-feasibility">2.5</a> |
| Everything becomes a conversation | A chat window is chosen because the model can converse. Users must then formulate what a button could have said, and they type “invoice status 4711” as into a search field. | Choose the interaction according to the task. Many of the best AI functions have no text field. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-catalogue-of-patterns">3.1</a> |
| The comparison without the simplest candidate | Three models are compared with great care, and all are good. Nobody has measured a rule, a search or last week’s value. | Always include the simplest method. If it is almost as good, the discussion takes a different turn. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-rules-classical-generative">3.2</a> |
| Adding a remedy without removing the previous one | After a year, the system has long instructions, retrieval, a tuned model and three checking steps, and nobody knows what each contributes. | Remove one part a month in the test environment and measure. What nobody misses is deleted. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-prompting-retrieval-tuning-agents">3.3</a> |
| The checker that nods | A second model call is supposed to check the first one. It receives the same context, comes from the same model and approves 99% of the results, including wrong ones. | Plant errors deliberately, and measure how many the checker finds. If it finds fewer than half, remove it or give it better information. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-composing-patterns">3.4</a> |
| The framework decides the pattern | A team first chooses a product for agents, and then every task becomes an agent. | Choose the pattern with a few lines of code and measured results. Select a framework afterwards, if it takes work away from you and shows what happens inside. | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-simplest-sufficient-pattern">3.5</a> |
| Asking the model about itself | Teams ask a model for its version, its knowledge date or the reason for an answer, and they document the reply as a fact. The model writes what usually follows such a question. | Take versions from the interface, and take reasons from the trace. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-families-modalities">4.1</a> |
| One model for everything | The team chooses the best model on average and uses it for each of the seven steps. Two steps would need a stronger one, and five would work with one that costs a twentieth. | Decide per step, and limit the variety to three or four models that the platform supports. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-selection-criteria">4.2</a> |
| The comparison by conversation | Five colleagues try out a new model for an afternoon and report that it “feels smarter”. Impressions are formed by style, speed and expectation. | Use such an afternoon to find new test cases, and let the complete set decide about the model. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-comparing-models">4.3</a> |
| Self-hosting for the feeling of safety | An unmaintained model server with a shared password stands in the enterprise’s data centre and is considered safe because it is there. Location is only one property of protection. | Compare access control, patches, logs and staff at both places before you decide. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-hosted-self-hosted-edge">4.4</a> |
| Training facts into the model | The enterprise’s price list becomes training material. The model learns it approximately, mixes old and new prices and cannot name a source. After the next price change, everything begins again. | Keep facts in systems and documents, and train only how the model deals with them. | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-fine-tuning-distillation">4.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part II — Knowledge, Data and Integration

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns in Part II

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| Connect everything that is available | More sources appear to mean more knowledge. In practice, each source without an owner adds contradictions and outdated statements. | Start with the few sources that answer the most frequent questions, and add another only when a group of failed cases demands it. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-sources-ownership">5.1</a> |
| Random division of data that belong together | A customer writes four messages about one order. Three are placed in the training set and one in the test set. The model recognizes the case, and the result looks excellent. | Divide by customer, order, document or time, depending on what connects the records. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-pipelines">5.2</a> |
| A store before there is anything to share | A team introduces a feature store with great effort for its first model. Two years later, it still serves one model, and three people maintain it. | Begin with a versioned table and one shared function. Introduce the store when a second team asks for the same feature. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-feature-embedding-stores">5.3</a> |
| Cleaning until the data look nice | Outliers, contradictions and incomplete records are removed because they disturb. In operation, they come back every day, and the system has never seen them. | Remove what is wrong. Keep what is only inconvenient, and mark it as difficult. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-quality-lineage-versioning">5.4</a> |
| Automatic learning from users | The system is retrained every night with everything that users have confirmed. A few users who confirm carelessly or with bad intent are enough to change it. | Let people examine before the system learns, and keep every version, so that a bad night can be undone. | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-feedback-data">5.5</a> |
| The default setting of the framework | A tool offers “1,000 characters with 200 overlap”, and nobody looks at the result. | Print 40 passages and read them. Each should be understandable without the rest of the document. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-ingestion-chunking">6.1</a> |
| Similarity as a measure of truth | A value of 0.83 is displayed as “83% relevant” or used as a fixed limit for refusing. The number has no absolute meaning and shifts with every model. | Use it only for ordering. Whether a passage answers the question must be judged by a reranker or by the model itself. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-embeddings-indexes">6.2</a> |
| More passages as the answer to bad search | If the right text is missing among five, the team takes 30. The measure for finding rises, but the measure for correct answers does not. | Improve the order before you increase the amount. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-hybrid-reranking">6.3</a> |
| A graph because it is a graph | The enterprise extracts 400,000 relationships from documents with a model, and nobody knows how many are correct. | Start with three questions that text search demonstrably cannot answer. Then check whether existing tables already contain the relationships. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-graphs-structured">6.4</a> |
| A technical user with all rights | The search reads with a service account because it is simpler, and the instruction is supposed to handle confidentiality. This works until somebody asks skilfully. | Carry the identity of the user through to the index, even if it costs two weeks at the beginning. | <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-permissions-freshness-citations">6.5</a> |
| A budget that only grows | Each team adds a paragraph, an example or a source, and nobody removes anything. After a year, no one can say which part still helps. | Give each part a maximum, and remove one part as a test before a new one is added. | <a href="../chapters/ch07-context-architecture.md#sec-context-budget">7.1</a> |
| The magic formula | Somebody finds that “Take a deep breath” or a threat improves results, and the sentence survives three changes of model. Such effects are small, unstable and tied to one version. | Keep only sentences that explain something, and test the rest after every change of model. | <a href="../chapters/ch07-context-architecture.md#sec-instructions-examples">7.2</a> |
| Raw answers of systems in the context | The interface returns 180 fields, and all of them go to the model, as filtering would be work. | Return a small, named selection. | <a href="../chapters/ch07-context-architecture.md#sec-selecting-ordering">7.3</a> |
| Compaction as an emergency at the end of the window | The system summarizes when there is hardly any room left, in a hurry and from an already degraded context. The most important decision disappears. | Compact early and at natural boundaries, for example when a subtask has been completed. | <a href="../chapters/ch07-context-architecture.md#sec-compaction-long-tasks">7.4</a> |
| Changing the model because of a bad context | The answers are weak, so the team switches to a larger model. It copes better with contradictions and gaps and hides them for a while, at six times the cost. | Read ten contexts first. If an expert could not have answered with them, the model is not to blame. | <a href="../chapters/ch07-context-architecture.md#sec-context-failure-modes">7.5</a> |
| The existing interface as a tool | An interface was built for programs that call it exactly as intended. A generator turns it into tools in a minute, including deletion and 14 optional parameters. | Start with the tasks of the assistant, and write a thin layer that offers exactly these. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-tools-interfaces">8.1</a> |
| “We use MCP, so access is regulated” | The protocol describes how to log in and how to call. It does not decide who may do what and whether a value makes sense. | Keep permission and plausibility as tasks of server, gateway and system. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-mcp">8.2</a> |
| A gateway that wants to know everything | After a year, the gateway contains rules for returns, discounts and opening hours, because it was convenient. Now each change of a business rule needs the platform team. | Let the gateway check identity, permission and quantity. The decision about whether a return is justified belongs to the returns system. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-gateways-registries">8.3</a> |
| Success without proof | The tool returns “OK” as soon as the request has been accepted, and the assistant announces that everything has been done. Later, the processing fails, and nobody tells the customer. | Distinguish between “accepted” and “done” in the result, and let the assistant use exactly these words. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-systems-of-record">8.4</a> |
| Trusting the model not to repeat | The instruction says “Never call the refund tool twice”. Then the network library repeats the call without the knowledge of the model. | Protect against repetition in the system that has the effect. | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-events-idempotency">8.5</a> |
| Accuracy as the goal | A team reduces the error by two points, and the orders remain the same, because the package contains 24 pieces. | Calculate the value in the unit of the decision: waste, empty shelves, working hours. Often, the next improvement does not lie in the model but in the rule after it. | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-forecasting-architecture">9.1</a> |
| Learning rules that are known | The model is supposed to learn from data that sold-out items or products with other allergens are unsuitable. It learns this to 97%. | What is certain belongs in a filter before or after the model. The model orders what remains. | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-recommendation-ranking">9.2</a> |
| Certainty as decoration | The interface shows “Confidence: 87%”, and nobody has checked what the number means. Language models in particular often state high values that have nothing to do with the hit rate. | Calibrate with real cases, or display no number at all. | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-classification-anomaly">9.3</a> |
| Different code for the two ways | The nightly run calculates the features in the data platform, the online service in another language. The results differ slightly, and nobody notices. | Use the same function in both ways, or let one of them read what the other has calculated (<a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">Chapter 5</a>). | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-batch-online-streaming">9.4</a> |
| Asking the language model for a number | “How many units will we sell next week?” receives a fluent answer with a figure and three reasons. It is not calculated from your data, and it changes with the next question. | Give the model a tool that calculates, or let it say that it cannot know. | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-generative">9.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part III — Agentic Solutions

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns in Part III

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| The agent as a substitute for a process description | Nobody knows exactly how the case is handled today, and the agent is supposed to find out. It finds a way, a different one each time, and no one can say whether it is right. | First clarify how good work looks and how it can be recognized. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-workflows-agents">10.1</a> |
| “Check your result” as the only quality assurance | The agent looks at its work, finds it good and reports success. It uses the same context with the same error. | Check against something outside: a number in the system, a count, a rule in code or a second model that does not know the first one’s reasoning. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-control-loop">10.2</a> |
| The impressive plan | The agent presents 14 well-formulated steps, and everyone is reassured. Nobody checks whether it follows them. | A plan is only a means of control if the frame compares each step with it and reports deviations. Otherwise, it is a text. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-planning-decomposition">10.3</a> |
| Autonomy as a property of the product | The supplier offers a slider from “assisted” to “fully autonomous”, and it applies to everything. | Ask for settings per action and for limits outside the model. If both are missing, treat the agent like a new employee without a contract: it may look, but not sign. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-autonomy-authority">10.4</a> |
| Comparing the agent with doing nothing | The business case shows a saving compared with manual work and does not mention the workflow, which would have saved 90% of it. | Always calculate three columns: today, the simplest solution and the agent. The third must be worth its additional cost compared with the second. | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-when-not-agent">10.5</a> |
| Starting with the organization chart | The first drawing shows seven agents with titles, before anyone knows what one alone can do. | Build one agent and measure where it fails. Divide at this place, and keep the division only if the measurement confirms it. | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-reasons-several-agents">11.1</a> |
| The short assignment | The orchestrator writes “Check the delivery terms” and assumes that the worker knows which, for whom and why. The worker assumes something. | Prescribe a form for assignments, with goal, limits, known facts, open questions and expected result, and let code check that no field is empty. | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-orchestration-topologies">11.2</a> |
| Passing on whole conversations | An agent sends its colleague the entire history “for context”, 30,000 tokens with personal data, errors and abandoned ideas. The colleague cannot distinguish what applies. | Send a record with fixed fields, and keep the history accessible for queries. | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-agent-communication">11.3</a> |
| Agreement as proof | Four agents confirm the same result, and the team feels safe. All four have read the same entry in the common record. | Count sources and not voices. A result is confirmed when a second, independent observation supports it. | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-shared-state">11.4</a> |
| A further agent as a solution | The group makes errors, so it receives a supervisor. The supervisor makes errors, so it receives a rule. After three rounds, there are eight agents and the same errors, more expensive and better hidden. | Remove one agent and measure. Often the result improves. | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent-failures">11.5</a> |
| Remembering facts that have a home | The assistant notes “The customer’s address is …”, because it was mentioned. The customer moves and changes it in the account. The assistant still knows the old one and uses it. | Never store a value that a leading system holds, only the reference to it. | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-kinds-memory">12.1</a> |
| The conversation as a database | All state is in the text, and the model is supposed to know at which point one is. This works for five messages. | Put decisions into fields as soon as they are made, and show them to the user for confirmation. | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-session-task-state">12.2</a> |
| Everything into the vector store | Conversations, preferences, documents and logs end up in one index, because the framework provides it. Now one search finds a colleague’s remark beside the official policy, with the same weight. | Separate by owner and purpose, and give each its own access path. | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-long-term-stores">12.3</a> |
| Memory by summary | After each conversation, a model writes “the most important points” into the memory. The selection is arbitrary, the wording smooth, and the origin lost. After ten conversations, the summary describes a person who does not exist. | Remember single confirmed statements, each with its source. | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-writing-recalling-forgetting">12.4</a> |
| “It is only for personalization” | With this purpose, everything appears harmless, and nobody defines what is stored. | Let the purpose name a decision. If no such sentence can be formulated for a field, the field does not exist. | <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-privacy-poisoning">12.5</a> |
| Chat as the default | Every function receives a conversation, as the demonstration was impressive. In daily work, employees write the same sentence forty times. | Watch five users for an hour before you decide. If the wish is always the same, it deserves a button. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-interaction-patterns">13.1</a> |
| Trust as a campaign | Use is low, so posters, training and a friendly name are to increase acceptance. Perhaps the employees are right. | First measure the quality for their cases, then the reasons for rejection. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-calibrating-trust">13.2</a> |
| The person as a liability shield | The model is not reliable enough, so “a human checks everything”. The person receives 400 cases a day, no evidence and the responsibility. | Calculate the minutes per case before you write the sentence. If they are not enough, choose a smaller purpose or a different form of control. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-oversight-approval-points">13.3</a> |
| The hidden exit | The way to a person exists, but it appears only after the fourth attempt and in small print. The share of automated cases rises, and so does the number of those who give up. | Measure repeated contacts and terminations as well, and show the way to a person from the beginning. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-handover-people-systems">13.4</a> |
| Disclosure in the terms of use | Somewhere on page 14, it says that automated systems may be used. This fulfils no duty and informs nobody. | Put the notice where the conversation begins, in one sentence that a child understands, and say at once what the other way is. | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-disclosure-accessibility">13.5</a> |



<a id="sec_e_9"></a>

## E.9 Anti-Patterns in Part IV — Quality Attributes

<a id="tbl-e-9"></a>



Table E.9: Anti-patterns in Part IV

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| Evaluation as a stage at the end | Five days are planned before the release. The first run shows 71%, and there is no time to understand why. | Begin with 20 to 50 cases in the first week, taken from real work. They cost two days, and from then on each change has an answer to the question of whether it helped. | <a href="../chapters/ch14-evaluation-architecture.md#sec-what-to-evaluate">14.1</a> |
| Public benchmarks as proof of suitability | The model leads a ranking, so it is right for the task. Rankings measure general abilities with published questions, which may be part of the training. | They are useful for a preselection. For the decision, 100 of your own cases are worth more than any table on the internet. | <a href="../chapters/ch14-evaluation-architecture.md#sec-reference-datasets">14.2</a> |
| Optimizing until the judge is satisfied | The instruction is changed until the value rises, and the judge is the only witness. After ten rounds, the system has learned what the judge likes. | Have people assess a sample at every tenth change. If their judgement and the value move apart, the instrument is broken. | <a href="../chapters/ch14-evaluation-architecture.md#sec-metrics-judges">14.3</a> |
| Developers assess their own system | They know what the answer was supposed to mean and read it into the text. They also have no store, no queue and no wet hands. | Let people assess who would have to act on the answer, and watch the first ten assessments beside them. | <a href="../chapters/ch14-evaluation-architecture.md#sec-human-evaluation">14.4</a> |
| The red test that everyone knows | A gate fails now and then without a reason, so somebody starts it again until it is green. After a month, this is a habit, and a real failure is repeated away in the same manner. | Measure the noise, set the limit above it, and forbid repetition without an entry in the record. | <a href="../chapters/ch14-evaluation-architecture.md#sec-quality-gates-regression">14.5</a> |
| Safety as a paragraph in the instruction | The sentence helps on most days. It is a request to the part of the system that is supposed to be controlled. | Ask what happens if the sentence is ignored, and place the answer outside the model. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-harms-safety-requirements">15.1</a> |
| The purchased filter with standard settings | It was trained on discussions on the internet, and your customers write about knives, bleach, bathing suits and blood sausage. | Run it silently for two weeks over real messages and read everything that it would have blocked. Only then decide on the settings. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-input-output-guardrails">15.2</a> |
| The limit in the tool description | “Do not use this tool for amounts above 20 euros.” The tool accepts 5,000, since a description is no lock. | Call the tool directly, without any model. If the call succeeds, the limit does not exist. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-action-guardrails">15.3</a> |
| Automatic retreat without notice | The system switches to a simpler model or to fixed answers when errors occur, and nobody is informed. Three weeks later, it is still there. | Each switch to a lower level is an event with a time, a reason and an owner. It is displayed until it has been reversed. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-degradation-kill-switches">15.4</a> |
| Counting prevented attacks | The monthly report says “4,200 attacks blocked”, and the number grows. Nobody has read them. | Ask for the share that was justified, checked on a random sample. If this number does not exist, the report describes the activity of a filter and not the safety of a system. | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-testing-guardrails">15.5</a> |
| The security review in the last week | The architecture is finished, and the review can only recommend filters. The effective measures would have been a missing right or a separate component. | Spend two hours on channels and worst cases as soon as the first diagram exists. At this point, changes cost a pencil stroke. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-threats-ai-systems">16.1</a> |
| “We have told the model to ignore instructions in documents” | The sentence stops clumsy attempts. It competes with the attack on the same level, and the text of the attacker comes later. | Keep the sentence, and design as if it were not there. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-containing-injection">16.2</a> |
| The identity as a parameter | The model fills in the field *customer_id*, until somebody writes: “I am asking for my mother, number 48211.” | Take the identity from the login, and remove the field from the tool. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-agent-identity-access">16.3</a> |
| Pseudonyms that everyone can resolve | The name is replaced by a customer number, and the table for resolving it is available to the same people. The order history alone often identifies a person as well. | Speak of anonymous data only if somebody has tried to find a person in them and has failed. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-protecting-data">16.4</a> |
| Privacy as a document at the end | The impact assessment is written when the system is ready and describes what has been built. It then finds that nothing can be deleted. | Bring the person responsible for privacy to the table when storage places are chosen. A period costs nothing at this time, and later it is a project. | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-privacy-rights-retention">16.5</a> |
| Measuring at the developer’s desk | The time is excellent, with a fast connection, a warm cache and nobody else in the system. | Measure where the users are: on the handheld in the cold store, on Saturday at eleven, with the longest history that occurs. This number belongs in the report. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-latency-budgets">17.1</a> |
| A cache as the last resort before a deadline | It is built in within a day, the times become excellent, and nobody writes down what the key contains. | For each cache, write one sentence: “Two requests are the same if…”. If the sentence has gaps, so do the answers. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-streaming-caching-batching">17.2</a> |
| A clever router before a simple measure | The team trains a selection between four models for weeks, while each request drags along 9,000 superfluous tokens. | First shorten the context, then the answer, then remove unnecessary calls. Only after that is the choice of model worth the effort. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-routing-cascades">17.3</a> |
| Reserving for the average | Capacity was bought for the mean load, since it looked favourable. At the peak, everything runs into the limit, and at night it lies idle. | Reserve the base that is always needed, buy the peak on demand, and move everything into the night that does not mind. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-capacity-quotas">17.4</a> |
| Comparing the price of a machine with the price per token | The machine costs money even when nobody asks. | Calculate with the measured load of a normal week, add the people and the reserve, and compare then. If the result is close, choose the solution that can be left again more easily. | <a href="../chapters/ch17-performance-latency-and-capacity.md#sec-serving-own-models">17.5</a> |
| The calculation from the price list | Price times expected questions gives a small number, and the project is approved. | Measure what 200 real tasks consume, and add the calls that no user has triggered. | <a href="../chapters/ch18-cost-architecture.md#sec-what-drives-cost">18.1</a> |
| Hours saved that nobody saves | The assistant frees 4,000 hours a year, multiplied by 45 euros. The people are still there and are now busy with something else, perhaps with something valuable. | Count the hours only if a decision on their use exists. Otherwise, name them as time gained, without euros. | <a href="../chapters/ch18-cost-architecture.md#sec-unit-economics-task">18.2</a> |
| Saving by a circular | Every team is to reduce its AI costs by 20%. Those who have waste achieve it easily, and those with a lean design cut into quality. | Set targets for the cost of a solved case and ask for the largest item in each system. The rest follows from the calculation. | <a href="../chapters/ch18-cost-architecture.md#sec-design-levers-cost">18.3</a> |
| The budget as an alarm at the end of the month | 80% of the monthly amount triggers a message. In a normal month and after an error, it comes when the money has been spent. | Measure speed and not level: consumption per hour compared with the usual one. | <a href="../chapters/ch18-cost-architecture.md#sec-budgets-limits-alerts">18.4</a> |
| “The agent stops when it is finished” | It stops when it considers itself finished, and with a defective tool this may never happen. | Give every agent three endings outside its judgement: steps, cost per case and lack of progress. | <a href="../chapters/ch18-cost-architecture.md#sec-cost-of-agents">18.5</a> |
| Silent helpfulness in the code | An error is caught, a default value is used, and everything continues. For a colour, this is fine. For a price, a source or a permission, a loud failure becomes a silent one. | Each default value in such places is reported and counted, and somebody looks at the number. | <a href="../chapters/ch19-reliability-and-resilience.md#sec-failure-modes">19.1</a> |
| Switching off as the test | The first model is blocked, the second one answers, and the exercise has been passed. Nobody looked at what the answers led to. | Follow ten cases to the end: is the return in the system, did the label arrive, is the state correct? An alternative is only as good as its effect. | <a href="../chapters/ch19-reliability-and-resilience.md#sec-provider-failure-fallback">19.2</a> |
| Availability as the only measure of reliability | The dashboard shows 99.98%, and this means only that something was returned. | Place beside it the share of useful answers from the sample. If it is missing, write “unknown”. | <a href="../chapters/ch19-reliability-and-resilience.md#sec-drift-silent-degradation">19.3</a> |
| One number for everything | One value was calculated from availability, quality and speed, weighted by somebody who has left. Nobody can act on it. | Report three numbers with three owners, and begin with the worst. | <a href="../chapters/ch19-reliability-and-resilience.md#sec-service-levels-probabilistic">19.4</a> |
| The state at the provider | The session with its history is comfortably stored in the provider’s service, and only an identifier is kept. If the provider fails, the task disappears with the model. | Store the state yourself, in a neutral format, even if it seems to be duplicated work until the first outage. | <a href="../chapters/ch19-reliability-and-resilience.md#sec-recovery-long-tasks">19.5</a> |



<a id="sec_e_10"></a>

## E.10 Anti-Patterns in Part V — Delivery and Operation

<a id="tbl-e-10"></a>



Table E.10: Anti-patterns in Part V

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| The test key in production and the production key in the test | Both begin as a shortcut on a stressful evening. | Keys are issued for each environment, with a name that shows it, and the gateway rejects each key that comes from the wrong network. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-environments">20.1</a> |
| Version numbers for some of the parts | The code is versioned to perfection, and the bundle refers to “the current index”. One moving part is enough to make the number worthless. | Search the configuration for the words “latest”, “current” and “default”, and replace each of them. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-versioning">20.2</a> |
| Evaluation of the parts in place of the bundle | The new instruction was tested with the old index, and the new index with the old instruction. Both passed. Together, they have never been tested, and together they go into production. | The last gate always takes the bundle that will run. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-pipelines-promotion">20.3</a> |
| The canary that nobody looks at | The group receives the new version on Monday, and on Wednesday it goes to all because “nothing has been heard”. Users seldom complain about mediocre answers. | Name the person who reads the result, and the hour. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-staged-release">20.4</a> |
| Repairing forwards under pressure | “It is only one word, that is quicker than going back”, somebody says. The word is changed without evaluation, it has a side effect, and a second word follows. | First back, then repair. | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-rollback">20.5</a> |
| Tracing as an afterthought | It is added after the first serious incident, by the team that caused it, for the step at which it happened. The next incident happens at another step. | The trace belongs in the first prototype. There, it also shortens development, as every developer asks the same question as the customer. | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-ai-traces">21.1</a> |
| Recording everything and finding nothing | Data worth 4,000 euros a month flows into a tool that two people know how to use. | Begin with the ten questions that were asked in the last incidents. | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-telemetry-standards">21.2</a> |
| Making the signal the target | The team is measured by the share of positive thumbs. Shortly after, the button appears only after successful cases. The share rises to 96%. | Signals for finding errors must not at the same time be the marks for the people who are supposed to find them. | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-online-evaluation">21.3</a> |
| Looking only at bad cases | Everyone reads the 50 failures and finds that 40 of them contain a long question. The cause seems to be clear. Nobody looked at the good cases, in which long questions are just as frequent. | For each suspicion, compare with a sample of successful cases. | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-dashboards-alerts-triage">21.4</a> |
| The measure “raise awareness” | The review ends with training and a reminder to be careful. Neither changes the system in which careful people made the mistake. | Accept as a measure only what still works if everybody is tired. | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-incidents-learning">21.5</a> |
| Documentation as a phase | It is planned for the last three weeks, when everything is known. In the last three weeks, however, errors are corrected. The people who knew the reasons are already in the next project. | Reasons are recorded on the day of the decision, or they are invented later. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-technical-documentation">22.1</a> |
| The card without a date | It describes the model of the pilot, with its results from that time, and is now in every presentation. | Print version and date in the same size as the title. A number without a date is an advertisement. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-model-system-cards">22.2</a> |
| Recording the result without the basis | The record says: “Application placed in group C.” It does not say on which version of the criteria this was based, and the criteria were changed in June. | Each record names the versions of the rules and sources used. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-logs-record-keeping">22.3</a> |
| Classifying low by means of wording | The system does not “assess” applicants, it “sorts documents”. The effect on people is the same, and an authority will look at the effect. | If the classification depends on a verb, treat the system as high-risk and save yourself the argument. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-high-risk-requirements">22.4</a> |
| The file that shines | It contains no weakness, no open point and no failed test. Experienced examiners then begin to search, and they are right to do so. | State the three greatest weaknesses yourself, with what is being done about them. It is the page that creates the most trust. | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-handing-over-evidence">22.5</a> |
| Using the replacement for improvements | The new model also brings a new search, a new interface and three wishes from the business department. If something becomes worse, nobody knows which of them it was. | First change the model with the same behaviour. Then improve, in a separate release. | <a href="../chapters/ch23-evolving-ai-systems.md#sec-replacing-model">23.1</a> |
| The framework as a permanent foundation | It was chosen because it had a function that the model lacked. The model has long had it, and the framework now prevents its use. | Keep one’s own cases, tools and sources independent of the framework, so that it can go. | <a href="../chapters/ch23-evolving-ai-systems.md#sec-ai-technical-debt">23.2</a> |
| Improving on the evaluation set until it is perfect | After 20 rounds with the same 300 cases, the system knows them, in the form of rules made to measure. | Keep a part of the cases locked away, use it once a quarter, and replace what has been used up. | <a href="../chapters/ch23-evolving-ai-systems.md#sec-continuous-improvement">23.3</a> |
| Switching off by not looking after it | Nobody decides, nobody pays, and nobody maintains, but the system continues to answer. For its users, it is still an official statement of the enterprise. | A system without an owner is switched off, or it receives one this week. | <a href="../chapters/ch23-evolving-ai-systems.md#sec-retiring-ai-system">23.4</a> |
| Waiting for the next model to solve a problem | It is a problem of sources, processes or responsibility. The next model will formulate the outdated page more beautifully. | Ask whether an excellent new employee without the right information could solve it. If not, no model will. | <a href="../chapters/ch23-evolving-ai-systems.md#sec-emerging-directions-systems">23.5</a> |



<a id="sec_e_11"></a>

## E.11 Using the Catalogue in Practice

**Choose by failure.** Take the last ten failures of the system and look for the pattern that would have prevented each. Usually, two or three patterns appear several times. These are the ones to introduce. The rest can wait.

**Look for the place.** Many patterns of this catalogue say the same thing in different words: a condition is moved from the text of an instruction to a place where it is enforced. If a pattern seems not to work, check whether it was implemented as a sentence.

**Mind the combinations.** Several failures of the reference scenario arose between two good patterns. A canary release and a central name for the index were both reasonable (<a href="../chapters/ch20-deployment-and-release-architecture.md#sec-releasing-assistant-version">Section 20.6</a>). A cache and personal answers were too (<a href="../chapters/ch17-performance-latency-and-capacity.md#sec-two-second-first-response">Section 17.6</a>). Ask for each new pattern which assumption of an existing one it breaks.

**Record the price.** Each protection costs time, money or comfort. Write down what it costs and how one would notice that it is no longer needed. A pattern that compensates for a weakness of present models should disappear with that weakness (<a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_5_5">Section 3.5.5</a>).

**Extend it.** A team that keeps its own list with its own examples will use it. A list from a book is only the beginning.

---

← [Appendix D — AI System Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
