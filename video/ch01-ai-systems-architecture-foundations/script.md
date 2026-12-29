---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch01-ai-systems-architecture-foundations.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 1, 1. AI Systems Architecture Foundations

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Design the system and not the model.

Artificial intelligence systems architecture foundations. The architect designs the system, not the
model.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch1-landscape-light.svg`)
- card: ch1
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway: the model proposes, the parts
around it decide, and every version of model, prompt, knowledge and tools ships as one release. In
short, it covers the distance between a demonstration and a system people rely on. The key ideas:
leave rules, limits and money to code, errors look like correct results, and evaluation cases
connect every stage. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 1.6); the answer in Section 1.6
- screen: *Why was a correct sentence in the instructions harmful? @sentence | Answer: instructions
  overrode sources; facts now live in sources @overrode | More questions in the chapter review @more

A question from the chapter review: why was a correct sentence about headphones in the instructions
harmful? Think about it. Thirty one such fixes piled up, and when the manual changed, the
instruction overrode the new source. Facts now live in sources with an owner, and instructions
describe only behavior. The chapter review has more questions, each naming the section that answers
it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 1.6) and Study this chapter
- screen: Worked example: scoping the store knowledge assistant @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example scopes a store knowledge assistant by naming an owner for
every part, including the people who maintain the manuals. Then practice the chapter with its
flashcards, quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
