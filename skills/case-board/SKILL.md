---
name: case-board
description: Research a question or topic and build an AI-powered interactive page to explore and judge what was found, published as a claude.ai artifact, a ChatGPT Site or a local file. The page lays out findings by sub-question, each with a plain explanation, brief verbatim evidence, what backs it, what weighs against it and what it leaves open, plus sources and their standing, open questions and gaps, a pinned vocabulary, and the reader's marks copied out as Markdown. Where the host offers a model, the reader can ask about, challenge or dig into each finding from the page. A single document can be the main source. Use when the user wants to research, investigate or map a question and wants a page to work through, not only a chat answer. Not for a conversational, reviewer-driven walkthrough of given material (review-assistant), an unattended cold review by other models (review-panel), or line-by-line code review.
metadata:
  source: https://github.com/ivan-avramov/dev-knacks
  version: "0.2.0"
---

# Case board

## Framing

Establish, asking only for what is missing:

- the question, and the decision or work it feeds;
- the sources allowed: the web, documents given, connected tools; a document to examine, if any;
- a prior state to compare against (an earlier version, a past answer), or none;
- who will read the page;
- the host: claude.ai artifact, ChatGPT Site, or a local file. Infer it from the tools you have; ask only if unclear. Load `hosts.md` for that host.

## Ground rules

- Read before writing. Change no source.
- Quote briefly and word for word, with a link or location. Check that each quote occurs exactly in its source. Never present a paraphrase as a quote.
- Keep four voices apart and label each: the sources (quoted), your plain explanation, your opinion, and live answers generated on the page when a reader asks. Label anything drawn from general knowledge rather than a source.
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

One self-contained HTML page, built and published for the host per `hosts.md`. Embed the findings, quotes, sources and vocabulary as one JSON block the page renders from and live actions draw on.

1. Overview:
   - the question; the answer so far in three sentences;
   - figures (findings, contested points, open questions, unsupported claims), each opening a view filtered to those findings;
   - one interactive diagram of the landscape or mechanism; clicking a box explains it and links to its findings;
   - a board: one column per sub-question, one card per finding;
   - what stands out; the reader's overall verdict.
2. Findings, the main view, grouped by sub-question. For each:
   - a plain explanation for a person first, the evidence folded beneath;
   - why it holds, what backs it, what weighs against it, what it leaves open;
   - the reader's mark (Agree, Question, Doubt) and note;
   - the live actions below.
3. Sources: each source, what it supports, its date and its standing.
4. Open questions and gaps: what the evidence cannot yet answer, findings that answer no part of the question, parts of the question that no finding answers, and what to look at next.

Also:

- Put a vocabulary at the top: key terms, sources and findings, each with a short code. Every code in the text opens its definition in a side panel. Definitions stay pinned as a stack, can be collapsed or removed, and pin the definitions they link to. Each shows the source text and your gloss, labelled.
- Give your expert opinion, marked as yours, only on the parts that matter most, each with its strongest counterpoint.
- Plain language; few pictures, each one earning its place; readable on a phone.
- Add a collapsed panel at the top holding the request that produced the page.

## Live actions

Per finding: Ask (a free question), Challenge (the strongest case against it), Simpler (explain it plainer), Dig (search further; only where the host's model can search). On the overview: Draft verdict (from the reader's marks and notes).

- Send the model the finding, its evidence, its sources and the question as data, with instructions to answer from them, say when they do not settle it, and keep to the four voices.
- Label every answer as a live answer, generated on request and not checked. Show the sources a search returns as links.
- Check each quote in an answer against the embedded quotes and source text; mark those that match as found, the rest as unverified.
- Treat answers as text, never markup.
- Where the host offers no model, each action copies a prompt holding the same data and instructions, to paste into a chat.
- Let the reader keep an answer as a note on the finding; kept answers export with the marks.
- Show the actions only once the model is known to be available; the page works fully without them.

## Marks

- Store each reader's marks, notes and kept answers privately, where `hosts.md` says for the host; fall back to the browser's local storage.
- State on the page where marks are stored and who can see them.
- Copy them out as Markdown on request, on every host.

## Before handing over

- Check that the page renders and that every interaction works, with the model available and without it.
- On each revision, keep the voices apart and the quotes verified.
- Give the user the link or file path, and say which live actions and which storage the host provides.
