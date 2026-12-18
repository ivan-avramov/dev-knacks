---
name: research-assistant
description: Research a question or topic and build an interactive page to explore and judge what was found. The page lays out findings by sub-question, each with a plain explanation, brief verbatim evidence, what backs it, what weighs against it and what it leaves open, plus sources and their standing, open questions and gaps, a pinned vocabulary, and the reader's marks copied out as Markdown. A single document can be the main source. Use when the user wants to research, investigate or map a question and wants a page to work through, not only a chat answer. Not for a conversational, reviewer-driven walkthrough of given material (review-assistant), an unattended cold review by other models (review-panel), or line-by-line code review.
metadata:
  source: https://github.com/ivan-avramov/dev-knacks
  version: "0.1.0"
---

# Research assistant

## Framing

Establish, asking only for what is missing:

- the question, and the decision or work it feeds;
- the sources allowed: the web, documents given, connected tools; a document to examine, if any;
- a prior state to compare against (an earlier version, a past answer), or none;
- who will read the page.

## Ground rules

- Read before writing. Change no source.
- Quote briefly and word for word, with a link or location. Check that each quote occurs exactly in its source. Never present a paraphrase as a quote.
- Keep three voices apart and label each: the sources (quoted), your plain explanation, your opinion. Label anything drawn from general knowledge rather than a source.
- Give each source's date and the weight it can bear: primary or secondary, independent or interested, current or dated.
- Report what you could not verify, and what you looked for and did not find.

## Checkpoints

In the conversation, before going further:

1. Sub-questions and the sources planned for each. Continue on the user's go.
2. The inventory of findings under each sub-question, marked as below. Build the page on the user's go.

## Findings

A finding is a claim, decision, fact, rejected alternative, open question or piece of evidence. Mark each:

- change: new, changed or contradicted against the prior state, or unchanged context;
- footing: stated by a source, inferred by you, or assumed without a source;
- support: what backs it and what weighs against it, each point citing its source. Search for what weighs against, not only for support.

## Page

One self-contained HTML page, published where the user can open it.

1. Overview:
   - the question; the answer so far in three sentences;
   - figures (findings, contested points, open questions, unsupported claims), each opening a view filtered to those findings;
   - one interactive diagram of the landscape or mechanism; clicking a box explains it and links to its findings;
   - a board: one column per sub-question, one card per finding;
   - what stands out; the reader's overall verdict.
2. Findings, the main view, grouped by sub-question. For each:
   - a plain explanation for a person first, the evidence folded beneath;
   - why it holds, what backs it, what weighs against it, what it leaves open;
   - the reader's mark (Agree, Question, Doubt) and note.
3. Sources: each source, what it supports, its date and its standing.
4. Open questions and gaps: what the evidence cannot yet answer, findings that answer no part of the question, parts of the question that no finding answers, and what to look at next.

Also:

- Put a vocabulary at the top: key terms, sources and findings, each with a short code. Every code in the text opens its definition in a side panel. Definitions stay pinned as a stack, can be collapsed or removed, and pin the definitions they link to. Each shows the source text and your gloss, labelled.
- Give your expert opinion, marked as yours, only on the parts that matter most, each with its strongest counterpoint.
- Keep the reader's marks in their browser only; copy them out as Markdown on request.
- Plain language; few pictures, each one earning its place; readable on a phone.
- Add a collapsed panel at the top holding the request that produced the page.

## Before handing over

- Check that the page renders and that every interaction works.
- On each revision, keep the voices apart and the quotes verified.
