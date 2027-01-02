← [8. Integration and Tool Architecture](ch08-integration-and-tool-architecture.md) · [Contents](../../README.md) · [10. Agent Architecture Patterns](ch10-agent-architecture-patterns.md) →

<a id="sec-predictive-ml"></a>

# 9. Predictive ML Solutions

Generative models receive the attention, and predictive ones often earn the money. In the retailer’s portfolio, two forecasts and one ranking cause less than 6% of the model costs. They influence purchasing for several hundred million euros. Their architecture is older and better understood, but it has traps of its own. A forecast changes the future that it predicts. A ranking learns from clicks that it has caused itself. A classifier that is right in 99% of cases can be useless if the interesting case occurs once in 10,000. This chapter describes the architecture of the three families: forecasts, recommendation with ranking, and classification with anomaly detection. It compares ways of computing, in batches, on request and in streams, and shows how predictive and generative models complement each other. The closing case is the forecast for fresh food and a bread shelf that became emptier from week to week while all measures improved.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Quantities, probabilities or orders are to be calculated from data.
> - Somebody proposes a language model for a table of numbers.
> - A model is accurate, and the decisions do not improve.
> - It must be decided whether to calculate nightly or on request.
> - Recommendations always show the same products.

> [!TIP]
>
> ### Key Takeaway
>
> Begin with the decision that the prediction serves, and with a simple method as a benchmark. Predict a range and not only one number. Check whether your data show reality or only what your own system allowed. Let predictive models calculate and generative ones explain.

<a id="sec-forecasting-architecture"></a>

## 9.1 Forecasting Architecture

Forecasts estimate future quantities from past ones. This section describes the parts of a forecasting system and the questions that must be answered before the model is chosen. <a href="#fig-9-1">Figure 9.1</a> shows that the decision sets the horizon and detail of the forecast, that rules turn it into an order, and that actual demand is compared with a simple benchmark.



<a id="fig-9-1"></a>

![A forecast is only one step on the way to a decision](../../assets/diagrams/rendered/ch09-forecast.png)

*Figure 9.1: A forecast is only one step on the way to a decision*



<a id="sec_9_1_1"></a>

### 9.1.1 From the Decision to the Forecast

**Definition.** Decision-oriented forecasting derives object, horizon, level of detail and accuracy from the decision that is to be made.

**Purpose.** It prevents a good forecast for the wrong question.

**What it includes.** Which decision is made when, by whom, and until when can it be changed? The horizon follows from this: an order placed at 05:00 for delivery the next day needs a forecast for two days. The level of detail as well: per store and product for orders, per region and week for transport. Cost of errors in both directions. The rules between forecast and decision: package sizes, minimum quantities, space on the shelf. These rules are visible code and not part of the model.

**Why it is needed.** The data team forecasts the sales of the next month with excellent accuracy. The store manager wants to know how many rolls to bake at six o’clock tomorrow. Both speak of “the forecast”. Whoever begins with the decision often notices something. A less accurate forecast at the right time is worth more than a perfect one that arrives at noon.

<a id="sec_9_1_2"></a>

### 9.1.2 The Simple Benchmark

**Definition.** A baseline forecast is a simple method, such as the value of the same weekday last week, against which every model is measured.

**Purpose.** It shows whether complexity achieves anything.

**What it includes.** Two or three simple methods: last comparable day, average of four weeks, exponential smoothing. The present practice, for example the planners’ figures. The gain is expressed relative to them. In the M5 competition with sales data of a large retailer, methods based on decision trees won. The organizers also found that most participating teams did not beat the best simple benchmark. The textbook by Hyndman and Athanasopoulos describes these methods openly accessible.

**Why it is needed.** “Our model has an error of 15%.” Is that good? If the same weekday last week gives 16%, the project has bought one percentage point with two years of work. If the planners are at 22%, it is a success. Without a benchmark, the number says nothing, and for some products, the simple method remains the best.

<a id="sec_9_1_3"></a>

### 9.1.3 Choosing a Model

**Definition.** The choice of a forecasting model determines how patterns, influences and relationships between many series are learned.

**Purpose.** It selects the method by data and need instead of by fashion.

**What it includes.** Four families, as in the table. One model for all series learns from similar products and usually beats thousands of individual ones. Foundation models for time series, such as Chronos, forecast without training of their own and are useful for new or few series. A general language model is unsuited as a calculator for quantities. Test on several past periods, always with only the knowledge of that time.

<a id="tbl-9-1"></a>



Table 9.1: Families of predictive models and what each suits

| Family | Strength | Suited for |
|:---|:---|:---|
| Statistical methods | Simple, explainable, fast | Few stable series, benchmark |
| Decision trees over all series | Many influences, robust | Trade with prices, weather, promotions |
| Neural networks | Complex patterns, very many series | Large volumes with an experienced team |
| Foundation models for time series | No training of their own | New series, quick start |



**Why it is needed.** The choice is often discussed for months and explains only a small part of the result. In the retailer’s experiments, the difference between the best two families was 0.6 points. Correct data on promotions brought 2.4 points. The recommendation is therefore boring: a proven method, a week of comparison, then the data.

<a id="sec_9_1_4"></a>

### 9.1.4 Ranges Instead of Single Numbers

**Definition.** A probabilistic forecast gives a range or several quantiles instead of one value.

**Purpose.** It makes uncertainty usable for the decision.

**What it includes.** Quantiles, for example: with a probability of 80%, at most 46 pieces will be sold. The choice of the quantile from the costs: if a missing piece costs more than a superfluous one, order above the middle. For fresh goods with a short life, the ratio differs from that of tins. A check of whether the range is right: do about 80% of the actual values lie below the 80% quantile? Presentation for people as a range and not as a curve.

**Why it is needed.** The best estimate for tomorrow is 40 loaves. Whoever orders 40 is sold out on every second day. The average is almost never the right order quantity. The question is not “How many will be sold?” but “How bad is one too few compared with one too many?” The business can answer it, if somebody asks.

<a id="sec_9_1_5"></a>

### 9.1.5 Hierarchies, New Items and Exceptions

**Definition.** Special cases in forecasting are series without history, sums that must match, and events without precedent.

**Purpose.** Planning for them prevents them from destroying trust in the normal case.

**What it includes.** *New products*: values of similar items, until they have their own. *Hierarchies*: the sum of the stores should match the region; reconciliation by calculation. *Events*: public holidays, a renovation, a road closure as known influences. *Shocks*: a limit beyond which the system reports that it knows no comparison. A place where people enter knowledge that the data do not have. Recording of these interventions and measurement of whether they helped.

**Why it is needed.** A store manager judges the forecast by the day of the street festival. The model knew nothing of it and proposed the usual quantity. If the manager can enter the festival, both are right. In the retailer’s evaluation, 58% of the manual interventions improved the result. Interventions with a stated reason did so in 81% of cases.

**Example.** The planners for bakery products had ordered by experience, with an error of 22%. The same weekday last week yielded 24%, and a first model 17%. The team then asked for the cost of errors. A superfluous loaf cost 0.60 euros, and a missing one 1.10 euros of margin plus annoyance. It therefore ordered at the 65% quantile, instead of the middle. The accuracy of the forecast remained the same. The result improved by a further 9%, without any change to the model.

> [!WARNING]
>
> ### Common Pitfall
>
> Accuracy as the goal. A team reduces the error by two points, and the orders remain the same, because the package contains 24 pieces. Calculate the value in the unit of the decision: waste, empty shelves, working hours. Often, the next improvement does not lie in the model but in the rule after it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the forecast becomes a decision.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | People see it as information | Start, few important decisions | Trust grows; benefit depends on use |
> | Proposal that can be changed | Many decisions, local knowledge | Good balance; changes must be measured |
> | Automatic within limits | Very many small decisions | Highest benefit; exceptions must be recognized |

*Developed as a case:* [Our best figures were our worst weeks](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/fresh-food-forecast/index.html).

<a id="sec-recommendation-ranking"></a>

## 9.2 Recommendation and Ranking

Many systems do not decide whether but in which order something is shown. This section describes the usual architecture and its effects on what people get to see. <a href="#fig-9-2">Figure 9.2</a> shows that rules act on a few hundred candidates before the ranking model, and that one of the ten places is kept for exploration.



<a id="fig-9-2"></a>

![From millions of items to ten places](../../assets/diagrams/rendered/ch09-ranking.png)

*Figure 9.2: From millions of items to ten places*



<a id="sec_9_2_1"></a>

### 9.2.1 Two Stages

**Definition.** A two-stage recommendation first selects a few hundred candidates from all items and then orders them carefully.

**Purpose.** It connects a large selection with a short response time.

**What it includes.** *Candidates*: several fast sources, such as similar items, purchases of similar customers and new products. *Ranking*: a model with many features that estimates the probability of an action. *Rules*: availability, legal limits, variety, no repetition. Covington and others described this structure for YouTube in 2016, and it is still the standard. It corresponds to search with a reranker in <a href="ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a>. The entire path takes 50 to 200 milliseconds.

**Why it is needed.** Nobody can evaluate two million items with a careful model within 100 milliseconds. Nobody needs to either. The first stage must not overlook anything good, and the second must put the best in front. Separating them allows two teams to improve them independently and errors to be found: was the item missing, or was it in the wrong place?

<a id="sec_9_2_2"></a>

### 9.2.2 What Is Optimized

**Definition.** The objective of a ranking is the quantity that the model estimates and by which it orders.

**Purpose.** It determines the behaviour of the system more strongly than any choice of model.

**What it includes.** Clicks are frequent and weak. Purchases are rarer and more meaningful. Returns, satisfaction and repeat purchases arrive late and are closest to the goal. A combination with weights that the business determines and that are documented. Conditions beside the objective: margin, stock, variety, fairness towards small suppliers. An explanation of why an item is shown. In the European Union, there are transparency duties for recommender systems on platforms.

**Why it is needed.** Optimizing clicks produces titles that promise more than they deliver. The numbers rise, and so do the returns. The model does exactly what was asked of it. The objective is therefore a business decision with side effects. It should be made by those who would also have to defend it in a newspaper.

<a id="sec_9_2_3"></a>

### 9.2.3 The Loop of Shown and Chosen

**Definition.** Position and selection bias arise because users can only choose what they see, and prefer what stands at the top.

**Purpose.** Knowing it prevents a ranking from confirming itself.

**What it includes.** Recording of what was shown and in which place, not only of the clicks. Correction for the effect of the place. A small share of exploration: one place in ten for items with little data. Observation of variety: what share of the assortment is ever shown? Comparison with a group without recommendations. Attention to new products, which would otherwise never receive a chance.

**Why it is needed.** The item in first place is bought most often, so it is in first place. After a few months, 3% of the assortment receives 80% of the views, and nobody can say whether the rest would have been better. The system has become certain because it no longer asks. A place for exploration costs a little today and keeps the system capable of learning.

<a id="sec_9_2_4"></a>

### 9.2.4 Personalization and Its Limits

**Definition.** Personalization adapts results to a person or group on the basis of their behaviour or details.

**Purpose.** It makes offers more relevant, where it is permitted and wanted.

**What it includes.** Steps: the same for all, by context such as time and store, by session, by history. The benefit of each step is measured; often most of it is already reached with the session. Consent where it is required. Excluded features, such as health or origin, and conclusions about them. A possibility to switch it off. No prices per person, which the retailer has excluded as a red line. Protection against embarrassing hints on shared screens.

**Why it is needed.** The assumption “The more we know, the better” leads to large collections of personal data for small gains. In the retailer’s online shop, the current session brought 80% of the effect. The three-year history added the rest and most of the obligations. The architect should show this calculation before the data store is built.

<a id="sec_9_2_5"></a>

### 9.2.5 Experiments

**Definition.** An online experiment compares two variants with randomly assigned users to measure the effect of a change.

**Purpose.** It separates improvement from coincidence.

**What it includes.** A hypothesis and one main measure, determined beforehand. Protective measures that must not become worse, such as returns or complaints. Calculated size and duration, at least two full weeks. Assignment per person and not per request. No stopping at the first good number. An analysis by groups. A long-term comparison group for effects that only become visible after months. An evaluation with past data comes first and never replaces it.

**Why it is needed.** Offline, the new ranking was 7% better. Online, sales did not change. This is a frequent result, for the old data contain only what the old ranking showed. The experiment is the only honest judge. It is also a good means of ending discussions between experienced people, who are wrong surprisingly often.

<a id="sec_9_2_6"></a>

### 9.2.6 Effect Instead of Probability

**Definition.** An uplift model estimates how much a measure changes the behaviour of a person, and not how probable the behaviour is.

**Purpose.** It directs a limited measure, such as a reminder or a call, to those with whom it achieves something.

**What it includes.** A usual model answers “Who will buy?”. The decision needs “Who will buy because of the reminder?”. There are four groups. Some buy only with it, some buy anyway, some never buy, and some are put off. Only the first is worth the money.

The estimate needs data from an experiment in which chance decided who received the measure (Section 9.2.5). Past campaigns are a poor substitute, since somebody chose the recipients for a reason. The model is judged by comparing groups: did people with a high estimated effect react more strongly than others? For a single person, the true effect can never be observed. Large numbers are needed, because effects are smaller than behaviour.

A probability can still be a useful stand-in, but nobody knows beforehand in which direction. Athey and colleagues examined reminders for student aid and evaluated 25,167 students of one year. Targeting half of them by estimated effect achieved about 68% of the possible gain. Targeting those least likely to act achieved less than a third. A simple model, based on the predicted probability and corrected with data from the experiment, reached about 75%.

The limits of <a href="#sec_9_2_4">Section 9.2.4</a> remain. A voucher only for selected people is close to a price per person, which the retailer has excluded. Reminders and services are the safer use. A measure that works best on people in debt is not permitted because it works.

**Why it is needed.** The call goes to the 10,000 customers with the highest probability of buying. 9,000 of them would have bought anyway. The report shows an excellent rate, and the enterprise has paid for 9,000 calls that changed nothing.

**Example.** For the substitutes in online orders, a rule-based list had existed: same category, similar price. The new system selected 200 candidates by similarity and purchases and ordered them by probability of acceptance. In an experiment with 60,000 orders, acceptance rose from 61% to 78%. One protective measure became worse: complaints about allergies rose from two to nine. Similar products had different ingredients. A strict rule was then placed before the ranking: no substitute with an additional allergen. Acceptance fell by one point, and the nine complaints became zero.

> [!WARNING]
>
> ### Common Pitfall
>
> Learning rules that are known. The model is supposed to learn from data that sold-out items or products with other allergens are unsuitable. It learns this to 97%. What is certain belongs in a filter before or after the model. The model orders what remains.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the basis of a ranking.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules and popularity | Few data, new product | Quickly available and explainable; the same for all |
> | Learned ranking with context | Enough interactions, regular experiments | Clear gain; needs exploration and maintenance |
> | Language model as ranker | Few candidates, much text, new situation | Good understanding of content; slow and more expensive |

<a id="sec-classification-anomaly"></a>

## 9.3 Classification and Anomaly Detection

Many decisions consist of an assignment: this or that, normal or conspicuous. This section shows how thresholds, rare cases and people work together. <a href="#fig-9-3">Figure 9.3</a> shows two thresholds that split cases into automatic yes, review by a person and automatic no, with a random sample kept to learn the truth.



<a id="fig-9-3"></a>

![Two thresholds and three ways](../../assets/diagrams/rendered/ch09-threshold.png)

*Figure 9.3: Two thresholds and three ways*



<a id="sec_9_3_1"></a>

### 9.3.1 Classes and Their Definition

**Definition.** Classification assigns a case to one of several predetermined classes, usually with a value for certainty.

**Purpose.** It directs cases automatically to the right treatment.

**What it includes.** Classes that lead to different actions; if two classes lead to the same action, one is sufficient. A definition with border cases, tested by two people: do they agree in 100 cases? The class “other” for what does not fit. A certainty that is calibrated: of the cases with 90%, nine out of ten should be right. Small trained models for large volumes, language models for few examples or frequently changing classes.

**Why it is needed.** The service centre had 64 contact reasons that had grown over years. Two experienced employees agreed on 58% of the cases. With such labels, a model can hardly be trained, and its quality cannot be measured. After the reduction to 14 reasons with different processing, people agreed in 91% and the model in 89% of cases. The most effective step was a meeting and not a training run.

<a id="sec_9_3_2"></a>

### 9.3.2 Thresholds from Costs

**Definition.** A decision threshold is the value from which a case is treated as belonging to a class.

**Purpose.** It translates the probability into an action that suits the costs of errors.

**What it includes.** The costs of a false alarm and of a missed case, estimated by the business. The threshold that minimizes the total cost, instead of 50% by habit. Two thresholds create three ways: automatic, examination by people, automatic in the other direction. The width in the middle follows from the available working time. Regular review, since frequencies change. The threshold is a configuration with an owner and not a number in the code.

**Why it is needed.** The data team chooses the threshold with the best statistical value. It has thereby decided how many innocent customers will be examined. Nobody noticed this decision. If the table with “per 1,000 cases: 12 found, 40 wrongly examined, 3 missed” lies on the table, the business can choose. This is its task.

<a id="sec_9_3_3"></a>

### 9.3.3 Rare Cases

**Definition.** Class imbalance means that the interesting class is very rare compared with the others.

**Purpose.** Taking it into account prevents impressive but empty results.

**What it includes.** Suitable measures: what share of alarms is right, and what share of the cases is found? Overall accuracy is useless here. Weighting or selection of examples in training, evaluation always with the real ratio. More true examples through targeted search. A calculation of the consequences, as in the table for 100,000 returns with 100 cases of fraud. The model finds 90% of them, and gives a false alarm in 1% of the honest cases.

<a id="tbl-9-2"></a>



Table 9.2: Alarms for a rare case: fraud among honest cases

|                       | Alarm | No alarm |
|:----------------------|:------|:---------|
| 100 cases of fraud    | 90    | 10       |
| 99,900 honest returns | 999   | 98,901   |



**Why it is needed.** This model is right in 99% of cases, and nevertheless eleven out of twelve alarms concern honest people. Whoever only hears “99%” will block accounts. Whoever sees the table uses the alarm as a reason for a friendly question. The arithmetic is simple and is forgotten in almost every presentation.

<a id="sec_9_3_4"></a>

### 9.3.4 Anomaly Detection

**Definition.** Anomaly detection finds cases or developments that deviate from the usual, without knowing in advance what is being sought.

**Purpose.** It reveals new faults and unknown patterns.

**What it includes.** A model of the normal: expected value and range by time and place. Methods from simple limits to neural networks; a good forecast with a range is often the best detector. A deviation is not yet a fault: it needs a ranking by significance and an explanation. Grouping of related reports. Feedback: useful or not. Limits on the number per day that somebody can really examine. Adaptation when the normal changes.

**Why it is needed.** The first version for refrigerators reported 700 anomalies a day. On the third day, nobody looked at them any more. A version with twelve reports, ordered by the value of the goods at risk, prevented 31 spoiled deliveries in a quarter. What matters is not how much a system notices but whether people act on its reports.

<a id="sec_9_3_5"></a>

### 9.3.5 Decisions on People

**Definition.** Classifications with consequences for people are assignments that influence access, treatment or opportunities of a person.

**Purpose.** Recognizing them triggers the necessary care.

**What it includes.** Examination of the legal class and of whether the use is permitted at all. Comparison of error rates between groups. Reasons that a person understands and can contest. An examination by people with time and authority (<a href="ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a>). Renunciation of features that merely stand for others, such as the postcode. Documentation of the threshold and its effects. The *Enterprise AI Governance Handbook* covers these duties in [Section 11.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-data-protection-ai) and [Section 14.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch14-responsible-ai-policies-and-controls.md#sec-fairness-bias-controls). For the architect, they mean additional data flows, logs and an objection process.

**Why it is needed.** “Conspicuous return” sounds technical. For the customer, it means waiting four weeks for the money. With the numbers from <a href="#sec_9_3_3">Section 9.3.3</a>, this would happen to 999 honest people. The question is whether they learn about it, can object and are heard by somebody who may decide differently.

**Example.** The retailer examined 4% of all returns manually, selected by rules. A model selected better: with the same number of examinations, it found 2.3 times as many cases of fraud. During the comparison of groups, the team noticed that customers of parcel stations were examined three times as often. Their share of fraud was not higher. The model had learned from old examinations, and these had focused on parcel stations. The feature was removed, and 5% of the examinations have since been chosen at random. They cost something and supply the only unbiased data on how much fraud there really is.

> [!WARNING]
>
> ### Common Pitfall
>
> Certainty as decoration. The interface shows “Confidence: 87%”, and nobody has checked what the number means. Language models in particular often state high values that have nothing to do with the hit rate. Calibrate with real cases, or display no number at all.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which kind of model classifies.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules | Clear criteria, few classes | Explainable, immediately changeable; brittle in detail |
> | Trained small model | Large volume, stable classes, examples available | Fast and cheap; retraining needed |
> | Language model | Few examples, changing classes, text | Ready in days; more expensive per case, less stable |

<a id="sec-batch-online-streaming"></a>

## 9.4 Batch, Online and Streaming Inference

The same model can calculate at night, on request or continuously. This section compares the three ways and their operation. <a href="#fig-9-4">Figure 9.4</a> shows that the time left to react decides between batch, online, streaming and hybrid, while the same feature definitions serve all four.



<a id="fig-9-4"></a>

![How fresh must the answer be, and how fast?](../../assets/diagrams/rendered/ch09-inference.png)

*Figure 9.4: How fresh must the answer be, and how fast?*



<a id="sec_9_4_1"></a>

### 9.4.1 Batch Inference

**Definition.** Batch inference computes predictions for many cases at fixed times and stores the results.

**Purpose.** It is the simplest and cheapest way when the cases are known in advance.

**What it includes.** A schedule with a latest completion time. Results in a table, from which applications read quickly. Checks before publication: number, range, comparison with yesterday. The last good result as a substitute. Division into parts that can be repeated. Cheap computing time, for generative models often at half price. The age of the results is known and displayed.

**Why it is needed.** “Real time” sounds modern and is demanded in many projects without need. An order is placed once a day. A forecast that is calculated every second changes nothing about it. Batch systems fail at night, when there is still time, and can be checked before anyone sees them. The burden of proof should lie with the faster variant.

<a id="sec_9_4_2"></a>

### 9.4.2 Online Inference

**Definition.** Online inference computes a prediction at the moment of the request and returns it immediately.

**Purpose.** It takes into account what has just become known.

**What it includes.** A service with a defined response time, usually 20 to 200 milliseconds for predictive models. Features that are available equally fast, some prepared, some from the request. Scaling with the load. A substitute answer after the deadline: rule, average or stored value. Several model versions in parallel for comparison. Recording of inputs and results for later training. <a href="ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity">Chapter 17</a> covers speed in detail.

**Why it is needed.** The substitute for a missing product depends on the shopping basket that has just been filled. This cannot be prepared for all baskets. The effort lies less in the model than in the features: ten values from five systems within 50 milliseconds. Teams plan three weeks for the model and discover this part in the fourth.

<a id="sec_9_4_3"></a>

### 9.4.3 Streaming Inference

**Definition.** Streaming inference processes a continuous flow of events and updates predictions constantly.

**Purpose.** It recognizes developments while they can still be influenced.

**What it includes.** An event platform, windows over time and stored intermediate states. Treatment of late or duplicate events. Typical uses: fraud in payments, disruptions in delivery, stock on promotion days. Results themselves become events to which others react. High demands on operation, monitoring and knowledge. Tests by replaying recorded streams. [Section 9.4 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_4) treats the fundamentals of distributed data.

**Why it is needed.** A stolen card is used five times within two minutes. The nightly run sees it the next morning, and nobody asks a question before then. Only a system that listens can stop the third payment. For this, the additional effort is justified. For the weekly analysis of the same data, it is not.

<a id="sec_9_4_4"></a>

### 9.4.4 Hybrid Ways

**Definition.** Hybrid inference calculates a large part in advance and adapts the result at the moment of use.

**Purpose.** It combines low cost with timeliness.

**What it includes.** Typical patterns. Candidates at night, ranking on request. A nightly forecast, corrected at noon with the sales of the morning. Prepared answers for frequent questions, a model for the rest. A small fast model decides whether a large one is needed. A clear definition of which value applies if the two disagree. Separate monitoring of both parts. The table compares all ways.

<a id="tbl-9-3"></a>



Table 9.3: Ways of serving predictions compared

| Way | Response time | Freshness | Cost per case |
|:---|:---|:---|:---|
| Batch | Immediately from the table | Hours to a day | Very low |
| Online | 20–200 milliseconds | At the moment | Medium |
| Streaming | Seconds after the event | Continuous | High, runs permanently |
| Hybrid | Like online | Minutes to the moment | Low to medium |



**Why it is needed.** The decision between “nightly” and “real time” is often presented as a question of principle. Most good systems do both. The retailer’s correction at noon uses only two numbers: sales until eleven o’clock and the forecast of the night. This small calculation brought a third of the benefit that had been expected from a complete streaming system.

<a id="sec_9_4_5"></a>

### 9.4.5 Retraining

**Definition.** Retraining renews a model with more recent data, on a schedule or on a signal.

**Purpose.** It keeps the model up to date with a changing world.

**What it includes.** Measurement of how fast quality declines without renewal: train with data up to January, and test on each following month. The rhythm follows from this. Automatic comparison with the current model and with the simple benchmark. Release only if it is better, including for the important groups. A way back. Treatment of unusual periods: should the week of the storm be learned? Attention to delayed truth: whether a return was fraud is often known after weeks.

**Why it is needed.** Monthly retraining is often introduced because others do it. The experiment sometimes shows that quality hardly declines in a year, or that it declines after five days. Both occurred at the retailer: tins and strawberries. Each retraining is also a release with a risk. It should take place when it achieves something.

**Example.** For the refrigerators, the operations department demanded “real-time AI”. The architect asked how quickly somebody could react. The technician needs two hours, and employees in the store can move goods within 20 minutes. A check every five minutes was sufficient, with a simple limit and a model for the expected temperature after opening the door. The solution ran on the existing platform as a small batch every five minutes. It cost a seventh of the streaming proposal. In the first year, it saved goods worth 210,000 euros.

> [!WARNING]
>
> ### Common Pitfall
>
> Different code for the two ways. The nightly run calculates the features in the data platform, the online service in another language. The results differ slightly, and nobody notices. Use the same function in both ways, or let one of them read what the other has calculated (<a href="ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">Chapter 5</a>).

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the way of calculating by the time that remains for a reaction.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Batch | Decisions at fixed times | Cheap, checkable in advance; blind between runs |
> | Online | Input only arises with the request | Current; response time and substitute needed |
> | Streaming | Events demand a reaction without a request | Fastest reaction; highest effort in operation |

*Developed as a case:* [Our best figures were our worst weeks](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/fresh-food-forecast/index.html).

<a id="sec-predictive-generative"></a>

## 9.5 Combining Predictive and Generative Models

The two families have complementary strengths. This section shows sensible divisions of labour and warns against confusing them. <a href="#fig-9-5">Figure 9.5</a> shows the division of work: the generative model reads texts and explains, the predictive model calculates, and code checks the explanation against the numbers.



<a id="fig-9-5"></a>

![One calculates, the other understands and explains](../../assets/diagrams/rendered/ch09-combination.png)

*Figure 9.5: One calculates, the other understands and explains*



<a id="sec_9_5_1"></a>

### 9.5.1 Who Can Do What

**Definition.** Complementary use assigns calculation from structured data to predictive models and work with language and images to generative ones.

**Purpose.** It uses each family where it is reliable and economical.

**What it includes.** Predictive: quantities, probabilities, order; cheap, repeatable, measurable with precision. Generative: understanding free text, writing, translating, dealing with the unexpected. A language model that is asked for a forecast gives a plausible number without a basis. A forecasting model cannot explain why the number rose. The table shows typical assignments at the retailer.

<a id="tbl-9-4"></a>



Table 9.4: Tasks for predictive and generative models in retail

| Task | Predictive | Generative |
|:---|:---|:---|
| Quantity of bread for tomorrow | Calculates | Explains the proposal |
| Complaint by e-mail | Priority by value and history | Reads the reason and drafts a reply |
| Supplier selection | Expected reliability | Summarizes contracts |
| Product search | Orders the hits | Understands the question |



**Why it is needed.** “We now do this with the language model” sometimes replaces a system that works. For the priority of complaints, a team replaced a small model with a large one. The result was 2% worse, 400 times more expensive and different on each repetition. The opposite also occurs: years of work on features from text, which a language model extracts in an afternoon.

<a id="sec_9_5_2"></a>

### 9.5.2 Generative Models as Producers of Features

**Definition.** Feature extraction with a language model turns texts or images into structured values that a predictive model uses.

**Purpose.** It makes unstructured information usable for precise calculations.

**What it includes.** A fixed set of questions for each text: reason, product, urgency, delivery promised? Answers in a prescribed form. Computation once per text, stored with the version of model and instruction. If one of them changes, all values are recomputed, as otherwise the meaning shifts. A sample is checked by people. Embeddings as compact features. Measurement of whether the additional feature improves the prediction.

**Why it is needed.** The free text of a complaint contains what no form asks for. “Third time this month” is a strong signal and stands in no column. The language model reads it and writes “repetition: yes”. The predictive model learns how much this counts. Each does what it can, and the result remains measurable.

<a id="sec_9_5_3"></a>

### 9.5.3 Explaining Predictions

**Definition.** A generated explanation describes in words which influences led to a prediction, based on calculated contributions.

**Purpose.** It helps people to assess and use a proposal.

**What it includes.** A method that calculates the contribution of each influence. The language model receives these numbers and formulates: “Twelve more than usual, mainly because of the holiday on Thursday and the promotion.” It may only name what stands in the numbers; code compares them. Limits: contributions show what the model used and not the cause in the world. The length of one sentence. The possibility to look at the numbers.

**Why it is needed.** Without a reason, a store manager follows the proposal or rejects it, both blindly. With a reason, they notice: “The promotion was cancelled yesterday.” This is exactly the knowledge that the model lacks. The danger lies in an explanation that sounds better than it is. An invented reason persuades just as well as a true one.

<a id="sec_9_5_4"></a>

### 9.5.4 Predictive Models as Tools

**Definition.** A predictive model as a tool can be called by an assistant or agent to obtain a number for its answer.

**Purpose.** It gives a conversational system reliable calculations.

**What it includes.** A tool such as “expected delivery date” or “forecast for product and store”, with range and time of calculation. The description says for what the value is suited and for what it is not. The assistant passes on the range and does not turn it into a promise. What-if questions: “What happens if the promotion lasts two days longer?” Rights as for any other tool. Recording of which version supplied the value.

**Why it is needed.** An assistant asked for the arrival of a parcel gives the standard time from the policy: three to five days. The predictive model knows the carrier, the region and the snow. “Probably Thursday, at the latest Saturday” helps the customer. The assistant alone would never have known it, and the model alone could never have said it.

<a id="sec_9_5_5"></a>

### 9.5.5 Evaluating Combined Systems

**Definition.** The evaluation of a combined system measures each part separately and the effect of the whole.

**Purpose.** It shows where an error arises and whether the combination is worthwhile.

**What it includes.** For the predictive part: error compared with the benchmark, by group. For the generative part: does the explanation match the numbers? For the whole: do people decide better? Four-way comparison: neither, one, the other, both. Attention to transferred errors: a wrong prediction becomes more convincing through a good text. Separate versions and releases, plus a common test at every change of either part.

**Why it is needed.** An explanation makes people follow a proposal more often. This is good if the proposal is right. In one experiment, planners with an explanation followed right proposals 14 points more often, and wrong ones 11 points more often. Only when the sentence also named the uncertainty did the second effect shrink. The whole must be measured, as both parts looked excellent on their own.

**Example.** In the order proposals for stores, the forecast calculated the quantity, and a language model wrote the reason. In a test with 24 stores, half received the reason. Interventions fell from 31% to 19%, and those that remained were better: 74% improved the result, compared with 58% before. The language model cost 0.02 cents per proposal, since it was called only for deviations of more than 20%. A check by code rejected 1.2% of the reasons because they contained an influence that did not appear in the numbers.

> [!WARNING]
>
> ### Common Pitfall
>
> Asking the language model for a number. “How many units will we sell next week?” receives a fluent answer with a figure and three reasons. It is not calculated from your data, and it changes with the next question. Give the model a tool that calculates, or let it say that it cannot know.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the division of labour between the two families.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Predictive only | Tables in, numbers out | Cheap and precise; people receive no reasons |
> | Generative reads, predictive calculates | Important information lies in text | Better predictions; two versions to coordinate |
> | Predictive calculates, generative explains | People decide on the basis of proposals | Better use; explanation must be checked |

<a id="sec-demand-forecasting-fresh-food"></a>

## 9.6 Worked Example — Demand Forecasting for Fresh Food

**Context and constraints.** The retailer orders about 2,000 fresh products for each of its 220 stores every day. Fourteen planners prepared the quantities with spreadsheets. Waste amounted to 7.8% of sales. Empty shelves were estimated but not measured. Orders had to be sent by 05:00, and sales data were complete at 02:00. The forecast had to cover three days. The enterprise had decided to build its own model on bought infrastructure, because fresh food is part of its core.

**Alternatives considered.** Three approaches were compared over 26 past weeks.

<a id="tbl-9-5"></a>



Table 9.5: Forecasting approaches compared for fresh food

| Option | Error | Reason for the decision |
|:---|:---|:---|
| Same weekday, corrected for promotions | 21% | Kept as benchmark and substitute |
| Foundation model for time series, no training | 18% | Rejected for now: weak on promotions, used for new products |
| Decision trees over all stores and products | 15% | Chosen |



**Outcome.** Each night, the system calculates 1.3 million quantities, with three quantiles each. The run takes 70 minutes. A rule layer turns them into orders with package sizes and shelf space. Deviations above 20% go to planners with a reason. If the run fails, the benchmark supplies the quantities. The rollout proceeded in four steps from 12 to 220 stores; the 40 acquired stores came in the last step. <a href="#fig-9-6">Figure 9.6</a> shows the nightly path to orders by 05:00, the correction for goods that sold out early, and the planner who sees every deviation above 20%.



<a id="fig-9-6"></a>

![The nightly path and the correction for empty shelves](../../assets/diagrams/rendered/ch09-retailer-forecast.png)

*Figure 9.6: The nightly path and the correction for empty shelves*



**Costs and measures.** Development cost 520,000 euros, and operation costs 6,000 euros a month. In the pilot with 12 stores, waste fell from 7.8% to 6.1% of sales. The error was 15%, compared with 22% for the planners. Three planners moved to other tasks, and the remaining eleven treat the exceptions.

**Failure scenario.** After four months in 60 stores, the project was considered the best in the portfolio. Waste had fallen to 5.4%, and the error to 13%. Then a store manager wrote to the head of the bakery department. Customers kept complaining that there was no rye bread after four in the afternoon. The manager had raised the quantity by hand several times, and the system had lowered it again the following week. The team checked: the forecast for rye bread in this store was 22, and 22 had been sold. It was perfect.

An analyst compared sales with the times of the last sale of the day. For 9% of all combinations of store and product, the last piece had regularly been sold before 17:00. The stores close at 21:00. The model had learned from sales, and it could not see the customers who left without bread. On a day with strong demand, 30 loaves were available, and all were sold. The model recorded “demand: 30”, although 38 people had wanted one. On a weaker day, 26 were sold. The average fell, the order fell, and even fewer could be sold. The forecast had made itself come true. Falling waste and a falling error were the two signs of success, and both also result from empty shelves.

For the retailer, this had cost an estimated 340,000 euros of margin in four months, more than the waste avoided. Three changes followed. Sold-out periods are recognized from the time of the last sale. Demand is then estimated from the course of comparable days. In 2% of the combinations, slightly more is ordered at random to observe real demand. A new measure stands beside waste: the share of opening hours in which a product was available. With the corrected data, the measured error rose from 13% to 16%, and the forecast was better than ever. Waste settled at 6.0%, and availability rose from 88% to 95%. In the quarterly report, the project team wrote a sentence that was not easy for it: “Our best figures were our worst weeks.”

> [!NOTE]
>
> ### Review Checklist — Predictive ML Solutions
>
> - □ Horizon and level of detail follow from a named decision.
> - □ A simple method serves as benchmark and as substitute.
> - □ The system predicts a range, and the quantile follows from the costs.
> - □ Tests use only the knowledge that existed at the time.
> - □ Data were checked for effects of the system itself, such as sold-out periods.
> - □ Known rules stand as filters beside the model.
> - □ Thresholds are chosen with a table of consequences per 1,000 cases.
> - □ Error rates were compared between groups of people, stores or products.
> - □ The way of calculating matches the time available for a reaction.
> - □ Generated explanations are checked against the calculated contributions.
> - □ Measures for selected people are based on a measured effect, and a random group checks it.

*Developed as a case:* [Our best figures were our worst weeks](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/fresh-food-forecast/index.html).

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- A forecast is as good as the decision that it improves.
- Without a simple benchmark, a measure of accuracy says nothing.
- The right order quantity is rarely the middle of the forecast.
- Rankings learn from what they have shown, and need room for exploration.
- For rare cases, most alarms are false, even with an accurate model.
- Batch processing is sufficient more often than is claimed.
- Predictive models calculate, and generative ones understand and explain.
- A measure is aimed at those whom it changes, and not at those who act anyway.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  Why should orders not simply equal the most probable value (<a href="#sec-forecasting-architecture">Section 9.1</a>)?
2.  What must be recorded besides clicks so that a ranking can learn (<a href="#sec-recommendation-ranking">Section 9.2</a>)?
3.  How can a model that is right in 99% of cases mostly raise false alarms (<a href="#sec-classification-anomaly">Section 9.3</a>)?
4.  Which question decides between batch and streaming (<a href="#sec-batch-online-streaming">Section 9.4</a>)?
5.  Which two measures improved because shelves were empty (<a href="#sec-demand-forecasting-fresh-food">Section 9.6</a>)?

<a id="sec_9_8"></a>

## 9.8 Further Reading

<!-- library:further-reading ch09 -->

- Hyndman, R. and Athanasopoulos, G. *Forecasting: Principles and Practice*, 3rd ed. OTexts, 2021.
- Makridakis, S., Spiliotis, E. and Assimakopoulos, V. “M5 Accuracy Competition: Results, Findings, and Conclusions”. *International Journal of Forecasting*, 38(4), 2022.
- Ansari, A. F. et al. “Chronos: Learning the Language of Time Series”. *Transactions on Machine Learning Research*, 2024.
- Covington, P., Adams, J. and Sargin, E. “Deep Neural Networks for YouTube Recommendations”. *ACM Conference on Recommender Systems*, 2016.
- Kohavi, R., Tang, D. and Xu, Y. *Trustworthy Online Controlled Experiments*. Cambridge University Press, 2020.
- Huyen, C. *Designing Machine Learning Systems*. O’Reilly Media, 2022.
- Lakshmanan, V., Robinson, S. and Munn, M. *Machine Learning Design Patterns*. O’Reilly Media,
  2020. 
- Lundberg, S. and Lee, S.-I. “A Unified Approach to Interpreting Model Predictions”. *Advances in Neural Information Processing Systems 30*, 2017.
- Athey, S., Keleher, N. and Spiess, J. “Machine Learning Who to Nudge: Causal vs Predictive Targeting in a Field Experiment on Student Financial Aid Renewal”. arXiv 2310.08672, 2024.

<!-- /library -->

---

← [8. Integration and Tool Architecture](ch08-integration-and-tool-architecture.md) · [Contents](../../README.md) · [10. Agent Architecture Patterns](ch10-agent-architecture-patterns.md) →
