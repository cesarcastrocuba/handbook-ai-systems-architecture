← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →

<a id="sec_app_g"></a>

# Appendix G — Standards, Frameworks and Regulations

This appendix brings together the standards, specifications, laws and guidelines that matter for the design of an AI system. Each entry gives the edition on which the text relies, its use for a design and the chapters to which it belongs. Some entries are not discussed in a chapter and complete the picture. The References give the full details of the sources that the chapters recommend.

**How to read the catalogue.** *Laws* bind, within their scope. *Standards* describe requirements or guidance that can be adopted. *Specifications* define protocols and formats. *Frameworks and catalogues* help to ask complete questions. None of them replaces a test with your own cases.

**Editions.** The state is December 2026. Drafts and specifications in development are marked. Check the current edition before you rely on a field name, a clause or a date.

<a id="sec_g_1"></a>

## G.1 Concepts, Lifecycle and Quality

<a id="tbl-g-1"></a>



Table G.1: References on concepts, lifecycle and quality

| Reference | Issuer and edition | Use for a design | See |
|:---|:---|:---|:---|
| <span data-source="iso-iec-22989">ISO/IEC 22989</span> | ISO/IEC, 2022 | Concepts and terms of AI | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a> |
| <span data-source="iso-iec-23053">ISO/IEC 23053</span> | ISO/IEC, 2022 | Framework for systems with machine learning | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a> |
| <span data-source="iso-iec-5338">ISO/IEC 5338</span> | ISO/IEC, 2023 | Life cycle processes of AI systems | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a> |
| <span data-source="iso-iec-21031">ISO/IEC 21031</span> | ISO/IEC, 2024 | Carbon intensity of software per unit | <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a> |
| <span data-source="iso-iec-tr-20226">ISO/IEC TR 20226</span> | ISO/IEC, 2025 | Environmental aspects of AI systems | <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a> |
| <span data-source="iso-iec-25059">ISO/IEC 25059</span> | ISO/IEC, 2023 | Quality model for AI systems | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a>, <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> |
| <span data-source="iso-iec-25010">ISO/IEC 25010</span> | ISO/IEC, 2023 | General quality model for software and systems | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch02-framing-the-problem-and-requirements.md#sec-framing-problem-requirements">2</a> |
| <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span> | ISO/IEC/IEEE, 2022 | Views and descriptions of an architecture | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a> |
| <span data-source="iso-iec-5259-series">ISO/IEC 5259 series</span> | ISO/IEC, 2024 and 2025 | Data quality for analytics and machine learning | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a> |



<a id="sec_g_2"></a>

## G.2 Evaluation and Testing

<a id="tbl-g-2"></a>



Table G.2: References on evaluation and testing

| Reference | Issuer and edition | Use for a design | See |
|:---|:---|:---|:---|
| <span data-source="iso-iec-ts-42119-2">ISO/IEC TS 42119-2</span> | ISO/IEC, 2025 | Overview of testing AI systems | <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> |
| <span data-source="iso-iec-ts-4213">ISO/IEC TS 4213</span> | ISO/IEC, 2022 | Measures for classification | <a href="../chapters/ch09-predictive-ml-solutions.md#sec-predictive-ml">9</a>, <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a> |
| <span data-source="owasp-2025-ai-testing">AI Testing Guide</span> | OWASP, version 1, November 2025 | Test cases for models, data and applications | <a href="../chapters/ch14-evaluation-architecture.md#sec-evaluation-architecture">14</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> |
| <span data-source="nist-2024-artificial-intelligence-risk">Generative AI Profile</span> | NIST AI 600-1, 2024 | Risks and actions, also as a source of test questions | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a>, <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |



<a id="sec_g_3"></a>

## G.3 Safety and Security

<a id="tbl-g-3"></a>



Table G.3: References on safety and security

| Reference | Issuer and edition | Use for a design | See |
|:---|:---|:---|:---|
| <span data-source="ogsp-2026-owasp-top-10">Top 10 for LLM Applications</span> | OWASP, edition 2026 | Common weaknesses of applications with language models | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="ogsp-2025-owasp-top-10">Top 10 for Agentic Applications</span> | OWASP, for 2026 | Common weaknesses of agents | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="ogsp-2026-agent-control-standard">Agent Control Standard</span> | OWASP, 2026 | Controls for agents | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="owasp-foundation-owasp-ai-exchange">AI Exchange</span> | OWASP, updated continuously | Threats and controls in one overview | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="mitre-atlas-adversarial-threat">ATLAS</span> | MITRE, updated continuously | Techniques of attackers against AI systems | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="vassilev-2025-adversarial-machine-learning">NIST AI 100-2</span> | NIST, edition E2025 | Taxonomy of attacks and mitigations | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="etsi-en-304-223">ETSI EN 304 223</span> | ETSI, V2.1.1, 2025 | Baseline security of models and systems | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a>, <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a> |
| <span data-source="iso-iec-27001">ISO/IEC 27001</span> | ISO/IEC, 2022 | Management of information security around the system | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="ii-2025-robotics-safety-requirements">ISO 10218-1 and ISO 10218-2</span> | ISO, 2025 | Safety of industrial robots and robot applications | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_1_6">3.1.6</a> |
| <span data-source="iso-3691-4">ISO 3691-4</span> | ISO, 2023 | Safety of driverless industrial trucks | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_1_6">3.1.6</a> |
| <span data-source="iec-61508">IEC 61508</span> | IEC, edition 2.0, 2010 | Functional safety of electrical and programmable systems | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_1_6">3.1.6</a> |



The threat catalogues overlap. One of them as a final check is sufficient, after your own channels and effects have been examined (<a href="../chapters/ch16-security-and-privacy-by-design.md#sec_16_1_4">Section 16.1.4</a>).

<a id="sec_g_4"></a>

## G.4 Protocols and Data Formats

<a id="tbl-g-4"></a>



Table G.4: Protocols and data formats

| Specification | Issuer and edition | Use for a design | See |
|:---|:---|:---|:---|
| <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> | Agentic AI Foundation, version 2026-07-28 | Connection of applications with tools and data | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a> |
| <span data-source="agentic-ai-foundation-2026-agent2agent-a2a-protocol">Agent2Agent Protocol</span> | Agentic AI Foundation, version 1.0, 2026 | Tasks between agents of different origin | <a href="../chapters/ch11-multi-agent-systems-and-protocols.md#sec-multi-agent">11</a>, <a href="../chapters/ch23-evolving-ai-systems.md#sec-evolving-ai-systems">23</a> |
| <span data-source="ccpa-2026-c2pa-technical-specification">C2PA Technical Specification</span> | Coalition for Content Provenance and Authenticity, version 2.5, October 2026 | Signed provenance of generated content | <a href="../chapters/ch13-human-ai-interaction-design.md#sec_13_5_6">13.5.6</a> |
| <span data-source="ietf-2012-rfc-6749-oauth">OAuth 2.0</span> | IETF RFC 6749, 2012 | Authorization for access to interfaces | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="ietf-2020-rfc-8693-oauth">OAuth 2.0 Token Exchange</span> | IETF RFC 8693, 2020 | Rights on behalf of a person | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="json-schema-2020-json-schema-specification">JSON Schema</span> | Draft 2020-12 | Form of outputs and tool parameters | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a> |
| <span data-source="w3c-2021-trace-context">Trace Context</span> | W3C Recommendation, 2021 | One trace across services | <a href="../chapters/ch08-integration-and-tool-architecture.md#sec-integration-tools">8</a>, <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">21</a> |
| <span data-source="opentelemetry-semantic-conventions-generative">OpenTelemetry semantic conventions for generative AI</span> | OpenTelemetry, version 0.1.0, November 2026; status Development | Names of fields in traces | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">21</a> |
| <span data-source="spdx-2024-spdx-specification-3">SPDX</span> | SPDX, version 3.0, 2024, with AI and Dataset profiles | List of parts with models and data sets | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |
| <span data-source="cyclonedx-machine-learning-bill">CycloneDX ML-BOM</span> | OWASP Foundation, machine learning bill of materials | List of parts with models and data sets | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |
| <span data-source="focus-specification">FOCUS</span> | FinOps Foundation, version 1.5, December 2026 | Common format of cost and usage data | <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a> |



<a id="sec_g_5"></a>

## G.5 People, Interaction and Accessibility

<a id="tbl-g-5"></a>



Table G.5: References on people, interaction and accessibility

| Reference | Issuer and edition | Use for a design | See |
|:---|:---|:---|:---|
| <span data-source="w3c-2023-web-content-accessibility">Web Content Accessibility Guidelines</span> | W3C, version 2.2, 2023 | Accessible conversations, notices and forms | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> |
| <span data-source="etsi-2026-en-301-549">EN 301 549</span> | ETSI, CEN and CENELEC, V4.1.1, 2026 | Accessibility of products and services in Europe | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> |
| <span data-source="iso-9241-210">ISO 9241-210</span> | ISO, 2019 | Human-centred design of interactive systems | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> |
| <span data-source="google-pair-people-ai-guidebook">People + AI Guidebook</span> | Google PAIR | Questions for the design of interaction, as a labelled example | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> |
| <span data-source="imda-2026-model-ai-governance">Model AI Governance Framework for Agentic AI</span> | IMDA, Singapore, January 2026, updated May 2026 | Responsibility and supervision of agents | <a href="../chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns">10</a>, <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> |



<a id="sec_g_6"></a>

## G.6 Laws

The table lists what a design must provide. Which duties apply to an enterprise, and from when, is the subject of [Section 11.1 of the *Enterprise AI Governance Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline) and [Section 11.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-roles-value-chain). The legal function decides.

<a id="tbl-g-6"></a>



Table G.6: Laws with consequences for the design of AI systems

| Law | Edition and state | Consequence for a design | See |
|:---|:---|:---|:---|
| AI Act, Articles 9 to 15 | <span data-source="eu-regulation-2024-1689">Regulation (EU) 2024/1689</span>, amended by (EU) 2026/1744; high-risk uses of Annex III from 2 December 2027, products of Annex I from 2 August 2028 | Risk management, data, documentation, records, information, oversight, accuracy and security | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |
| AI Act, Article 14 | As above | People can understand, override and stop the system | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a>, <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a>, <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |
| AI Act, Articles 18, 19 and 26 | As above | Documents for ten years, logs for at least six months | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |
| AI Act, Article 50 | Applies since 2 August 2026; marking by systems already on the market since 2 December 2026 | Notice that one speaks with an AI; marking of generated content | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> |
| AI Act, Article 73 | As above, for high-risk systems | Report of serious incidents | <a href="../chapters/ch21-observability-and-production-evaluation.md#sec-observability-production">21</a> |
| General Data Protection Regulation | <span data-source="eu-regulation-2016-679">Regulation (EU) 2016/679</span> | Purpose, minimization, deletion, information, automated decisions | <a href="../chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai">5</a>, <a href="../chapters/ch12-memory-and-state-architecture.md#sec-memory-state">12</a>, <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| <span data-source="edpb-2024-opinion-28-2024">EDPB Opinion 28/2024</span> | December 2024 | Personal data in models | <a href="../chapters/ch16-security-and-privacy-by-design.md#sec-security-privacy-by-design">16</a> |
| General product safety | <span data-source="eu-regulation-2023-988">Regulation (EU) 2023/988</span> | Reports of danger must reach a person quickly | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> |
| Accessibility | <span data-source="eu-directive-2019-882">Directive (EU) 2019/882</span> | Services that everybody can use | <a href="../chapters/ch13-human-ai-interaction-design.md#sec-human-ai-interaction">13</a> |
| Data Act | <span data-source="eu-regulation-2023-2854">Regulation (EU) 2023/2854</span> | Switching between providers of data processing | <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a>, <a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a> |
| Machinery Regulation | <span data-source="eu-regulation-2023-1230">Regulation (EU) 2023/1230</span>, applies from 20 January 2027 | Independent safety function; third-party assessment for self-evolving safety components | <a href="../chapters/ch03-solution-patterns-and-selection.md#sec_3_1_6">3.1.6</a> |



<a id="sec_g_7"></a>

## G.7 Records, Evidence and Management

<a id="tbl-g-7"></a>



Table G.7: References on records, evidence and management

| Reference | Issuer and edition | Use for a design | See |
|:---|:---|:---|:---|
| <span data-source="iso-iec-24970">ISO/IEC 24970</span> | ISO/IEC, approved, under publication in December 2026 | Logging in AI systems; not yet published | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |
| <span data-source="en-18286">EN 18286</span> | CEN and CENELEC, 2026 | Quality management of providers; presumption of conformity for Articles 17(1) and 11(1) of the <span data-source="eu-regulation-2024-1689">AI Act</span> | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |
| <span data-source="iso-iec-42001">ISO/IEC 42001</span> | ISO/IEC, 2023 | Management system of the enterprise for AI | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |
| <span data-source="iso-iec-42005">ISO/IEC 42005</span> | ISO/IEC, 2025 | Impact assessment of AI systems | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a>, <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |
| <span data-source="iso-iec-23894">ISO/IEC 23894</span> | ISO/IEC, 2023 | Guidance on risk management for AI | <a href="../chapters/ch15-safety-and-guardrail-architecture.md#sec-safety-guardrails">15</a> |
| <span data-source="nist-2026-si-rmf-2">SI RMF 2.0</span> | NIST SP 2400-101, initial public draft, December 2026 | “SI” for super intelligence, as NIST uses the term; planned successor of the AI Risk Management Framework; draft | <a href="../chapters/ch22-system-governance-and-evidence.md#sec-system-governance-evidence">22</a> |



<a id="sec_g_8"></a>

## G.8 Architecture and Operation

<a id="tbl-g-8"></a>



Table G.8: Architecture and operation references

| Reference | Issuer and edition | Use for a design | See |
|:---|:---|:---|:---|
| Well-architected frameworks | AWS, Google Cloud and Microsoft, as labelled examples | Questions for AI workloads | <a href="../chapters/ch01-ai-systems-architecture-foundations.md#sec-ai-systems-architecture-foundations">1</a>, <a href="../chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing">4</a> |
| FinOps for AI | FinOps Foundation, 2026 | Allocation and control of cost | <a href="../chapters/ch18-cost-architecture.md#sec-cost-architecture">18</a> |
| <span data-source="beyer-2026-site-reliability-engineering">Site Reliability Engineering</span> | Google, 2nd edition 2026 | Service levels and error budgets | <a href="../chapters/ch19-reliability-and-resilience.md#sec-reliability-resilience">19</a> |
| MLOps overview | Kreuzberger, Kühl and Hirschl, 2023 | Roles and parts of the delivery of models | <a href="../chapters/ch20-deployment-and-release-architecture.md#sec-deployment-release">20</a> |



<a id="sec_g_9"></a>

## G.9 Keeping the Catalogue Current

**Put a layer in between.** Field names, protocols and formats change faster than systems. A separate name inside and a translation at the edge limit each change to one place (<a href="../chapters/ch21-observability-and-production-evaluation.md#sec_21_2_3">Section 21.2.3</a>).

**Read the status and not the title.** A specification in development may rename a field next month. A final draft of a standard is not a standard. A law may be in force and not yet applicable.

**Test after each change.** A new protocol version is an external change like a new model. It passes through the same gates (<a href="../chapters/ch20-deployment-and-release-architecture.md#sec_20_3_5">Section 20.3.5</a>).

**Let one person watch.** An hour a month is enough for the few entries that concern a system. The enterprise function that watches laws and standards supplies the rest.

---

← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →
