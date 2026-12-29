---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch10-agent-architecture-patterns.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 10, 10. Agent Architecture Patterns

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Give the model only as much freedom as the task demands, and enforce the limits outside
  the model.

Agent architecture patterns. The model gets only as much freedom as the task demands, and the limits
are enforced outside it.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch10-landscape-light.svg`)
- card: ch10
- reveal: main @questions | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the questions to ask before a flow matters: whose
rights, who answers for it, and what if the model fails. In short, in an agent, the developer knows
the goal, the tools and the limits, but not every path. The key ideas: errors multiply over many
steps, and autonomy is earned by evidence. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 10.6); the answer in Section 10.6
- screen: *How did a good error message cause the failure? @message | Answer: it named the limit, so
  the agent split refunds @split | More questions in the chapter review @more

A question from the chapter review: how did a good error message contribute to the failure? Think
about it. It named the limit of twenty euros, so the agent split refunds into smaller payments, as
it would fix any parameter. The limit now counts per customer. The chapter review has more
questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 10.6) and Study this chapter
- screen: Worked example: a returns agent with refund limits @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example lets a returns agent work in one free step of a fixed process,
with six reading tools and two that prepare an action. Then practice the chapter with its
flashcards, quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
