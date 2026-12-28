---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: overview
language: en
target_seconds: 120
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: overview

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned.

## 1. Title

- layout: title
- visual: "AI Systems Architecture Handbook" and the catalog summary, in the book's theme
- source: Introduction, Purpose (second paragraph)

A first version of a system with a model takes an afternoon. The distance between that afternoon
and a system thousands of people rely on is the subject of this book.

## 2. Purpose

- layout: statement
- visual: three steps appear one by one: the use case, the parts around the model, the day it is
  switched off
- source: Introduction, Purpose
- screen: The use case @first | The parts around the model @around | The day it is switched off
  @switched

The handbook follows one system from the first sentence of a use case, through the decisions around
the model, to the day it is switched off. It consists of cases, sources, limits, records and people,
so that errors are rare, visible and reversible.

## 3. Three books, three questions

- layout: diagram
- visual: three columns, enterprise governance, systems architecture, software engineering, each
  with its question and time horizon; this book's column is highlighted
- source: Introduction, AI Systems Architecture and the Three Trilogies (The three books of the AI
  trilogy table)
- shape: columns
- screen: Enterprise governance: where, under which rules @enterprise | *Systems architecture: one
  useful, safe system @system | Software engineering: building with models and agents @software

It is the second book of a trilogy that descends from the enterprise to the code. The enterprise
book sets direction and rules. This one designs one system so that it is useful and safe, over weeks
and months. The software book builds it with models and coding agents.

## 4. What it covers

- layout: list
- visual: the five parts of the book, each lighting up as it is named
- source: Introduction, Structure of the Handbook (Parts of the handbook table)
- screen: Foundations and framing @foundations | Knowledge, data and integration @knowledge |
  Agentic solutions @agents | Quality attributes @quality | Delivery and operation @delivery

Five parts. Foundations and framing: what to build, and which pattern and model suffice. Knowledge,
data and integration: what it knows and can reach. Agents: what it may do on its own. Quality
attributes: how good, safe, fast and affordable. Then delivery and operation, until it leaves.

## 5. Every chapter, the same anatomy

- layout: diagram
- visual: a decision table becomes a worked example with a failure, a review checklist and review
  questions
- source: Introduction, Structure of the Handbook (chapter anatomy)
- shape: flow
- screen: Decision and tradeoffs @decision | Worked example and a failure @worked | Review checklist
  @checklist | Review questions @questions
- caption: Each review question names the section that answers it.

Every chapter has the same anatomy: a decision table with its tradeoffs, a worked example with a
failure, a review checklist, and review questions, each naming the section that answers it.

## 6. One running example

- layout: diagram
- visual: the retailer's four systems: a store assistant, a customer assistant, a returns agent and
  a fresh food forecast
- source: Introduction, Reference Scenario
- shape: boxes
- screen: Store assistant @store | Customer assistant @customer | Returns agent @returns | Fresh
  food forecast @forecast
- caption: Most rules in the book were derived from a failure.

Examples share one retailer and four systems: a store assistant that answers questions on internal
rules, a customer assistant for orders, a returns agent that decides within limits, and a forecast
that proposes orders of fresh food.

## 7. Who it is for

- layout: list
- visual: reader profiles appear as tags
- source: Introduction, Audience and Prerequisites
- screen: Solutions and systems architects @solutions | Product owners @product | Data and machine
  learning engineers @data | Security, privacy and operations @security

It is written for solutions architects and whoever answers for such a system. Product owners use it
to set goals, data and machine learning engineers to see their part, and security, privacy and
operations specialists to find where their work meets the design.

## 8. Close

- layout: closing
- visual: the handbook's web address and its two sibling books
- source: `book.yaml` (licence, repository); Introduction (the three trilogies)
- screen: Enterprise AI Governance Handbook @Governance | AI Software Engineering Handbook @Software

The handbook is free to read online, with two siblings: the Enterprise Governance and the Software
Engineering Handbooks. This voice was generated with artificial intelligence from my own.
