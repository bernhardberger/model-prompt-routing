# Official Claude Prompting Guides

Opus 5.6 and Sonnet 5.6 prompting, migration and what's-new pages, plus the
effort, models overview and pricing pages, checked on 2026-12-22. Fable 5.2
pages checked on 2026-11-10; Haiku 5.5 prompting and migration on 2026-10-25.
Other specification claims retain their original 2026-10-07 date where
identified below. Canonical pages remain authoritative; these are vendor
observations, not local performance measurements.

**Current Opus and Sonnet guidance is for 5.6.** Opus/Sonnet 5.5 and 5 are
superseded, retained below only for historical interpretation and migration
from an explicitly identified old target. Do not use those sections for new
assignments or as additional instructions for 5.6.

**Current Fable and Mythos guidance is for 5.2.** Fable 5.1 and Fable 5 are
superseded. Their section below is historical only, on the same terms.

## Canonical Sources

- All current Claude models: [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md)
- Claude Fable 5.2 and Mythos 5.2: [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)
- Fable 5.2 migration: [Migrating to Claude Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide)
- Claude Fable 5.1 and Mythos 5.1 (legacy): [Prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1)
- Claude Fable 5 and Mythos 5 (legacy): [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)
- Claude Haiku 5.5: [Prompting Claude Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5)
- Haiku 5.5 migration: [Migrating to Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide)
- Claude Sonnet 5.6: [Prompting Claude Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6)
- Sonnet 5.6 changes: [What's new](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6) and [migration guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)
- Claude Sonnet 5.5 (legacy): [Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5)
- Sonnet 5.5 migration (legacy): [Migrating to Claude Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide)
- Claude Sonnet 5 (legacy): [Prompting Claude Sonnet 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5)
- Claude Opus 5.6: [Prompting Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)
- Opus 5.6 changes: [What's new](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6) and [migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)
- Claude Opus 5.5 (legacy): [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)
- Opus 5.5 migration (legacy): [Migrating to Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide)
- Claude Opus 5 (legacy): [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5)

- Effort levels and defaults: [Effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- Model comparison: [Models overview](https://platform.claude.com/docs/en/models/overview)

## Selection Rule

1. Resolve the delegated target's actual model family and version.
2. Use `SKILL.md` alone for routine packet construction.
3. For migration, harness design, or a measured behavior problem, fetch the
   general best-practices page and exactly one matching model page.
4. Prefer the matching model page when its guidance qualifies a general rule.
5. Extract only instructions relevant to the current packet. Never copy a whole
   guide into a system prompt, task packet, or repository policy.
6. Project policy, tool permissions, acceptance criteria, and operator approval
   remain authoritative over vendor examples.

## Stable General Guidance

- Be clear, direct, and explicit about desired output, constraints, and actions.
- Add only context and motivation that help the model make the requested
  judgment. Use a truthful role sentence when it materially focuses expertise.
- For complex prompts that mix instructions, context, examples, variable inputs,
  or multiple documents, use descriptive XML tags when they make boundaries less
  ambiguous. Ordinary prompts can use clear prose, headings, or lists. Put long
  documents first and the query or task last.
- Use examples only when format or tone needs stronger steering; keep them
  relevant, diverse, and clearly tagged.
- Prefer configured effort and adaptive thinking controls over reasoning theater.
- State whether the target should assess, suggest, or use tools to implement.
- Make irreversible, shared, or destructive action boundaries explicit.

## Model-Specific Deltas

### Claude Opus 5.6

- Vendor default for most workloads, especially long-running agentic coding and
  knowledge work. Consider Fable 5.2 for demanding reasoning and long-horizon
  work, or when Opus at higher effort still falls short in evaluation.
- Opus 5.5 prompts carry over. Change them only for an observed behavior; the
  vendor's sample texts have measured side effects and are not defaults.
- API default effort is `medium`, as on 5.5, but a level does not produce the
  same amount of thinking. Pin effort, start at `medium` and retest, including
  `low`; go higher where the quality gain is worth the cost. This is vendor
  guidance; installation policy and explicit user choices govern.
- It can be over-cautious: pausing over minor side effects, or treating another
  agent's warning as a rule and leaving work unfinished. In packets, name the
  steps needing approval, present inherited warnings as things to check, and say
  that minor side effects are reported rather than a reason to stop. The
  vendor's broad "fewer check-ins" text also weakened compliance with some
  system and tool instructions, so prefer specific boundaries.
- With search or document tools it can read more than needed. For non-coding
  research, ask for narrow searches and small outputs; the vendor saw lower cost
  but slightly lower web-research scores and does not recommend it for coding.
- It writes more concisely than 5.5. Where the output is the full record
  (audits, evidence, legal detail), say that omitted points are lost to the
  reader. Remove old style rules that drop grammar for brevity. It can slightly
  overshoot strict word limits.
- It may call tools before stating a plan. Request a one- or two-sentence plan
  and updates at major phases only where someone reads them (about 10% more
  output tokens).
- It can spend long on tests, builds and scripts. Allow independent checks to
  run in parallel only within the project's resource limits; never trade away
  required checks.
- At `low`/`medium`, a bare-number answer can be miscalculated; ask it to work
  the calculation out or use a tool.
- Visual work stays simple unless more polish is requested.
- Time estimates usually assume the model does the work. If people will do it,
  say so; ask for waiting periods or rollout time explicitly.
- Treat `stop_reason: refusal` as a stop condition. Biology, LLM-development and
  cryptography/math refusals are broader than on 5.5. Never request its
  reasoning in the response (`reasoning_extraction`).

### Claude Sonnet 5.6

- Choose it for well-scoped coding, agent and document work with a clear spec
  and a checkable result. Vendor guidance places it below Opus 5.6 on price; it
  does not claim parity on judgment-heavy or long-horizon work.
- Run existing prompts first and add text only for an observed behavior.
- API default effort drops to `medium` (Sonnet 5.5: `high`), and levels are
  recalibrated. Pin effort. Start at `medium`; `low` costs less and often still
  beats Sonnet 5.5 but checks its work less; try `high`, then `xhigh`, before
  `max`, which can use many more tokens for no gain. This is vendor guidance;
  installation policy and explicit user choices govern.
- More thorough than 5.5: about 10% more cost at default levels in the vendor's
  Claude Code testing, with more tools pulled into context.
- It can stop to ask questions, and can also make changes or send messages
  nobody requested. State the done criteria, that unclear details get the most
  sensible choice and are reported, and which risky steps need approval. Ask for
  the smallest complete change, with extras suggested instead of done. The
  vendor found this pairing less effective on coding than on office tasks, so
  review the diff.
- Final reports can omit important details. Require every change, failure,
  assumption and anything unread or untested, with only tool-backed facts.
- Web research can run long, or stop early when an answer is hard to find. Give
  a stopping rule (a good source for each part); raise effort for hard-to-find
  answers. A time limit can also cause an early stop.
- It follows formatting instructions very closely; an old "minimize Markdown"
  rule can remove lists entirely. Yet it can drop a format or persona rule when a
  user pushes back, so keep durable rules in the system prompt.
- On interrupted or resumed work it can repeat actions. Have it record each
  state-changing action and its exact result before the next one.
- Compaction can lose full file paths. Ask summaries to keep paths verbatim, and
  do not show them to end users: they can expose confidential instructions.
- Treat `stop_reason: refusal` as a stop condition; biology and cryptanalysis
  refusals are broader than on 5.5. Never request its reasoning in the response.

### Opus 5.6 and Sonnet 5.6 harness constraints (not packet text)

- Adaptive thinking is always on: `disabled`, `between_tools` and fixed budgets
  return 400. `tool_choice` is `auto` or `none`; no sampling parameters or
  prefill. Thinking counts toward `max_tokens`, so an answer can be cut off or
  empty; the vendor suggests 128,000 with streaming for Opus agentic coding.
- History is append-only. Editing the system prompt, tools (including a changed
  MCP tool list) or earlier messages before a replayed thinking block returns a
  400 by default. Apply prompt and tool changes in new conversations.
- Reasoning on a model switch: Opus 5.6 reads blocks from Opus 5.5, Sonnet 5.6,
  Haiku 5.5, earlier models in those classes and Fable/Mythos 5.2, but no other
  model reads Opus 5.6's. Sonnet 5.6 reads Opus, Sonnet and Haiku 5.5 or earlier;
  its own carry over only to Opus 5.6. Unreadable blocks are dropped. Both
  models' blocks are account-bound.
- Thinking summaries arrive only after reasoning ends, so raise idle timeouts
  or show progress another way.
- Structured output can end with `schema_enforcement_failed`; check the stop
  reason before parsing or running a strict tool call. Most nonstandard schema
  keywords, such as `nullable`, return 400.
- Context editing clears old tool results without warning the model. Opus 5.6
  compaction needs `max_tokens` of at least 16,000, or 64,000 at `xhigh`/`max`.
- Opus 5.6 requires 30-day data retention unless the organization is eligible
  for zero retention. Sonnet 5.6 rejects Sonnet 5.5 as an advisor; Opus 5.6
  rejects any Sonnet or Haiku advisor.
- The 2026-12-22 check recorded 1M context, 128k output, and per-MTok prices of
  $4/$20 (Opus) and $2/$10 (Sonnet), unchanged from 5.5 for Opus. Recheck the
  pricing page before budgeting; subscription routes differ.

### Claude Haiku 5.5

- Choose it for high-volume, latency-sensitive, checkable work: classification,
  extraction, triage, routing and narrow subagent tasks. Route ambiguous,
  long-horizon or judgment-heavy work to Sonnet 5.6 or Opus 5.6.
- First Haiku with effort; API default `medium`, which also suits agentic coding.
  Use `low` only for short chat or short tool tasks, `high` for longer agent
   tasks, knowledge work or strict instruction following. Compare Sonnet 5.6
   when choosing `xhigh`/`max`; higher effort can still be worthwhile. At `xhigh` a
   multi-turn answer can appear entirely in thinking, leaving an empty reply.
   Top-level effort changes invalidate the message cache; supported beta
   per-message effort changes with adaptive thinking can preserve it.
- Thinking can be disabled only at `low`/`medium`/`high`; `none` is not an API
   effort level. Provider variant names are adapter-specific. With
  thinking off plus JSON structured output it can skip a needed tool call; forced
  `tool_choice` is allowed but skips thinking. Harness concerns, not packet text.
- With long agent prompts at `low` it stops early and skips searches and checks.
  State the done criteria, that it should keep working until they are met, and
  not to add unrequested features, tests or docs.
- At `low`/`medium` it can report code done without a real check. Name the check
  that must run and require it to say which check could not run and why.
- Give the current date and ask it to search for facts that may have changed; do
  not issue a blanket "always search".
- User text injected inside tool results is treated as untrusted. Resend a
   mid-turn follow-up as user content, or a fresh prompt if the harness requires it.
- New safeguard refusals (cyber, frontier-LLM, bio, general harms) versus Haiku
  4.5, with no server-side fallback; treat `stop_reason: refusal` as a stop
  condition, since retries usually refuse again.
- Migration from Haiku 4.5: about 30% more tokens for the same text (new
  tokenizer); no `temperature`/`top_p`/`top_k` or assistant prefill; thinking
   blocks are account-bound and history must stay append-only under applicable
   binding checks. Recount prompts and leave thinking headroom in `max_tokens`.
   The original 2026-10-07 check recorded 1M context and 5x pricing above 100K
   input; recheck the current pricing page before budgeting. Subscription and
   per-token routes differ; provider names alone do not establish billing.

### Claude Fable 5.2 / Mythos 5.2

- Use this section and the official Fable 5.2 page for current assignments.
  Migration from 5.1 is mostly drop-in (`claude-fable-5-2`), but 5.1 effort
  levels and prompt workarounds do not carry over unreviewed.
- Effort: API default `high`; pin it and re-run the sweep. Vendor mapping: `low`
  for quick, well-specified, high-volume or fast-subagent work (scores near 5.1
  at higher levels); `medium` for interactive coding and everyday knowledge
  work; `high` for hard coding, research and long unattended runs; `xhigh` only
  where a gain is measured (slight gain, many more tokens); `max` for ceiling
  measurement. Most of the gain arrives by `high`. This is vendor guidance, not
  a hard limit; installation policy and explicit user choices govern.
- "Answer directly" or think-less lines do not stop thinking at `medium` and
  above; lower effort instead. Effort barely changes reply length; steer
  length in the prompt.
- Long multistep tasks can end early with a remaining-work list, an offer to
  continue, or a stop at an ordinary obstacle such as a timeout, more often at
  `low`/`medium`. State the done criteria and separate ordinary obstacles
  (diagnose and work through) from deliberate blockers (leave and report). Keep
  the confirmation step for risky or irreversible actions.
- Approval rules are applied as written. Name the exact actions that need
  approval and the routine steps that need none; a broad rule makes it hold
  back routine work, and a general "act more freely" line changes nothing.
  Write an exception into the rule itself. Replace a bare "continue" with what
  to continue with.
- Cautions accumulate: it follows cautious lines in memory, notes, instruction
  files and inter-agent messages closely. Delete cautions whose reason no longer
  holds, give absolute rules a scope and a reason, and check what reviewer or
  parent agents attach to a child (for example "stop at the first error").
- Code ownership: by default it adds to existing structure, duplicates code and
  reports nearby problems instead of fixing them. The vendor's ownership
  sentence makes it consolidate, at about 1.5x output tokens, with unrequested
  changes and occasional behavior changes; a "no drive-by refactors" rule does
  not cancel it. Use it only where the agent really owns the code, and review
  the diff, not the closing summary.
- It writes little user-facing text during long tool runs and may make the
  first tool call unannounced. Where the reader needs progress, ask for an
  opening line, brief updates and a standalone closing recap.
- Delegation follows the harness: rare with a minimal spawn tool, ready where
  prompts invite it. Review standing "delegate" lines first, then the
  spawn-tool description (cost, when it is worth it, how to brief). At
  `xhigh`/`max` it can spawn subagents to review its own work. It works well
  as planner and orchestrator for other models; check which model its children
  default to. Coordinate parallel children only where project policy
  authorizes independent work and shared state is controlled.
- Review inherited instructions: prompt-written token budgets, Opus 5.5 "treat
  that answer as done" lines (5.2 then flags fewer of its own earlier
  mistakes), and hard style caps such as a word limit (choppy prose).
- For reports, describe the reader (low context, key points first, plain
  words, prose where ideas connect) rather than imposing format rules.
- Treat `stop_reason: refusal` as a stop condition. Never ask it to write out
  or explain hidden reasoning (`reasoning_extraction`).
- Harness, not packet text: adaptive thinking is always on (`disabled` or
  `budget_tokens` returns 400); no prefill or sampling parameters;
  `tool_choice` is `auto` or `none` only; a small `max_tokens` can end the
  turn after thinking and before any text. The prefix check now applies to
  every account: editing the system prompt, tools or an earlier message
  invalidates later thinking blocks and the request fails, and an unpinned
  tool list that changes between requests counts as an edit. Keep history
  append-only, change prompts and tool descriptions in new conversations only,
  and compact so that no earlier turns remain after the summary. Fable 5.1 and
  Opus 5.5 cannot read 5.2 thinking blocks, which are dropped silently on a
  model switch or fallback; Opus 5.6 can read them. `computer_20251124` is rejected outside Bedrock,
  and a 5.2 executor accepts only a Fable/Mythos 5.2 advisor. The 2026-11-10
  check recorded 1M context, 128k output and $8/$40 per MTok with a rate limit
  separate from 5.1; recheck the pricing page before budgeting.

### Historical only: Claude Opus 5.5 and Opus 5 (outdated)

- 5.5 defaulted to `medium` (Opus 5: `high`), and medium on 5.5 matched or beat
  Opus 5 high on coding. Thinking was already always on and forced `tool_choice`
  already rejected on 5.5.
- 5.5 could end unattended turns with a text-only progress report: give a done
  checklist and cap automatic continuations at two or three.
- For review recall, ask for all behaviorally relevant findings, including
  uncertain and lower-severity ones, then adjudicate separately.
- Opus 5 narrated, broadened scope, self-verified and delegated readily. Remove
  inherited double-check and verifier-subagent prompts unless a requirement
  needs them.

### Historical only: Claude Sonnet 5.5 and Sonnet 5 (outdated)

- 5.5 defaulted to `high`. It accepted `between_tools` at `high` or below to
  turn off up-front thinking; 5.6 rejects it.
- 5.5 could check in before finishing at `low`/`medium`, add unrequested tests,
  docs or files, start its own review rounds at `xhigh`, and at `low` report code
  done without a real check. Name the required check and the done criteria.
- 5.5 could distrust user text arriving right after tool results: deliver user
  steering as user content after the tool-result blocks.
- Sonnet 5 followed instructions literally at low and medium effort. Review
  prompts saying "only high severity" or "be conservative" could suppress real
  findings; use recall-oriented reporting and downstream ranking.

### Historical only: Claude Fable 5.1 / Mythos 5.1 and Fable 5 / Mythos 5 (outdated)

- Fable 5 prompts carry over to 5.1. Re-run effort selection rather than carrying
  levels over (API default `high`); 5.1 `medium` roughly matches Fable 5 at lower
   cost.
- 5.1 writes fewer progress updates in long tool chains and can end with "Next,
  I'll …" or ask permission for covered steps. Request progress updates where
  they matter and state that reversible in-scope steps proceed without asking.
- 5.1 can add unrequested fixes, extensions or tests; restate the scope.
- Expect longer autonomous turns and long-horizon work. Harness timeouts,
  progress delivery, context continuity, and state tracking must support that.
- Ground every progress claim in tool evidence from the current run.
- Define when to act, when state-changing operations need approval, and when the
  model may pause. Avoid re-litigating decisions already made.
- Fable can coordinate persistent parallel children effectively. Use that only
  where project policy authorizes independent work and shared state is controlled.
- Long-running acceptance plans may benefit from periodic fresh-context
  verification, but this is a harness decision, not a default child instruction.
- Never request transcription or explanation of hidden reasoning; this can
  trigger the `reasoning_extraction` refusal category.

## Additional current guidance and harness boundaries

- Client-side compaction should retain user constraints, decisions and reasons,
  exact hard-to-reconstruct facts, completed work and every open item (Fable 5.1
  guide, 2026-10-25). On Fable 5.2 it must also leave no earlier turns after
  the summary, or the prefix check fails.
- For Fable 5.2's silent tool runs, the vendor documents a turn-scoped system
  reminder to give a short status update. It is an integration option, not a
  rule to append to every child packet.
- Opus/Sonnet 5.6 and Fable 5.2 progress can arrive in thinking blocks whose text
  is omitted by default. Check client delivery before adding narration prompts.
  `display: "updates"` is a beta integration feature, not a packet instruction.
- Top-level effort changes and supported per-message effort changes have different
  caching behavior. Preserve the conversation prefix and replay thinking blocks
  unmodified. Editing earlier history can invalidate them. A UI effort selector
  does not prove that its adapter uses a cache-preserving API path.
- Haiku 5.5 fixed-budget thinking is removed. Select response blocks by type,
  not position; handle an empty visible reply or `max_tokens` without claiming
  task completion. Model-switch compatibility for preserved thinking is
  asymmetric; consult the migration guide before replaying across models.
- For dense images, provide original resolution and crop/zoom tools where
  available. For frontend work, explicit product/design direction is more useful
  than generic aesthetic bans. Preserve the existing design system.

The Opus/Sonnet 5.5 and 5 sections are historical migration references only
(5.5 last reviewed 2026-10-25). For current work, use the 5.6 sections and
matching official pages; do not layer old thinking controls or effort
semantics onto 5.6.
The same applies to the Fable 5.1 / Fable 5 section (5.1 last reviewed
2026-10-25, Fable 5 on 2026-10-07): use the 5.2 section for current work.

## Maintenance

Re-fetch the canonical pages before changing a production harness, adopting a
new Claude model revision, or responding to a repeated evaluation failure. When
this index and an official page disagree, follow the official page and update
this file's verification date and affected summary.
