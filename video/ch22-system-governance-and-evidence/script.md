---
book: ai-systems-architecture-handbook
book_commit: 03340302469bab741f92500a21d8cf2ab03846f1
subject:
  kind: chapter
  source: manuscript/chapters/ch22-system-governance-and-evidence.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Systems Architecture Handbook: chapter 22, 22. System Governance and Evidence

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Create evidence where the fact arises, and connect it to the version.

System governance and evidence. Evidence is created where the fact arises, and connected to the
version.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.8.0,
  `handbook-render/cards/web/ch22-landscape-light.svg`)
- card: ch22
- reveal: main @documentation | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, how documentation is produced: generated facts with
written reasons, by hand with a checklist, or by a central department. In short, someday somebody
asks what the system does, how you know, and what happened on a given day. The key ideas: machines
write facts and people write reasons, and an answer to an authority must be checked against reality.
Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 22.6); the answer in Section 22.6
- screen: *Which check would have prevented the wrong answer? @check | Answer: comparing the file
  with the running system @comparing | More questions in the chapter review @more

A question from the chapter review: which check would have prevented the wrong answer to the
authority? Think about it. Comparing the file with the running system. Seventeen of forty six
statements were no longer true. The pipeline now generates the file for each release, and people
confirm the rest. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 22.6) and Study this chapter
- screen: Worked example: the evidence file of the assistant @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example answers a consumer authority with a polished evidence file
that describes a version switched off long before. Then practice the chapter with its flashcards,
quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Systems
Architecture Handbook.
