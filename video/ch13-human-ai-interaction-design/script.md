---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch13-human-ai-interaction-design.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 13, 13. Human-AI Interaction Design

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Design the person's task with the same care as the model's.

Human and artificial intelligence interaction design. The person's task deserves the same design
care as the model's.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch13-landscape-light.svg`)
- card: ch13
- reveal: main @approvals | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, approvals for the returns agent, from three designs
compared with employees to a failure with wrong photos. In short, a correct answer nobody believes
has no value, and a wrong one everybody believes does harm. The key ideas: aim for trust that
matches quality, explanations should make checking easier, and consent near a hundred percent within
seconds is a warning. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 13.6); the answer in Section 13.6
- screen: *Why were refunds with wrong photos approved? @employees | Answer: the screen showed
  conclusions, not evidence @ticks | More questions in the chapter review @more

A question from the chapter review: why did eight employees approve refunds with a wrong photo?
Think about it. The screen showed green ticks instead of evidence, yes cost one click and no a
written reason. Even the managers missed errors in a test. The display now shows the evidence. The
chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 13.6) and Study this chapter
- screen: Worked example: approvals for the returns agent @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example redesigns approvals of refunds above twenty euros, so a person
really decides. Then practice the chapter with its flashcards, quiz, mind map and infographic, in
Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
