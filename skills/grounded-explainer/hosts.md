# Hosts

Build for the host the session runs in. The page renders everywhere. Live answers and stored marks, used only in board mode or by Ask boxes the user asked for, depend on the host; skip those lines otherwise.

## claude.ai artifact

Applies in claude.ai, and in Claude Code or Claude Desktop with the claude-artifacts connector.

- Publish: with the connector, read its `guide` (topics `pages`, `design`; `diagrams` for the diagram) before the first publish; create with `publish_version`, revise with `edit_version`. In claude.ai, use the built-in artifact tool.
- Declare, after the first publish, only what the page uses: `declare_capabilities` with `sample` (`{webSearch: true}` for Dig) for live answers, `db: {}` and `user: {}` for stored marks. Read `describe_capabilities` for `sample`, `db` and `user` before writing page code. Without declaration support, the page runs without them.
- Model: `const sample = await claude.use("sample")`; `null` → copy-prompt fallback. `await sample(input, {onText, signal})` → `{text, truncated}`; `webSearch: true` only on Dig, and only if `(await sample.limits()).webSearch`; show the returned `sources` as links. Call on click only. The first call asks the reader's consent; hide actions on `not_granted`, back off on `rate_limited`, never retry in a loop. Calls use the reader's own Claude usage.
- Marks: `const db = await claude.use("db")`, `const user = await claude.use("user")`; store under `data/users/<await user.id()>/marks`, one document per finding. That path is private even from the owner. `db` is `null` when signed out → local storage.
- Page statement: marks are private to the reader's account; in a Team or Enterprise organization the owner can see who opened the page and when.
- Never call `window.claude.*` members other than `use`.

## ChatGPT Site

Applies in ChatGPT web or desktop, or Codex, with Sites. Sites has no documented model API for page code.

- Publish: ask ChatGPT or Codex to build a Site (or mention `@Sites`); review the private preview; save a version; deploy. Default sharing: "Just me" or "Only those invited", until the user says otherwise.
- Model, default: copy-prompt fallback for every live action.
- Model, only when the user asks for in-page answers and accepts the cost: a server route that calls the OpenAI API with the user's key stored as a Site secret. Never put the key in client code. Rate-limit per signed-in visitor. Tell the user every visitor's question is billed to their key. Dig needs a model with web search on that route; otherwise omit it.
- Marks: require "Sign in with ChatGPT"; key rows in the Site database by the signed-in identity (`oai-authenticated-user-email` header, read server-side); enforce in server code that a visitor reads and writes only their own rows. Signed out → local storage.
- Page statement: marks are stored in the Site's database, which the Site's editors can read.

## Local file

Any other host, or when no publishing tool is available.

- Write one HTML file; give the user its absolute path.
- Model: copy-prompt fallback.
- Marks: local storage; the page says they stay in this browser.
