---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch18-cost-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 18, 18. Cost Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Calculate the cost of a successfully completed task, including the work of people.

Cost architecture. The cost to count is the cost of a successfully completed task, including the
work of people.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch18-landscape-light.svg`)
- card: ch18
- reveal: main @sections | panel-info @short | panel-takeaways panel-when @ideas

Here is the chapter at a glance. At its center, the sections in order, from what drives cost to the
cost of one conversation. In short, every sentence costs money, so a design decision appears on the
monthly invoice. The key ideas: human work and errors usually cost more than the model, avoiding
comes before a cheaper model, and averages hide the few cases that ruin a budget.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 18.6); the answer in Section 18.6
- screen: *Why did a sixty cent limit allow a huge bill? @limit | Answer: it limited the run, not
  the conversation @run | More questions in the chapter review @more

A question from the chapter review: why did a limit of sixty cents not prevent a conversation
costing four hundred ten euros? Think about it. It applied to each run, and the frame kept starting
new runs while a parcel status stayed pending, for nine days. Limits are now needed at every level
that can repeat. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 18.6) and Study this chapter
- screen: Worked example: the cost of one conversation @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example finds that reading the whole history, every tool and many
passages caused most of the cost. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
