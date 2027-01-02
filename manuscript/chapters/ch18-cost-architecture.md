← [17. Performance, Latency and Capacity](ch17-performance-latency-and-capacity.md) · [Contents](../../README.md) · [19. Reliability and Resilience](ch19-reliability-and-resilience.md) →

<a id="sec-cost-architecture"></a>

# 18. Cost Architecture

In most software, one more user costs almost nothing. In a system with language models, every sentence costs money. This changes the work of architects, because a design decision now appears on the monthly invoice. A longer context, one more check, an agent that thinks twice: each has a price that is multiplied by all users. The amounts seem small, since they are counted in cents. Yet they grow with success, and in the case of agents they grow with failure as well. This chapter shows what drives cost and how to calculate it for one completed task. It then arranges the levers of design by their effect and describes the limits that stop a runaway process. A section of its own deals with agents, whose cost rises faster than their number of steps. The closing case halves the price of a conversation. Two months later, 500 conversations cost more than all the others together.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The invoice for models rises, and nobody can assign it to a function.
> - A pilot was cheap, and the extension to all users must be calculated.
> - Savings are being sought, and the first idea is a cheaper model.
> - Agents work without supervision, for minutes or hours.
> - Management asks what the AI system brings in compared with what it costs.

> [!TIP]
>
> ### Key Takeaway
>
> Calculate the cost of a successfully completed task, including the work of people. Look at the distribution and not only at the average, because a few cases can cost more than all the rest. Limit cost at every level at which a process can repeat itself.

<a id="sec-what-drives-cost"></a>

## 18.1 What Drives Cost

The price of a model stands on a public list. The cost of a system does not. This section shows where it arises. <a href="#fig-18-1">Figure 18.1</a> shows the chain from the price per token to the cost of a solved case, which adds hidden calls, errors and the work of people.



<a id="fig-18-1"></a>

![From the price list to the cost of a completed task](../../assets/diagrams/rendered/ch18-drivers.png)

*Figure 18.1: From the price list to the cost of a completed task*



<a id="sec_18_1_1"></a>

### 18.1.1 The Whole Picture

**Definition.** The cost of an AI system comprises everything that is consumed so that it can deliver useful results in the long term.

**Purpose.** It prevents the most visible item from being mistaken for the most important.

**What it includes.** The groups in the table. The proportions differ: in a system with little use, the fixed part dominates, and in a large one, consumption does. Human work is often the largest item and stands in a different budget. The *Enterprise AI Governance Handbook* treats the economics of a use as a whole in [Section 4.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch04-ai-value-economics-and-funding.md#sec-total-cost-ai-use-case). [Section 17.4 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch17-investment-portfolio-and-value-management.md#sec-total-cost-ownership) describes total cost in general. This chapter concentrates on the part that is determined by the architecture.

<a id="tbl-18-1"></a>



Table 18.1: Groups of cost of an AI system

| Group | Examples | Grows with |
|:---|:---|:---|
| Consumption | Models, search, tools, storage | Use and design |
| Quality | Evaluation, judges, samples | Changes and risk |
| People | Handover, approval, correction | Errors and unclear cases |
| Operation | Platform, monitoring, on-call service | Number of systems |
| Change | New models, new sources, rebuilding of indexes | Time |



**Why it is needed.** A team spent three months lowering its model invoice from 4,000 to 2,500 euros a month. In the same period, 14 employees corrected the outputs for 60 hours a week. Nobody had put the two side by side. Whoever draws the whole picture first usually changes the order of the work.

<a id="sec_18_1_2"></a>

### 18.1.2 Tokens and Their Prices

**Definition.** Token pricing charges for the amount of text that is read and written, with different prices for different kinds.

**Purpose.** Knowing it makes the effect of design decisions calculable.

**What it includes.** Written tokens cost several times as much as read ones. Tokens that a model produces for its own reflection are usually charged as written ones, although nobody sees them. Read tokens from the prefix cache are much cheaper, while writing to the cache may cost a surcharge. Pictures and sound are converted into tokens. Languages differ: the same sentence can need two or three times as many tokens in one language as in another (<a href="ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">Chapter 4</a>). In addition, there are prices for tools of the provider, such as web search, and fees for reserved capacity.

**Why it is needed.** “Three euros per million tokens” says little until the relation is known. A grounded answer typically reads 5,000 tokens and writes 200. A summary reads 20,000 and writes 500. A single call that generates code may write 10,000. For the first, the context is the lever, and for the last, the length of the output. For agents, reading dominates again (<a href="#sec-cost-of-agents">Section 18.5</a>). Whoever does not know the relation optimizes the wrong side.

<a id="sec_18_1_3"></a>

### 18.1.3 Hidden Consumption

**Definition.** Hidden consumption consists of calls that are not triggered directly by a user request, or that lead to no useful result.

**Purpose.** It explains the difference between the calculation and the invoice.

**What it includes.** Repetitions after errors and timeouts. Rewriting of questions, classification, checks before and after. Answers whose reader has already left. Judges and evaluation runs. Test environments and forgotten experiments. Attempts by developers with the largest model. Agents that run in the background. A simple method finds them: the number of calls divided by the number of completed tasks. A factor of eight is not unusual where two were expected.

**Why it is needed.** The calculation said 1.6 cents per question, and the invoice says 4.9. The search begins with the price, which is correct. Then it turns out that each question causes six calls, that a fifth is repeated, and that the nightly evaluation uses the most expensive model. No single item is wrong. Nobody had added them up.

<a id="sec_18_1_4"></a>

### 18.1.4 The Cost of Errors

**Definition.** Failure cost is the effort caused by a wrong or missing result, for people, customers and systems.

**Purpose.** It connects quality with economics.

**What it includes.** Correction by employees. Handover of the case, including the time for reading into it. A second contact by the customer. Goodwill, returns, lost sales. Rarely, a serious harm with a very large amount. For each kind of error, an estimate in euros, as described in <a href="ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">Chapter 2</a>. Multiplied by the rate, this gives the failure cost per case. It is placed directly beside the consumption. In most systems that support people, it is ten to a hundred times as large.

**Why it is needed.** A wrong result costs 4 euros and occurs in 5% of the cases. Each case then bears 20 cents of failure cost. The model call costs 1.5 cents. A better model at triple the price that lowers the errors to 4% then saves money. This calculation has four lines. Without it, the invoice is optimized, since the invoice arrives every month, and the failures do not send one.

<a id="sec_18_1_5"></a>

### 18.1.5 Falling Prices, Rising Use

**Definition.** Price dynamics describe how unit prices, consumption per task and the number of tasks change over time.

**Purpose.** They protect against conclusions that are only valid today.

**What it includes.** For a given level of ability, prices fall rapidly. In 2025, Epoch AI examined the price of reaching a certain benchmark value. It had fallen by a factor of 9 to 900 a year, depending on the task. The newest models, however, cost as much as their predecessors did. At the same time, consumption per task rises, because models reflect longer and agents take more steps. In calculations, prices are therefore an assumption with a date. A decision that is only right because of today’s price receives a date for review.

**Why it is needed.** “It will soon be cheaper” is true and is a dangerous reason for doing nothing. The price per token falls, and the invoice rises, since more and longer tasks are assigned. Both statements stand in the same report. The falling prices benefit those who can change their model quickly. This is a property of the architecture (<a href="ch23-evolving-ai-systems.md#sec-evolving-ai-systems">Chapter 23</a>).

**Example.** The assistant for contract questions was calculated at 2,100 euros a month and cost 6,400. The team assigned every call to its cause for a week. Questions from users accounted for 34%. The nightly evaluation used 27%, as it ran over all cases each night, even if nothing had changed. A test environment with an old agent caused 19%. It had been checking for new documents every five minutes since the spring. Repetitions after timeouts made up 11%, and the rest was development. The evaluation now runs only after changes, and the old agent was switched off. The invoice fell to 3,900 euros. For the users, nothing changed.

> [!WARNING]
>
> ### Common Pitfall
>
> The calculation from the price list. Price times expected questions gives a small number, and the project is approved. Measure instead what 200 real tasks consume, with everything belonging to them. Then add the calls that no user has triggered. The result is usually two to four times as high.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where the search for savings begins.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Failure cost and human work | People correct or take over cases | Largest amounts; needs measurement in the business |
> | Hidden consumption | Invoice far above the calculation | Quick success without loss of quality |
> | Price per call | High volume, stable design | Visible effect; danger for quality |

<a id="sec-unit-economics-task"></a>

## 18.2 Unit Economics per Task

A total amount says nothing about whether a system is worthwhile. One case does. This section calculates it.

At enterprise level, the *Enterprise AI Governance Handbook* covers the total cost of a use case, including the human share in [Section 4.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch04-ai-value-economics-and-funding.md#sec-total-cost-ai-use-case). <a href="#fig-18-2">Figure 18.2</a> shows that the consumption of all cases and the cost of handovers and wrong answers are divided by the solved cases only.



<a id="fig-18-2"></a>

![The unit is the completed task, and its cost has two sources](../../assets/diagrams/rendered/ch18-unit.png)

*Figure 18.2: The unit is the completed task, and its cost has two sources*



<a id="sec_18_2_1"></a>

### 18.2.1 Choosing the Unit

**Definition.** The cost unit is the result for which the business would pay, stated so that it can be counted.

**Purpose.** It makes cost comparable with benefit and with other solutions.

**What it includes.** Not the call, not the token, not the conversation, but the solved case: order question answered without a person, invoice booked correctly, text published. A definition of success with a check, for example no renewed contact within seven days. Secondary units help the team: cost per call, per conversation, per user. The FinOps Foundation also recommends measuring the cost of a successful result rather than that of a token. The unit remains the same for at least a year, so that trends become visible.

**Why it is needed.** A cost per conversation can be lowered easily: the assistant answers briefly and badly. Customers come back, and each return is a new, cheap conversation. All the numbers improve. With the solved case as the unit, this trick fails. A unit that improves when users are served worse is not a unit but a trap.

<a id="sec_18_2_2"></a>

### 18.2.2 Calculating One Case

**Definition.** The unit calculation adds up all costs of a group of cases, including those that people finish, and divides them by the solved cases.

**Purpose.** It delivers one number that can be explained line by line.

**What it includes.** Consumption per case, measured. Shares of fixed costs, at the real volume. Human work for cases that were not solved. Failure cost for those solved wrongly. The table shows a simple example for two designs. Design B consumes three times as much and is cheaper overall. Per case solved correctly without a person (57 and 66), it costs 1.86 euros and design A 2.56. The calculation is a small table that everyone can check, with a source for every number. It is updated when a measurement deviates by more than 15%.

<a id="tbl-18-2"></a>



Table 18.2: Cost of 100 cases in two designs

| Per 100 cases                |          Design A |          Design B |
|:-----------------------------|------------------:|------------------:|
| Consumption                  |           4 euros |          12 euros |
| Solved without a person      |                60 |                68 |
| Handed over, 3.10 euros each |         124 euros |          99 euros |
| Wrongly solved, 6 euros each | 3 cases, 18 euros | 2 cases, 12 euros |
| Sum                          |         146 euros |         123 euros |



**Why it is needed.** Discussions on cost are often discussions between numbers that measure different things. The platform team knows the invoice, customer service knows the minutes, and finance knows the total. The unit calculation is the only page on which all three appear. It is regularly surprising. The item over which the team has been arguing for weeks is the smallest.

<a id="sec_18_2_3"></a>

### 18.2.3 The Distribution

**Definition.** The cost distribution shows how consumption is spread over the individual cases, and in particular how much the most expensive ones account for.

**Purpose.** It reveals processes that an average conceals.

**What it includes.** Median, average, the value for the most expensive 1%, and their share of the total. A distance between median and average is the first sign. The most expensive cases are read one by one every month: what did they have in common? Typical causes are long histories, large attachments, loops, misuse. Separate evaluation by kind of task. For language models, distributions are always skewed, and for agents extremely so. It is normal that 1% of the cases cause 10% of the cost. 40% is a finding.

**Why it is needed.** An average of 5 cents may mean that all cases cost 5 cents. It may also mean that 99 cost one cent and one costs 4 euros. The two situations need completely different measures. In the first, one works on the design. In the second, one looks for a single error. A dashboard with only the average offers no way of telling them apart.

<a id="sec_18_2_4"></a>

### 18.2.4 Comparing With the Benefit

**Definition.** The benefit comparison places the cost of a case beside the value that its solution has for the enterprise or the customer.

**Purpose.** It answers the question of whether more or less should be spent.

**What it includes.** Avoided work, valued only if it really disappears. Additional sales or avoided losses, measured with a comparison group. The value of one additional point of quality. This number is particularly useful for architects. If a person’s handling costs 3.10 euros, one point more of cases solved is worth 3.1 cents per conversation. The threshold up to which a more expensive design is worthwhile follows directly from this. [Section 18.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_18_2) describes the general method of unit economics.

**Why it is needed.** A conversation costs 7 cents, of which the team wants to save two. A better search would cost 1.5 cents more and solve two points more. The first saves 2 cents, the second brings 6.2 and costs 1.5. Without the value of a point, both appear as opposites: saving and spending. With it, they are two offers with a price.

<a id="sec_18_2_5"></a>

### 18.2.5 Assumptions and Scenarios

**Definition.** A cost scenario calculates the result for changed assumptions, such as volume, length, price or success rate.

**Purpose.** It shows on which assumption the result depends.

**What it includes.** Three cases: expected, tenfold volume, and poor quality. The point at which the design tips over, for example the volume at which own capacity becomes cheaper. The two or three most influential assumptions, which are then measured first. A calculation for the worst day and not only for the month. A statement on what is fixed and what can be reduced within a week. The scenario is part of the architecture decision and is stored together with it.

**Why it is needed.** Cost calculations have the unpleasant property of looking exact. “31,400 euros a year” rests on eleven estimates. The scenario restores the honesty. It often turns out that nine of the eleven hardly matter. The length of the conversation and the share of handovers decide on everything. One afternoon of measurement for these two is then worth more than a week of spreadsheets.

**Example.** Two designs competed for reading supplier invoices. The first used a large model, at 2.8 cents per invoice. The second used a small one, at 0.4 cents. With 900,000 invoices a year, this meant 25,200 against 3,600 euros, and the decision seemed clear. Then the team measured the rejections. With the large model, 6% went to a clerk, and with the small one 11%. Each needs three minutes, or 1.90 euros. The failures therefore cost 102,600 and 188,100 euros. The expensive model saved about 64,000 euros a year in total. In the end, a cascade was used, which passed on only doubtful invoices. It reached 6.5% rejections at 0.9 cents.

> [!WARNING]
>
> ### Common Pitfall
>
> Hours saved that nobody saves. The assistant frees 4,000 hours a year, multiplied by 45 euros. The people are still there and are now busy with something else, perhaps with something valuable. Count the hours only if a decision on their use exists. Otherwise, name them as time gained, without euros.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the unit for the regular report.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Cost per solved case | Result can be checked | Connects cost and quality; needs data from the business |
> | Cost per user and month | Assistants for general work | Easy to plan; says nothing about results |
> | Cost per call | Technical comparison within the team | Quickly available; misleading for management |

*Developed as a case:* [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html).

<a id="sec-design-levers-cost"></a>

## 18.3 Design Levers for Cost

Cost is a property of the design. This section arranges the levers in the order in which they should be tried.

At software level, the *AI Software Engineering Handbook* covers cost tactics in the code in [Section 9.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.md#sec-cost-tactics).

<a href="#fig-18-3">Figure 18.3</a> shows the order of the cost levers, from avoiding calls to reserved capacity, with the evaluation set run after each step.



<a id="fig-18-3"></a>

![First avoid, then shorten, then buy more cheaply](../../assets/diagrams/rendered/ch18-levers.png)

*Figure 18.3: First avoid, then shorten, then buy more cheaply*



<a id="sec_18_3_1"></a>

### 18.3.1 The Order of the Levers

**Definition.** The lever order ranks measures by their effect on cost and by their risk for quality.

**Purpose.** It protects against beginning with the most painful measure.

**What it includes.** The table. The first three rows usually do not harm quality, and often improve it. Only from the fourth row onwards does an exchange begin that must be measured. After each measure, the evaluation set runs (<a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>). Effects are not added but multiplied: half as many calls with half the length cost a quarter. The levers that also save time are described in Chapter 17.

<a id="tbl-18-3"></a>



Table 18.3: Order of the cost levers and their typical effect

| Order | Lever | Typical effect on consumption |
|:---|:---|:---|
| 1 | Remove unnecessary calls | 20–50% less |
| 2 | Shorten context and output | 30–60% less |
| 3 | Stable beginning, stored prefix | 20–50% less for reading |
| 4 | Smaller model for suitable steps | 40–80% less for the step |
| 5 | Delayed processing for background tasks | About half the price |
| 6 | Reserved or own capacity | Depends on the degree of use |



**Why it is needed.** “Let us take the cheaper model” is the first proposal in nearly every discussion, as it consists of changing one line. It is the fourth in the list. It touches quality, whereas the three before it do not. A design without superfluous calls and with a clean context often costs so little that the change of model is no longer worthwhile.

<a id="sec_18_3_2"></a>

### 18.3.2 Avoiding Calls

**Definition.** Call avoidance answers or processes a request without a model wherever this leads to at least the same result.

**Purpose.** It saves cost, time and errors simultaneously.

**What it includes.** Code for rules, calculations and lookups. Prepared answers for frequent questions. Exact caches with a complete key (<a href="ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">Chapter 17</a>). Combining several small calls into one. Leaving out checks that never find anything. Rewriting questions only if there is a history. Changes at the source: if 8% of customers ask about the delivery date, it belongs on the order page. The cheapest conversation is the one that was not necessary, and customers see it in the same way.

**Why it is needed.** Once a model is available, it is used for everything, including the question of whether today is a Sunday. Each of these calls is cheap, and together they form the largest item. A good exercise is to print the trace of one conversation and to ask at each call: “What would happen if it were missing?” In a third of the cases, the answer is “nothing”.

<a id="sec_18_3_3"></a>

### 18.3.3 Shorter Is Cheaper

**Definition.** Token reduction decreases the amount of text read and written while keeping the information needed for the task.

**Purpose.** It lowers the variable cost at its root.

**What it includes.** Fewer and better passages: five in place of twenty. Results of tools reduced to the necessary fields. Older parts of the history as a summary. Instructions without repetitions and without examples that no longer have any effect. Descriptions of tools loaded only when needed. Outputs as fields and not as prose. An upper limit for reflection. Each reduction is tested, as sometimes the seemingly superfluous sentence was the important one. <a href="ch07-context-architecture.md#sec-context-architecture">Chapter 7</a> describes the budget of a context in detail.

**Why it is needed.** Contexts grow like attics. After each incident, a sentence is added, and none is ever removed. After a year, the instruction has 4,000 tokens. Half of it deals with problems of a model that has long been replaced. Clearing out saves money with every single call and also improves the attention that the model pays to the rest.

<a id="sec_18_3_4"></a>

### 18.3.4 The Same Work at a Lower Price

**Definition.** Price levers obtain identical processing more cheaply through time, commitment or place.

**Purpose.** They use the conditions of the market without changing the design.

**What it includes.** Delayed processing for everything that nobody is waiting for. Discounts for a commitment, but only for the volume that has been certain for months. Regions with different prices, if the data may be processed there. Open models from several providers in competition. Negotiation with real consumption data in hand. Price differences of several times the amount for comparable quality occur, so a comparison every six months is worthwhile. The gateway makes the change a matter of configuration.

**Why it is needed.** These levers are popular with purchasing, since they need no developers. They belong at the end, because they apply to whatever the design consumes. A discount of 20% on a wasteful design is a commitment to waste for three years. In the right order, the discount is negotiated for the consumption that remains, and it is then easier to keep.

<a id="sec_18_3_5"></a>

### 18.3.5 When Spending More Is Cheaper

**Definition.** Quality investment is additional consumption that lowers the total cost through fewer errors or handovers.

**Purpose.** It corrects the view that saving always means less.

**What it includes.** A better model for the difficult tenth. A second search if the first finds nothing. A check that prevents expensive errors. More context at a place where cases often fail. The decision follows from the unit calculation: additional consumption against avoided failure cost. A limit applies here as well, as each further point costs more than the previous one. The measure is withdrawn if the expected effect does not appear within a quarter.

**Why it is needed.** In many systems, consumption is 5% of the total cost and receives 95% of the attention. The reason is human: it is measured exactly, arrives as an invoice and has an owner. A second search for 0.4 cents that avoids a handover in one of 40 cases saves 7 cents. The invoice rises, and the enterprise saves money. This sentence should be in the report, before somebody else notices the invoice.

<a id="sec_18_3_6"></a>

### 18.3.6 Energy and Emissions

**Definition.** The energy footprint of an AI system is the electricity and the emissions that it causes per unit of work.

**Purpose.** It makes a second kind of consumption visible, which the invoice shows only indirectly.

**What it includes.** The standard <span data-source="iso-iec-21031">ISO/IEC 21031</span> gives the method: emissions are related to one unit, such as a resolved case, and not to the system as a whole. The *<span data-source="green-software-foundation-2026-sci-ai-specification">SCI for AI</span>* specification of the Green Software Foundation extends it to AI, from the preparation of data to operation. The technical report <span data-source="iso-iec-tr-20226">ISO/IEC TR 20226</span> lists the aspects to look at, with equipment, water and waste among them.

The levers of this section work here as well: fewer calls, shorter context, a smaller model. Two are added. Work that nobody is waiting for runs at an hour and in a region with cleaner electricity, if the data may go there. Your own hardware saves energy only if it is well used.

The figures are uncertain. A provider of models often publishes no value per request, or one with limits of its own. The calculation then states an assumption and a range. It serves to compare two designs of the same system and not to rank providers. Whoever publishes a value names method, boundary and date.

**Why it is needed.** The price per token falls, so the cost per case can look better while the energy per case rises. The invoice does not show this. For the sustainability report, somebody then needs a figure within three days, and one is invented. A value per case, measured once a quarter with the same method, takes an hour.

**Example.** The assistant for product questions cost 5.1 cents per conversation. The team worked through the list. It removed two checks that had found nothing in three months. It limited tool results to 12 of 90 fields. The order of the context was changed, and 78% of the read tokens then came from the prefix cache. The cost fell to 1.9 cents, with the same model. The planned change to a smaller one would have saved a further 0.6 cents and lost three points of quality. The team calculated: three points were worth 4 cents per conversation in this case, because buyers with an open question often buy nothing. The change was cancelled, and the calculation hangs beside the coffee machine.

> [!WARNING]
>
> ### Common Pitfall
>
> Saving by a circular. Every team is to reduce its AI costs by 20%. Those who have waste achieve it easily, and those with a lean design cut into quality. Set targets for the cost of a solved case and ask for the largest item in each system. The rest follows from the calculation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a system that is too expensive is changed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Revise the process | Many calls, grown design | Largest effect; needs weeks and a good evaluation |
> | Smaller models per step | Clean process, known thresholds | Quick; quality must be watched by group |
> | Reduce the scope | Little benefit for a part of the cases | Honest and immediate; some users lose a function |

<a id="sec-budgets-limits-alerts"></a>

## 18.4 Budgets, Limits and Alerts

A system that can spend money without a limit will do so one day. This section places the brakes.

At enterprise level, the *Enterprise AI Governance Handbook* covers FinOps for AI across the portfolio in [Section 4.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch04-ai-value-economics-and-funding.md#sec-finops-for-ai). <a href="#fig-18-4">Figure 18.4</a> shows a separate limit for each level at which work can repeat itself, from 800 tokens per call to 1.5 times the normal daily cost of the application.



<a id="fig-18-4"></a>

![Each level at which something can repeat itself has its own limit](../../assets/diagrams/rendered/ch18-limits.png)

*Figure 18.4: Each level at which something can repeat itself has its own limit*



<a id="sec_18_4_1"></a>

### 18.4.1 Attributing Cost

**Definition.** Cost attribution assigns each consumption to an application, function, team and, if possible, a kind of task.

**Purpose.** It makes cost visible to those who cause it.

**What it includes.** Marks on each call: application, step, version, environment, country. They are set by the gateway and not left to the goodwill of developers. A daily comparison with the provider’s data, since one’s own count and the invoice always differ slightly. Uniform names across providers. The open format <span data-source="focus-specification">FOCUS</span> serves this purpose. Its version 1.5 of December 2026 describes model, direction of tokens and use of the cache for the first time. Calls without a mark are rejected after a transition period.

**Why it is needed.** The invoice consists of one line: “Model use, 38,214 euros.” Seven teams share an account. The discussion about who consumed this amount takes longer than any optimization would. With marks, the question is answered by a table. Even better, it is no longer asked, because each team saw its number yesterday.

<a id="sec_18_4_2"></a>

### 18.4.2 Forecasting

**Definition.** The consumption forecast estimates future cost from volume, cost per task and planned changes.

**Purpose.** It gives finance a reliable expectation and the team a comparison.

**What it includes.** Expected tasks times cost per task, by month, with known peaks. A range in place of a point. Planned changes with their effect: new country, new model, longer answers. A comparison with actual values each week, with an explanation above a deviation of 15%. The first three months of a new system have a wide range, and this is said openly. The forecast belongs to the same person as the design, since only this person can explain the reason for a deviation.

**Why it is needed.** Finance departments are used to fixed contracts. An amount that depends on the behaviour of customers makes them nervous, and rightly so. A range with reasons creates trust, even if it is wide. An exact number that is wrong three times destroys it. The most useful sentence in the forecast is: “If more people use it than planned, it becomes more expensive, and this is good news.”

<a id="sec_18_4_3"></a>

### 18.4.3 Limits at Every Level

**Definition.** Cost limits stop or change a process when it has used up an amount set beforehand.

**Purpose.** They turn a possible catastrophe into a known maximum.

**What it includes.** The levels in the table. Each repeats itself in a different way, so a limit at one level does not replace that at another. The limit is enforced by the frame or the gateway and not by a request to the model. For each limit, a reaction: deliver the interim result, hand over, simplify, reject. The user learns what has happened. The values follow from the distribution: normal maximum times a small factor. Test environments have their own, much lower ones.

<a id="tbl-18-4"></a>



Table 18.4: Cost limits at every level

| Level                | Protects against       | Example                  |
|:---------------------|:-----------------------|:-------------------------|
| Call                 | Endless output         | 800 tokens               |
| Run of an agent      | Loop                   | 20 steps, 60 cents       |
| Conversation or case | Repeated runs          | 1.50 euros               |
| User and day         | Misuse, script         | 5 euros                  |
| Application and day  | Error in a new version | 1.5 times the normal day |



**Why it is needed.** A limit per run seems sufficient until something starts runs. A limit per user seems sufficient until a new version makes all users expensive at once. The question for each level is: what could repeat itself here? The answer “nothing” should be mistrusted. In the closing case of this chapter, exactly one row of the table was missing.

<a id="sec_18_4_4"></a>

### 18.4.4 Alerts That Come in Time

**Definition.** Cost alerts report unusual consumption early enough to limit the damage.

**Purpose.** They shorten the time between cause and reaction from weeks to hours.

**What it includes.** Comparison with the same hour of the previous week and not only with a monthly budget. Alerts for the amount, for the cost per task and for the share of the most expensive cases. A recipient who can do something, at any hour, with a switch. A message that names the cause: application, version, step. Few alerts, each of which leads to a look. Consumption in near real time from one’s own count, as the providers’ data often arrive a day later. A test: does the alert really come if a loop is started on purpose?

**Why it is needed.** Monthly invoices are obituaries. They report that something died five weeks ago. A runaway process can consume the budget of a month in one night, for models are fast and never tire. The alert has to be faster. An hour is a good target, and it is technically simple. It only requires that somebody has thought about it before the first night.

<a id="sec_18_4_5"></a>

### 18.4.5 Who Pays

**Definition.** Cost allocation determines whether teams only see their consumption or have to pay for it.

**Purpose.** It creates incentives that fit the aims of the enterprise.

**What it includes.** Showing without charging, as a beginning. Charging by consumption when volumes are significant and teams can influence them. A free allowance for experiments, so that trying out does not begin with an application. Central payment for what serves everybody, such as evaluation and safety. No surcharge on safe paths, since otherwise teams look for others. The business bears the cost of its use and receives the benefit too. The rules of the platform are found in [Section 16.5.2 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec_16_5_2).

**Why it is needed.** If everything is free, the largest model is used for everything. If every experiment costs money, nobody experiments, and the ideas move to private accounts. Both have been observed in the same company within two years. Good allocation makes waste visible and leaves curiosity alone. It is a small rule with a great effect on what is built.

**Example.** On a Thursday evening, a developer started a script that was to translate product texts. An error in the loop began again with the first text after each hundred. The gateway counted 41,000 calls within two hours, against 600 in the same hour of the previous week. The alert named the application and the environment. The developer was at the cinema with his telephone switched off. The limit for test environments, 200 euros a day, stopped the script at 21:14. The damage was 200 euros and one embarrassed mail. Without the limit, by the calculation of the team, it would have been about 9,000 euros by Monday morning. He has since then held the introductory course on limits for new colleagues.

> [!WARNING]
>
> ### Common Pitfall
>
> The budget as an alarm at the end of the month. 80% of the monthly amount triggers a message. In a normal month, it comes on the 24th, when nothing can be done any more. After an error, it comes on the 3rd, when the money is already gone. Measure speed and not level: consumption per hour compared with the usual one.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what happens when a daily limit is reached.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hard stop | Tests, background tasks, unknown cause | Safe maximum; work remains undone |
> | Switch to a simpler mode | Functions for customers | Service continues; quality falls visibly |
> | Alert and a person decides | High benefit, explainable peaks | Flexible; needs somebody who answers at night |

*Developed as a case:* [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html).

<a id="sec-cost-of-agents"></a>

## 18.5 Cost of Agents

Agents consume differently from single calls. They read their own history again and again, and they decide themselves how long they work. <a href="#fig-18-5">Figure 18.5</a> shows the three ways an agent ends, and that when nothing new happens it stores its state and waits instead of trying again.



<a id="fig-18-5"></a>

![An agent ends by success, by lack of progress or by a limit](../../assets/diagrams/rendered/ch18-agents.png)

*Figure 18.5: An agent ends by success, by lack of progress or by a limit*



<a id="sec_18_5_1"></a>

### 18.5.1 Growth With Every Step

**Definition.** Quadratic context growth means that the total amount read by an agent rises with the square of the number of steps. Each step reads the entire history.

**Purpose.** It explains why long tasks are disproportionately expensive.

**What it includes.** The table calculates an agent that starts with 6,000 tokens and adds 2,000 per step. Twice as many steps cost three times as much or more. Countermeasures: short results from tools, a stable beginning in the cache, summarizing after a section, division into independent parts with their own small contexts. The cache lowers the price of repetition and does not change the shape of the curve. The most effective measure is fewer steps, for example by a tool that does in one call what used to need five (<a href="ch08-integration-and-tool-architecture.md#sec-integration-tools">Chapter 8</a>).

<a id="tbl-18-5"></a>



Table 18.5: Tokens read as agent steps grow

| Steps | Tokens read in total | Relative to five steps |
|------:|---------------------:|-----------------------:|
|     5 |               50,000 |                      1 |
|    10 |              150,000 |                      3 |
|    20 |              500,000 |                     10 |
|    40 |            1,800,000 |                     36 |



**Why it is needed.** The pilot had tasks of six steps and cost four cents. In operation, there are tasks with 40. Everyone expects seven times the cost, and it is thirty times. The table should be filled in with one’s own values before the maximum number of steps is set. It usually leads to a lower number, and to the question of whether long tasks should not be cut into pieces.

<a id="sec_18_5_2"></a>

### 18.5.2 A Budget for the Task

**Definition.** A task budget gives an agent an amount for the whole assignment, across all runs, subagents and repetitions.

**Purpose.** It connects the permitted effort with the value of the result.

**What it includes.** A normal value and a maximum, derived from the benefit: a task that saves 3 euros must not cost 5. A counter that belongs to the case and not to the process, so that a restart does not reset it. The passing on of a share to subagents. An indication to the agent of what remains of its budget, so that it can finish sensibly. At the maximum, an orderly end with an interim result. Different budgets by kind of task. The person who assigns the task may increase it.

**Why it is needed.** People ask after two hours whether the matter is still worth the effort. An agent does not ask. It has been given a goal and has patience without limits. The budget replaces the feeling for proportion that it lacks. The place of the counter is decisive here. If it stands in the process, every new start is a new purse.

<a id="sec_18_5_3"></a>

### 18.5.3 Recognizing Lack of Progress

**Definition.** Progress detection recognizes that an agent continues to work without coming closer to its goal.

**Purpose.** It ends useless effort before the maximum is reached.

**What it includes.** Simple signs in code: the same tool with the same parameters, the same result three times, alternation between two states, no new fact in five steps. Waiting is not a task for a model: if a system answers “in progress”, the case is stored and awakened by an event or at a fixed time. A rule for each sign: change the path, ask, hand over. The number of ends due to lack of progress is a quality measure. Its causes usually lie in tools and not in the model.

**Why it is needed.** A loop does not look like an error. Every single step is sensible: “I will check the status again.” The trace reads like the diary of a conscientious employee. Only the hundredth entry reveals that nothing has been happening for a long time. Fifteen lines of code notice this at the third entry. No other fifteen lines in an agent system pay for themselves faster.

<a id="sec_18_5_4"></a>

### 18.5.4 More Expensive Is Not Better

**Definition.** The cost-quality frontier contains the designs that no other design surpasses in both cost and quality.

**Purpose.** It excludes alternatives that are more expensive and no better.

**What it includes.** A diagram with one point for each design: model, effort for reflection, number of agents, tools. Only the points at the edge are candidates. In the *Holistic Agent Leaderboard* of 2026, Sayash Kapoor and others compared many combinations. The most expensive model was at this edge in only one of nine benchmarks. More reflection brought equal or lower accuracy in 21 of 36 cases. Results on public tasks do not transfer directly. The method does, and one’s own diagram needs a day.

**Why it is needed.** “We take the best model with maximum effort, to be on the safe side.” This sounds responsible. It is an assumption that can be wrong in both directions. In the diagram, it is often seen that three designs achieve practically the same quality at 4, 11 and 90 cents. The discussion then ends without a winner in the debate, and with one in the diagram.

<a id="sec_18_5_5"></a>

### 18.5.5 Attended and Unattended Work

**Definition.** Unattended execution is work by an agent on which no person is currently waiting or looking.

**Purpose.** The distinction determines how strict limits must be.

**What it includes.** Attended: the user sees the progress and stops it. Unattended: stricter budgets, fixed end times, reports even if nothing was found. A check of whether the principal is still interested, if a conversation was abandoned. A list of all recurring tasks with owner, purpose and cost per month. An expiry date for each, with an extension by the owner. No agent may set up a recurring task without it appearing in this list. Processes at night have their own daily limit.

**Why it is needed.** The most expensive agents are those that everyone has forgotten. Somebody had asked for a daily overview of competitors’ prices in March and changed departments in May. The overview still arrives in a mailbox that nobody reads, at 11 euros a day. It is an excellent overview. For people, there is a colleague who asks at some point whether anyone still needs this. For agents, there must be an expiry date.

**Example.** The agent for market observation was to compare 300 articles each week. It cost 380 euros a run, since it read the history of all previous articles for each one. The team divided the task: one small run for each article with its own context, and a final step for the summary. The amount read fell from 41 million to 5 million tokens. A run now cost 52 euros. In addition, the result became better, since the agent had started to confuse articles from about the sixtieth onwards. The team then asked the recipients which articles they needed. There were 90 of them. The weekly run now costs 16 euros.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting the agent to stop when it is finished. It stops when it considers itself finished, and with a defective tool this may never happen. Every agent needs three endings that do not depend on its judgement: a limit for steps, a limit for the case and a rule for lack of progress.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the cost of long agent tasks is limited.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Divide into independent runs | Many similar parts | Cost grows evenly; a final step is needed |
> | Summarize the history regularly | One connected task | Continues for long; details may be lost |
> | Fixed process with few free steps | Path is largely known | Cheapest and predictable; less flexible |

<a id="sec-cost-one-conversation"></a>

## 18.6 Worked Example — The Cost of One Conversation

**Context and constraints.** The order assistant conducted 30,000 conversations a month. The business case had assumed 14 cents for models and search per conversation, and this was correct. Now two more countries were to follow, with a total of 45,000 conversations. At the same time, an agent was to be added for difficult cases such as lost parcels. The finance partner asked for a cost per conversation of at most 8 cents, without loss of quality. A contact handled by a person cost 3.10 euros in avoidable work.

**Alternatives considered.** The team first divided the 14 cents among the steps, and then compared three ways.

<a id="tbl-18-6"></a>



Table 18.6: Ways compared to lower the cost of a conversation

| Option | Cost per conversation | Reason for the decision |
|:---|---:|:---|
| Small model for every answer | 5.8 cents | Rejected: 3 points fewer solved, worth 9.3 cents |
| Revised process with the same model | 7.2 cents | Chosen |
| Reserved capacity with a discount | 11.9 cents | Postponed until the volume is stable |



**Outcome.** Most of the cost had been caused by reading. Each turn of the conversation sent the complete history, all tool descriptions and up to 20 passages.

<a id="tbl-18-7"></a>



Table 18.7: Cost of one conversation before and after, by step

| Step                         | Before (cents) | After (cents) |
|:-----------------------------|---------------:|--------------:|
| Reading by the main model    |            5.6 |           1.9 |
| Writing the answers          |            2.9 |           1.6 |
| Checks                       |            1.4 |           0.5 |
| Search and ranking           |            1.3 |           0.9 |
| Rewriting and classification |            1.0 |           0.6 |
| Tools, traces, evaluation    |            1.8 |           1.7 |
| Sum                          |           14.0 |           7.2 |



<a href="#fig-18-6">Figure 18.6</a> shows that the fixed path costs 7.2 cents, that the agent for difficult cases has a budget of 1.50 euros per case over all runs, and that the report names the top 1%.



<a id="fig-18-6"></a>

![The cost of a conversation, with limits after the correction](../../assets/diagrams/rendered/ch18-retailer-cost.png)

*Figure 18.6: The cost of a conversation, with limits after the correction*



**Costs and measures.** The revision took 31 days of work. The share of cases solved rose by one point, since the shorter context contained less distraction. The new agent for difficult cases had a limit of 60 cents per run, as in the returns process. The invoice for the first month with 45,000 conversations was 3,300 euros, almost exactly as calculated. The report showed two numbers: the median cost of a conversation and the average cost of a call.

**Failure scenario.** The invoice for February was 14,900 euros. It arrived on 6 March. The dashboard showed a median of 5 cents per conversation, as in January. The average call cost 0.6 cents, also as in January. At first, the finance partner suspected an error by the provider.

A developer sorted the conversations by cost. The most expensive had cost 410 euros. It had lasted nine days. The customer had asked where her parcel was. The carrier’s system had answered “status pending”, and the agent had asked again. After 60 cents, the run ended at its limit. The frame noted “run finished” and saw an open task, as intended for interruptions. It started a new run. This one read the summary of the previous run, recognized that the status was still pending, and asked again. The customer had closed the window after four minutes.

There were 500 such conversations, 1.1% of all. They had cost 11,600 euros, about 23 euros each, and the remaining 44,500 only 3,300. All concerned one carrier, which had changed the wording of its status in the last week of January. The limit had worked perfectly, 39 times on average in every conversation. It had applied to the run. Nobody had asked what happens if runs repeat themselves. What troubled the head of customer service more was a different number. All 500 customers had received no answer, and in the statistics their conversations counted as “in progress”.

The correction took four days. The budget now belongs to the case: 1.50 euros across all runs, after which a person takes over. If the same tool delivers the same result three times, the case is stored. A message from the carrier or a fixed time wakes it again, without a model in between. If a customer has left the conversation, only one further run is permitted, and its result is sent by email. The number of open cases without progress is now a measure of its own, with a limit of 24 hours.

The report was changed as well. The median has disappeared from it. In its place stand the cost per solved case, the value for the most expensive 1%, and their share of the total. This share has since been between 6% and 9%. An alert compares every hour with the same hour of the previous week. It has been triggered twice. The first time, a new version was sending pictures twice. The second time, it was Mother’s Day. The conversation now costs 7.4 cents. The additional 0.2 pay for the brakes.

> [!NOTE]
>
> ### Review Checklist — Cost Architecture
>
> - □ The cost of a solved case is known, including handover and errors.
> - □ Calls without a user request are counted and assigned.
> - □ The value of one point of quality is known and used in decisions.
> - □ Superfluous calls and tokens were removed before the model was changed.
> - □ Each call carries marks for application, step, version and environment.
> - □ There are limits for call, run, case, user and application.
> - □ The counter of a budget survives a restart.
> - □ Lack of progress ends or stores a task without a model.
> - □ The report shows the share of the most expensive 1%.
> - □ Every recurring agent task has an owner and an expiry date.
> - □ Energy and emissions are stated per unit of work, with method, boundary and uncertainty.

*Developed as a case:* [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html).

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- The unit is the solved case and not the token.
- Human work and errors usually cost more than the model.
- Avoiding and shortening come before a cheaper model.
- Additional consumption is worthwhile if it prevents more expensive failures.
- Limits are needed at each level at which something can repeat itself.
- The cost of an agent grows faster than the number of its steps.
- Averages and medians conceal the few cases that ruin the budget.
- Energy is counted per case, with a stated method and an honest range.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  Which calls does a calculation from the price list overlook (<a href="#sec-what-drives-cost">Section 18.1</a>)?
2.  How is the value of one point of quality determined (<a href="#sec-unit-economics-task">Section 18.2</a>)?
3.  Why does a smaller model come only fourth among the levers (<a href="#sec-design-levers-cost">Section 18.3</a>)?
4.  Which levels need a limit, and what does each protect against (<a href="#sec-budgets-limits-alerts">Section 18.4</a>)?
5.  Why did a limit of 60 cents not prevent a conversation costing 410 euros (<a href="#sec-cost-one-conversation">Section 18.6</a>)?

<a id="sec_18_8"></a>

## 18.8 Further Reading

<!-- library:further-reading ch18 -->

- Storment, J.R. and Fuller, M. *Cloud FinOps*. O’Reilly Media, 2nd edition, 2023.
- FinOps Foundation. *AI FinOps Overview: Managing AI Cost and Usage*. Updated December 2026.
- FinOps Foundation. *FinOps Open Cost and Usage Specification (FOCUS)*. Consulted December 2026.
- Google Cloud. *The Unit Economics of Agentic AI*. 2026.
- Amazon Web Services. *AWS Well-Architected Framework: Generative AI Lens*. 2025.
- Cottier, B. et al. “LLM Inference Prices Have Fallen Rapidly but Unequally Across Tasks”. Epoch AI, 2025.
- Chen, L., Zaharia, M. and Zou, J. “FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance”. arXiv 2305.05176, 2023.
- Kapoor, S. et al. “AI Agents That Matter”. arXiv 2407.01502, 2024.
- Kapoor, S. et al. “Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation”. *ICLR*, 2026.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- ISO/IEC 21031:2024. *Information Technology — Software Carbon Intensity (SCI) Specification*.
- ISO/IEC TR 20226:2025. *Information technology — Artificial intelligence — Environmental sustainability aspects of AI systems*.
- Green Software Foundation. *Software Carbon Intensity for Artificial Intelligence (SCI for AI) Specification*. Ratified 17 December 2025.

<!-- /library -->

---

← [17. Performance, Latency and Capacity](ch17-performance-latency-and-capacity.md) · [Contents](../../README.md) · [19. Reliability and Resilience](ch19-reliability-and-resilience.md) →
