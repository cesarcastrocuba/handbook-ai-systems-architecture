---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch23-evolving-ai-systems.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 23, 23. Evolving AI Systems

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Plan the replacement of every part on the day it is introduced.

Evolving artificial intelligence systems. The replacement of every part is planned on the day it is
introduced.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch23-landscape-light.svg`)
- card: ch23
- reveal: main @decision | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the decision on accepted losses, made by the
business owner and not by the development team. In short, a system is never finished, and it is not
even allowed to stand still. The key ideas: replacing a model is an appointment, an equal average
can hide gains and losses for different people, and better checks prepare for better models. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 23.6); the answer in Section 23.6
- screen: *What was the right conclusion from eleven cases? @conclusion | Answer: too few to change
  a country's model @few | More questions in the chapter review @more

A question from the chapter review: what was the right conclusion from eleven cases? Think about it.
That eleven cases are too few to change the model for a whole country, not that the drop was chance.
Every segment now has at least forty cases, and its owner signs. The chapter review has more
questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 23.6) and Study this chapter
- screen: Worked example: changing the model without regressions @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example changes the model in eighteen days with an equal average,
while three segments quietly get worse. Then practice the chapter with its flashcards, quiz, mind
map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
