[Contents](../../README.md) · [Introduction](introduction.md) →

<a id="sec_document_control"></a>

# Document Control

<a id="tbl-0-1"></a>



Table 0.1: Document control

| Field | Value |
|:---|:---|
| Title | AI Systems Architecture Handbook |
| Subtitle | From Use Case to Operation |
| Author | Franz César Castro Cuba |
| Approver and maintainer | Franz César Castro Cuba |
| Version | 1.10.0 |
| Status | Released |
| Date | January 2027 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The AI Systems Architect Role, Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>–<a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-ai-system-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a> and References |
| Companion works | The architecture trilogy, the security trilogy and the sibling AI books, *Enterprise AI Governance Handbook* and *AI Software Engineering Handbook*; all are cross-referenced rather than repeated |
| Review cycle | At least every six months, and whenever a referenced law, standard or framework publishes a new version |



<a id="B_sec_version_history_manuscr_812837511f"></a>

#### Version History

<a id="tbl-0-2"></a>



Table 0.2: Version history

| Version | Date | Summary of changes |
|:---|:---|:---|
| 1.10.0 | January 2027 | Figures and study edition: the 139 figures share one book look (grey boxes, one blue key box, bold titles over grey detail, about 9 pt text, boxes fitted to their text), 72 wide figures are laid out top to bottom, the text cites every figure, and Figures <a href="../chapters/ch07-context-architecture.md#fig-7-6">7.6</a>, <a href="../chapters/ch10-agent-architecture-patterns.md#fig-10-7">10.7</a>, <a href="../chapters/ch13-human-ai-interaction-design.md#fig-13-6">13.6</a>, <a href="../chapters/ch20-deployment-and-release-architecture.md#fig-20-2">20.2</a> and <a href="../chapters/ch20-deployment-and-release-architecture.md#fig-20-6">20.6</a> show only numbers that their text gives. Every chapter table is numbered and titled, and the tables of market examples are dated in their titles. <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">Appendix E</a> (patterns and anti-patterns) is generated from the chapters. Each chapter’s reference card fills a full page. Learning inside the book: <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a>, Answers to the Review Questions (one short answer per review question, each restating the section it cites), a “Practice this chapter” box after each chapter’s Review Questions and a “Study this book” section. The products, standards, documentation and terms the book names were checked at their origin in January 2027: Google’s Agent Engine is now Agent Runtime, NotebookLM Enterprise is now Gemini Notebook for business, the Gen AI evaluation service is now Agent Platform evaluations, and x402 is governed by the x402 Foundation. A reference to another book of the library names that book. Every release file carries a GitHub attestation of its origin (see Authenticity of This Edition) (toolkit 0.54.2). |
| 1.9.2 | December 2026 | Shared library refreshed after the review of 2026-12-29: corrected source records (titles, editions, years and citations) and glossary definitions are taken into the references, the further reading and the glossary. <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-threat-modelling-returns-agent">Section 16.6</a> states the effort plainly and <a href="../chapters/ch09-predictive-ml-solutions.md#sec-demand-forecasting-fresh-food">Section 9.6</a> says the 40 acquired stores came in the last rollout step. |
| 1.9.1 | December 2026 | Corrections after the review of December 2026: <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">Chapter 22</a> adds the fundamental rights impact assessment (Article 27, ISO/IEC 42005), the presumption of conformity of EN 18286 and the limit of Article 43(4); <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">Chapter 12</a> adds state kept at the model provider and a store for statements with time; <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">Chapter 1</a> limits the legal duty of documentation to high-risk use. The retailer has 220 stores (180 own and 40 acquired) throughout, and six figures now match their text. |
| 1.9.0 | December 2026 | Shared library: the references, the further reading and the glossary are generated from the shared records of the handbook library, and the standards, laws and market products named in the text are linked to those records. Every chapter was reviewed: <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">Chapter 2</a> states the share as three fifths (71 of 120), the example in <a href="../chapters/ch12-memory-and-state-architecture.md#sec-kinds-memory">Section 12.1</a> is reworded so that its numbers agree, <a href="../appendices/appendix-a-worked-ai-system-cases.md#sec_app_a">Appendix A</a> covers all 23 chapters and <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> names standards by their full names (toolkit 0.53.0). |
| 1.8.1 | December 2026 | Links to the data trilogy: <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">Chapter 5</a> opens with a paragraph on the three data handbooks, and the Further Reading of Chapters <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a>, <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">12</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> and <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a> lists the sections of the *Data Governance Handbook*, the *Data Architecture Handbook* and the *Data Engineering Handbook* that go deeper (22 links). The link lock is refreshed. No other text changes. |
| 1.8.0 | December 2026 | From prompt to graph: <a href="../chapters/ch10-agent-architecture-patterns.md#sec_10_1_8">Section 10.1.8</a> describes prompt, context, loop and graph as four layers of design around a model, with a figure and a table of when each layer is enough. It explains the recent terms context, harness, loop and graph engineering and their sources, says that the layers add up and that the last is not always best, and links Chapters <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">7</a> and <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">12</a> and the *AI Software Engineering Handbook*. Later figures of <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a> are renumbered; the glossary and the references follow. |
| 1.7.0 | December 2026 | Market examples and new subjects: <a href="../chapters/ch03-solution-patterns-and-selection.md#sec-solution-patterns-selection">Chapter 3</a> adds patterns in the physical world, with the independent safety function and the Machinery Regulation; <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a> adds marking of generated content (C2PA, watermarks, fingerprints). Chapters <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a>, <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>, <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">6</a>, <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a>, <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>, <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">11</a>, <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">12</a> and <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">21</a> add dated tables of market examples: cloud building blocks, serving software for models, web crawling and extraction, document extraction, embedding models, vector search, ready-made assistants over documents, agent commerce protocols, visual platforms for flows and agents, orchestration frameworks, memory for agents and observability tools. Products are named only in these tables, as examples and not recommendations. The checklist, the glossary, <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> and the references follow, and the link lock moves to the current editions of the other books. |
| 1.6.0 | December 2026 | On the web, the Reference Cards page opens with an index of the cards and has a full-screen button under each card (toolkit 0.51.0) |
| 1.5.0 | December 2026 | Further ways of working: <a href="../chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge">Chapter 6</a> adds search in rounds, <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">Chapter 8</a> programs that call tools and functions for agents of others, <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">Chapter 9</a> the effect of a measure instead of its probability, <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a> controls inside the conversation, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">Chapter 15</a> agents that deviate without an attacker, and <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">Chapter 18</a> energy and emissions. <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">Chapter 4</a> adds reinforcement tuning. The checklist, the glossary and the references follow. |
| 1.4.0 | December 2026 | Visual platforms: <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">Chapter 10</a> adds platforms on which flows and agents are drawn without code, with questions on rights, credentials, run history, changes and failures, and the signs for moving a flow to code. <a href="../chapters/ch07-context-architecture.md#sec-context-architecture">Chapter 7</a> adds procedures on demand, <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">Chapter 8</a> agents that operate a screen, <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">Chapter 11</a> orchestration in one product or above several, and <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">Chapter 13</a> spoken conversation in real time. The checklist, the glossary and the references follow. |
| 1.3.0 | December 2026 | Cross-references within the AI trilogy: most sections now open with a sentence naming where the other two AI handbooks treat the same subject at their level, earlier mentions of those books point to the section meant, and the link lock includes the book’s companion case site. No other text changes. |
| 1.2.0 | December 2026 | Reference cards gathered on one Reference Cards page at the end of the book, before the References, no longer inside the Introduction and each chapter, and without the boxes that repeated the chapter’s text (toolkit 0.50.0) |
| 1.1.0 | December 2026 | Reference cards: the Introduction opens the book with a card of its parts and chapters, and every chapter has a card after “When to Use This Chapter” (one of nine shapes chosen from what the chapter holds), each quoting the chapter word for word and followed by its boxes as text; in Word the card is drawn with native shapes and text boxes laid out as in the PDF (toolkit 0.48.0) |
| 1.0.0 | December 2026 | First edition: front matter, Chapters <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>–<a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> in five parts, Conclusions, Appendices <a href="../appendices/appendix-a-worked-ai-system-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References, written to the standard handbook profile with the omnichannel retailer reference scenario |



<a id="B_sec_maintenance_and_contrib_3ec98f394d"></a>

#### Maintenance and Contributions

The handbook follows a single-maintainer model: the maintainer is the author and final approver of all changes. Substantive changes, including the maintainer’s own, also require an independent review record before approval. The reviewer must not be the author.

- **Minor corrections**, such as typographical errors, broken references and formatting, are integrated directly.
- **Substantive changes** are published as proposals open for comments and are reviewed independently before approval.
- **Contributions** from architects and practitioners are welcome as proposals with a short rationale and supporting sources. They are accepted under the same CC BY-SA 4.0 license.

Each release is recorded in the version history. A minor version adds or corrects content without changing the structure. A major version changes the structure or the reference scenario.

Statements that depend on a law, standard or framework name it, so that they can be rechecked when it changes. Models, protocols and conventions for AI systems change within months. The text reflects the state of December 2026, which includes:

- The Model Context Protocol, version 2026-07-28, and the Agent2Agent Protocol, version 1.0.
- The OpenTelemetry semantic conventions for generative AI, version 0.1.0, with the status “Development”.
- The OWASP Top 10 for LLM Applications, edition 2026, and the Top 10 for Agentic Applications for
  2026. 
- Regulation (EU) 2024/1689, the AI Act, as amended by Regulation (EU) 2026/1744.
- ISO/IEC 24970 on logging in AI systems, approved and under publication.

<a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> lists every standard, framework and regulation with the chapters that use it.

<a id="B_sec_authenticity_of_this_ed_f96d9d071a"></a>

#### Authenticity of This Edition

Every file of a released edition (PDF, Word, EPUB, Markdown, the HTML and source archives and their checksums) carries an origin seal: a build-provenance attestation that GitHub records when the release workflow builds the file from the repository’s commit. The seal shows that the file came from the book’s repository and has not been changed since. To check a downloaded file, run `gh attestation verify book.pdf --repo cesarcastrocuba/handbook-ai-systems-architecture` with the GitHub CLI; the checksums in `SHA256SUMS.txt` check the bytes without it. The seal proves origin and integrity; it is not a legal signature and does not restrict copying, which the licence below allows.

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0). It may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference. It is not legal, regulatory, audit or contractual advice. Numeric targets and examples are illustrative and describe a fictitious company. Standards, frameworks, bodies of knowledge and product names cited are the property of their respective owners and appear only as labelled examples. ISO and IEC standards are the property of their publishers. TOGAF is a registered trademark of The Open Group. OWASP is a registered trademark of the OWASP Foundation. MITRE ATLAS is a trademark of The MITRE Corporation.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
