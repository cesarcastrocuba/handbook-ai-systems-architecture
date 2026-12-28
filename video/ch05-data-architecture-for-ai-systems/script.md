---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch05-data-architecture-for-ai-systems.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 5, 5. Data Architecture for AI Systems

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Give every source an owner, every transformation a version and every data set one
  purpose.

Data architecture for artificial intelligence systems. Every source has an owner, every
transformation a version, and every data set one purpose.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch5-landscape-light.svg`)
- card: ch5
- reveal: main @sections | panel-info @short | panel-takeaways panel-when @ideas

Here is the chapter at a glance. At its center, the sections in order, from data sources and
ownership to the data flows of two systems. In short, a model can change in a week, but the data a
system reads and learns from stay for years. The key ideas: data problems appear at the end, and
leaks from evaluation give excellent and worthless results.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 5.6); the answer in Section 5.6
- screen: *How could the sudden jump have looked suspicious? @jump | Answer: test answers were in
  the index; a jump now triggers a data check @solutions | More questions in the chapter review
  @more

A question from the chapter review: how could a sudden jump to ninety seven percent be spotted as
suspicious? Think about it. Test cases came from the same confirmed answers added to the index, so
the assistant saw the solutions. Now a wall separates the pipelines, and big jumps prompt a data
check. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 5.6) and Study this chapter
- screen: Worked example: the data flows of two AI systems @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example shares sources, contracts, checks and lineage between the
order assistant and the fresh food forecast, and separates only the last step. Then practice the
chapter with its flashcards, quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
