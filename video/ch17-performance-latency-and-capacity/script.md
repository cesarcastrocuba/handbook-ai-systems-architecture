---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch17-performance-latency-and-capacity.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 17, 17. Performance, Latency and Capacity

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Give each step a share of a time budget, and measure the slow cases rather than the
  average.

Performance, latency and capacity. Each step gets a share of a time budget, and the slow cases
matter more than the average.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch17-landscape-light.svg`)
- card: ch17
- reveal: main @target | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the target for each situation, from suggestions
while typing to reports in the background. In short, models are slow and vary, so calling one five
times in a row adds up. The key ideas: most waiting comes from steps in sequence, and an answer
cache claims two questions are equal. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 17.6); the answer in Section 17.6
- screen: *Why did the suite miss the wrong opening hours? @suite | Answer: it bypassed the cache;
  now it tests from outside @cache | More questions in the chapter review @more

A question from the chapter review: why did the evaluation suite miss the wrong opening hours? Think
about it. It never went through the cache, which served one store's holiday hours to customers of
another. The suite now calls the whole system from outside, with pairs of similar questions that
need different answers. The chapter review has more questions, each naming the section that answers
it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 17.6) and Study this chapter
- screen: Worked example: meeting a two-second first response @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example brings the first word under two seconds by giving each step a
share and halving the context. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
