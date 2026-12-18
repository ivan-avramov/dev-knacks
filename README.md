# dev-knacks

Agent skills for reviewing material, running development work across several models, and writing knowledge-vault notes. Each skill is a folder of Markdown under `skills/` that installs on its own: with `npx skills` for Claude Code, Codex and Cursor at once (recommended), as a Claude Code plugin from the `dev-knacks` marketplace, or by copying the folder. Each skill's README explains what it does and why it works the way it does.

## Catalog

| Skill | Purpose | Version | Requires |
|---|---|---|---|
| [review-assistant](skills/review-assistant/) | Interactive, reviewer-driven review of design docs, products, vendors, patents, repos and benchmarks, ending in a shareable writeup. | 0.1.0 | none |
| [four-eyes](skills/four-eyes/) | Non-trivial development work in separated roles: the session designs and judges, one model implements and tests, another checks the result, a panel reviews once. | 0.10.1 | review-panel 0.5.0 or later |
| [review-panel](skills/review-panel/) | A cold review, verification or research round by a panel of other models, judged by the driving session. | 0.5.0 | none |
| [vnote](skills/vnote/) | Frontmatter schema, relation vocabulary and provenance rules for writing Basic Memory vault notes. | 0.1.0 | Basic Memory MCP server |
| [grounded-explainer](skills/grounded-explainer/) | Research a question or explain a change as a page that argues one answer from checked evidence: the answer as title, an overview diagram and figures where they explain (architecture diagrams for software, illustrations for physical subjects), a pinned vocabulary quoting sources word for word, sections whose headings state their point, rival accounts or alternatives, open questions with recommendations, sources and their standing. A board of findings to mark is opt-in. Runs only when invoked by name. | 0.8.0 | a way to publish or show an HTML page; web search, a repository or connected tools for research beyond given documents; a host model (claude.ai) for opt-in in-page answers |

## Install

Install only the skills you want, or all of them. Keep each skill's folder name; Cursor requires the name to match the folder.

### Recommended: `npx skills`, every agent at once

[`npx skills`](https://github.com/vercel-labs/skills) keeps one copy of each skill in `~/.agents/skills/` and links Claude Code, Codex and Cursor to it, so one install and one update cover every agent on your machine. `-g` makes the install user-wide, for all projects.

Every skill, for all three agents:

```
npx skills add ivan-avramov/dev-knacks --skill '*' -g -a claude-code -a codex -a cursor
```

Chosen skills only; `four-eyes` needs `review-panel`, so install both:

```
npx skills add ivan-avramov/dev-knacks --skill four-eyes --skill review-panel -g -a claude-code -a codex -a cursor
```

Drop any `-a` agent you don't use. Without `-g`, skills install into the current project by default, for that repository only:

```
npx skills add ivan-avramov/dev-knacks --skill <skill> -a claude-code -a codex -a cursor
```

Installed this way, a skill runs as `/<skill>` in Claude Code and Cursor and as `$<skill>` in Codex, and also triggers from its description. If you also installed the Claude Code plugins below, remove them (`claude plugin uninstall <skill>@dev-knacks`) so each skill loads once.

### Alternative: Claude Code plugin

For Claude Code only. On Claude Code 2.1.275 or later, one command adds the marketplace and installs a skill:

```
/plugin install review-assistant --marketplace ivan-avramov/dev-knacks
/plugin install four-eyes --marketplace ivan-avramov/dev-knacks
/plugin install review-panel --marketplace ivan-avramov/dev-knacks
/plugin install vnote --marketplace ivan-avramov/dev-knacks
/plugin install grounded-explainer --marketplace ivan-avramov/dev-knacks
```

On earlier versions, add the marketplace first:

```
/plugin marketplace add ivan-avramov/dev-knacks
/plugin install <skill>@dev-knacks
```

A plugin skill runs as `/<skill>:<skill>`, for example `/review-assistant:review-assistant`, and also triggers from its description. Installing `four-eyes` pulls in `review-panel` automatically.

### Manual copy

Or copy `skills/<skill>/` into an agent's skills folder, keeping the folder name. Example: `mkdir -p ~/.agents/skills && cp -R skills/review-assistant ~/.agents/skills/review-assistant`. To track `git pull` instead, symlink from a clone's root: `mkdir -p ~/.agents/skills && ln -s "$PWD/skills/<skill>" ~/.agents/skills/<skill>`. For `four-eyes`, install `review-panel` the same way. Paths per agent:

| Agent | User-wide | Per-repo | Invoke |
|---|---|---|---|
| Claude Code | `~/.claude/skills/` | `<repo>/.claude/skills/` | `/<skill>` |
| Codex | `~/.agents/skills/` | `<repo>/.agents/skills/` | `$<skill>` |
| Cursor | `~/.cursor/skills/`, `~/.agents/skills/` | `<repo>/.cursor/skills/`, `<repo>/.agents/skills/` | `/<skill>` |

Cursor also reads the `.claude/skills` and `.codex/skills` paths.

## Update

Installs don't follow new releases on their own.

- **`npx skills`:** `npx skills check` lists skills with upstream changes; `npx skills update -g` updates user-wide installs, `npx skills update -p` the current project's. Add skill names to update only those. Updates follow each skill folder's latest commit on GitHub, not its version, and reach every linked agent at once. To run it unattended, schedule `npx skills update -g -y` (cron or launchd).
- **Claude Code plugin:** each skill's version is pinned, so an update arrives only when that skill's version is bumped. Auto-update is off by default for marketplaces outside Anthropic's: turn it on under `/plugin` → Marketplaces → dev-knacks, or refresh by hand with `/plugin marketplace update dev-knacks`, then `claude plugin update <skill>@dev-knacks` and restart the session.
- **Copy:** copy the folder again after `git pull`. **Symlink:** `git pull` is enough, but the agent then runs whatever is in your clone, including uncommitted edits.

## Global instructions

[`global/AGENTS.md`](global/AGENTS.md) holds my own user-wide instructions, separate from the skills; no skill install includes it. Its first line carries its version. To use it on a machine, link it from a clone's root, then point each agent at the link. `ln -s` refuses to replace an existing file, so move any existing one aside first.

```
mkdir -p ~/.config ~/.codex
ln -s "$PWD/global/AGENTS.md" ~/.config/AGENTS.md
ln -s ~/.config/AGENTS.md ~/.codex/AGENTS.md
```

For Claude Code, put the line `@~/.config/AGENTS.md` in `~/.claude/CLAUDE.md`.

## Repository layout

- `.claude-plugin/marketplace.json`: the marketplace; one plugin entry per skill, with its version.
- `skills/<skill>/`: the skill (`SKILL.md` and its support files) and its human `README.md`. For example `skills/review-assistant/` holds `SKILL.md`, `references/` and `README.md`.
- `extras/four-eyes/`: instruction snippets that make qualifying work invoke four-eyes, and a prompt for removing duplicate tests that earlier versions left behind.
- `global/AGENTS.md`: the master copy of my user-wide agent instructions; see [Global instructions](#global-instructions).
- `tests/`: catalog-wide checks and the review-assistant suite.
- `AGENTS.md`: guidance for agents working on this repository (`CLAUDE.md` imports it).

## Check

```
python3 -m unittest discover -s tests
```

`claude plugin validate .` checks the marketplace manifest.

## License

MIT; see [LICENSE](LICENSE).
