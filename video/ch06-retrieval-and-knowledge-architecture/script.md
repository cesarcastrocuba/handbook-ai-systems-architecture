---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch06-retrieval-and-knowledge-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 6, 6. Retrieval and Knowledge Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Measure search separately from the answer.

Retrieval and knowledge architecture. Search is measured separately from the answer.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch6-landscape-light.svg`)
- card: ch6
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the review checklist: whole passages with headings,
filters, combined search, a reranker, permissions and verified citations. In short, a grounded
assistant can only be as good as the passage it is shown. The key ideas: most wrong answers are
errors of search, word search and meaning search are strong together, and permissions belong in the
search, not the instruction. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 6.6); the answer in Section 6.6
- screen: *Why did the checks miss the damaged tables? @checks | Answer: they counted, but never
  asked if a passage stood alone @counted | More questions in the chapter review @more

A question from the chapter review: why had the ingestion checks not found the damaged tables? Think
about it. They counted documents, passages and characters, and never asked whether a passage could
be understood alone. Long tables lost their headings. Now random passages are tested for that every
time. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 6.6) and Study this chapter
- screen: Worked example: retrieval for store procedures @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example turns forty six food safety tables into six hundred ten
records, each with product, value, limit and source. Then practice the chapter with its flashcards,
quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
