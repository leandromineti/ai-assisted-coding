---
key: 2026-freehand
title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
authors: [Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, "et al."]
year: 2026
venue: "arXiv preprint"
peer_reviewed: false
arxiv: 2612.02442
citations: "3 (0 influential) — Semantic Scholar"
citations_at: 2026-12-18
url: https://arxiv.org/abs/2612.02442
kind: empirical-study
read_depth: full   # v2 (2026-12-09), all 34 pages: body, references, appendices A–I
retrieved: 2026-12-18
pdf: references/papers/pdf/2026-freehand.pdf
bears_on: [conclusion-2, conclusion-12, conclusion-16, conclusion-23, design-principles, taxonomy, category-2-program, codex, gemini-cli, pi, opencode, dsh, claude-code]
verdict: "the first same-model harness-swap evaluation this repo holds, and it qualifies conclusion 2 — six tracked harnesses under two frontier models on five benchmarks; a one-tool harness beats every first-party harness in 11 of 11 settings (+5.1 pp, 45% cheaper) and loses to them on three lower-tier models, independent support for conclusion 12's tier absorption; author-run throughout, only 4 of 11 per-setting wins survive correction, so the aggregate is the claim"
---

# Freehand: The Bitter Lesson Comes to Agent Harnesses

`retrieved: 2026-12-18` · `read_depth: full` · [arXiv:2612.02442](https://arxiv.org/abs/2612.02442) (v2, 2026-12-09)

## What it does

Argues that what a harness decides before the task starts (prompt rules, a fixed tool
suite, fixed command timeouts, threshold compaction) helps weaker models and holds
frontier ones back. Builds Freehand, a harness that hands those decisions to the model,
and runs it against six existing harnesses with the model held fixed. Microsoft with
three universities; code at `microsoft/FreeHand` (sighted in
[`tools/candidates.md`](../../tools/candidates.md), not ingested).

## Design

- **The harness** (§3, Appendix B). One tool, `bash(command, timeout_s?)`, default 120 s,
  model-settable from 1 to 86,400 s. A ~200-word prompt printed verbatim in Appendix B,
  with no workflow or tool-preference rules. The conversation is serialized each turn to
  `transcript.json` in the provider's native message format; if the model edits the file,
  the edited array is what gets sent next. A one-line footer after every turn reports turn
  number, context size, cumulative tokens, cost and elapsed time.
- **The comparison** (§4.1, Table 4). GPT-6-astra and Claude Opus 5.5 on five benchmarks
  (Terminal-Bench 4, 63 tasks; Terminal-Bench Science, 70; Agents' Last Exam, 105;
  OSWorld 2.1, 108; AutomationBench, 600), plus Gemini 4 Carbon on Terminal-Bench 4:
  11 settings, all at `high` reasoning effort, 2 to 5 rounds each. Baselines: each
  model's first-party harness (Codex, Claude Code, Gemini CLI), OpenCode, Pi, DeepSeek
  Harness, and mini-swe-agent on Terminal-Bench 4. Same containers, wall-clock limits and
  official verifiers per benchmark.
- **Statistics worth borrowing** (Appendix G.1). The task is the unit, never the
  task×round trial; paired sign-flip permutation tests on per-task differences; a
  two-level bootstrap that resamples tasks and then rounds within task; Holm correction
  at two stated family sizes (all 42 comparisons, and the 11 first-party ones);
  leave-one-benchmark-out; an equivalence test where the claim is "no difference"; a
  difference-in-differences test for the tier reversal instead of comparing significance
  across tiers by eye.
- **Ablations inside one loop** (§5.2, Appendix E). Two arms modify Freehand itself, so
  the runner is constant: one swaps self-managed memory for 90% threshold summarization,
  one restores Codex's prompt and 22-entry toolset.
- **Appendix A is a separate instrument.** A source and captured-request audit of nine
  harnesses at named versions, which the authors keep apart from the causal claims
  ("verified implementation facts" vs "causal performance claims", p. 17).

## Numbers worth keeping

**Headline.**

- Mean over the ten Astra and Opus settings (§4.2, Figure 3): Freehand 63.2% at $3.41 and
  31.7 min normalized runtime; first-party 58.4% / $6.48 / 33.0; Pi 59.3% / $4.59 / 36.5;
  DeepSeek Harness 57.4% / $13.31 / 35.2; OpenCode 56.8% / $5.06 / 32.0.
- Against first-party harnesses over all 11 settings (Table 10): **+5.1 pp** (95% CI
  +3.3 to +7.0), **45.4%** lower mean cost (CI 36.1% to 52.0%), both p < 0.001.
- Against whichever baseline scored highest in each setting (Table 10): +2.7 pp
  (CI +0.9 to +4.5), 36.9% lower cost.
- Per setting it is thinner (Appendix G.3): 25 of 42 score comparisons reach unadjusted
  p < 0.05 and 9 of 42 survive Holm; of the 11 first-party comparisons, 7 reach
  unadjusted p < 0.05 and 4 survive 11-test Holm. Mean CI half-width is 9.1 pp on
  Terminal-Bench Science (70 tasks) and 2.5 pp on AutomationBench (600 tasks).
- Cost is the sturdier result: 33 of 42 comparisons survive Holm on means, 41 of 42 on
  the rank test (Appendix G.3).

**A first-party harness is not the best one for its own frontier model.** Per-model
means over five benchmarks (Figure 1): on GPT-6-astra, Pi 60.1% and OpenCode 58.9%
against Codex 57.9%; on Claude Opus 5.5, DeepSeek Harness 59.9% against Claude Code
58.8%.

**The tier reversal** (Terminal-Bench 4 only, 63 tasks, 5 rounds; Table 8, Table 14).

| Model | First-party | Freehand | Gap |
|---|---|---|---|
| DeepSeek V4.1 Flash (DeepSeek Harness) | 28.9 | 23.8 | −5.1 |
| GPT-6 Sol (Codex) | 34.9 | 29.2 | −5.7 |
| Claude Sonnet 5.5 (Claude Code) | 41.6 | 34.9 | −6.7 |
| Gemini 4 Carbon (Gemini CLI) | 49.5 | 57.1 | +7.6 |
| GPT-6-astra (Codex) | 54.6 | 57.1 | +2.5 |
| Claude Opus 5.5 (Claude Code) | 54.9 | 61.9 | +7.0 |

Interaction test: Claude family +13.7 pp (CI +4.1 to +23.5, p < 0.001); GPT-6 family
+8.3 pp (CI −1.6 to +18.1, permutation p = 0.053); pooled +11.0 pp (CI +3.7 to +18.6,
p < 0.001).

**Where the gain comes from** (GPT-6-astra; Table 7, Table 13).

| Arm | Terminal-Bench 4 | Agents' Last Exam |
|---|---|---|
| Freehand | 57.1% / $3.34 | 67.5% / $2.06 |
| without self-managed memory (90% threshold compaction) | 56.8% / $3.52 | 67.7% / $2.43 |
| with Codex prompt and tools | 54.6% / $5.07 | 63.7% / $3.44 |
| Codex | 54.6% / $6.13 | 63.6% / $4.64 |

- Restoring prompt and tools: −3.8 pp on Agents' Last Exam (p = 0.016; 0.064 after Holm
  over the four ablation tests), −2.5 pp on Terminal-Bench 4 (p = 0.428); cost ×1.67 and
  ×1.52, both p < 0.001.
- Removing self-management: score unchanged (equivalence certified within ±3 pp on
  Agents' Last Exam only); cost ×1.18 (p < 0.001) and ×1.06 (p = 0.132).
- Prompt alone, one task: swapping in only Codex's system prompt turns 10 of 10 passes
  on a benign protein-docking task into 10 of 10 first-turn refusals (§5.4).

**Narrowness is not the lever** (Terminal-Bench 4, GPT-6-astra; Table 17).

- mini-swe-agent, also bash-only: 53.7% at $4.33 against Freehand's 57.1% at $3.34,
  cross-round SD ±5.5 against ±3.0 (Table 6). Its fixed 30 s command timeout interrupts
  38 of 63 tasks; on one task that turns a wait into 334 polling steps (§5.4).
- Terminus-2: 55.2% at $4.36. DeepSeek Harness Minimal (single bash, fixed 300 s cutoff,
  no editable memory, no meter): 54.6% at $3.91.

**What models do with the editable transcript** (Table 9, one round per setting). Share
of tasks with at least one edit: 0.2% and 2.2% on AutomationBench (about 11 to 16 turns),
23.8% and 6.7% on Agents' Last Exam, 39.7% and 28.6% on Terminal-Bench 4, 64.3% and 58.6%
on Terminal-Bench Science, 91.7% and 77.8% on OSWorld (GPT-6-astra first in each pair).
No prompt rule says when to prune.

**The audit** (Table 1, Table 3; default sessions on the frontier models).

| Harness (inspected version) | Static prefix | Default tools | Default context management |
|---|---|---|---|
| Codex CLI (0.167.0-alpha.3.2) | ~15.1K tokens | 23 | auto-summarize at 90% of window; `TokenBudget` (`new_context_window`) off by default |
| Gemini CLI (commit 6814e00) | ~9.5K | 16 | 50% compression; masks tool responses above 256 KiB |
| Claude Code (2.1.314 / 2.1.319) | ~8.5K | 22 in print mode, 30+ interactive | window − min(max output, 20K) − 13K; clears old tool results; stops after 3 failed compactions |
| DeepSeek Harness (0.2.3-alpha.2) | ~6.5K | 34 | prunes tool outputs over 8,192 chars; auto-summary at 80% |
| OpenCode (v1.19.5) | ~5.2K | 10 | overflow at input limit − min(20K, max output); 2K–15K recent tail; `prune` off by default |
| Pi | ~1.2K | 4 | summarize when tokens > window − 16,384; keeps 20,000 recent tokens |
| Freehand | ~0.35K | 1 | none in the harness |

**Scale.** 191 evaluation rounds and 23,955 counted main-table trials (Appendix C), plus
30 lower-tier rounds evaluated separately (Table 8).

## What it means for this repo

- **Conclusion 2 is qualified, not overturned.** It says no public benchmark isolates
  model from harness. This is a published study that does the isolation on public
  benchmarks, with pinned harness versions. It is one author-run paper, not a standing
  leaderboard, and the leaderboards still pair model and harness.
- **Conclusion 16 and § Maker span keep their fact and lose an inference.** Every maker
  still ships a harness tuned to its weights. What the paper removes is the reading that
  tuning makes the first-party harness the best choice at the frontier tier (Figure 1),
  and § Maker span's "you cannot hold the model fixed and swap the harness": six
  harnesses were swapped under two fixed models.
- **Conclusion 12 gains independent support at a different layer.** exp-03 found one
  model tier absorbing an instruction file's whole measured value; this finds the same
  sign change for harness presets, with an interaction test. The paper's lower tier
  includes Sonnet 5.5, so "weak" here is relative to Terminal-Bench 4, not a model name.
- **[2024-swe-agent](2024-swe-agent.md)'s stated limit has come due.** That note warned
  its interface deltas "could compress as models get better at raw shells". Two model
  generations later the sign has flipped for frontier models and held for lower-tier
  ones. The two results are consistent as a tier effect; neither is wrong.
- **Design principles confronted** (dated paragraphs in
  [`docs/design-principles.md`](../../docs/design-principles.md)): H8 gets its first
  measurement, with the mini-swe-agent caveat; H7 gets one author-run eval on the
  light-prompt side; H3's gating claim is contradicted for frontier models; H1's
  compaction policy moves cost and not score; H6 is untested because no arm isolates the
  meter; H2 gains an abstainer.
- **The Harness A/B track has a template and a power bound.** A 5 pp harness effect
  needed 105 or more tasks to resolve per setting; at 63 to 70 tasks it did not
  (Appendix G.3). Recorded in
  [`docs/category-2-program.md`](../../docs/category-2-program.md).
- **The audit confronts our category-2 cells**, two at identical versions (Table 4 pins
  Codex `0.156.1` and Pi `0.87.1` for Terminal-Bench 4, our pins). Outcome of the
  confrontation, 2026-12-18:
  - Agrees: Pi's trigger and four default tools; OpenCode's 20K buffer, 15K tail and
    off-by-default pruner; DeepSeek Harness's 80%; Gemini CLI's 50%.
  - **Corrected ours:** codex's `new_context` and `get_context_remaining` are registered
    only under `Feature::TokenBudget` (`UnderDevelopment`, `default_enabled: false`;
    `core/src/tools/spec_plan.rs:1162-1165` and `features/src/lib.rs:1672-1677` at
    `b412ff32c4`). Our report's prose described them without the gate; fixed in
    [`codex.md`](../../tools/2-harnesses/codex.md).
  - Unresolved, by pin: the paper's 256 KiB masking limit for Gemini CLI is not in our
    pin (`git grep` for `256 * 1024|262144|256KiB` under `packages/core/src` at
    `bb523741c`, 2026-09-23, finds only telemetry limits), where masking triggers on
    50k protected + 30k prunable tokens (`toolOutputMaskingService.ts:25-26`). The paper
    read a commit five weeks later. A drift item for the next gemini-cli re-read.
  - New and unverified: the Claude Code compaction formula, which our report has no
    value for. The authors read it from captured requests on a closed binary; it stays
    testimony here.
- **Registry gap.** None of the paper's axes has a key. Two candidates are parked in
  [issue #59](https://github.com/leandromineti/ai-assisted-coding/issues/59); the
  Freehand ingest is [issue #60](https://github.com/leandromineti/ai-assisted-coding/issues/60).

## The shipped product (added 2026-12-18, after the deep-dive)

[`tools/2-harnesses/freehand.md`](../../tools/2-harnesses/freehand.md) reads the
software at `v0.1.5`, the release cut the day of this paper's second version. Three
things a reader of the paper should carry:

- The evaluated version cannot be identified. The paper names none, and the public
  history starts with a squashed import on 2026-12-01.
- The benchmark path at the pin matches Appendix B except in two places: the `bash`
  schema has a third, required `description` parameter with 984 bytes of instruction
  (present in `v0.1.0`), and a provider overflow error triggers one LLM summarization
  (also in `v0.1.0`). Table 1's "~0.35K" static prefix was not reproduced: prompt plus
  tool schema measured 2,875 bytes on the wire.
- The product path differs more: a default-on summarizer at the window's edge since
  0.1.5, a longer prompt and timed reminders in interactive sessions, a 1,000-turn cap.

None of this touches the paper's measurements, which were taken on whatever version was
run. It does mean "Freehand" names two things, and the harness a reader can install
today decides more than the one described.

## Limits

- **Author-run, every arm.** The authors built one arm and configured the other six.
  No independent reproduction exists at the retrieval date. The code is public.
- **Preprint**, v2 eight days after v1.
- **Per-setting power.** The claim that survives is the aggregate. A reader quoting any
  single cell of Table 2 as a win is quoting a difference that mostly did not survive
  correction.
- **The reversal rests on one benchmark** (63 binary tasks) and three lower-tier models;
  the GPT-6 family interaction is at the 5% boundary.
- **No meter-only arm.** The "without self-management" arm removes the editable
  transcript and the status footer together (Appendix E), so the footer's own effect is
  not measured.
- **OSWorld changes two things.** Codex, Claude Code, OpenCode, Pi and DeepSeek Harness
  connect to the benchmark's GUI tool server; Freehand does not (Appendix C).
- **Model fallback.** On Opus 5.5, Freehand falls back to older Claude models on
  classifier refusals, "following Claude Code's" fallback (Appendix C). A sensitivity
  table drops affected tasks and the lead holds in 10 of 10 settings against first-party
  harnesses, but against Pi it becomes 8 wins, 1 tie and one 0.6 pp deficit (Table 5).
- **Runtime is the weakest axis.** The main-table times are normalized after the fact
  for API speed and host hardware (Appendix H.1); the unadjusted same-machine check
  covers 44 tasks (Table 15), where OpenCode scores 68.6% against Freehand's 69.1%.
- **Baseline costs are lower bounds in places** (Gemini CLI on Terminal-Bench 4, 6 to 10
  Codex and Claude Code trials per round on Agents' Last Exam; Appendix G.1), which
  works against Freehand, not for it.
- **Defaults only.** Each baseline runs in its default headless configuration. That is
  the right treatment for "what ships", and says nothing about a tuned configuration.
- **No contamination statement** for any of the five benchmarks.
