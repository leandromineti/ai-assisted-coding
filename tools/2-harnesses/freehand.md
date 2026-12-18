---
name: freehand
category: 2
surfaces: [terminal, web, desktop]  # TUI and headless `-p` (cli.py:569-710); `freehand web` on 127.0.0.1 with a token (server.py:8-12); an Electron app wrapping that web server (desktop/). ACP over stdio (acp.py) is an editor protocol, recorded in prose
execution: local  # every surface runs commands on the launching machine; the Harbor adapter copies the runtime into a benchmark's container (integrations/harbor.py:1-8) and is not a user surface
environments: [host, worktree]  # host: bash -lc as the user (agent.py:1515-1521). worktree: opt-in, web/desktop only, when a person creates a conversation (server.py:743-750 → gitflow.py:191-205). Container use is docs advice (docs/container.md); no Dockerfile ships
# environment_relation deliberately UNSET — the product ships no sandbox, drives none and detects none
# ("no sandbox and no approval prompt", docs/security.md:3). pi's null, second instance.
maker: Microsoft
url: https://github.com/microsoft/FreeHand
license: MIT
access: open-source
stack: [Python, Electron]
version: v0.1.5   # = PyPI `freehand-ai` 0.1.5; the wheel's 76 package files are byte-identical to the tag (§ Run probe)
commit: 50ffa88
first_commit: 2026-11-17
stars: 13329
stars_at: 2026-12-18
read_at: 2026-12-18
depth: deep-dive  # all three ADR-0021 components traced at the pin by three readers, load-bearing claims re-read in the main session; run probe on the published wheel against a recording stub, no model called. NOT traced: the web UI's JavaScript (web/app.js, 319 KB) and the desktop app beyond outbound-URL greps; the Copilot provider's device-code flow; the Responses WebSocket steering path; tests/
harness_features:
  mcp: true              # DEFAULT-OFF (no server ships; user config `mcp_servers` or an ACP client). A stdlib client, stdio + streamable HTTP + a persistent mode (mcp.py:17-211). Reached THROUGH BASH (`freehand mcp tools|call`), never as extra tool schemas: "Freehand gives the model one tool, bash, and that does not change here" (mcp.py:3-5)
  lsp: false             # checked and absent: word-bounded grep `lsp|language server|languageserver|pyright|gopls|tsserver|rust-analyzer|textDocument` over src/, docs/, README.md at the pin → one hit, a binary image
  hooks: true            # DEFAULT-OFF (config default "none", docs/config.md:350). 4 events (hooks.py:25): on_session_start, pre_bash, post_bash, post_turn. Only pre_bash has a return contract: non-zero exit blocks the command (agent.py:1510-1513). User config only, never a repository (hooks.py:1,32). Not wired in the bare runtime the benchmark adapter runs
  context_retrieval: model-driven  # bash is the only tool; no index, repo map, embeddings or search tool (grep `embedding|repo ?map|ripgrep|tree-sitter|ctags` over runtime/*.py, session.py, prompt.md → no retrieval code)
  context_compaction: llm-summarize  # DEFAULT-ON as a fallback since 0.1.5, with `compaction.enabled: false` (compaction.py:13): summarizes when estimated context passes context_window − 16384 (agent.py:1397-1400, compaction.py:98-104; product sessions fill the window from a model table, session.py:566) and on any provider overflow error via force=True (agent.py:1724-1727; this half is in v0.1.0). Same model, tools=[], keeps ~20,000 recent tokens native (compaction.py:13,175-207). `enabled: true` moves the trigger to a chosen threshold. The 40,000-char tool-output cut (agent.py:212,1570) is per-result, not a context-pressure mechanism
  turn_end_gates: false  # checked and absent: the only turn exit is agent.py:1854-1855; post_turn is non-blocking and fires after the turn ended (control.py:741-742). The engine does continue past a reply cut off by the output limit and retries empty replies twice (agent.py:1793-1808,1853) — "no reply yet", not a veto on a finished one
  tool_approval: none    # no ask, no policy, no stand-in at dispatch in any surface: dispatch is `if name == "bash": result = self.tool_bash(args, k)` (agent.py:1833-1838). Searched Freehand's own vocabulary (permission|approv|confirm|allowlist|denylist|dangerous|sandbox|policy|full.?auto|yolo|bypass over src/*.py): hits are person-started workbench confirmations and the Copilot org-policy refusal, none at model dispatch. ACP permission requests are not used (acp.py:286-312). Folder trust gates what is READ into the first message, never an action
  gate_model_authority: none  # no gate, so nothing for a model to decide
  unbypassable_gates: false  # no gate and no full-auto flag to dissolve one; an opt-in pre_bash hook is re-read from user config on every event (hooks.py:32), a file the model's own commands can write
  skills: true           # DEFAULT-ON when a skill exists: */SKILL.md with name + description frontmatter (session.py:1030-1043); roots ~/.freehand/skills always, <repo>/.agents/skills and .freehand/skills only in a trusted folder (session.py:1020-1027); name, description (≤500 chars) and path listed in the first message, bodies read on demand (session.py:1066-1070)
  subagents: false       # checked and absent: grep `subagent|sub-agent|spawn_agent|delegate` over the whole tree → only the contributor rules that ban one (AGENTS.md:48, CONTRIBUTING.md:24)
  ptc: false             # checked and absent: no code-execution channel besides bash itself (grep `code.?execution|programmatic` over src/, docs/ → 0)
  plan_mode: false       # checked and absent: grep `plan.mode|plan_mode` → only the same contributor ban (AGENTS.md:48)
  rules_files: ["AGENTS.md", "CLAUDE.md"]  # first that exists per directory, git root down to cwd, 40,000 chars per file (session.py:54,966-977,1052-1064); DEFAULT-ON in a trusted folder, injected into the FIRST USER MESSAGE, not the system prompt. ~/.freehand/AGENTS.md also loads, and that one is not trust-gated (session.py:992-995)
  model_agnostic: true   # 4-entry provider registry (providers.py:1576): OpenAI Responses, Chat Completions, Anthropic Messages, Copilot; 22 service presets (count of `"<id>": {"label"` entries, session.py:57-114). Default is OpenAI Responses, model gpt-6.1-sol (docs/config.md, session.py:29-31); Azure presets sit beside Bedrock and Vertex with no privilege
  session_sharing: true  # ARTIFACT form only: `freehand sessions export` writes Markdown or self-contained HTML locally (cli.py:720-729); no hosted link (export.py makes no network call)
  evals: false           # checked and absent as its OWN harness: tests are offline with scripted fakes ("Never call a real model API from a test", AGENTS.md:50); integrations/harbor.py adapts Freehand to an external benchmark runner and ships no tasks or scoring; nightly-live.yml is a one-task connectivity check
  learning_loop: false   # checked and absent: grep `memory|memories|remember|learn|lesson|reflect` over src/freehand/*.py, runtime/*.py, prompt.md → no agent-written store; /init writes an AGENTS.md only when a person asks (usercommands.py:20-24)
---

# Freehand

Deep-dive 2026-12-18, three readers at the pin, one per ADR-0021 component — **all three
components traced**: the loop, context assembly, and the permission gate. Claims carry
file:line at `50ffa88` (tag `v0.1.5`, 2026-12-09, on `main`'s first-parent line). Run probe
on the published wheel. Promoted from the candidates ledger the day it was sighted;
executes [issue #60](https://github.com/leandromineti/ai-assisted-coding/issues/60). The
paper that introduced it is read in full at
[2026-freehand](../../references/papers/2026-freehand.md); this report is about the
software, and § Paper vs shipped product confronts the two.

## What it is

A Python coding-agent harness from Microsoft: one loop, one `bash` tool, the conversation
kept as a file the model may edit, and a status line after every turn. Around that core
the repository ships a terminal UI, a local web UI, an Electron desktop app, an ACP
server for editors, an MCP client, user hooks, skills, per-turn undo snapshots and a
benchmark adapter. First public commit 2026-12-01; six tagged releases in the nine days
to the pin.

## The distinguishing bet

That the decisions a harness usually makes for the model (which tools, how long a command
may run, what stays in context) are better left to the model, and that the harness's job
is to hand over the lever for each. The contributor rules state it as a prohibition: "Do
not add a feature that decides something for the model: no plan mode, todo tool, sub-agent
tool, automatic compaction or approval prompt" (`AGENTS.md:48-49`).

Its rivals dispute this directly: the six harnesses its paper compares ship 4 to 34
default tools (the paper's Table 1). The read's finding is narrower than the bet: **the core holds it,
and the product around the core has started to make exceptions**, one of which
(`automatic compaction`) contradicts the rule's own list.

## Stack & repo shape

`py(211) js(36) md(32) svg(11) yml(10) json(5)`, 330 tracked files (`repo-facts.sh`).
One Python package, `src/freehand/`, 46 `.py` files (`git ls-tree -r --name-only v0.1.5 -- src/freehand | grep -c '\.py$'`); the largest are `ui.py` (3,344
lines), `runtime/agent.py` (1,885), `runtime/providers.py` (1,809) and `tui.py` (1,777)
(`git show v0.1.5:<path> | wc -l`). `src/freehand/runtime/` is standard-library Python
written to be copied into a benchmark container as it is (`docs/benchmarks.md`); the
rest of the package is the product around it. Runtime dependencies: `prompt_toolkit`,
`rich`, `anthropic` (wheel `METADATA`). `desktop/` is the Electron shell. 170 files
under `tests/`.

## Architecture — the traced loop

`Agent.run_turn` (`runtime/agent.py:1683-1855`) is one `while True`. An iteration:
check the caps, adopt a transcript the model edited, deliver queued user messages,
compact if due, call the model, run each tool call in order, adopt a mid-turn edit,
append the status line. A reply with no tool call returns (`1854-1855`).

- **One tool, run fresh each time.** `[shell, "-lc", cmd]`, new process group, stdin
  closed, cwd from config (`1515-1521`). Nothing persists between calls. Several calls in
  one response run one after another (`1819`).
- **The model sets the timeout.** `timeout_s` from the call, else `bash_timeout_s` (120);
  bounds 1 to 86,400 s, out of range is refused without running (`1497-1504`). At timeout
  the process group is killed and the result ends `[killed after {timeout}s timeout]`;
  otherwise `[exit {rc}, {dur}s]` (`1540-1572`). Nothing is backgrounded for the model;
  the tool description tells it to use `nohup` itself (`304-306`).
- **No stuck-state policy.** No loop or repeat-call detection: grep
  `remind|nudge|stuck|stall|doom|loop.detect|identical (call|command)` over
  `src/freehand/` finds only the progress reminder below and an ACP writer constant.
- **Caps exist, and the model is never told them.** `max_turns: 1000` for headless runs
  and `max_cost_usd: None` (`215-216`, consumed `1694-1697`); interactive sessions set
  `max_turns=None` (`session.py:555`). The cost cap reads a price table, so for a model
  with no known price it never fires (`1369-1372`).
- **Stopping at a cap exits 0.** Only `error` and `stopped_usage_limit` return 1
  (`1640`); `stopped_max_turns`, `stopped_max_cost`, `context_full` and
  `stopped_refusal` are indistinguishable from success without `--json`.
- **Retries.** 4 request retries and 5 stream retries (`224-225`); a lost connection is
  retried without limit by default, waits of 5 to 60 s (`226`, `1315-1320`).
- **Steering.** A message typed mid-turn is queued and delivered before the next model
  call (`829-836`, `1701-1704`); Stop kills the command's process group (`797-819`).

**Hooks** are the only extension seam in the loop, and they are a user's, not a
repository's. `pre_bash` receives the command as JSON and blocks it with a non-zero exit,
a timeout or a failure to start (`hooks.py:86-96`); the model sees `bash: blocked by
hook: {reason}`. The other three events observe only.

## Context assembly — a 202-word prompt, and what travels beside it

**System prompt.** `prompt.md` is 1,152 bytes and 202 words at the pin (`git show
v0.1.5:src/freehand/prompt.md | wc -c -w`), with two placeholders. It is the whole
system prompt for headless and benchmark runs. Interactive sessions append an
interactive note and a progress-updates instruction, and web sessions an image-display
note (`session.py:36-45,581-583`; `agent.py:922-923`): 365 words in the terminal, 424 on
web (a reader's count over the string constants, not re-derived here). No per-model
text; the only per-provider difference is the name of the image part.

**The tool schema is larger than the prompt.** `tool_specs` adds a third parameter to
`bash`, `description`, marked required, carrying 984 bytes of instruction on how to
narrate each command for a person (`agent.py:277-294`): "Never use words like 'complex'
or 'risk'". It reaches the model on every surface, benchmark runs included. The harness
validates only `command` (`366,378`), so a call without it still runs.

**First user message.** `session.context_block` (`session.py:1052-1075`) prepends a
`<context>` block: environment (cwd, OS, shell, date, git root), then
`~/.freehand/AGENTS.md`, then project instruction files, a skills list and MCP server
names. The environment and the user's own file are added whether or not the folder is
trusted; trust gates only what comes from the project.

**The editable transcript** is the mechanism the paper is about, and it holds.
`<session>/transcript.json` holds `{"items": [...]}` in the provider's native message
format, written after every turn (`996-1005`, `1850`). A change is detected by SHA-256
(`1015`), checked before each model call and again mid-turn after the tools ran
(`1699`, `1846`). A malformed edit is ignored with a note; an edit the API rejects is
rolled back to `.state/transcript.last_good.json` with the provider's error quoted to
the model (`1019-1024`, `1731-1741`). The system prompt and tool schema are not in the
file.

**The status line** is `Agent.status_line` (`1592-1598`): turn, context tokens (with
`/ window` when known), cumulative in, cached and out, cost when a price is known,
minutes elapsed. One is appended per turn and they accumulate. It is display only; no
code reads it back. No threshold message is ever sent to the model: the 85%-full warning
goes to the person (`ui.py:2050-2053`).

**Compaction runs by default.** `compaction.enabled` defaults to false
(`compaction.py:13`), and `compact_context` still runs before every model call: "Off,
compaction is still a last resort at the window's edge" (`agent.py:1397-1400`). Disabled
means the threshold is `context_window − 16384` (`compaction.py:98-104`), and product
sessions fill `context_window` from a model table (`session.py:566`). On a provider
overflow error it runs with `force=True` regardless (`1724-1727`), which covers benchmark
runs, where no window is recorded. The summarizer is the session's own model with no
tools; the last ~20,000 estimated tokens stay native; the rest becomes one user message
wrapped in `<summary>`. The proactive half is new in 0.1.5 (`CHANGELOG.md:12-14`); the
overflow half is in `v0.1.0` (`git grep "force=True" v0.1.0`).

**Other reductions.** A tool result over 40,000 characters is cut in the middle with a
pointer to the full output on disk (`212`, `1570`). Images and reasoning items are
stripped only after a provider rejects them (`1744-1766`).

**No memory, no retrieval.** No agent-written store across sessions and no index; both
absences are in the frontmatter with their searched surfaces.

**Side requests.** Session titles are on by default in interactive surfaces, use the
session's model at low effort, and are not counted in session cost (`session.py:780-825`).

## Permission model — none, and it says so

"Freehand is a local tool that acts with your permissions. It has no sandbox and no
approval prompt" (`docs/security.md:3`). Source agrees: nothing stands between a tool
call and `Popen` except argument validation and the optional hook.

- **Folder trust is a context gate, not an action gate.** It decides whether a project's
  `AGENTS.md`/`CLAUDE.md`, skills and slash commands are loaded. Stored per git toplevel
  in `~/.freehand/config.json` (`session.py:944-963`). The terminal asks on first use;
  web refuses to start until answered (`server.py:740-742`); headless and ACP treat an
  undecided folder as untrusted. Both prompts say "Either way, commands run with your
  permissions" (`cli.py:561-562`).
- **The `pre_bash` hook is the only stand-in, and it is soft.** Off by default. Its
  config is re-read on every event (`hooks.py:32`) from a file the model's commands can
  write; an unreadable config returns `{}` and the hook vanishes (`session.py:185-191`).
  It is not wired into the bare runtime.
- **Secrets reach commands by default.** `shell_environment_policy` defaults to none and
  the whole environment is inherited (`shellenv.py:19-23`). The `*KEY*`, `*SECRET*`,
  `*TOKEN*` excludes apply only when `ignore_default_excludes` is set to `false`
  (`31-32`); the key reads backwards from its effect.
- **One place refuses.** The Copilot provider declines a connection carrying
  organisation-managed policy: "Freehand's external tool loop cannot enforce those
  controls; use an approved Copilot client instead" (`copilot_bridge.py:57-64`).

## Environment relationship & surfaces

Commands run on the host as the launching user. `environment_relation` is unset, as for
[pi](pi.md): the null is the finding. Two things the harness does to the working
directory on its own initiative, both outside headless runs:

- **Per-turn snapshots, on by default, no setting to turn them off.** Before every turn
  the working directory is committed to a private repository under
  `~/.freehand/snapshots/`, and commands wait until it is done (`snapshots.py:1-11`;
  `agent.py:1493-1495`). Nothing is written to the project's own repository.
- **Worktrees, opt-in.** A person may start a web conversation in a new `git worktree`
  (`gitflow.py:191-205`).

"No telemetry" holds for the Python package: outbound call sites besides the model
provider are the ChatGPT sign-in, an explicit `models --sync`, the Copilot device code
and user-configured MCP servers (grep `urlopen(|HTTPSConnection(|create_connection(|
Request(` over `src/*.py`). The web UI fetches favicons for public links from Google's
favicon service with no setting to disable it (`web/md.js:142`), which
`docs/security.md` discloses.

## Run probe — 2026-12-18

Published artifact, then execution against a stub. No model was called and nothing was
spent. Runtime kept in `upstream/_runtimes/freehand-v0.1.5/`.

- **Artifact parity.** `freehand_ai-0.1.5-py3-none-any.whl` from PyPI (sha256
  `11a1023f…ca06a`, uploaded 2026-12-09) unpacked and hashed against `git archive v0.1.5
  src/freehand`: 76 of 76 files identical (`sha256sum` per file, `diff` empty). The pin's
  own source says "not published on PyPI yet" (`install.sh:6`, `cli.py:22`); the comment
  is stale, the release workflow publishes on tag.
- **Wire capture.** The wheel installed in `python:3.12-slim`, run with `--network none`,
  `provider: openai-chat` pointed at a local stdlib HTTP stub that records each request
  and returns canned replies. One headless run, `freehand -p`, three requests.
  - Tools sent: **1** (`bash`), in all three requests.
  - System message: one, 1,235 bytes, 204 words after placeholder filling, identical
    across requests.
  - Tool schema: 1,640 bytes of compact JSON, of which the `description` parameter's
    instruction is 984; `required` is `["command", "description"]`.
  - First user message opens with the `<context><environment>` block (185 bytes with a
    30-byte task).
  - The stub's canned calls omitted `description` and both ran.
- **Transcript edit, observed.** The first canned command ran `sed` on
  `transcript.json`. The next request carried the edited text, plus a user-role message
  `[harness] loaded your edited transcript.json (1 -> 1 items; the 2 items of the current
  turn were appended after them).` The edit was adopted in the same turn.
- **Status line, observed.** A separate user-role message per turn: `[harness] turn 1 |
  context 1,000 tokens | total in 1,000 (cached 0) out 50 | 0.0 min elapsed`. No cost
  and no window, because the stub's model has neither a price nor a catalog entry; the
  session log ends `cost unknown`.

Limits of the probe: one wire family (Chat Completions) of three, headless only, an
unknown model, so the default-on compaction fallback was not armed and was not observed.

## Paper vs shipped product

The paper's Appendix A/B description, confronted at the pin. The evaluated version is not
identifiable: the paper names none, its runs date from November, and the public history
begins with a squashed import on 2026-12-01 (`a00c66c`).

| Paper claim | At `v0.1.5` |
|---|---|
| One tool, `bash(command, timeout_s?)` | **CHANGED.** One tool, three parameters; `description` is required in the schema and carries 984 bytes of instruction. Present in `v0.1.0`. |
| ~200-word prompt, same for every model | **HOLDS** headless and in benchmark runs (202 words). **CHANGED** interactive: 365 to 424 words. |
| Default timeout 120 s, model-settable 1 to 86,400 s | **HOLDS** (`agent.py:211`, `1497-1504`). |
| Transcript as an editable native-format file, edits adopted, bad edits reverted with feedback | **HOLDS** (source and probe). |
| One-line footer with context, tokens, cost, time | **HOLDS**, with `/ window` added and cost omitted when unpriced. |
| No workflow rules, no runtime reminders | **CHANGED.** Interactive sessions inject "The user hasn't heard from you in a while" after 5 silent responses, or 60 s and one, up to 3 times (`progress.py:18-24`; on by default, `session.py:557`). Off headless. |
| No harness-run compaction; a 90% summarizer only as an ablation arm | **GONE.** A summarizer runs by default at the window's edge and on overflow. |
| Static prefix ~0.35K tokens (Table 1) | **NOT REPRODUCED.** Prompt plus tool schema is 2,875 bytes on the wire in the probe; no tokenizer was run, and 0.35K tokens would be about half of that at four bytes a token. |
| Budgets left to the host | **CHANGED.** A 1,000-turn cap ships for headless runs. |
| No permission system | **HOLDS.** |

The benchmark path (`integrations/harbor.py`) is the closest to the paper: the bare
runtime, `prompt.md` alone, no hooks, no context block beyond a one-line environment
note, no recorded window. It still sends the `description` parameter and still
summarizes on overflow.

## Scored predictions

From the candidates row written 2026-12-18, before the read.

1. *No summarizer or pruner runs in the harness at the shipped default.* **FALSE.** The
   fallback summarizer is default-on. The row named this falsifier.
2. *No approval prompt exists by default.* **TRUE.** `tool_approval: none`.
3. *On 2027-03-18 the default tool list is still exactly one tool.* **Open**; one tool
   at the pin and at `origin/main` `3a712af`. Scored at the next re-read.

One claim in the row was not a prediction and was wrong: "no tagged release". Six tags
existed (`v0.1.0` to `v0.1.5`). The row searched the GitHub Releases API, which returned
404 because the project publishes tags and PyPI releases without Release objects. The
absence was real on the surface searched and false about the subject (rule 1b).

## Bleed

- **To category 3:** none in-product. Containment is delegated to documentation
  (`docs/container.md`), pi's posture.
- **To category 6:** consumes MCP servers, `SKILL.md` skills and `AGENTS.md`/`CLAUDE.md`
  rules files. MCP is exposed as a command-line client the model calls from bash, so no
  server's tool schemas enter the context until the model asks; that is the same bet
  applied to extensions.
- **To category 1:** none. Microsoft trains no model the harness privileges; the default is
  OpenAI's.

## Cost model

Free and MIT. Bring a provider key, a ChatGPT sign-in or a Copilot seat. Harness-initiated
model spend beyond the task: the fallback summarizer (counted in session totals) and
session titles (not counted). After the pin, `main` adds a third (§ Drift).

## Drift check — 2026-12-18 (same day; the pin is unchanged)

`origin/main` is `3a712af`, 23 commits past the tag. Of the files this report cites,
`runtime/agent.py`, `session.py` and `mcp.py` changed; `prompt.md`, `compaction.py`,
`progress.py`, `hooks.py` and `shellenv.py` did not (`git diff --stat v0.1.5 origin/main
-- <files>`).

- **Corroborated:** `1abb49f` "read session workdir from config.json before attaching
  hooks" fixes a defect a reader found from source at the pin (headless hooks received
  the default workdir).
- **New, not at the pin:** `31462c9` adds an Anthropic prompt-cache keep-alive, default
  240 s, that issues requests while a long command runs. It is a fourth default-on
  decision made without the model, and harness-initiated spend.
- **Untouched:** the tool schema, the prompt, the compaction fallback, the gate.

## Surprises

1. **The harness built to not compact, compacts by default**, against its own
   contributor rule, and its docs still say "By default, the model decides what to keep"
   (`docs/usage.md:375`).
2. **The one tool carries the product's largest instruction.** The `description`
   parameter's text is 984 bytes against a 1,235-byte system prompt, and it is there for
   the person's display, not the model's work.
3. **Default-on decisions made without the model:** snapshots that block commands until
   taken, the compaction fallback, progress reminders in interactive sessions, the
   environment block. Small each; together they are the presets the paper counts in
   other harnesses.
4. **A cap that silently does nothing.** `max_cost_usd` cannot fire for an unpriced
   model, and a run stopped by any cap exits 0.
5. **MCP without tool schemas.** Server tools are never mounted into the tool list;
   the first message lists server names and two commands, and discovery is left to the
   model.
6. **The only policy check points outward.** The harness refuses managed Copilot
   connections because it cannot honour their controls.
7. **A documented key that does not exist.** `docs/config.md:379` lists
   `writable_roots`; `git grep writable_roots v0.1.5` finds only that line.

## Open questions

- Which version did the paper evaluate, and did it include the `description` parameter?
  The public history cannot answer; an upstream question could.
- Does the fallback summarizer fire in practice for models that edit their own
  transcript? The changelog says "Models that manage their own context never reach it";
  nothing measures it. A live session near a small window would.
- Does the status line change model behaviour? The paper has no meter-only arm and this
  read cannot supply one.
- Prediction 3, due 2027-03-18.
