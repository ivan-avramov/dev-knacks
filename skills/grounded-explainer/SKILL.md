---
name: grounded-explainer
description: Research a question, topic, decision or change and write an explainer page that argues one answer from checked evidence, as a claude.ai artifact, ChatGPT Site or HTML file. The page opens with the answer as its title and one diagram of the mechanism, then a pinned vocabulary quoting sources word for word, sections whose headings state their point, rival accounts or alternatives not taken, the evidence and its limits, open questions each with a recommendation and its strongest counterpoint, and sources with their standing. Fits a research question and a design doc for a change, pull request or proposal. A board of findings to mark is built only on request. Use when the user asks for an explainer, a write-up, a design doc or a page, or asks to research or explain a question in depth, including from research or documents already gathered; not for a quick chat answer. Not for a reviewer-led walkthrough of given material (review-assistant), a cold review by other models (review-panel) or line-by-line code review.
metadata:
  source: https://github.com/ivan-avramov/dev-knacks
  version: "0.4.0"
---

# Grounded explainer

## Framing

Establish, asking only for what is missing:

- the question or the change, and what the reader will do with the answer;
- the reader and what they already know;
- the sources allowed: the web, documents given, a repository, connected tools; the main source, if one;
- a prior state to compare against (an earlier version, the code before a change), or none;
- the host: claude.ai artifact, ChatGPT Site, or local file. Infer it from the tools you have; ask only if unclear. Load `hosts.md` for that host.

Mode: explainer, the default. Build a board only when the user asks for a board; then follow `board.md` in place of the Checkpoints, Page and Before handing over sections below.

## Ground rules

- Read before writing. Change no source. For a repository, read from a clean checkout of each state you compare, never from the user's working tree.
- Quote briefly and word for word, with a link or location; for code, file and line. Check that each quote occurs exactly in its source before it goes on the page, by script where you can. Never present a paraphrase as a quote.
- Keep the voices apart and label them: the sources (quoted), your explanation, your opinion. Label anything from general knowledge rather than a source.
- Give each source its date and standing: primary or secondary, independent or interested, current or dated.
- Search for what weighs against the answer, not only for support.
- Report what you could not verify, and what you looked for and did not find.

## Checkpoints

In the conversation, before going further:

1. The answer you expect to argue, the sub-questions it rests on, and the sources planned for each. Continue on the user's go.
2. The outline: the title as the answer; each section heading, stated as its point; under each, the two or three pieces of evidence it rests on and what weighs against it; the open questions, each with your recommendation. Build the page on the user's go.

Never present a list of findings for the user to judge one by one.

## Page

One self-contained HTML page, built and published for the host per `hosts.md`, read top to bottom like a well-made design doc or long-form explainer. In order:

1. A collapsed panel at the top holding one prompt that would reproduce the page, with a Copy button.
2. A meta line: what the page covers, the state or sources it reads from, the date.
3. The title: the answer, as one sentence that makes a claim. Under it, a lede of three to five sentences: the answer, why it holds, the main caveat.
4. One diagram of the mechanism or landscape the answer turns on. Label the arrows; mark what is new, contested or inferred; let the caption state the claim. Codes in it open their definitions.
5. A row of section links.
6. The vocabulary: key terms, sources and named items, each with a short code, grouped.
7. The body, one section per part of the argument, in the order it needs. For a question: context, then each sub-question, then rival accounts. For a change: the problem, goals and non-goals, the design part by part, then the alternatives not taken. Then for both: the evidence and its limits, the open questions, the sources.
8. A footer: the page's history and what could not be checked.

Body sections:

- Each heading states the section's point as a sentence.
- Prose first: short paragraphs that explain. Each claim sits in the prose with the code of its source or term; quote in place where the words carry the point, otherwise leave the quote to the definition panel.
- Show comparisons as before and after (for a change, the old and new wording as a diff), a table, or bars; set key figures large, with their source.
- Mark footing in the sentence where it matters: what the sources say, what you infer, what is assumed. Put your own reading of a point in a labelled note.
- Open questions as a table: the question, your recommendation, the strongest counterpoint ranked strong, moderate or weak, and its state.
- Sources as a list or table: each with its date, its standing and what it supports.

Vocabulary panel:

- Every code or term in the text opens its definition in a side panel. Definitions stay pinned as a stack, newest on top; each can be collapsed or removed; codes inside a definition pin theirs too.
- Each definition quotes its source word for word with its location, then your gloss, labelled as yours. Where two states are compared, a toggle shows the definition in each.
- Embed the vocabulary, quotes and sources as one JSON block the panel renders from.

Also:

- Give your recommendation on the answer and on every open question, each with its strongest counterpoint.
- Plain language for the stated reader; define a term once, then use its code. No counts of findings as figures; no lists of facts standing in for explanation.
- Few pictures, each earning its place; readable on a phone.
- In-page questions to a model are off by default. Add them only when the user asks: an Ask box on each section and each open question, following Live answers in `board.md` and the host's recipe in `hosts.md`.

## Before handing over

- Render the page; open every code, the panel and any toggle; check it at phone width.
- On each revision, keep the voices apart and the quotes verified.
- Give the user the link or file path, what the page does on that host, and what you could not check.
