---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch11-multi-agent-systems-and-protocols.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 11, 11. Multi-Agent Systems and Protocols

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Start with one agent, and divide it only for a measured reason: parallel work, separate
  rights or separate ownership.

Multi agent systems and protocols. Start with one agent, and divide it only for a measured reason.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch11-landscape-light.svg`)
- card: ch11
- reveal: main @sections | panel-info @short | panel-takeaways panel-when @ideas

Here is the chapter at a glance. At its center, the sections in order, from reasons to use several
agents to one agent or four for supplier queries. In short, several agents resemble an organization,
and experience with them is sober. The key ideas: several agents help with parallel parts and harm
dependent steps, code is often the best orchestrator, and evidence must travel with each statement.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 11.6); the answer in Section 11.6
- screen: *Where did the question become a statement? @transition | Answer: at the coordinator,
  which dropped the question mark @coordinator | More questions in the chapter review @more

A question from the chapter review: at which transition did the question become a statement? Think
about it. At the coordinator: is there a quality problem became check the quality problem, and the
question mark was gone. Each agent worked correctly, and a dairy was told its invoice would be cut.
The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 11.6) and Study this chapter
- screen: Worked example: one agent or four for supplier queries @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example routes supplier queries to one of four areas, and runs areas
in parallel only when a query spans several. Then practice the chapter with its flashcards, quiz,
mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
