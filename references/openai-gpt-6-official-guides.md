# GPT-6 family official guidance (Astra, Sol, Terra, Luna)

## Current family

The family guide ("Using GPT-6.3") now highlights GPT-6.3 Astra as the flagship.
There is no GPT-6.3 Sol (its model page did not exist on 2026-12-11): GPT-6.2 Sol
stays the everyday tier, with GPT-6.1 Terra and GPT-6 Luna as the lower-cost
tiers. GPT-6.2 Astra, GPT-6 Astra and GPT-6.1 Sol are earlier versions (see
below). Resolve the exact provider ID and available variants in the installed
catalog instead of assuming a local pin.

GPT-6.3 family guide, the GPT-6.3 Astra and GPT-6.2 Sol model pages, the
reasoning, persistent-reasoning and keep-prefix guides, model selection, Codex
models and the Codex launch note checked 2026-12-11. The Codex GPT-6.2 prompting
page was checked 2026-11-17 and Terra guidance 2026-10-25. Fetch the relevant
sources again when behavior or support changes; this is not an adapter guarantee.

- Family guide ("Using GPT-6.3", what's new + migration + prompting): https://developers.openai.com/api/docs/guides/latest-model.md
- GPT-6.3 Astra: https://developers.openai.com/api/docs/models/gpt-6.3-astra.md
- GPT-6.2 Sol: https://developers.openai.com/api/docs/models/gpt-6.2-sol.md
- Reasoning effort and mode: https://developers.openai.com/api/docs/guides/reasoning.md
- Persistent reasoning (beta): https://developers.openai.com/api/docs/guides/persistent-reasoning.md
- Keep the prefix unchanged: https://developers.openai.com/api/docs/guides/keep-prefix-unchanged.md
- Model selection: https://developers.openai.com/api/docs/guides/model-selection.md
- Audio and video understanding: https://developers.openai.com/api/docs/guides/audio-understanding, https://developers.openai.com/api/docs/guides/tools-video-understanding
- Codex availability: https://developers.openai.com/codex/models
- Codex GPT-6.3 Astra launch note: https://developers.openai.com/codex/whats-new/gpt-63-astra.md
- Codex GPT-6.2 prompting (no GPT-6.3 edition on 2026-12-11): https://developers.openai.com/codex/learn/prompting-gpt-6-2-astra.md
- GPT-6.1 Terra: https://developers.openai.com/api/docs/models/gpt-6.1-terra.md
- Earlier models: https://developers.openai.com/api/docs/models/gpt-6.2-astra.md, https://developers.openai.com/api/docs/models/gpt-6-astra, https://developers.openai.com/api/docs/models/gpt-6.1-sol.md, https://developers.openai.com/api/docs/models/gpt-6-luna
- OpenAI migration skill: https://github.com/openai/codex/tree/main/codex-rs/skills/src/assets/samples/openai-docs

## Tiers

Map by task, cost and exact model version, not by tier name alone:

- **GPT-6.3 Astra**: flagship "for your hardest projects": complex coding, visual
  design and research. OpenAI describes it as following project conventions,
  checking its work and trying another approach when a check fails. Replaces
  GPT-6.2 Astra in that role at the same list price.
- **GPT-6.2 Sol**: OpenAI's "go-to model for everyday work": implementation in an
  existing codebase, drafting, analysis across several sources and bounded
  review. Most API workflows are still told to start here at `medium`.
- **GPT-6.1 Terra**: fast, efficient writing, visual understanding, computer use
  and scoped fixes. OpenAI's strength ranking places it below GPT-6.2 Sol in every
  listed category, so choose it for cost and latency, not for capability.
- **GPT-6 Luna**: cheapest tier for high-volume, narrow contracts with a known
  good result.

OpenAI ranks GPT-6.3 Astra above GPT-6.2 Sol, Terra and Luna in every listed
category. The model-selection page suggests: Luna low for small edits and field
extraction; Luna xhigh for clearly constrained cross-app work; Terra medium for
desktop apps, record updates and verifiable focused fixes; GPT-6.2 Sol medium for
bug fixes and features in an existing codebase or drafts for review; Sol xhigh
for multistep work that needs testing and revision; GPT-6.3 Astra low for turning
a clear brief into polished work that follows existing style and conventions;
Astra medium for revising an application to match a mockup while keeping its
features; Astra xhigh for comparing conflicting studies and testing assumptions
(and as the "higher quality" software-engineering column); persistent reasoning
for tasks that need many rounds of testing. A well-scoped bug fix stays on Luna,
Terra or Sol at low. Treat these as vendor starting points. Efforts do not map
exactly between models or generations.

## GPT-6.3 Astra: facts

Accepts text, images and audio and returns text: 1,050,000 context, 922,000
maximum input, 128,000 output, knowledge cutoff 2026-05-18. Standard
per-million-token prices are unchanged from GPT-6.2 Astra:

| Model | Input | Cached input | Cache write (30 min) | Output |
|---|---:|---:|---:|---:|
| GPT-6.3 Astra | $8 | $0.40 | $10 | $40 |
| GPT-6.2 Sol | $2 | $0.10 | $2.50 | $10 |

A 12-hour cache write costs $20 (Astra) or $5 (Sol). Above 272K input the whole
request bills input/cache at 2x and output at 1.5x. Batch is 50% of Standard and
Fast 2x.

New with GPT-6.3 Astra:

- **Persistent reasoning** (beta, Responses API): one task for up to 24 hours.
  See the integration section below.
- **Native audio understanding**: audio input is read directly (tone, background
  sounds) without a transcription step.
- **Video understanding tool**: inspects parts of a video at varying frame rates.

Removed compared with GPT-6.2 Astra:

- **No Pro mode.** `reasoning.mode: "pro"` is not supported; remove `mode`.
- **No Ultrafast.** Fast mode is supported; change `service_tier: "ultrafast"` to
  `"fast"` or omit it. In the Agents API change the tier in the same request as
  the model, otherwise the update fails.

Reasoning effort: `low`, `medium`, `high`, `xhigh` and `max`; no `none`. Leave
effort unset when persistent reasoning is used. The installed catalog's levels
are the source for what the adapter exposes. The model page lists Chat
Completions, Responses and Batch as supported and `fine_tuning` and
`predicted_outputs` as unsupported. The migration guide says to keep most other
settings from GPT-6.2 Astra, so carry over that model's restrictions (tools via
Responses; omit `temperature`, `top_p`, `logprobs` and `top_logprobs`) unless a
current page says otherwise.

In ChatGPT and Codex it is available on supported plans. Codex's default context
is 272K (GPT-6.3 Astra) and 500K (GPT-6.2 Sol); `model_context_window` can be
raised to 872,000 for either. Codex suggests Light (`low`) for a quick first
pass and Fast mode for speed; Max spends more time on one task and Ultra uses
subagents. Published API context and pricing do not establish subscription
quotas, the OAuth route's context, or adapter capabilities.

## GPT-6.2 Sol: facts

Text and image input, text output, the same context envelope as Astra, knowledge
cutoff 2026-06-01, prices in the table above. Unlike GPT-6.3 Astra it keeps
Ultrafast (3x Standard through 2027-02-28, 6x from 2027-03-01 Pacific; US only)
and `reasoning.mode: "pro"` in Responses, independent of effort and billed as
additional work at standard rates. The API rejects `none`; OpenAI suggests
`medium` for a new integration and `low` in place of `none` or `minimal`. Tool
calling requires the Responses API; Chat Completions works only without tools.
Omit `temperature`, `top_p`, `logprobs` and `top_logprobs`.

## GPT-6.3 Astra prompting

OpenAI's advice is to start from the existing GPT-6.2 prompt and subtract:

- **Remove broad instructions one at a time.** Try dropping general instructions
  about formatting, coding style and frontend design, and compare each change on
  the same tasks with the production reasoning settings. Keep the conventions,
  design requirements and output formats the application relies on.
- **Independent judgment.** If it should hold a position under pushback, say so:
  evaluate feedback on its merits, defend reasoning that still holds, investigate
  when unsure, and acknowledge and correct a specific mistake when wrong.
- **Task completion.** State how the result is verified and leave room to try
  several approaches. Ask it to check with the user before substituting a
  different result, to finish the rest when a blocker affects only part of the
  task, and to change approach within scope when its own approach creates the
  obstacle. Project approval gates and genuine dependencies still stop it.
- **Progress updates.** Say how often and what to report (the guide's example is
  brief commentary roughly every 60 seconds) rather than leaving it implicit.
- **Writing for others.** Give the audience and purpose; ask it to leave out
  internal deliberation and background the reader does not need.
- **Code-driven animation.** Describe the motion; name a tool only as an
  example. Ask it to check the motion between frames, not single frames.

The launch note lists web design, software engineering (follows team patterns,
works alone for longer and knows when it needs input), video and animation, 3D
design, financial analysis and research reporting as its strengths. Those are
vendor claims, not measurements in this installation.

## GPT-6.2 prompting (Sol, and the baseline GPT-6.3 Astra starts from)

OpenAI's observations come from GPT-6.2 Astra and Sol and apply across the
GPT-6.2 family. They replace the earlier GPT-6 Astra observations below:

- **More concise and direct writing by default.** Remove or soften inherited
  "be concise" instructions. For material other people will read, name the
  audience and ask for the background they need. For long tasks, ask for a
  self-contained final answer without working shorthand from tool calls or
  delegated agents.
- **May propose a next step and wait when intent is unclear.** State the outcome,
  routine authority, the decisions that need the user and the stop conditions.
  Allow reasonable, reversible, stated assumptions within scope. Keep the owning
  project's approval gates: the guide's autonomy examples (worktrees, draft PRs)
  are not authorization.
- **More efficient, higher-quality code.** State repository conventions, behavior
  callers rely on, how narrowly to scope the change and the project's test policy.
  The guide's default skips new tests unless they are requested, required or
  needed for a specific regression. Repository and acceptance requirements win.
- **Frontend and visual work.** Specify imagery and typography, or give a visual
  reference. Ask it to render the result and check it at its real display size,
  and to try any interaction it should support.
- **Say what you will check in review.** The Codex guide recommends describing the
  task as to a colleague who knows the project, plus the review criteria.
- **Effort by depth.** Codex suggests medium for a quick survey, high for tracing
  one suspected cause across systems, and xhigh when several causes may interact.
  Higher effort helps persistence through final checks on long tasks.
- **Delegation.** "Use subagents as needed" grants the model permission to divide
  work. Do this only where project delegation rules and the harness allow it.
  Keep AGENTS.md and skills lean: conventions the model cannot infer, not
  routine how-to.

## GPT-6.3 integration: persistent reasoning

Persistent reasoning is a beta of the Responses API, not a prompt setting. The
request sets `reasoning.experimental.persistent.deadline` to `"24h"` (the only
value), includes the hosted `clock` tool and leaves effort unset: effort and
persistent reasoning cannot be combined. OpenAI suggests background mode; queue
time and tool wait time count toward the deadline, and mid-turn steering does not
extend it. A `configuration_update` item renews the deadline mid-turn. On expiry
the response is `incomplete` with reason `reasoning_deadline_exceeded`. It can
raise token use and cost, and it is not supported with the Conversations API, the
`truncation` parameter or multi-agent. In the ChatGPT desktop app's Codex it is
"Persistent mode", the infinity button next to the reasoning slider.

A harness or provider adapter has to send these fields. A child prompt cannot
enable persistent reasoning, and an effort variant in a catalog is not it.

## GPT-6.2 and later integration: reasoning is dropped on prefix changes

Starting with GPT-6.2, and still on GPT-6.3 Astra, the API drops reasoning items
when it detects a change to earlier conversation history (prefix edits), a model
downgrade, or a change of end user or organization. Quality can drop and the
model may redo work, using more tokens. Prefix edits include rewriting
instructions or developer messages, changing `tools` or `text.format`,
shortening earlier tool outputs, downsizing images, and replacing earlier turns
with a summary.

OpenAI recommends append-only patterns: `configuration_update` items for effort
or schema changes, `additional_tools`/`allowed_tools` for tool changes, a new
developer message for changed instructions, and OpenAI compaction
(`/responses/compact` or `context_management`), which keeps later reasoning. For
custom compaction, place the compacted item at the end of the context instead of
before recent turns, or accept the dropped reasoning. Diagnose with Prompt Cache
Diagnostics and the response's `input_transformations`.

These are harness and provider-adapter properties. A child prompt cannot change
them. Weigh any context pruning, summarization or tool-output truncation plugin
against this cost on GPT-6.2 and GPT-6.3 routes, and avoid switching a running
session to a weaker model.

## GPT-6.1 Terra: usage and prompting

OpenAI recommends Terra for product-photo matching, technical drawings, acting
on application screens, drafting/revising text and scoped code fixes. Give it
clear inputs, requirements and a way to verify the result. These are vendor
starting points, not measured superiority in this installation.

- Start at `medium` (the default), raising effort when quality gains justify
  the extra time and tokens. Supported levels are `none`, `low`, `medium`,
  `high`, `xhigh` and `max`; `minimal` is not supported.
- For writing, specify audience and voice, preserve required facts and
  qualifications, and judge usefulness rather than brevity alone.
- For computer use, define the outcome and require reopening the saved record
  or page, checking unrelated data was preserved, and matching the completion
  report to the actual result. Keep the project's action and approval boundaries.
- For code, name relevant regression checks; for interactive interfaces, inspect
  the rendered result on desktop and mobile where applicable.
- Compare Terra with GPT-6.2 Sol on the same inputs and effort, including review
  and repair time. Then vary effort while holding model and inputs fixed. This
  is selection guidance, not a mandatory comparison on every ordinary task.

Terra's API page specifies 1,050,000 context, 922,000 maximum input and 128,000
maximum output tokens. Standard per-million-token prices are $1 input, $0.05
cached input, $1.25 cache writes (30-minute retention) and $5 output. Above 272K
input the full request uses 2x input/cache and 1.5x output pricing. These API
figures do not establish subscription quotas or the installed adapter's
capabilities. Terra 6.1 requires Responses for tool calling, including at `none`.

## Earlier versions: GPT-6.2 Astra, GPT-6 Astra, GPT-6.1 Sol, GPT-6 Sol

Keep existing sessions, historical launch records and explicit selections on
these models. Do not sweep them.

- **GPT-6.2 Astra** (previous flagship, 2026-11-17 to 2026-12-11): same list
  price and context as GPT-6.3 Astra, text and image input only, no `none`
  effort. It still offers Pro mode and Ultrafast, which GPT-6.3 Astra does not,
  so a route that depends on either stays here deliberately. Codex lists it
  under additional models.
- **GPT-6 Astra** (first flagship): no `none` effort; list price $10/$50 per
  million input/output tokens (recorded 2026-09-22). Codex suggests starting it at
  `low`. Its prompting observations: stronger sensitivity to skills and AGENTS.md,
  more clarification questions, heavy list/markdown writing, less delegation than
  some coordinators need, and excess testing on small tasks.
- **GPT-6.1 Sol** (previous balanced tier): `low` through `max`, default `medium`,
  no `none`/`minimal`; $2/$0.10/$2.50/$10 (checked 2026-10-25); Codex default
  context 500K. Still offered in Codex and the API.
- **GPT-6 Sol** (first GPT-6 Sol) and **GPT-6 Luna** support `none`. Their tool
  calling through Chat Completions requires effort `none`; use Responses for
  reasoning with tools.

## Migration

When moving a route from GPT-6.2 Astra to GPT-6.3 Astra, change the model ID and
keep the effort, tools and other settings. Remove `reasoning.mode: "pro"` and
replace an Ultrafast tier with Fast or the default. Then try removing broad
formatting, coding-style and frontend-design instructions one at a time, as
described above. The price is unchanged, so the comparison is about accepted
results and correction turns, not cost per token.

When moving a route from GPT-6 Astra to a current Astra, or from GPT-6.1 Sol to
GPT-6.2 Sol, keep the supported effort at first and map `none`/`minimal` to `low`.
Then revisit concision instructions, autonomy and stop conditions, and test policy
as described above. Compare accepted results, correction turns and total usage on
representative tasks without adding an evaluation workflow to ordinary work.
Choose higher effort when its expected value justifies cost and latency; evident
difficulty can justify it before any failure. Review coverage is independent of
effort. Preserve specialized models, permissions and budgets.

Drop `temperature`/`top_p`/`top_logprobs` when effort is not `none`. Async tools,
mid-turn steering and cache-preserving effort changes need harness support;
prompts alone do not enable them. Cache-preserving effort changes use
`configuration_update` on supported routes; keep the request-level setting stable.
For GPT-5.5-or-earlier migrations the family guide replaces
`prompt_cache_retention` with `prompt_cache_options.ttl: "30m"`. These are API
integration changes, not child-prompt instructions. Keep provider implementation
changes separate from agent prompt migration.

Do not sweep started or historical launch records. Preserve historical manifests,
fixtures and cheaper workers.
