# Changelog

## Unreleased

Personal state and knowledge base kinds, the first step toward sharing a
knowledge base between people.

- `kb.kind` in `acadus-kb.toml` is `personal` (the default; every existing
  knowledge base) or `shared`. A personal knowledge base behaves exactly as
  before, byte for byte, on `get`, `queue`, `mark`, the papers list, the
  overview, and the MCP tools.
- Reading status, personal notes, and focus concepts sit behind one
  interface (`personal.py`) with a file backend (the records and the
  config) and an overlay backend (a per-user store; locally the SQLite file
  `overlay/personal.sqlite`). In a shared knowledge base the records carry no
  `reading` block, the index holds no reading status, `## Notes` is the
  team's, and each person sees and changes only their own state. The
  validator rejects a `reading` block in a shared record.
- `--user EMAIL` (default `ACADUS_USER`) on `mark`, `get`, `queue`, `add`,
  `sync`, `serve mcp`, and `serve web` says whose state a shared knowledge
  base shows. `mark` without a user fails in a shared knowledge base.
- `acadus-kb kind show` and `kind set shared --owner EMAIL
  [--keep-notes-as-team-notes]` / `kind set personal --from-user EMAIL`
  convert a knowledge base in place and in git. A record that goes shared
  and comes back has exactly its original bytes, `human_reviewed` records
  included. Both directions refuse on a dirty git working tree.
- In a shared knowledge base `overlay/` stays out of git: a sync commit
  leaves it out, `kind set shared` and `init --kind shared` add it to
  `.gitignore` (and the conversion untracks it), and `validate` fails when
  git tracks a file under it. `kind set personal` removes the ignore line
  unless other users' rows remain.
- `acadus-kb focus show|set|clear [--user EMAIL]` manages focus concepts in
  either kind of knowledge base.
- `personal.strip_personal` returns a record's text without its personal
  state, for contributions to another knowledge base.
- Shared records keep the date they entered the knowledge base in a new
  optional frontmatter field, `added_at`, since they have no `reading`
  block to hold it. Dates in timelines, briefs, and the papers list use it.
- A brief of a shared knowledge base has no reading queue section.
- `kb://` resources could be read from any folder under the knowledge base
  through a path such as `papers/../overlay/personal.sqlite`; the resolved
  path must now sit in an allowed folder.

## 1.1.0 (2026-10-04)

Fixes and additions for running several knowledge bases side by side, as
the Acadus IDE plugin does with one per project.

- The web UI's session cookie is named per port (`acadus_token_<port>`).
  Browsers share cookies across ports, so two servers on 127.0.0.1 used to
  sign each other out. A request is now accepted when any one of its
  cookie or `X-Acadus-Token` header matches, so a stale cookie no longer
  hides a valid header.
- `agent install claude --scope local` registers the MCP server for the
  current directory only, in the user's own Claude Code config, so the
  knowledge base's absolute path is never committed in `.mcp.json`.
- `add --plan` runs the duplicate check and prints how many papers would be
  added and what they would cost, without adding anything.

## 1.0.0 (2026-10-02)

The first release for use across JetBrains Research.

- The pipeline: intake from `inbox/`, `add`, and Zotero; the text ladder;
  one evidence-checked card per paper; the concept and challenge vocabulary
  with promotion and proposals; citations and typed links; "What's new here"
  deltas; concept and challenge synthesis; an incremental SQLite index.
- Completion of candidates at the promotion threshold: a light call drafts
  the definition and parents a well-known concept is missing.
- Challenges promote on a paper that raises, evidences, or reframes them; one
  that only addressing papers support becomes a `promote-challenge` proposal.
- `acadus-kb heal` and the web UI's Source panel for papers without full
  text: retry, a PDF, a DOI, an arXiv id, a PDF URL, or pasted text, with an
  attempt log for every source tried.
- Duplicate checks before anything is added (`add --on-duplicate`, the Drop
  page) and `acadus-kb dedupe` over the library.
- The MCP server, the `acadus-kb` agent skill, `acadus-kb agent install` for
  Claude Code and Codex, and a Claude Code plugin.
- The web UI, with bundled fonts, and a Docker image.
- The documentation and its site.
