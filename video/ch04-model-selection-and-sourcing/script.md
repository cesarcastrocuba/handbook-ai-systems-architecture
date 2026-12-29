---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch04-model-selection-and-sourcing.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 4, 4. Model Selection and Sourcing

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Choose models with your own cases, for each group of users, and record the numbers.

Model selection and sourcing. Models are chosen with your own cases, for each group of users, and
the numbers are recorded.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch4-landscape-light.svg`)
- card: ch4
- reveal: main @criteria | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the criteria and how to measure them, from task
quality per group to the effort of changing models. In short, the question is not which model is
best, but which one is sufficient for a task. The key ideas: choose the smallest sufficient model
for every step, and cost per successful case can reverse a price comparison. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 4.6); the answer in Section 4.6
- screen: *Why did the sample miss the weakness in other languages? @sample | Answer: assessors
  skipped what they could not read @skipped | More questions in the chapter review @more

A question from the chapter review: why did the monthly sample miss the weakness in other languages?
Think about it. All comparison cases were in the official language, and assessors skipped answers
they could not read. Cases now cover twelve languages, and reports start with what was not assessed.
The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 4.6) and Study this chapter
- screen: Worked example: choosing models for the assistant @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example routes each question by topic to a small or medium model, and
keeps the large one as a nightly judge. Then practice the chapter with its flashcards, quiz, mind
map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
