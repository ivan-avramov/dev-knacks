---
name: grounded-explainer
description: Research a question, topic, decision or change and write an explainer page that argues one answer from checked evidence, as a claude.ai artifact, ChatGPT Site or HTML file. The page opens with the answer as its title and an overview diagram, then a pinned vocabulary quoting sources word for word, sections whose headings state their point, figures where they explain, rival accounts or alternatives not taken, the evidence and its limits, open questions each with a recommendation and its strongest counterpoint, and sources with their standing. Fits a research question and a design doc for a change, pull request or proposal. A board of findings to mark is built only on request. Use only when the user invokes this skill by name or asks for a grounded explainer. Never for a request to explain, ground, research or write up something in the conversation, however deep; not for a reviewer-led walkthrough (review-assistant) or a cold review by other models (review-panel).
disable-model-invocation: true
metadata:
  source: https://github.com/ivan-avramov/dev-knacks
  version: "0.9.0"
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
- Search for what weighs against the answer, not only for support. When every source comes from one party, such as a vendor's own documentation, look for independent ones: outage reports, critiques, third-party measurements. If none turn up, say so in the lede's caveat.
- Report what you could not verify, and what you looked for and did not find.

## Checkpoints

In the conversation, before going further:

1. The answer you expect to argue, the sub-questions it rests on, and the sources planned for each. Continue on the user's go.
2. The outline: the title as the answer; each section heading, stated as its point; under each, the two or three pieces of evidence it rests on and what weighs against it; the open questions, each with your recommendation. Build the page on the user's go.

Never present a list of findings for the user to judge one by one.

## Page

One self-contained HTML page, built and published for the host per `hosts.md`, read top to bottom like a well-made design doc or long-form explainer. In order:

1. A collapsed panel at the top holding the user's request word for word: each of their messages that shaped the page, in order, unedited, with a Copy button. Never a paraphrase or a reconstructed prompt.
2. A meta line: what the page covers, the state or sources it reads from, the date.
3. The title: the answer, as one sentence that makes a claim. Under it, a lede of three to five sentences: the answer, why it holds, the main caveat.
4. An overview diagram of the mechanism or landscape the answer turns on. Label the arrows; mark what is new, contested or inferred; let the caption state the claim. Terms and items in it open their definitions. Draw it to the standard in Pictures below.
5. A row of section links.
6. The vocabulary: only the few concepts the answer turns on, grouped. Not every term used, and no sources; those stay linked where they appear and in the sources table.
7. The body, one section per part of the argument, in the order it needs, scaled to the depth asked for. For a question: context, then each sub-question, then rival accounts. For a change: the problem, goals and non-goals, the design part by part, then the alternatives not taken. Then for both: the evidence and its limits, the open questions, the sources.
8. A footer: the page's history and what could not be checked.

Body sections:

- Each heading states the section's point as a sentence.
- Depth: a simple or short version keeps the answer, the overview, three to five sections, the open questions and the sources, and folds rival accounts and the limits of the evidence into those sections instead of dropping them.
- Prose first: short paragraphs that explain. Each claim names its source or term in the sentence as a link: a term as its own word, a source by its author or short title. Give short codes only to numbered items such as changes, questions or incidents (C1, Q1). Quote in place where the words carry the point, otherwise leave the quote to the definition panel.
- Show comparisons as before and after (for a change, the old and new wording as a diff), a table, or bars; set key figures large, with their source. Follow Data below.
- Mark footing in the sentence where it matters: what the sources say, what you infer, what is assumed. Put your own reading of a point in a labelled note.
- Open questions as a table: the question, your recommendation, the strongest counterpoint ranked strong, moderate or weak, and its state.
- Sources as a list or table: each with its date, its standing and what it supports.

Pictures:

- Besides the overview, look in each section for a detail that a picture would convey better than prose. Draw one to three such figures where they earn their place, each inside the section it explains, with a caption that states its point; none where prose is clearer.
- Choose each figure's form as an expert in the field would draw it. Software: an architecture or component diagram, a sequence or data-flow diagram, a state machine. A physical subject: a recognisable illustration, a plan, a cross-section or a map. Change over time: a timeline. Numbers: a chart. An argument: a map of claims and objections. A change: before and after, side by side.
- Read the host's design and diagram guidance first, where `hosts.md` names it.
- Diagrams: shapes aligned to a grid with even gaps; components and boundaries named as the sources name them; every arrow labelled with what it carries or does; the part the point turns on in the accent colour; nothing decorative.
- Illustrations: recognisable objects in true proportion and in their real setting, one light direction with shadow planes, two or three depth layers, parts labelled in place. Never stick figures, bare boxes or clip-art standing in for real things.
- Animate a figure where its subject moves: messages or requests travelling between components in order, steps of a process lighting up in turn, a state changing, a quantity growing over time. Give it play, pause and step controls; keep the still frame fully labelled and readable; stop it under reduced-motion settings and while it is off screen; animate only position and opacity. Never animate for decoration.
- Size the overview to carry the first screen, from a third to half of it. It fits a phone screen without sideways scrolling: re-lay it out or simplify it on narrow screens. A body figure may scroll sideways only when it cannot fit. Keep every figure's labels legible at phone width.
- Look at each figure rendered at full size and at phone width, and run each animation through once; redraw anything that reads as a placeholder.

Data:

- Never show more precision than the data has. Length, position, area and colour scale all claim a measurement: use them only for a quantity a source reports or one you calculated and label as yours.
- Match the form to what is known. An order or ranking: an ordered list or steps. Categories: labels or groups. A judgement, such as the strength of evidence or your confidence: words (strong, moderate, thin). A measured quantity: a chart on a true scale.
- Draw to scale, from a zero baseline for bars. When values span orders of magnitude, use a labelled logarithmic scale or put the numbers in words; never a scale that is not to scale.
- Keep the source's precision and uncertainty: round as it rounds, show its ranges and error bars, write "about" where it does. Do not derive precise figures from rough inputs.
- Mark illustrative or assumed numbers as such inside the figure, not only in its caption.

Vocabulary panel:

- Every linked term, source or numbered item in the text opens its definition in a side panel. Definitions stay pinned as a stack, newest on top; each can be collapsed or removed; links inside a definition pin theirs too.
- The panel's header shows how many definitions are pinned and holds Collapse all (which becomes Expand all), Clear and Close. Closing keeps the stack: a small button with the count stays on screen to reopen it. Escape closes the panel.
- Dock the panel beside the text, never over it. From about 720px wide, the panel takes at most 40% of the width and the main column narrows to the rest, so both stay fully visible; closing it restores the full width. Below that, open it as a bottom sheet of at most 60% of the height, with a close button.
- Each definition quotes its source word for word with its location, then your gloss, labelled as yours. Where two states are compared, a toggle shows the definition in each.
- Embed the vocabulary, quotes and sources as one JSON block the panel renders from.

Also:

- Give your recommendation on the answer and on every open question, each with its strongest counterpoint.
- Plain language for the stated reader; define a term once, then link it where it recurs. No counts of findings as figures; no lists of facts standing in for explanation.
- Readable on a phone.
- In-page questions to a model are off by default. Add them only when the user asks: an Ask box on each section and each open question, following Live answers in `board.md` and the host's recipe in `hosts.md`.

## Before handing over

- Test in a real browser before calling it done. Open every link to the panel and any toggle. With two definitions pinned, capture the page at about 1280, 720 and 390px wide, and check that no text sits under the panel and nothing scrolls sideways. Where the browser cannot size its window that small, load the page in a frame of that width. If no browser can be driven, say so.
- On each revision, keep the voices apart and the quotes verified.
- Give the user the link or file path, what the page does on that host, and what you could not check.
