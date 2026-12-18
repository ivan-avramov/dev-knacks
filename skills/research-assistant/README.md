# research-assistant

An agent skill that researches a question and builds an interactive page to explore and judge what it found. The page lays the findings out by sub-question, each with a plain explanation, brief verbatim evidence, what backs it, what weighs against it and what it leaves open. The reader marks each finding Agree, Question or Doubt, adds a note, and copies the whole set out as Markdown. A single document can be the main source, which makes the page a way to examine what that document holds.

## What the page holds

- **Overview:** the question, the answer so far in three sentences, figures that each open a filtered view, one interactive diagram of the landscape, a board with one card per finding, what stands out, and the overall verdict.
- **Findings:** each with a plain explanation first, the evidence folded beneath, what backs it, what weighs against it and what it leaves open, then the reader's mark and note.
- **Sources:** what each supports, its date and how much weight it can bear.
- **Open questions and gaps:** what the evidence cannot yet answer, and what to look at next.
- A vocabulary with a side panel of pinned definitions, and the agent's own opinion only where it matters.

## Why it works this way

- **A page, not a report.** A narrative report is read once. A page with findings, evidence and marks is worked through: the reader can doubt one finding, follow a term, filter to the contested points and come back.
- **Three voices, labelled.** The sources, the agent's explanation and the agent's opinion are kept apart, so a reader always knows what they are looking at. Every quote is checked to occur word for word in its source, so a paraphrase cannot pass as a quote. Quotes stay brief, with a link to the rest.
- **Two checkpoints.** The agent agrees the sub-questions and sources first, then the inventory of findings, before it builds anything. Correcting a list is cheap; correcting a finished page is not.
- **Against, not only for.** The agent searches for what weighs against each finding. Research that only collects support confirms what the asker already believed.
- **Sources carry their standing.** Each source shows its date and whether it is primary, independent and current, so a strong claim resting on a weak source is visible.
- **Opinion only where it matters.** Takes on every item become noise; a few, each with its strongest counterpoint, get read.
- **Marks stay local.** The reader's marks live in their own browser and leave only when copied out, so a shared page shows everyone the same findings and nobody else's marks.

## Using it

Give the agent the question, what it is for, the sources it may use, and who will read the page. To examine a document, name it as the main source; to see what changed, give a prior version or an earlier answer. Expect a round or two of feedback on the first page.

## Install

Install as described in the [dev-knacks README](https://github.com/ivan-avramov/dev-knacks#install). The skill folder holds `SKILL.md`. The agent needs a way to publish or show a self-contained HTML page, and, for research beyond the documents you give it, web search or connected tools.
