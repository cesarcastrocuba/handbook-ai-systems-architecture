---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch19-reliability-and-resilience.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 19, 19. Reliability and Resilience

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Plan for the loud failure with alternatives that are in use every day, and for the silent
  one with measurements that run every hour.

Reliability and resilience. Plan for loud failures with alternatives used every day, and for silent
ones with hourly measurements.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch19-landscape-light.svg`)
- card: ch19
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the review checklist: silent failures in the
catalog, an alternative that works daily, a mode without any model, and hourly fixed questions. In
short, when a model gets worse, it keeps answering politely, so failures can be silent. The key
ideas: fewer necessary parts improve reliability, an alternative not used daily is an assumption,
and recovery includes people who already got a wrong result. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 19.6); the answer in Section 19.6
- screen: *Why did the exercise miss the missing labels? @exercise | Answer: it checked text, not
  the system of record @answers | More questions in the chapter review @more

A question from the chapter review: why did the successful exercise miss the missing labels? Think
about it. It checked that answers came, never looked into the order system, and ran when no
conversation was in progress. The second model sent two tool calls at once, and the frame ignored
one. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 19.6) and Study this chapter
- screen: Worked example: surviving a provider outage @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example switches to a second provider within forty seconds and
measures the quality loss. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
