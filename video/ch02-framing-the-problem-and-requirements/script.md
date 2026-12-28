---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch02-framing-the-problem-and-requirements.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 2, 2. Framing the Problem and Requirements

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Begin with the task and the price of each kind of error.

Framing the problem and requirements. Requirements start from the task and the price of each kind of
error.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch2-landscape-light.svg`)
- card: ch2
- reveal: main @error | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the error costs per topic, from an annoyed customer
on returns to possible harm to health on food safety. In short, a wish for an assistant names a
solution and says nothing about errors. The key ideas: thresholds come from error costs, never
cannot be promised by a model, and the weakest group decides on a release. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 2.6); the answer in Section 2.6
- screen: *Why did ninety one percent correct miss the requirement? @system | Answer: the average
  hid food safety; thresholds are now per topic @average | More questions in the chapter review
  @more

A question from the chapter review: why did a system with ninety one percent correct answers miss
the real requirement? Think about it. Food safety was only sixty five percent correct, hidden by the
average. Would you eat the fish? The pilot started without that topic, and thresholds are now set
per topic. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 2.6) and Study this chapter
- screen: Worked example: requirements for the knowledge assistant @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example writes the store assistant's requirements from two hundred
forty real cases and the error costs of each topic. Then practice the chapter with its flashcards,
quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
