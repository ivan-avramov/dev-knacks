# case-board

An agent skill that researches a question and builds an AI-powered interactive page to explore and judge what it found: a claude.ai artifact, a ChatGPT Site, or a local HTML file. The page lays the findings out by sub-question, each with a plain explanation, brief verbatim evidence, what backs it, what weighs against it and what it leaves open. The reader marks each finding Agree, Question or Doubt, adds a note, asks the model about it from the page, and copies the whole set out as Markdown. A single document can be the main source, which makes the page a way to examine what that document holds.

Formerly `research-assistant` (0.1.0). The name changed because "research" skills are many and the old name collided with them.

## What the page holds

- **Overview:** the question, the answer so far in three sentences, figures that each open a filtered view, one interactive diagram of the landscape, a board with one card per finding, what stands out, and the overall verdict.
- **Findings:** each with a plain explanation first, the evidence folded beneath, what backs it, what weighs against it and what it leaves open, then the reader's mark and note.
- **Live actions:** on each finding, Ask, Challenge (the strongest case against), Simpler, and Dig (search further); on the overview, Draft verdict from the reader's marks.
- **Sources:** what each supports, its date and how much weight it can bear.
- **Open questions and gaps:** what the evidence cannot yet answer, and what to look at next.
- A vocabulary with a side panel of pinned definitions, and the agent's own opinion only where it matters.

## Hosts

| Host | Live actions | Marks |
|---|---|---|
| claude.ai artifact | Answered in the page by Claude, on the reader's own usage; Dig searches the web and cites sources | Private to the reader's claude.ai account |
| ChatGPT Site | Each action copies a ready prompt to paste into ChatGPT. On request, a server route answers in the page with your OpenAI key, billed to you | In the Site's database, after Sign in with ChatGPT; the Site's editors can read it |
| Local file | Each action copies a ready prompt | In the browser |

ChatGPT Sites documents no way for page code to call a model, so in-page answers there need your own API key. The skill uses one only when you ask, and keeps it server-side.

## Why it works this way

- **A page, not a report.** A narrative report is read once. A page with findings, evidence and marks is worked through: the reader can doubt one finding, follow a term, filter to the contested points and come back.
- **Four voices, labelled.** The sources, the agent's explanation, the agent's opinion and the live answers the page generates are kept apart, so a reader always knows what they are looking at. Every quote the agent writes is checked to occur word for word in its source. Live answers cannot be checked that way, so they are labelled as such, and any quote in them is matched against the page's own evidence and flagged if it is not found.
- **Grounded answers.** The page embeds its findings, quotes and sources as data and sends the relevant part with each question, so the model answers from the research rather than from memory, and says when the research does not settle it.
- **Works without a model.** The page is complete without the live actions; they appear only when the host offers a model, and otherwise copy a prompt with the same data.
- **Two checkpoints.** The agent agrees the sub-questions and sources first, then the inventory of findings, before it builds anything. Correcting a list is cheap; correcting a finished page is not.
- **Against, not only for.** The agent searches for what weighs against each finding, and the Challenge action does the same on demand. Research that only collects support confirms what the asker already believed.
- **Sources carry their standing.** Each source shows its date and whether it is primary, independent and current, so a strong claim resting on a weak source is visible.
- **Opinion only where it matters.** Takes on every item become noise; a few, each with its strongest counterpoint, get read.
- **Marks are the reader's.** Each reader's marks are stored privately where the host allows, and the page says where, so a shared page shows everyone the same findings and nobody else's marks.

## Using it

Give the agent the question, what it is for, the sources it may use, and who will read the page. To examine a document, name it as the main source; to see what changed, give a prior version or an earlier answer. Run it in the place you want the page hosted: claude.ai or Claude Code with the claude-artifacts connector for an artifact, ChatGPT or Codex with Sites for a Site. Expect a round or two of feedback on the first page.

## Install

Install as described in the [dev-knacks README](https://github.com/ivan-avramov/dev-knacks#install). The skill folder holds `SKILL.md` and `hosts.md`. The agent needs a way to publish or show a self-contained HTML page, and, for research beyond the documents you give it, web search or connected tools.
