---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch15-safety-and-guardrail-architecture.qmd
language: en
target_seconds: 90
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 15, 15. Safety and Guardrail Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Place each limit outside the model, as close as possible to the effect that it should
  prevent.

Safety and guardrail architecture. Each limit sits outside the model, as close as possible to the
effect it should prevent.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch15-landscape-light.svg`)
- card: ch15
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway: guardrails are detectors with two
kinds of error, and a blocked request starts another path. In short, safety means errors stay small,
are noticed and can be reversed. The key ideas: the best guardrail is an ability the system lacks,
when danger is rare most alarms are false, and blocked people must be counted. Six sections cover
it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 15.6); the answer in Section 15.6
- screen: *How did a guardrail delay a product recall? @guardrail | Answer: it hid injury reports;
  now they reach a person fast @blocked | More questions in the chapter review @more

A question from the chapter review: how did a successful guardrail delay a product recall? Think
about it. It blocked customers reporting burns from a kettle as threats or manipulation, so nobody
in the company saw them for five weeks. Now the filter is only a signal, and injury reports reach a
person within fifteen minutes. The chapter review has more questions, each naming the section that
answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 15.6) and Study this chapter
- screen: Worked example: guardrails for refunds @example | Practice: flashcards, quiz, mind map,
  infographic @practice | *Study this chapter @study

To see it applied, the worked example adds a manipulation filter to the returns agent, while the
payment service keeps the real limit. Then practice the chapter with its flashcards, quiz, mind map
and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
