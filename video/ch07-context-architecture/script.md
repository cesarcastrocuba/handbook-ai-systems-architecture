---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch07-context-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 7, 7. Context Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Treat the context as a scarce budget, even if the window is large.

Context architecture. The context is a scarce budget, even when the window is large.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch7-landscape-light.svg`)
- card: ch7
- reveal: main @budget | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the context budget for the store assistant, from its
constraints to a wrong answer on a shared device. In short, the context is the only part of the
model's knowledge that the enterprise controls completely. The key ideas: instructions influence
while code enforces, order affects quality and cost, and an expert must be able to solve the case
with the same context. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 7.6); the answer in Section 7.6
- screen: *Which test would have found the shared device error? @test | Answer: two people on one
  device @people | More questions in the chapter review @more

A question from the chapter review: which test would have found the error with the shared device?
Think about it. Follow up questions from two different people on one device; all test cases came
from one person at a desk. History now expires after four minutes. The chapter review has more
questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 7.6) and Study this chapter
- screen: Worked example: a context budget for the assistant @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example fixes a token budget for each part of the context, so the
stable beginning is cached in almost every call. Then practice the chapter with its flashcards,
quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
