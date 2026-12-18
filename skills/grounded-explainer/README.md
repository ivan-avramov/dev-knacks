# grounded-explainer

An agent skill that researches a question, topic, decision or change and writes a research-backed explainer page: a claude.ai artifact, a ChatGPT Site, or a local HTML file. The page argues one answer. Its title is the answer, an overview diagram shows the mechanism, and each section's heading states its point. Every claim is grounded in brief quotes checked word for word against their sources, and every term opens its source text in a side panel. It suits a research question written for any reader as well as a design doc for a change, a pull request or a proposal, grounded in a repository or documents.

History: `research-assistant` 0.1.0, then `case-board` 0.2.0, then `grounded-explainer` 0.3.0. Version 0.4.0 widens the trigger: asking for an explainer, a write-up or a design doc, or to explain a question in depth, now calls the skill, including when the research is already gathered, where 0.3.0 waited for a request for a page. Version 0.5.0 docks the definition panel beside the text instead of over it, adds up to three figures beside the overview diagram, animated where their subject moves, where a picture explains a detail better than prose, sets a standard for drawing them, and requires a browser check of the page with the panel open. The first rename avoided the many "research" skills. This one follows a change of shape. `case-board` built a worksheet: a board of atomic findings, each to be marked Agree, Question or Doubt and interrogated through live AI actions. The pages it was modelled on were explainers, and the name itself pulled the output toward a board. The board survives as an opt-in mode.

## What the page holds

- **Top:** a collapsed panel with the prompt that would rebuild the page; a meta line; the answer as the title, with a short lede; an overview diagram of the mechanism; section links; a vocabulary of terms, sources and named items, each with a short code.
- **Body:** one section per part of the argument. For a question: context, each sub-question, rival accounts. For a change: the problem, goals and non-goals, the design part by part with before and after wording, the alternatives not taken. Then the evidence and its limits, the open questions with a recommendation and the strongest counterpoint for each, and the sources with their date and standing.
- **Side panel:** any code or term opens its definition, quoted word for word from its source with its location, beside the agent's labelled gloss. Definitions stay pinned as a stack. When two states are compared, such as a pull request and main, a toggle shows each.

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
- **Definitions beside the text.** Codes keep the prose short. The pinned panel lets a reader check a term or a quote without losing their place, and a stack lets them compare several. The panel docks beside the text and the text narrows to make room, because a panel laid over the page hides the sentence the reader was checking.
- **Pictures where they explain.** The overview diagram carries the answer on the first screen. Inside the body, a sequence, a layout, a comparison or a before and after is often clearer drawn than described, so the agent looks for such details and draws one to three figures where they earn their place. Each takes the form an expert in that field would draw, so software research gets architecture, sequence or data-flow diagrams, and a historical or physical subject gets illustrations, plans or timelines.
- **Motion where the subject moves.** A message flow, a request path or a sequence of steps is easier to follow when it plays out in order, so such figures animate, with play, pause and step controls and a still frame that reads on its own. Nothing moves for decoration, and motion stops for readers who turn it off.
- **Drawn with care.** A diagram is precise: aligned, every arrow labelled, components named as the sources name them. An illustration is recognisable, drawn in true proportion. Stick figures and bare boxes tell the reader the page was not worked on.
- **Tested with the panel open.** A page can look finished closed and still fail open. The agent captures it at desktop, side-pane and phone widths with definitions pinned before handing it over.
- **Opinion where a decision is due.** The agent recommends an answer to the main question and to each open question, each with its strongest counterpoint. Elsewhere it explains.
- **Two checkpoints.** First the expected answer and the sources, then the outline with its headings and the evidence under each. Correcting an outline is cheap; correcting a finished page is not.
- **Against, not only for.** Rival accounts, alternatives not taken and the limits of the evidence each get their own section, so the answer is shown to survive them.

## Using it

Give the agent the question or the change, what the answer is for, the reader, the sources it may use, and any prior state to compare against. For a pull request or a design, name the repository and the states to compare; the agent reads from clean checkouts, never your working tree. Ask for Ask boxes or a board explicitly if you want them. Run it in the place you want the page hosted: claude.ai or Claude Code with the claude-artifacts connector for an artifact, ChatGPT or Codex with Sites for a Site.

## Install

Install as described in the [dev-knacks README](https://github.com/ivan-avramov/dev-knacks#install). The skill folder holds `SKILL.md`, `board.md` and `hosts.md`. The agent needs a way to publish or show a self-contained HTML page, and, for research beyond the documents you give it, web search or connected tools.
