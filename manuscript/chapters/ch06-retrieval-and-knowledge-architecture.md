← [5. Data Architecture for AI Systems](ch05-data-architecture-for-ai-systems.md) · [Contents](../../README.md) · [7. Context Architecture](ch07-context-architecture.md) →

<a id="sec-retrieval-knowledge"></a>

# 6. Retrieval and Knowledge Architecture

A grounded assistant can only be as good as the passage it is shown. If the right paragraph is missing, the best model has two possibilities: it admits that it does not know, or it invents something. Most errors in such systems are therefore errors of search. They are nevertheless looked for in the model, since the model is the part that speaks. The paper by Patrick Lewis and others in 2020 gave the pattern its name, retrieval-augmented generation. The craft behind it is older and comes from libraries and search engines. This chapter follows the path of a text from the document to the answer. It covers reading and dividing, embeddings and indexes, and combined search with reranking. It shows when graphs and tables are the better memory, and how permissions, freshness and citations are secured. The closing case returns to the store procedures of the second chapter and to a column heading that disappeared.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Answers must be based on documents of the enterprise.
> - The assistant says “I do not know”, although the text exists.
> - Tables, product codes or names are not found reliably.
> - Different users may see different documents.
> - The team changes the instruction for weeks, and the quality does not improve.

> [!TIP]
>
> ### Key Takeaway
>
> Measure search separately from the answer. Divide documents along their structure, search by words and by meaning together, and let a reranker choose the few best passages. Enforce permissions in the search and never in the instruction. Every statement leads back to a valid source.

<a id="sec-ingestion-chunking"></a>

## 6.1 Ingestion and Chunking

Before a text can be found, it has to be read and divided. This section treats the step in which most knowledge is lost without anyone noticing.

At software level, the *AI Software Engineering Handbook* covers documentation that agents can use in [Section 13.2](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch13-context-engineering-for-codebases.md#sec-documentation-agents). <a href="#fig-6-1">Figure 6.1</a> shows that a passage is published only when it can be understood alone, after dividing along headings and adding context.



<a id="fig-6-1"></a>

![From a document to passages that can stand alone](../../assets/diagrams/rendered/ch06-ingestion.png)

*Figure 6.1: From a document to passages that can stand alone*



<a id="sec_6_1_1"></a>

### 6.1.1 Reading Documents Correctly

**Definition.** Extraction converts a file into text with its structure: headings, paragraphs, lists, tables and images.

**Purpose.** It preserves the meaning that lies in the arrangement on the page.

**What it includes.** A tool for each format. Web pages and text formats are easy, presentations and scanned files difficult. Recognition of columns, headers and footers. Tables as tables with their headings and not as a sequence of numbers. Descriptions for images that carry information. Optical recognition for scans, with a value for confidence. A visual check of 30 random pages for each type of document: original on the left, extracted text on the right.

Extraction tools fall into two kinds. Libraries run on the enterprise’s own machines, often with small models for layout and tables. Services of cloud and model providers do the same behind an interface and are billed per page.

<a id="tbl-6-1"></a>



Table 6.1: Market examples of document readers (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Libraries run in house | <span data-product="docling">Docling</span>, <span data-product="marker">Marker</span>, <span data-product="mineru">MinerU</span>, <span data-product="unstructured">Unstructured</span> | Documents stay inside; layout, tables and formulas as Markdown or JSON; quality depends on the hardware and the models chosen |
| Extraction services | <span data-product="amazon-textract">Amazon Textract</span>, <span data-product="azure-document-intelligence">Azure Document Intelligence</span>, <span data-product="google-document-ai">Google Document AI</span>, <span data-product="llamaparse">LlamaParse</span> | Nothing to operate; forms, handwriting and many languages; pages leave the enterprise and are paid per page |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The licences need a look. Docling is under the MIT licence and Unstructured under Apache 2.0. The code of Marker is under Apache 2.0, but its model weights are free only for research, personal use and small companies. MinerU adds conditions to Apache 2.0 for very large users and for services offered to third parties. No tool reads every document well: the check of 30 pages decides, not the name of the tool.

**Why it is needed.** Extraction errors are silent. The text looks like text, only the second column has been mixed with the first. The search finds the passage, and the model makes sense of the confusion. Whoever has never compared the extracted text with the original searches for the error at the wrong end. The check of 30 pages takes an hour and often decides the success of the project.

<a id="sec_6_1_2"></a>

### 6.1.2 Dividing into Passages

**Definition.** Chunking divides a document into passages that are embedded, found and shown to the model individually.

**Purpose.** It produces units that answer a question without dragging along everything else.

**What it includes.** Three methods. Fixed length with overlap is simple and cuts through sentences and tables. Division along the structure follows headings and sections. Division by meaning looks for changes of subject and costs more. The size is a compromise: small passages are found precisely, large ones explain more. A common solution searches with small passages and gives the model the surrounding section. Typical starting values are 200 to 500 words. They are then tested with evaluation cases.

<a id="tbl-6-2"></a>



Table 6.2: Division into passages by document type

| Document type | Division | Attention to |
|:---|:---|:---|
| Policy, manual | By section | Exceptions that stand in the next section |
| Table | Whole, or by row with headings | Headings and units in every part |
| Frequent questions | One pair per passage | Question and answer stay together |
| Product data | By product and property | Identifier in every passage |
| Minutes, e-mails | By topic or message | Date, author, validity |



**Why it is needed.** The rule is in one passage, and “This does not apply to opened packages” in the next. The search finds the first, and the assistant gives a wrong answer with a correct quotation. No later step can repair this. The boundary of a passage is a decision about what the system may take out of its context.

<a id="sec_6_1_3"></a>

### 6.1.3 Passages with Their Context

**Definition.** Contextual enrichment adds information to a passage that is missing when it stands alone.

**Purpose.** It makes a passage understandable and findable.

**What it includes.** Title of the document and path of headings in front of the text. Product, country and period of validity. A sentence that explains the place of the passage in the document, generated by a model at ingestion. Anthropic described this method in 2024 as contextual retrieval and reported clearly fewer failed searches in its tests. Questions that the passage answers, as additional text for the search. The original remains unchanged, and only the original is quoted.

**Why it is needed.** “The period is 14 days.” This is a passage from a real manual. 14 days for what, in which country, since when? The author did not need to say it, for the heading stood three lines above. After the division, the sentence is an orphan. A line with its origin costs almost nothing and is one of the most effective improvements.

<a id="sec_6_1_4"></a>

### 6.1.4 Attributes

**Definition.** Attributes are structured information about a passage that serves for filtering, ordering and citing.

**Purpose.** They allow the search to exclude what can be excluded with certainty.

**What it includes.** Source, version, owner, language, country, area, valid from and until, confidentiality, type of document. Preference for attributes from the source system over those guessed by a model. A small number that is maintained reliably. Mandatory attributes, without which a passage is not published. Use as a filter before the search, for instance “Austria, valid today, stores”.

**Why it is needed.** Similarity knows no dates and no borders. The rule for Austria and that for Spain are almost identical in wording and are therefore neighbours in the index. The difference of 14 or 30 days does not change the similarity. A filter by country solves with certainty what the best embedding can only do by chance.

<a id="sec_6_1_5"></a>

### 6.1.5 What Does Not Belong in the Index

**Definition.** Selection determines which documents are excluded because they would harm the quality of the answers.

**Purpose.** It reduces contradictions and keeps the search precise.

**What it includes.** Exclusion of drafts, copies, withdrawn versions and personal files. Detection of near duplicates. Values that change daily remain in their system and are queried there. A rule for old documents: relevant only with a period of validity. A list of excluded groups with reasons, reviewed with the owners. The number of documents is not a target.

**Why it is needed.** In search engines for people, a superfluous hit does no harm: the reader scrolls on. A model reads all five passages and takes them seriously. An outdated passage among them can overturn the answer. A smaller collection, maintained by owners, regularly beats a larger one that nobody maintains.

**Example.** The store procedures comprised 640 pages in the selected scope. The first ingestion used a fixed length of 400 words and produced 2,900 passages. A check of 40 passages showed that 11 began or ended in the middle of a table or a list. The team then used division along headings and treated 214 tables separately. The result was 3,300 passages with the path of headings, area and validity. The right passage was among the first five in 79% of the test questions, up from 64%. Neither the model nor the search had been changed.

> [!WARNING]
>
> ### Common Pitfall
>
> The default setting of the framework. A tool offers “1,000 characters with 200 overlap”, and nobody looks at the result. Print 40 passages on paper and read them. Would a new colleague understand each one without the rest of the document? If not, the model will not either.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the method of division.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed length with overlap | Plain text without structure, quick start | Simple; cuts tables and exceptions |
> | Along the structure | Maintained documents with headings | Usually the best result; needs good extraction |
> | Small passage, large context | Precise questions, long explanations | Accurate search and full context; more text for the model |

<a id="sec-embeddings-indexes"></a>

## 6.2 Embeddings and Indexes

Search by meaning translates texts into numbers. This section explains the principles to the extent that an architect needs them for decisions. <a href="#fig-6-2">Figure 6.2</a> shows that questions and passages go through the same embedding model, and that filters on country, validity and rights apply before the nearest passages are found.



<a id="fig-6-2"></a>

![Questions and passages in the same space](../../assets/diagrams/rendered/ch06-embedding.png)

*Figure 6.2: Questions and passages in the same space*



<a id="sec_6_2_1"></a>

### 6.2.1 What an Embedding Expresses

**Definition.** An embedding is a vector that represents the meaning of a text, so that similar texts lie close together.

**Purpose.** It finds passages that say the same in other words.

**What it includes.** An embedding model that converts texts up to a certain length. A measure of distance, usually the angle. The same model for questions and passages, often with different markings for the two. Karpukhin and others showed in 2020 that such a dense search can find passages for questions better than the classical word search. Its limits: exact codes, rare names, numbers and negations are represented weakly. “With receipt” and “without receipt” lie close together.

**Why it is needed.** The customer writes “The thing makes a noise”, and the manual says “acoustic irregularities during operation”. Word search finds no connection. An embedding does. At the same time, it finds article 4711 when asked for article 4712, because both are “an article number”. Whoever understands this property does not use it for everything.

<a id="sec_6_2_2"></a>

### 6.2.2 Choosing an Embedding Model

**Definition.** The choice of the embedding model determines languages, passage length, cost and quality of the search by meaning.

**Purpose.** It selects a model with the enterprise’s own questions rather than by a ranking.

**What it includes.** Public comparisons as a first filter. BEIR compared search methods on 18 data sets from different fields and showed that results from one field transfer poorly to another. Then a test with 200 pairs of question and passage from your own users. Criteria: languages, including a question in one language and a passage in another; maximum length; size of the vector; location; price; possibility of self-hosting. Two or three candidates are enough.

<a id="tbl-6-3"></a>



Table 6.3: Market examples of embedding models (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Embedding models as a service | <span data-product="cohere-embed">Cohere Embed</span>, <span data-product="gemini-embedding">Gemini Embedding</span> (Google), <span data-product="openai-embeddings">OpenAI embeddings</span>, <span data-product="voyage-ai">Voyage AI</span> (MongoDB) | Called through an interface and paid per token; passages leave the enterprise; the provider can retire a version |
| Open-weight embedding models | <span data-product="bge-m3">BGE-M3</span>, <span data-product="multilingual-e5">Multilingual E5</span>, <span data-product="nomic-embed">Nomic Embed</span>, <span data-product="qwen3-embedding">Qwen3 Embedding</span> | Run in house on modest hardware; many languages; the enterprise keeps the version as long as it likes |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The families change their versions several times a year, and each new version needs a new index (<a href="ch05-data-architecture-for-ai-systems.md#sec_5_3_4">Section 5.3.4</a>). An open-weight model that the enterprise hosts stays the same until the enterprise decides otherwise; a service can withdraw a version with some months of notice. Both kinds appear near the top of public comparisons, which is why the enterprise’s own 200 pairs decide.

**Why it is needed.** The first place in a ranking was achieved with English encyclopedia articles. The retailer searches in Portuguese instructions for ovens. In its own test, a model from the middle of the list was in front, and it cost a fifth. The test took two days, and it is repeated at each change.

<a id="sec_6_2_3"></a>

### 6.2.3 Approximate Search

**Definition.** Approximate search finds most of the nearest vectors very quickly without comparing all of them.

**Purpose.** It makes search in large collections possible within milliseconds.

**What it includes.** The most widespread structure is a graph with several levels, called HNSW, published by Yury Malkov and Dmitry Yashunin. Parameters determine the balance between accuracy, memory and speed. Measurement of the share of true neighbours that are found, compared with an exact search on a sample. Attention to filters: if only a few passages meet the condition, the graph may miss them. For up to about 50,000 passages, exact search is often fast enough.

The algorithms are available in four kinds of product. Which kind fits depends less on speed than on where the data already lives and who operates it.

<a id="tbl-6-4"></a>



Table 6.4: Market examples of vector search (December 2026)

| Kind | Examples | Fits when |
|:---|:---|:---|
| Extension of an existing database | <span data-product="mongodb-atlas-vector-search">MongoDB Atlas Vector Search</span>, <span data-product="oracle-ai-vector-search">Oracle AI Vector Search</span>, <span data-product="pgvector">pgvector for PostgreSQL</span> | Passages and attributes already live there; filters with joins |
| Search engine with vectors | <span data-product="elasticsearch">Elasticsearch</span>, <span data-product="opensearch">OpenSearch</span>, <span data-product="vespa">Vespa</span> | Words and meaning in one query (<a href="#sec-hybrid-reranking">Section 6.3</a>) |
| Dedicated vector database | <span data-product="lancedb">LanceDB</span>, <span data-product="milvus">Milvus</span>, <span data-product="pinecone">Pinecone</span>, <span data-product="qdrant">Qdrant</span>, <span data-product="weaviate">Weaviate</span> | Very large indexes, many collections |
| Service of a cloud platform | <span data-product="amazon-s3-vectors">Amazon S3 Vectors</span>, <span data-product="azure-ai-search">Azure AI Search</span>, <span data-product="google-vector-search">Vector Search in Google Cloud</span> | Little operation, data in that cloud |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

An extension of the existing database keeps passages next to the data they describe, and permission filters can use ordinary joins; its limit is scale. Search engines combine word search and vector search in one query, which suits most document retrieval. Dedicated vector databases scale furthest and offer the most index types, and they add one more system to run and to secure. Cloud services remove operation and tie the index to one cloud. For a first system, the kind that the team already operates is usually the right answer.

**Why it is needed.** The word “approximate” is easily overlooked. In an index with strict filters, a search returned three hits, although 40 passages met the condition. The team had suspected the embedding for a week. A comparison with an exact search on 100 questions shows such losses immediately.

<a id="sec_6_2_4"></a>

### 6.2.4 Size and Cost of an Index

**Definition.** The size of an index follows from the number of passages, the length of the vectors and the additional structures.

**Purpose.** An estimate prevents surprises in memory and price.

**What it includes.** A simple calculation: a vector with 1,024 numbers of four bytes needs about 4 kilobytes. One million passages thus need about 4 gigabytes, plus the graph and the texts. Shorter vectors or compressed numbers reduce this to a fraction with little loss. The cost of computation occurs once per passage and again at each change of model. The cost of the search per question is usually negligible beside the model that answers.

**Why it is needed.** Teams fear the size of the index and save on the wrong point. For 3,300 passages, the vectors need about 13 megabytes, no more than a few photographs. For 50 million product texts, the calculation looks different, and compression decides about the platform. The calculation fits on a slip of paper and should be done before the choice of product.

<a id="sec_6_2_5"></a>

### 6.2.5 Several Indexes or One

**Definition.** The division of indexes determines which collections are searched together and which separately.

**Purpose.** It separates what must not be mixed and avoids unnecessary fragmentation.

**What it includes.** Reasons for separation: different owners, confidentiality, embedding models or rhythms of change. Reasons for sharing: questions across areas and common maintenance. Attributes instead of separate indexes where a filter is sufficient. Selection of the index by a rule or a classification of the question. A separate index for each tenant if the law or a contract demands it. A register of indexes with owner and purpose.

**Why it is needed.** An index for everything is convenient until the personnel department joins in. An index for each document type forces the system to guess where to search. The boundary should follow ownership and confidentiality, just as with any other data. The format of the file is not a good reason.

**Example.** The team compared three embedding models with 220 questions from stores. Of these, 40 were in a language other than that of the passages. The strongest model of the public ranking reached 81% among the first five for questions in the same language and 52% for the others. A multilingual model reached 80% and 75%. The third was cheaper and reached 74% and 70%. The multilingual one was chosen. The test also revealed 17 questions that no model answered, all with article numbers or names of devices. They became the starting point for combined search.

> [!WARNING]
>
> ### Common Pitfall
>
> Similarity as a measure of truth. A value of 0.83 is displayed as “83% relevant” or used as a fixed limit for refusing. The number has no absolute meaning and shifts with every model. Use it only for ordering. Whether a passage answers the question must be judged by a reranker or by the model itself.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the search by meaning is operated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Embedding from the provider, index in the database | Normal confidentiality, moderate volume | Little operation; dependence on the life of the model |
> | Self-hosted embedding model | Confidential texts, very large volume | Independent and cheap per text; must be operated |
> | No search by meaning | Codes, fixed terms, small collection | Simple and explainable; fails with free wording |

<a id="sec-hybrid-reranking"></a>

## 6.3 Hybrid Search and Reranking

No single search method masters all questions. This section combines methods and explains how five good passages emerge from a hundred candidates. <a href="#fig-6-3">Figure 6.3</a> shows that two cheap searches find many candidates, that a reranker reads 30 to 100 of them, and that only 3 to 8 reach the model.



<a id="fig-6-3"></a>

![Many candidates cheaply, a few passages carefully](../../assets/diagrams/rendered/ch06-hybrid.png)

*Figure 6.3: Many candidates cheaply, a few passages carefully*



<a id="sec_6_3_1"></a>

### 6.3.1 Search by Words

**Definition.** Search by words finds passages that contain the terms of a question and weights rare terms more strongly.

**Purpose.** It hits exactly where meaning is too vague: codes, names, technical terms.

**What it includes.** The method BM25, used in search engines for decades. Treatment of the language: word forms, compounds, spelling. Lists of synonyms for terms of the enterprise. Fast, cheap and explainable, since it is visible which word was found. No understanding of paraphrases. In the BEIR comparison, this old method proved to be a strong baseline that several neural methods did not beat outside their own field.

**Why it is needed.** “Error E47” is a question that an employee asks with a queue in front of the oven. Search by meaning returns general advice on errors. Search by words returns the line with E47. Because embeddings are newer, word search is often left out entirely, although it often answers questions with codes and part names best.

<a id="sec_6_3_2"></a>

### 6.3.2 Combining the Results

**Definition.** Hybrid search runs several methods in parallel and merges their lists of hits into one.

**Purpose.** It combines the strengths without having to decide in advance which method suits a question.

**What it includes.** Merging by rank rather than by value, since the values of the methods are not comparable. The usual method, reciprocal rank fusion, was described by Cormack, Clarke and Büttcher in 2009. A passage that ranks high in both lists rises to the top. Weights for the methods can be determined with evaluation cases. Filters apply to both. The additional effort is small, and many databases offer the function ready-made.

**Why it is needed.** The alternative is a rule that decides whether a question is “more a code or more a meaning”. This rule is wrong precisely with mixed questions: “What does E47 mean when the door is stuck?” Merging does not need to decide. It is among the few improvements that help almost always and harm almost never.

<a id="sec_6_3_3"></a>

### 6.3.3 Reranking

**Definition.** A reranker reads question and passage together and orders the candidates by how well they answer.

**Purpose.** It makes a careful selection from a rough one.

**What it includes.** A small specialized model that evaluates 30 to 100 candidates. More accurate than the comparison of vectors, since it sees both texts at the same time. An additional 50 to 200 milliseconds and low cost. Selection of the best three to eight passages. A minimum below which the system says that it has found nothing. In contrast to the similarity value, this limit can be calibrated with cases.

**Why it is needed.** The right passage is often in place 14. Those who give the model 20 passages for safety pay for them with every question, and the answers become worse because of the noise. With a reranker, the passage moves to place two, and five passages suffice. Cost and quality improve at the same time, which is rare.

<a id="sec_6_3_4"></a>

### 6.3.4 Improving the Question

**Definition.** Query transformation changes the user’s question before the search so that it finds more suitable passages.

**Purpose.** It bridges the distance between how people ask and how documents are written.

**What it includes.** Completion from the conversation: “And in Spain?” becomes a full question. Division of a double question into two searches. Translation into the language of the documents. Additional wordings. Recognition of filters: “yesterday”, “in our store”. A small model does this in a few hundred milliseconds. The original question remains the basis of the answer. In more demanding cases, the model decides itself whether to search again (<a href="#sec_6_3_6">Section 6.3.6</a>).

**Why it is needed.** In a conversation, the second question is rarely complete. “And without a receipt?” contains no word that leads to the returns of electronic goods. Without completion, the assistant answers well once and then badly. The error is found quickly if evaluation cases also contain conversations and not only single questions.

<a id="sec_6_3_5"></a>

### 6.3.5 Measuring Search Separately

**Definition.** Retrieval evaluation measures whether the right passages are found, independently of the final answer.

**Purpose.** It shows whether to work on the search or on the model.

**What it includes.** For each test question, the passages that contain the answer, marked by an expert. Two main measures: the share of questions with the right passage among the first five, and its average place. The share of superfluous passages. Evaluation by language, document type and kind of question. Questions without an answer in the collection, for which nothing should be found. Methods such as RAGAS and ARES measure additional aspects with the help of models. Their judgement must be checked against people (<a href="ch14-evaluation-architecture.md#sec-evaluation-architecture">Chapter 14</a>).

<a id="tbl-6-5"></a>



Table 6.5: Search and answer measured separately: where to work

| Search              | Answer          | Work on                                |
|:--------------------|:----------------|:---------------------------------------|
| Right passage found | Correct         | Nothing                                |
| Right passage found | Wrong           | Instruction, model, amount of context  |
| Not found           | “I do not know” | Search, or knowledge is missing        |
| Not found           | Wrong           | Both: search and the rule for refusing |



**Why it is needed.** Without this measurement, every improvement is an experiment in the dark. The table divides failures into four groups, and each has a different repair. In the retailer’s grounded assistants, about 70% of the wrong answers came from the lower half. Teams that only looked at the final answer had worked on the instruction for weeks.

<a id="sec_6_3_6"></a>

### 6.3.6 Searching in Rounds

**Definition.** Agentic retrieval lets a model plan several searches, judge the results and search again if something is missing.

**Purpose.** It answers questions for which one search cannot be enough.

**What it includes.** The model divides the question into parts and chooses a source for each: documents, a table, a current value from a system. Independent parts are searched at the same time. After each round, a small model judges whether the passages suffice, and it names the gap. The next search looks for the gap and does not repeat the question.

Three limits end the search: enough was found, the number of rounds is reached, or the budget for time and tokens is used up. The guidance of one cloud provider names two to three rounds for most tasks. If the limit comes first, the answer says what is missing (<a href="#sec_6_5_4">Section 6.5.4</a>). The permissions of <a href="#sec_6_5_1">Section 6.5.1</a> apply in every round and for every source.

A simple question takes the direct way. A rule or a small model sorts the questions beforehand. Both ways are measured on the same cases: passages found, rounds, time and cost per answer. The second round is kept only if it finds something new. If it rarely finds anything new, the first search needs work and not a third round.

**Why it is needed.** “May I return the mattress that I bought in Lyon at my store in Turin?” This question needs the rule for mattresses, the rule for France and the rule for returns abroad. The first round finds the rules for mattresses and for France. The check notices that nothing covers a return in another country, and a second round looks for exactly this. Without it, the model fills the gap with great confidence. The answer takes two seconds longer.

**Example.** The store team measured the individual steps with 240 cases. Search by meaning alone brought the right passage among the first five in 80% of cases. Search by words alone reached 69%. Both together reached 88%, and with a reranker 94%. Completing questions from the conversation helped only for follow-up questions, from 61% to 90%. The entire search took 210 milliseconds. The model took 1.6 seconds afterwards. The order in which the steps were introduced followed the gain per week of work.

> [!WARNING]
>
> ### Common Pitfall
>
> More passages as the answer to bad search. If the right text is missing among five, the team takes 30. The measure for finding rises, but the measure for correct answers does not. The model now has to do the search itself among noise, and each question costs six times as much. Improve the order before you increase the amount.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Determine the depth of the search for a use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One method, few passages | Small and uniform collection | Fast and cheap; weak with mixed questions |
> | Hybrid with reranker | Standard for documents of the enterprise | Best ratio of effort and quality; three parts to run |
> | Search in several rounds by the model | Research, questions with several parts | Higher quality in hard cases; seconds more, variable cost |

<a id="sec-graphs-structured"></a>

## 6.4 Graphs and Structured Knowledge

Not all knowledge consists of paragraphs. This section shows when tables, databases and graphs answer better than similar texts. <a href="#fig-6-4">Figure 6.4</a> shows that each type of question needs its own kind of memory, and that the answer marks where its facts came from.



<a id="fig-6-4"></a>

![The type of question decides on the type of memory](../../assets/diagrams/rendered/ch06-structures.png)

*Figure 6.4: The type of question decides on the type of memory*



<a id="sec_6_4_1"></a>

### 6.4.1 Questions that Text Search Cannot Answer

**Definition.** Structural questions ask for quantities, comparisons, relationships or completeness instead of the content of a passage.

**Purpose.** Recognizing them prevents text search from being used where it must fail.

**What it includes.** Counting: “How many stores have this oven?” Completeness: “Which products contain nuts?” Comparison: “Which supplier delivers faster?” Chains of relationships: “Which menus are affected by the recall of this flour?” Overview: “What are the main topics of the complaints?” For each group, a different path from the table. A classification of incoming questions, and an honest refusal for those without a path.

<a id="tbl-6-6"></a>



Table 6.6: Question types and the memory that suits them

| Question type | Suitable memory | Way |
|:---|:---|:---|
| What does the rule say? | Passages | Hybrid search |
| How many, how much? | Database | Prepared query |
| Which ones, completely? | Database with attributes | Filter, not similarity |
| What depends on what? | Graph | Follow relationships |
| What is it about overall? | Summaries | Prepared at several levels |



**Why it is needed.** The search returns the five most similar passages. If 23 products contain nuts, the answer names five and sounds complete. This is not a weakness of the method but a wrong use. For allergens, it is dangerous, and that is why the retailer’s assistant takes them only from the database.

<a id="sec_6_4_2"></a>

### 6.4.2 Access to Tables and Databases

**Definition.** Structured access answers a question through a query to a database instead of a search in texts.

**Purpose.** It provides exact and complete values.

**What it includes.** Two ways. Prepared queries with parameters: the model selects “stock of an article in a store” and fills in article and store. Generated queries: the model writes the query itself, based on a description of the tables. The first way is limited and safe. The second is flexible and needs a read-only account, a restricted view, limits for rows and time, and a display of the query. The result returns to the model as a small table with units and date.

**Why it is needed.** The freely generated query impresses in every demonstration. In operation, it joins two tables with a similar name and provides a plausible number that is wrong. For recurring questions, a prepared query is better. For analysts who can read and check the query, the free way is a real gain. The architecture may offer both, for different users.

<a id="sec_6_4_3"></a>

### 6.4.3 Knowledge Graphs

**Definition.** A knowledge graph stores objects and their named relationships, such as product, ingredient, supplier and recipe.

**Purpose.** It answers questions that lead across several steps from one object to another.

**What it includes.** A model of the few types and relationships that are really asked about. Unique identifiers. Data from leading systems where possible, from texts only with examination. Queries along relationships. Combination with passages: the graph finds the objects, the text explains them. An owner for the model of the graph. The effort for building and maintaining is high, particularly if relationships must be extracted from texts.

**Why it is needed.** A recall concerns a batch of flour. Which bread, which bakery, which stores and which customers? No paragraph contains this answer. Relationships in databases contain it. Often the graph already exists in the form of tables, and only the path through them is missing. A new graph product is then the second question and not the first.

<a id="sec_6_4_4"></a>

### 6.4.4 Summaries at Several Levels

**Definition.** Hierarchical summaries condense a collection in advance, from passages through groups of topics to an overview.

**Purpose.** They answer questions about the whole that no single passage can answer.

**What it includes.** Grouping of related passages. A summary for each group, then one of the groups. With the question, the appropriate level is chosen. The approach called GraphRAG by Darren Edge and others builds a graph of entities from the texts and summarizes its communities. Its authors report more comprehensive answers to overview questions. The preparation needs many model calls and has to be repeated when texts change. Every statement keeps a reference to its origin.

**Why it is needed.** “What annoys our customers about delivery?” is a question for 12,000 texts. Five similar passages give five anecdotes. A prepared summary gives a picture with numbers. The method is expensive and therefore belongs to stable collections and recurring overview questions. It is not a replacement for ordinary search.

<a id="sec_6_4_5"></a>

### 6.4.5 Combining Kinds of Knowledge

**Definition.** Combined retrieval directs parts of a question to different memories and merges the results for the answer.

**Purpose.** It enables complete answers to questions that concern rules and facts at the same time.

**What it includes.** Recognition of the parts: rule from the documents, date of purchase from the order system, article group from the product database. Parallel queries. A clear marking in the context of what comes from where. A rule of priority for contradictions. Behaviour if one source does not respond: a partial answer with a note. A limit on the number of paths per question.

**Why it is needed.** “Can I still return these headphones?” needs the rule and the date of purchase. Customers do not know that these are two systems. An assistant that only cites the rule leaves the calculation to them. The value of the system often lies exactly at this seam between text and record.

**Example.** A manufacturer recalled a spice mixture. The quality department asked the assistant which of its own products were affected. It named four, with sources. A check in the recipe database found 19. The assistant had found the four product descriptions that mentioned the name of the mixture. The team then built a prepared query: from the ingredient through recipes and batches to the stores. It took six days, since all relationships already existed in two databases. Questions with “which” and “all” have since been directed to queries, and the assistant states when it cannot guarantee completeness.

> [!WARNING]
>
> ### Common Pitfall
>
> A graph because it is a graph. The enterprise extracts 400,000 relationships from documents with a model, and nobody knows how many are correct. Start with three questions that text search demonstrably cannot answer. Then check whether existing tables already contain the relationships.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the system obtains structured facts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Prepared queries | Recurring questions, external users | Exact and safe; new questions require development |
> | Generated queries | Experts who check the result | Flexible; errors look like results |
> | Knowledge graph | Many questions across several relationships | Powerful for chains; permanent maintenance |

<a id="sec-permissions-freshness-citations"></a>

## 6.5 Permissions, Freshness and Citations

A search that finds everything is not finished. This section secures that users see only what they may see, that it is still valid and that they can check it.

At enterprise level, the *Enterprise AI Governance Handbook* covers enterprise knowledge as an asset with owners in [Section 17.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch17-data-and-knowledge-foundations.md#sec-enterprise-knowledge-asset). <a href="#fig-6-5">Figure 6.5</a> shows the four conditions a passage must meet before it reaches the model, and that a failed condition leads to an honest refusal and a recorded gap.



<a id="fig-6-5"></a>

![Four conditions before a passage reaches the model](../../assets/diagrams/rendered/ch06-permission.png)

*Figure 6.5: Four conditions before a passage reaches the model*



<a id="sec_6_5_1"></a>

### 6.5.1 Permissions in the Search

**Definition.** Permission-aware retrieval returns only passages that the asking person may read in the source system.

**Purpose.** It prevents the assistant from becoming the back door to confidential documents.

**What it includes.** Permissions as attributes of each passage, taken from the source. Identity of the user in every search, set by the application and not by the model. Filter before the search and not after the answer. Updating of rights within a defined time, for sensitive collections immediately. A check with test users: does a person without the right find anything? Behaviour in the event of a refusal: no hint that a document exists. [Section 20.2 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-securing-models-retrieval) treats the security of models, data and retrieval.

**Why it is needed.** The instruction “Do not reveal salary data” is a request to a model that has the data in front of it. A clever question circumvents it. What the model has never received, it cannot reveal. In addition, old folders often have rights that are too broad. The assistant makes this visible, as it finds what nobody had ever searched for.

<a id="sec_6_5_2"></a>

### 6.5.2 Freshness

**Definition.** Freshness is the time between a change in the source and its effect in the answers.

**Purpose.** It makes the promise about timeliness measurable.

**What it includes.** A target for each source: minutes for withdrawals, a day for manuals. Triggers through events instead of nightly complete runs, where it matters. Validity dates that take effect without a new run: a rule that applies from 1 January is found from 1 January. A regular comparison between source and index: number of documents, last change, deletions. A display of the date in the answer. An alarm when the update has not run.

**Why it is needed.** The update fails on a Friday, and the assistant continues to answer as if nothing had happened. It has no feeling that its knowledge is old. The stock of passages looks the same as on the previous day. Only a comparison from outside notices the difference, and it should be done before the first user does it.

<a id="sec_6_5_3"></a>

### 6.5.3 Citations

**Definition.** A citation connects a statement in the answer with the passage on which it is based.

**Purpose.** It allows people to check and the system to be checked.

**What it includes.** Identifiers of passages in the context, which the model must repeat. A check by code: does the identifier exist, and was the passage really in the context? A check of the content by a second model or by comparing numbers and names. A link that opens the document at the correct place, with version and date. No citation, no statement: sentences without support are removed or marked. Presentation in the language of the user, for example “Returns policy, section 4”.

**Why it is needed.** Models can also invent citations or attach a genuine one to a wrong statement. The mere presence of a link increases trust and must therefore be earned. In a check of 300 answers, 6% had a citation that did not support the statement. A comparison of numbers by simple code found half of them.

<a id="sec_6_5_4"></a>

### 6.5.4 Saying that Nothing Was Found

**Definition.** Justified refusal is the behaviour of a system that finds no sufficient passage and says so instead of guessing.

**Purpose.** It protects credibility and shows the enterprise its gaps.

**What it includes.** A limit from the reranker and a question to the model whether the passages are sufficient. A helpful message: what was searched, whom can one ask? Recording of the question for the owner of the area. A target for the share of refusals, with a lower and an upper limit. Test cases without an answer, at least 10% of the total. Distinction between “there is no rule” and “I have found no rule”.

**Why it is needed.** An assistant that always answers is wrong exactly where it matters. One that refuses too often is abandoned. The balance can only be set with cases for both sides. The list of refusals is also one of the most useful by-products: it shows which rules employees need and nobody has written down.

<a id="sec_6_5_5"></a>

### 6.5.5 Knowledge as a Product

**Definition.** Knowledge as a product means that a collection has an owner, quality targets, users and a process for improvement.

**Purpose.** It keeps the content good after the project has ended.

**What it includes.** An owner for each area with time for this task. Measures: answered questions, refusals, reported errors, age. A weekly list of the ten most frequent gaps. Writing rules that help people and machines: one topic per section, exceptions beside the rule, complete tables, dates. Feedback to authors on how their texts are used. A process for contradictions between areas. [Section 19.3 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_3) describes the authority of knowledge sources.

**Why it is needed.** After the introduction, the quality of a grounded system depends more on authors than on developers. Authors do not know this. In the retailer’s stores, the owner of cash processes received a list every Monday with five unanswered questions. After ten weeks, the refusals in this area had been halved. No line of code had been changed.

**Example.** Before extending the policy search to headquarters, the retailer ran a test with four accounts: trainee, buyer, HR employee and board assistant. The trainee’s account found passages from a reorganization plan. The assistant had worked correctly. The folder had been readable for all employees for three years, and nobody had known. The search was stopped for two weeks. An examination of 61 folders with broad rights led to 14 corrections. The test with four accounts has been part of every release ever since.

<a id="sec_6_5_6"></a>

### 6.5.6 Ready-Made Assistants over Documents

**Definition.** A ready-made assistant over documents is a finished product that ingests a collection, builds the index and answers questions with citations, without the enterprise building the pipeline of this chapter.

**Purpose.** It gives a team grounded answers in days and shows whether the collection is good enough before anything is built.

**What it includes.** Every such product contains the parts of Sections <a href="#sec-ingestion-chunking">6.1</a> to <a href="#sec-permissions-freshness-citations">6.5</a>: extraction, passages, embeddings, an index, search and citations. What differs is who decides about them and where they run. Open-source products are installed on the enterprise’s own servers, often with a model served in house (<a href="ch04-model-selection-and-sourcing.md#sec_4_4_2">Section 4.4.2</a>). Commercial products connect to the enterprise’s file stores, mail and tickets and respect their permissions. Choosing one means asking whether permissions are checked at query time (<a href="#sec_6_5_1">Section 6.5.1</a>), which parts can be configured, whether the index can be exported and how answers are evaluated.

<a id="tbl-6-7"></a>



Table 6.7: Market examples of ready-made assistants over documents (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source assistants run in house | <span data-product="anythingllm">AnythingLLM</span>, <span data-product="khoj">Khoj</span>, <span data-product="open-webui">Open WebUI</span>, <span data-product="ragflow">RAGFlow</span> | Installed in an hour, with local or hosted models; the enterprise operates them and checks their settings itself |
| Commercial assistants over enterprise content | <span data-product="glean">Glean</span>, <span data-product="notebooklm-enterprise">Gemini Notebook for business</span> (Google, formerly NotebookLM Enterprise) | Connectors to many business systems, permissions taken from the sources, operation by the provider |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The licences differ. AnythingLLM is under the MIT licence and RAGFlow under Apache 2.0; Khoj uses the AGPL, and Open WebUI uses a licence of its own that requires keeping its branding. A ready-made assistant is the right first step for a team, a department or a test of the collection. It becomes the wrong one when the answers feed a process, when several collections with different owners must be combined, or when the defaults for passages and search cannot be changed. Then the parts of this chapter are built, and the ready-made assistant has already shown which questions matter.

**Why it is needed.** Many projects begin by building a pipeline for a collection that nobody has yet looked at with a working assistant. A product installed in an afternoon shows within a week whether the documents answer the questions at all.

**Example.** Before funding a retrieval project for the buying department, the retailer installed an open-source assistant on one server with the 2,300 supplier documents. In two weeks, 19 buyers asked 640 questions. A third of the failed answers came from scanned contracts without text, which the project then put first. The assistant was switched off when the project went live.

> [!WARNING]
>
> ### Common Pitfall
>
> A technical user with all rights. The search reads with a service account because it is simpler, and the instruction is supposed to handle confidentiality. This works until somebody asks skilfully. Carry the identity of the user through to the index, even if it costs two weeks at the beginning.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where permissions are checked.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rights as attributes in the index | Many users, stable rights | Fast; changes of rights arrive with a delay |
> | Check in the source for each hit | Highly confidential, frequent changes | Always current; slower and dependent on the source |
> | Separate index per group | Few groups, strict separation | Simple proof; double content and maintenance |

<a id="sec-retrieval-store-procedures"></a>

## 6.6 Worked Example — Retrieval for Store Procedures

**Context and constraints.** The second chapter ended with a test run in which food safety reached only 65% correct answers. The pilot had begun with the other three topics. Food safety was to follow when its answers reached 97%, with none dangerous. The knowledge consisted of 118 pages on food safety. They contained 46 tables with temperatures, holding times and storage periods. Employees ask with a handheld device, often in a cold room, and need the answer within three seconds. The owner of food safety was ready to change documents, but had only one day a week.

**Alternatives considered.** Three ways were examined with the 116 food safety cases.

<a id="tbl-6-8"></a>



Table 6.8: Ways of retrieving store procedures compared

| Option | Correct | Reason for the decision |
|:---|:---|:---|
| Larger model, more passages | 74% | Rejected: does not solve the lost headings, 6× cost |
| Tables as images for a model that can see | 88% | Rejected: slow, citations imprecise |
| Tables as records with complete statements | 98% | Chosen |



**Outcome.** The 46 tables became 610 records. Each states product, process, value, unit, limit and source. A sentence is generated from each record by a template and not by a model: “Fresh poultry, storage in the cold room: at most 4 degrees Celsius.” Search uses these sentences, and the answer shows the value from the record. Rules in prose remained passages along headings. <a href="#fig-6-6">Figure 6.6</a> shows that the 46 tables became 610 records with value, unit and source, while the rules in prose stayed as passages.



<a id="fig-6-6"></a>

![Two forms of knowledge behind one question](../../assets/diagrams/rendered/ch06-retailer-retrieval.png)

*Figure 6.6: Two forms of knowledge behind one question*



**Costs and measures.** Conversion took nine days of work, including four for the expert, who checked every record. The share with the right passage among the first five rose from 68% to 99% for food safety. Of 116 cases, 114 were correct, and the two others were refusals. With this number, the uncertainty is still a few points, so the weekly sample continues to include food safety. The topic went live eight weeks after the others. The complete search for all four topics now costs less than 0.1 cents per question.

**Failure scenario.** The cause of the 65% had been the subject of three theories. The provider suspected the model, the developers the instruction, and the business the documents. The team printed the passages for ten failed cases and laid them on a table. The seventh sheet showed a column of numbers: “4, 7, 2, 2, −18”. It was the lower half of a table. The heading with “fresh poultry, dairy, minced meat, fish, frozen” had remained in the previous passage. The model had seen five temperatures without knowing to which goods they belonged. It had assigned them, plausibly and wrongly.

The same error existed in 31 of the 46 tables. The first sample of passages had shown cut tables, and tables had been kept whole since then. Long ones were still divided, and their second halves had no heading. Nobody had noticed, because the routine check counted only documents, passages and characters. All counts were right. No measure asked whether a passage could be understood on its own. For minced meat, the assistant had given seven degrees instead of two in one test. In a cold room, this would have been a danger to health.

The repair of the tables has been described. More important was a new step in the pipeline. For every new document, 20 passages are selected at random, and a model answers one question for each: “Can this be understood without the rest?” An expert looks at the passages with doubts. Every table must keep its headings, and publication fails otherwise. In the first run across all areas, the step found another 58 damaged passages, among them the bonus table of the returns area. The chief architect summed up the lesson in the review: “We had tested the answers for three months. In ten minutes, we would have seen the error in the text.”

> [!NOTE]
>
> ### Review Checklist — Retrieval and Knowledge Architecture
>
> - □ Extracted text was compared with the original for every document type.
> - □ Every passage can be understood alone, and tables keep their headings.
> - □ Country, validity and language are filters and not hopes.
> - □ The embedding model was chosen with real questions from users in all relevant languages.
> - □ Search by words and by meaning are combined, and a reranker selects the best.
> - □ Search is measured separately from the answer, by group of questions.
> - □ Questions about quantity and completeness go to a database.
> - □ Permissions take effect in the search with the identity of the user.
> - □ Freshness has a target per source, and deletions are checked.
> - □ Citations are verified, and the system may say that it found nothing.
> - □ Search in rounds has limits for rounds, time and cost, and it says what is missing.

*Developed as a case:* [Seven degrees for minced meat](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/food-safety-knowledge/index.html).

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- Most wrong answers of grounded systems are errors of search.
- Extraction and division determine what can be found at all.
- Embeddings find meaning, and word search finds codes and names; together they are strong.
- A reranker improves quality and lowers cost, because fewer passages are needed.
- Similarity cannot count, and it does not guarantee completeness.
- Permissions belong in the search and not in the instruction.
- After the release, quality depends mainly on the owners of the content.
- Hard questions need several searches, and a limit for the number of rounds.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  How do you check whether a passage has been divided well (<a href="#sec-ingestion-chunking">Section 6.1</a>)?
2.  Why does an embedding confuse two article numbers (<a href="#sec-embeddings-indexes">Section 6.2</a>)?
3.  What does it mean if the right passage was found and the answer is wrong (<a href="#sec-hybrid-reranking">Section 6.3</a>)?
4.  Which memory is suitable for “Which products contain nuts?” (<a href="#sec-graphs-structured">Section 6.4</a>)?
5.  Why had the checks of the ingestion not found the damaged tables (<a href="#sec-retrieval-store-procedures">Section 6.6</a>)?

<a id="sec_6_8"></a>

## 6.8 Further Reading

<!-- library:further-reading ch06 -->

- Lewis, P. et al. “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks”. *Advances in Neural Information Processing Systems 33*, 2020.
- Karpukhin, V. et al. “Dense Passage Retrieval for Open-Domain Question Answering”. *Conference on Empirical Methods in Natural Language Processing*, 2020.
- Thakur, N. et al. “BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models”. *NeurIPS Datasets and Benchmarks Track*, 2021.
- Cormack, G., Clarke, C. and Büttcher, S. “Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods”. *ACM SIGIR Conference*, 2009.
- Malkov, Y. and Yashunin, D. “Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs”. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 42(4), 2020.
- Edge, D. et al. “From Local to Global: A Graph RAG Approach to Query-Focused Summarization”. arXiv 2404.16130, 2024.
- Anthropic. “Introducing Contextual Retrieval”. 2024.
- Es, S. et al. “RAGAs: Automated Evaluation of Retrieval Augmented Generation”. *EACL System Demonstrations*, 2024.
- Alammar, J. and Grootendorst, M. *Hands-On Large Language Models: Language Understanding and Generation*. O’Reilly Media, 2024.
- Lakshmanan, V. and Hapke, H. *Generative AI Design Patterns*. O’Reilly Media, 2025.
- Amazon Web Services. *Well-Architected Framework: Agentic AI Lens*, practice AGENTPERF03-BP05.
  2026. 
- Microsoft. “Agentic retrieval in Azure AI Search”. Microsoft Learn, 2026.

<!-- /library -->

- Section 6.1 in the data trilogy: *Data Engineering Handbook*, [Section 21.2, Chunking and Enrichment](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch21-building-ingestion-for-retrieval.md#sec-chunking-and-enrichment).
- Section 6.2 in the data trilogy: *Data Architecture Handbook*, [Section 9.2, Index Algorithms](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch09-vector-databases-and-indexes.md#sec-index-algorithms); *Data Engineering Handbook*, [Section 22.1, Writing to Vector Stores](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch22-working-with-vector-and-search-stores.md#sec-writing-to-vector-stores).
- Section 6.3 in the data trilogy: *Data Architecture Handbook*, [Section 9.4, Hybrid Search and Filters](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch09-vector-databases-and-indexes.md#sec-hybrid-search-filters).
- Section 6.4 in the data trilogy: *Data Architecture Handbook*, [Section 21.5, Knowledge Graphs and Graph-Based Retrieval](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-knowledge-graphs-graph-based-retrieval).
- Section 6.5 in the data trilogy: *Data Architecture Handbook*, [Section 21.3, Permission-Aware Retrieval](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-permission-aware-retrieval) and [Section 21.4, Freshness and Change Feeds](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-freshness-and-change-feeds).

---

← [5. Data Architecture for AI Systems](ch05-data-architecture-for-ai-systems.md) · [Contents](../../README.md) · [7. Context Architecture](ch07-context-architecture.md) →
