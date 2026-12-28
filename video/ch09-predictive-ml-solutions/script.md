---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch09-predictive-ml-solutions.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 9, 9. Predictive ML Solutions

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Begin with the decision that the prediction serves, and with a simple method as a
  benchmark.

Predictive machine learning solutions. The decision a prediction serves comes first, with a simple
method as a benchmark.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch9-landscape-light.svg`)
- card: ch9
- reveal: main @forecast | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, how a forecast becomes a decision: information for
people, a proposal they can change, or automatic within limits. In short, generative models get the
attention, and predictive ones often earn the money. The key ideas: without a simple benchmark,
accuracy says nothing; rankings learn from what they showed; and batch processing is enough more
often than claimed. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 9.6); the answer in Section 9.6
- screen: *Which two measures improved because shelves were empty? @measures | Answer: waste and
  error; now availability is measured too @waste | More questions in the chapter review @more

A question from the chapter review: which two measures improved because shelves were empty? Think
about it. Waste and forecast error. The model learned from sales, and could not see customers who
left without bread. Sold out periods are now detected, and availability is measured beside waste.
The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 9.6) and Study this chapter
- screen: Worked example: demand forecasting for fresh food @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example forecasts fresh food demand every night, with a rule layer
that turns quantities into orders. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
