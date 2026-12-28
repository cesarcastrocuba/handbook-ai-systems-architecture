---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch20-deployment-and-release-architecture.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 20, 20. Deployment and Release Architecture

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Release the whole and not its parts: model, instruction, index, tools and settings form
  one version with one number.

Deployment and release architecture. Model, instruction, index, tools and settings form one version
with one number.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch20-landscape-light.svg`)
- card: ch20
- reveal: main @releasing | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, releasing version five of the customer assistant,
from its constraints to a failure in a smaller country. In short, one sentence in an instruction can
change more than a thousand lines of code. The key ideas: only the combination tested together may
run together, conversations belong to one version, and you go back first and look for the cause
later. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 20.6); the answer in Section 20.6
- screen: *Which number would have shown the damage on day one? @number | Answer: the old version
  against its previous week @week | More questions in the chapter review @more

A question from the chapter review: which number would have revealed the damage on the first day?
Think about it. The old version compared with its own week before. It fell from ninety one to eighty
two percent because the shared index moved for everyone. The dashboard now shows that column. The
chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 20.6) and Study this chapter
- screen: Worked example: releasing a new assistant version @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example runs a canary with five percent of requests, and the new
version looks better than it is. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
