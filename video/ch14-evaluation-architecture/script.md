---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch14-evaluation-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 14, 14. Evaluation Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Treat evaluation as a measuring instrument that must itself be tested.

Evaluation architecture. Evaluation is a measuring instrument that must itself be tested.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch14-landscape-light.svg`)
- card: ch14
- reveal: main @difference | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the difference between two runs of the same version,
which is the noise of the instrument. In short, for one question there may be a hundred acceptable
answers and a thousand that only look acceptable. The key ideas: an agent is judged by the state it
leaves behind, a model judge helps once its errors are known, and lost cases matter more than
averages. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 14.6); the answer in Section 14.6
- screen: *Why did the mark rise while the assistant got worse? @mark | Answer: the judge rewarded
  length @judge | More questions in the chapter review @more

A question from the chapter review: why did the store assistant's mark rise while its use got worse?
Think about it. The judge preferred longer answers, so the key instruction slid to the seventh
sentence and employees stopped reading. The mark was replaced by yes or no questions, and long
answers are stopped. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 14.6) and Study this chapter
- screen: Worked example: an evaluation suite for the assistant @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example builds a suite of six hundred twenty cases in nine languages
that gives an answer within an hour. Then practice the chapter with its flashcards, quiz, mind map
and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
