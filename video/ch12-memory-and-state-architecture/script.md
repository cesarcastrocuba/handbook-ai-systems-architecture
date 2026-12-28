---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch12-memory-and-state-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 12, 12. Memory and State Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Separate the state of the work from the memory about people.

Memory and state architecture. The state of the work stays separate from the memory about people.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch12-landscape-light.svg`)
- card: ch12
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the review checklist: a decision improved by each
remembered item, entries with source and expiry, and people who can delete them. In short, a model
forgets after each call, so the enterprise decides what is remembered. The key ideas: better access
to existing systems replaces most memory, forgetting improves quality and lowers risk, and a
poisoned memory acts long after the attack. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 12.6); the answer in Section 12.6
- screen: *Why was a confirmed change still an error? @confirmed | Answer: a medical need was stored
  as a preference @preference | More questions in the chapter review @more

A question from the chapter review: why was a confirmed change nevertheless an error? Think about
it. A son on the same account changed a gluten free preference to normal, and a daughter with
coeliac disease received wheat bread. What is dangerous if wrong must never be stored as a
preference. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 12.6) and Study this chapter
- screen: Worked example: memory for the customer assistant @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example keeps the state of open cases and six remembered fields, and
shows customers everything stored about them. Then practice the chapter with its flashcards, quiz,
mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
