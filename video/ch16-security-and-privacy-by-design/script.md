---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch16-security-and-privacy-by-design.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 16, 16. Security and Privacy by Design

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Assume that the model will be deceived.

Security and privacy by design. Design assumes that the model will be deceived.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch16-landscape-light.svg`)
- card: ch16
- reveal: main @depth | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the depth of threat analysis: a short check, a
workshop with a data flow, or a workshop plus an external test. In short, a model reads instructions
and data through the same opening, and cannot reliably tell them apart. The key ideas: ask who can
write into each channel, and keep untrusted content, sensitive data and external action apart. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 16.6); the answer in Section 16.6
- screen: *Which assumption made the forged slip effective? @assumption | Answer: photos were
  evidence, not untrusted content @photo | More questions in the chapter review @more

A question from the chapter review: which assumption made a forged slip of paper effective? Think
about it. The photo was treated as evidence, not as untrusted content, so a fake damage report in it
convinced the model. A hundred eighteen refunds were paid before an employee spotted a coffee ring.
The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 16.6) and Study this chapter
- screen: Worked example: threat-modelling the returns agent @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example models threats to the returns agent before it reaches four
more countries, finding forty one threats and agreeing twelve measures. Then practice the chapter
with its flashcards, quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
