# grounded-explainer

An agent skill that researches a question, topic, decision or change and writes a research-backed explainer page: a claude.ai artifact, a ChatGPT Site, or a local HTML file. The page argues one answer. Its title is the answer, an overview diagram shows the mechanism, and each section's heading states its point. Every claim is grounded in brief quotes checked word for word against their sources, and every term opens its source text in a side panel. It suits a research question written for any reader as well as a design doc for a change, a pull request or a proposal, grounded in a repository or documents.

History: `research-assistant` 0.1.0, then `case-board` 0.2.0, then `grounded-explainer` 0.3.0. Version 0.4.0 widens the trigger: asking for an explainer, a write-up or a design doc, or to explain a question in depth, now calls the skill, including when the research is already gathered, where 0.3.0 waited for a request for a page. Version 0.5.0 docks the definition panel beside the text instead of over it, adds up to three figures beside the overview diagram, animated where their subject moves, where a picture explains a detail better than prose, sets a standard for drawing them, and requires a browser check of the page with the panel open. Version 0.6.0 shows the user's request word for word at the top instead of a reconstructed prompt, names terms and sources in the prose as words instead of short codes, keeps charts to quantities a source reports, and scales the number of sections to the depth asked for. Version 0.7.0 triggers only when the skill is invoked by name or a grounded explainer is asked for: "explain" is too common a request to start building a page. In Claude Code, `disable-model-invocation: true` enforces this, so only `/grounded-explainer` starts it there; Codex and Cursor follow the description, which says the same. Version 0.8.0 gives the definition panel stack controls: a count, Collapse all, Clear, Close and a button to reopen it; looks for independent sources when all come from one party; and makes the overview fit a phone without sideways scrolling. Version 0.9.0 keeps the vocabulary to the concepts the answer turns on and replaces the rule against invented numbers with a general one against false precision in any figure. The first rename avoided the many "research" skills. This one follows a change of shape. `case-board` built a worksheet: a board of atomic findings, each to be marked Agree, Question or Doubt and interrogated through live AI actions. The pages it was modelled on were explainers, and the name itself pulled the output toward a board. The board survives as an opt-in mode.

## What the page holds

- **Top:** a collapsed panel with the user's request, word for word; a meta line; the answer as the title, with a short lede; an overview diagram of the mechanism; section links; a vocabulary of the few concepts the answer turns on.
- **Body:** one section per part of the argument. For a question: context, each sub-question, rival accounts. For a change: the problem, goals and non-goals, the design part by part with before and after wording, the alternatives not taken. Then the evidence and its limits, the open questions with a recommendation and the strongest counterpoint for each, and the sources with their date and standing.
- **Side panel:** any linked term, source or numbered item opens its definition, quoted word for word from its source with its location, beside the agent's labelled gloss. Definitions stay pinned as a stack, with Collapse all, Clear and Close in the panel's header and a button to reopen it. When two states are compared, such as a pull request and main, a toggle shows each.

## Modes

| Mode | When | What it adds |
|---|---|---|
| Explainer | Default | The page above. |
| Explainer with Ask boxes | When asked | An Ask box per section and open question, answered in the page where the host offers a model. |
| Board | Only when a board is asked for | Findings as cards to mark Agree, Question or Doubt, live actions per finding (Ask, Challenge, Simpler, Dig), private marks, Markdown export. See `board.md`. |

## Hosts

| Host | Live answers (opt-in modes) | Marks (board mode) |
|---|---|---|
| claude.ai artifact | Answered in the page by Claude, on the reader's own usage; Dig searches the web | Private to the reader's claude.ai account |
| ChatGPT Site | A ready prompt to paste into ChatGPT; in-page answers only with your own OpenAI key, kept server-side | In the Site's database, readable by the Site's editors |
| Local file | A ready prompt | In the browser |

## Why it works this way

- **An argument, not an inventory.** A reader who asked a question wants the answer and the reasons, in an order that builds. A list of findings hands the work of synthesis back to the reader and invites them to audit each item.
- **The title is the answer.** A topic as a title says nothing. A claim tells the reader in one line what the page establishes, and every section after it either supports, limits or questions that claim.
- **Headings state their point.** Someone who reads only the headings should still get the argument.
- **Checked quotes, labelled voices.** The sources' words, the agent's explanation and the agent's opinion are kept apart, and every quote is checked to occur word for word in its source, so the page can be trusted without re-reading every source.
- **Words, not codes.** A term appears as itself and a source by its author, both clickable, so the prose reads to someone who has never seen the vocabulary. Short codes are kept for numbered items, such as a change or an open question, where a number is the natural name.
- **Definitions beside the text.** The pinned panel lets a reader check a term or a quote without losing their place, and a stack lets them compare several. The panel docks beside the text and the text narrows to make room, because a panel laid over the page hides the sentence the reader was checking.
- **No more precision than the data has.** A bar, a position or a colour scale claims a measurement. So a ranking is shown as an order, a judgement in words, and only a reported or labelled calculated quantity gets a chart, drawn to scale, with the source's own rounding and uncertainty. A chart of the agent's confidence, or bars "not to scale", look measured and are not.
- **A vocabulary of what matters.** The vocabulary lists the few concepts the answer turns on, not every term and source on the page, so it reads as a map of the idea rather than an index.
- **Depth follows the request.** A simple first version keeps the answer, the overview, a few sections and the open questions, and folds rival accounts and limits into those sections, so it shortens without losing what weighs against the answer.
- **The request as given.** The top panel shows what the user actually wrote, so a reader sees what the page was asked to do, not the agent's restatement of it.
- **Pictures where they explain.** The overview diagram carries the answer on the first screen. Inside the body, a sequence, a layout, a comparison or a before and after is often clearer drawn than described, so the agent looks for such details and draws one to three figures where they earn their place. Each takes the form an expert in that field would draw, so software research gets architecture, sequence or data-flow diagrams, and a historical or physical subject gets illustrations, plans or timelines.
- **Motion where the subject moves.** A message flow, a request path or a sequence of steps is easier to follow when it plays out in order, so such figures animate, with play, pause and step controls and a still frame that reads on its own. Nothing moves for decoration, and motion stops for readers who turn it off.
- **Drawn with care.** A diagram is precise: aligned, every arrow labelled, components named as the sources name them. An illustration is recognisable, drawn in true proportion. Stick figures and bare boxes tell the reader the page was not worked on.
- **The overview fits a phone.** The first picture is the one most readers see, often on a phone, so it re-lays itself out for a narrow screen rather than making the reader scroll sideways.
- **Tested with the panel open.** A page can look finished closed and still fail open. The agent captures it at desktop, side-pane and phone widths with definitions pinned before handing it over.
- **Opinion where a decision is due.** The agent recommends an answer to the main question and to each open question, each with its strongest counterpoint. Elsewhere it explains.
- **Two checkpoints.** First the expected answer and the sources, then the outline with its headings and the evidence under each. Correcting an outline is cheap; correcting a finished page is not.
- **Against, not only for.** Rival accounts, alternatives not taken and the limits of the evidence each get their own section, so the answer is shown to survive them. When every source is one party's own, such as a vendor's documentation, the agent looks for independent accounts, and if it finds none it says so up front, in the lede.

## Using it

Invoke the skill by name (`/grounded-explainer` in Claude Code and Cursor, `$grounded-explainer` in Codex) or ask for a grounded explainer; asking to explain something does not call it. Give the agent the question or the change, what the answer is for, the reader, the sources it may use, and any prior state to compare against. For a pull request or a design, name the repository and the states to compare; the agent reads from clean checkouts, never your working tree. Ask for Ask boxes or a board explicitly if you want them. Run it in the place you want the page hosted: claude.ai or Claude Code with the claude-artifacts connector for an artifact, ChatGPT or Codex with Sites for a Site.

## Install

Install as described in the [dev-knacks README](https://github.com/ivan-avramov/dev-knacks#install). The skill folder holds `SKILL.md`, `board.md` and `hosts.md`. The agent needs a way to publish or show a self-contained HTML page, and, for research beyond the documents you give it, web search or connected tools.
