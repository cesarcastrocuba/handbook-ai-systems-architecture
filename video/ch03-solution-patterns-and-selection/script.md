---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch03-solution-patterns-and-selection.qmd
language: en
target_seconds: 90
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 3, 3. Solution Patterns and Selection

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Start with the simplest pattern that could meet the requirements, and measure it.

Solution patterns and selection. The first choice is the simplest pattern that could meet the
requirements, measured before anything more complex.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch3-landscape-light.svg`)
- card: ch3
- reveal: main @form | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the form of support for a task: estimate in the
background, draft for a person, or act within limits. In short, most systems that seem new combine a
few recurring patterns. The key ideas: the cause of failure picks the remedy, retrieval supplies
facts while tuning shapes behavior, and every extra step must earn its place. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 3.6); the answer in Section 3.6
- screen: *Why did reported deviations fall without better deliveries? @deviations | Answer: the
  reader saw the order and filled in what it expected @blurred | More questions in the chapter
  review @more

A question from the chapter review: why did reported deviations fall although deliveries had not
improved? Think about it. The model saw both the delivery note and the order, and where a scan was
blurred, it read what it expected. Now the reading step never sees the order, and only rules compare
both sides. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 3.6) and Study this chapter
- screen: Worked example: selecting patterns for three use cases @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example gives three uses three patterns, an extraction, a
transformation and a classical ranking, and none needs an agent. Then practice the chapter with its
flashcards, quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
