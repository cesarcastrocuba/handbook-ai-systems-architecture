---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch08-integration-and-tool-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 8, 8. Integration and Tool Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Build few tools with clear purposes, and design them for a caller that errs.

Integration and tool architecture. Few tools with clear purposes, designed for a caller that makes
mistakes.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch8-landscape-light.svg`)
- card: ch8
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway: access rights, limits and
protection against double execution belong in the tool or behind it. In short, a model alone only
writes text, and tools link it to the systems that matter. The key ideas: the application decides
whether a proposed call runs, descriptions and error messages instruct the model, and repetition
must be made harmless. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 8.6); the answer in Section 8.6
- screen: *Which three errors produced the duplicate returns? @errors | Answer: unknown called
  failure, blind repeats, no duplicate guard @gateway | More questions in the chapter review @more

A question from the chapter review: which three errors together produced the duplicate returns?
Think about it. The gateway called an unknown result a failure, the assistant repeated without
checking the status, and the order system had no protection against a second return. Each intention
now carries an identifier. The chapter review has more questions, each naming the section that
answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 8.6) and Study this chapter
- screen: Worked example: connecting order and stock systems @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example connects the order and stock systems through seven tools on
two servers, with one place for control. Then practice the chapter with its flashcards, quiz, mind
map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
