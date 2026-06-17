# The Frontier AI Usage Playbook

**How to live at the cutting edge of AI — and use Claude to its fullest — as a technical power user**

*Compiled June 2026. A deep-research synthesis across the frontier model landscape, advanced Claude/Claude Code capabilities, agentic automation, context engineering, personal-workflow stacks, evals, cost strategy, the research-backed traps, and a maturity roadmap.*

---

## How to read this document

This is long on purpose. It is organized so you can either read it end-to-end once, or treat it as a reference you return to. Each section ends with **"Do this"** — concrete, immediately actionable moves. The very end has a **30/60/90-day plan** and an annotated **source list**.

**A word on freshness and trust.** This space moves weekly, so I've graded claims:
- **[Documented]** — confirmed against primary/official sources (Anthropic docs, lab cards, peer-reviewed papers).
- **[Vendor claim]** — a number a company reports about its own product; directionally useful, not independently audited.
- **[Practitioner lore]** — community-reported; the underlying primitive is usually real but exact details vary.
- **[Contested]** — evidence is genuinely too noisy to act on.

Point benchmark scores should be read as ±2–3 points (they're harness-dependent), and any model "release date / status" can change overnight — as the live Fable 5 story below shows.

---

## TL;DR — the 12 highest-leverage moves

If you do nothing else from this document, do these:

1. **Stop thinking "prompt," start thinking "context."** The unit of work is the entire token configuration the model sees, managed across many turns. Everything below follows from this.
2. **Become a manager of agents, not a typist.** The frontier working pattern is: you set intent and architecture; agents generate; you verify fast. Karpathy's "keep the AI on the leash" + tight generation–verification loops.
3. **Learn the Claude capability ladder** — plain chat → CLAUDE.md → Skills → subagents → Agent SDK — and climb one rung at a time. Each rung trades a little setup for durable leverage.
4. **Exploit context isolation.** Subagents and the new programmatic-tool-calling let intermediate work happen *outside* your main context — a documented ~38% token cut on multi-tool agents, no accuracy loss.
5. **Run agents in parallel on git worktrees.** The single biggest throughput unlock for solo builders in 2026; the real ceiling is your review bandwidth (~4–8 concurrent), not the model.
6. **Build your own evals.** "Evals are the hottest new skill." Public benchmarks tell you the average model; only *your* tasks tell you the best model for *you*. This is the durable edge as raw skills commoditize.
7. **Dictate, don't type.** Voice at ~150 wpm vs typing at ~40 wpm removes the prompt-authoring bottleneck. Wispr Flow (cloud) or superwhisper (local/private).
8. **Treat your notes as a repo the agent manages.** Point Claude Code at a plaintext Obsidian/markdown vault; it becomes long-term memory the agent files, links, and reasons over.
9. **Use prompt caching and batch APIs deliberately.** ~90% cheaper cache reads, 50% off batch — the highest-ROI cost levers for heavy users.
10. **Respect the lethal trifecta.** Never let one agent simultaneously have private data + untrusted input + the ability to communicate externally. This is *the* security rule of agentic AI.
11. **Verify everything that matters — especially citations.** Real lawyers have been sanctioned for AI-fabricated cases. Use the model as a tutor/collaborator, not an oracle, to protect your own thinking.
12. **Curate a tiny, high-signal information diet** (one daily, 2–3 weeklies) and spend the saved time *building*. Reading tells you what to build; building is what makes you frontier.

---

## Part 1 — The 2026 frontier model landscape, and how to track it

### The single most important meta-fact

**There is no longer one "best model."** Different models genuinely hold different crowns, and the leader changes hands every few months. As of mid-2026:

- **Coding / agentic work:** Claude (Opus 4.8, and Fable 5 before its suspension) and OpenAI's GPT-5.5 trade the lead; GPT-5.5 leads agentic terminal benchmarks while Claude leads interactive coding. **[Documented]**
- **Hardest abstract reasoning:** GPT-5.5 (ARC-AGI-2 ~85%) and Gemini 3.1 Pro (GPQA Diamond ~94%). **[Vendor claim / leaderboard]**
- **Multimodal / video / audio:** Google Gemini 3.1/3.5 — the only frontier family with native in-architecture video+audio and multi-hour video. **[Documented]**
- **Long context:** Gemini (best long-context *eval quality* at 1–2M tokens); Llama 4 Scout for the raw 10M-token window. **[Documented]**
- **Cost / value frontier:** open-weight DeepSeek V4, MiniMax M3, plus Grok 4.3 and Gemini Flash — near-frontier coding at roughly **1/30th** the price of flagships. **[Documented]**

### The live story: a model can be switched off by government order

The biggest current event is a new *kind* of risk. Anthropic introduced a **"Mythos-class" tier above Opus** — **Claude Fable 5** (public) and **Claude Mythos 5** (restricted) launched June 9, 2026, with Fable 5 topping Humanity's Last Exam and leading SWE-bench. On **June 12, 2026**, a US export-control directive forced Anthropic to suspend access for all foreign nationals; unable to cleanly segment access, Anthropic **disabled both models entirely for all customers**. They are contesting it, but the practical effect today is that **Opus 4.8 is the best *available* Anthropic model**. **[Documented, rapidly changing]**

The lesson for a frontier user: **don't hard-wire your workflow to a single model.** Build provider-agnostic habits (and an abstraction layer — see OpenRouter/LiteLLM below) so a sudden suspension, price change, or capability regression doesn't break you.

### Anthropic family, current pricing (per million tokens)

| Model | Input | Output | Context | Best for |
|---|---|---|---|---|
| Haiku 4.5 | ~$1 | ~$5 | 200K | Cheap agentic subtasks, routing, classification |
| Sonnet 4.6 | ~$3 | ~$15 | 1M | The daily workhorse — fast, strong, cheap-enough |
| Opus 4.8 | ~$5 | ~$25 | 1M | Hardest coding/reasoning; best available flagship |

Note the naming asymmetry: it's **Sonnet 4.6** and **Haiku 4.5** alongside **Opus 4.8** — not a uniform version number. **1M context is now native at standard pricing** on Opus 4.8/4.7/4.6, Sonnet 4.6, and Fable 5 (the old premium-priced 1M beta retires April 30, 2026). **[Documented]**

### The benchmarks that matter — and how to read them critically

This is where most people get fooled. The frontier-user skill is *reading benchmarks skeptically*:

- **SWE-bench Verified is effectively "dead" at the top.** OpenAI publicly stopped reporting it in early 2026 after auditing found a large fraction of problems unsolvable as written and significant solution leakage; contamination-controlled re-tests cut scores roughly in half. **Treat any quoted ">90% on SWE-bench Verified" as a yellow flag, not a green one.** **[Documented]**
- **Terminal-Bench 2.x** (real agentic coding: compile, train, sysadmin) and **ARC-AGI-2** (genuine abstract reasoning, hard to game) are the credible successors. **[Documented]**
- **Humanity's Last Exam (HLE)** is the hardest knowledge/reasoning exam; **GPQA Diamond** is approaching saturation (~92–94%) and losing discriminating power. **[Documented]**
- **LMArena is preference, not truth.** It's now 9+ separate leaderboards, cost-blind, with real Goodhart risk (providers reportedly training on preference-style data). Read Elo *with* its confidence interval and vote count, never alone. **[Documented]**
- **OpenRouter usage rankings** are the best signal for what people *actually use* (by token volume) — and they routinely disagree with benchmark leaderboards, favoring cheaper/faster models. **[Documented]**

### How to track releases in real time

- **X/Twitter is the wire** (~24–72h ahead of newsletters). Follow the labs (@AnthropicAI, @OpenAI, @GoogleDeepMind, @xai) and the fastest aggregator, **@_akhaliq (AK)**.
- **Live dashboards (the daily-driver set):** [OpenRouter rankings](https://openrouter.ai/rankings) (real usage), [Artificial Analysis](https://artificialanalysis.ai/) (Intelligence Index + price-performance), [llm-stats.com](https://llm-stats.com/) (per-benchmark), [tbench.ai](https://www.tbench.ai/) (Terminal-Bench), [Scale SEAL](https://scale.com/leaderboard) (contamination-resistant).
- **The durable trend:** cost per unit of benchmark performance is falling **~10× per year**, yet the cost of *marginal frontier gains* is rising (top scores increasingly need heavy inference-time compute). Both "AI is getting cheaper" and "the frontier is getting more expensive" are true at once. **[Documented]**

**Do this:** Bookmark OpenRouter rankings + Artificial Analysis. Follow 5 accounts, not 50. Build one personal benchmark task (see Part 8) and run it on every new flagship. Never switch your whole workflow on a benchmark headline alone — test on *your* tasks.

---

## Part 2 — The mindset shift (this reframes everything else)

The gap between average and frontier users is **less about secret prompts and more about how they think about the work.** Six shifts, each from named practitioners:

1. **Collaborator, not tool (Ethan Mollick's "Co-Intelligence").** Four rules: *always invite AI to the table* (try it on everything to learn its shape); *be the human in the loop*; *treat it like a person but tell it what kind of person*; *assume this is the worst AI you'll ever use* (plan for rapid growth). **[Documented]**

2. **Verification over generation (Andrej Karpathy).** AI leads on generation; your value moves to fast verification. "It's less Iron Man robots and more Iron Man *suits*." Design for an autonomy slider and **"keep the AI on the leash"** — smaller tasks, clearer scope, incremental changes. **[Documented]**

3. **Be the architect (Anthropic, ~400K Claude Code sessions).** "People decide *what* to build; the agent decides *how*." The striking finding: **domain expertise — not raw coding skill — is what amplifies the tool.** The more you know the domain, the more work Claude does per instruction. **[Documented]**

4. **Manager of agents (Steve Yegge's CHOP; the "six waves").** "Chat-oriented programming" → agent clusters → **agent fleets (2026)**. Developers become supervisors of agents; frontier practitioners run dozens of agents in parallel. **[Documented]**

5. **Taste is the bottleneck.** As production commoditizes, the binding constraint shifts to judgment — *what's worth building*, and *what "good" even means*. Taste ≠ preference; it's being able to articulate *why* something works for a specific purpose and audience, consistently. Notably, frontier models still lack "research taste," so this stays a human edge. **[Practitioner consensus]**

6. **Software 3.0 (Karpathy) / the AI Engineer (swyx).** Programming by prompting an LLM "interpreter" in natural language; design systems with agents as first-class consumers. swyx's 2026 thesis: *"2025 was the year of coding agents; 2026 is the year coding agents break containment to do everything else."* **[Documented]**

**Do this:** For one week, run Mollick's rule #1 — try AI first on *every* task, even ones you assume it can't do. You're not trying to succeed every time; you're building an accurate mental model of the capability frontier. That model is what frontier users have and average users don't.

---

## Part 3 — Advanced Claude & Claude Code features (the 99%-don't-know layer)

This is the densest, most immediately profitable section. Two corrections to widespread lore first, because they bite people daily:

> **The "think < think hard < think harder < ultrathink" ladder is obsolete.** Current Claude Code recognizes only `ultrathink` as a keyword; the rest pass through as plain text. Intensity is now controlled by **effort levels** (`low|medium|high|xhigh|max`) via `/effort`, `--effort`, or settings. On the frontier API, the fixed `thinking.budget_tokens` parameter is **removed** — use `thinking:{type:"adaptive"}` + `output_config.effort`. **[Documented]**

### The capability ladder (climb it deliberately)

**Plain chat → custom/system instructions → CLAUDE.md (persistent memory) → Skills (on-demand) → subagents (delegated context) → Agent SDK (programmable).** Each rung trades setup for a durable reduction in repetition or context cost. Maturity is knowing *which rung* a given need belongs on.

### CLAUDE.md — persistent project memory

A file Claude reads at the start of every conversation; generated via `/init`, refined over time, checked into git. **It compounds in value.** Load order is broad→specific (managed policy → `~/.claude/CLAUDE.md` user → `./CLAUDE.md` project → `./CLAUDE.local.md`), all concatenated; `@path` imports go up to 4 hops.

The discipline that separates pros: **prune ruthlessly.** For each line ask, *"Would removing this cause Claude to make a mistake?"* If not, cut it — **a bloated CLAUDE.md causes Claude to ignore your actual instructions.** Surprising, underused tricks:
- **HTML comments `<!-- ... -->` are stripped before injection** — free, zero-token maintainer notes. **[Documented]**
- **`.claude/rules/*.md` with `paths:` frontmatter** loads big conditional instructions *only when matching files are touched* — the right home for bulky context. **[Documented]**
- CLAUDE.md is delivered as a **user message**, not the system prompt; for true system-level rules use `--append-system-prompt`. The **`InstructionsLoaded` hook** is the definitive tool for debugging "Claude isn't following my CLAUDE.md." **[Documented]**

### Skills — "maybe a bigger deal than MCP" (Simon Willison)

A Skill is just a directory with a `SKILL.md` (YAML frontmatter: `name`, `description`) plus optional scripts/resources. Custom slash commands and skills have **merged** — `.claude/commands/deploy.md` and `.claude/skills/deploy/SKILL.md` both yield `/deploy`. Willison's point is that skills are radically simpler than MCP: just Markdown + optional scripts, leveraging the model's existing code-execution ability rather than a new protocol. As of December 2025, Agent Skills is an **open standard (agentskills.io) adopted by ~40 clients** including Copilot, Cursor, Codex, and Gemini CLI. **[Documented]**

The core mechanic is **progressive disclosure**, three loading levels:
- **Level 1 (metadata):** always loaded, ~100 tokens/skill — just `name` + `description`.
- **Level 2 (instructions):** the SKILL.md body, loaded only when triggered (<5K tokens).
- **Level 3 (resources):** bundled files **executed, not loaded** — ship a huge generator script and Claude runs it at near-zero token cost.

This is why you can install *many* skills with no context penalty. Create a skill the moment you notice you keep pasting the same checklist or a CLAUDE.md section has grown into a *procedure* rather than a *fact*. **[Documented]**

### Subagents — context isolation as a superpower

Each subagent runs in **its own context window** with a custom system prompt, tool allowlist, and model choice (`sonnet|opus|haiku|fable|inherit`). They burn tens of thousands of tokens exploring and return a clean ~1–2K-token summary — keeping your main context pristine. The genuinely surprising tactics:
- **`isolation: worktree`** runs a subagent in a throwaway git worktree, auto-cleaned if unchanged. **[Documented]**
- **Inline `mcpServers:` in a subagent** means an MCP server's tool schemas *never touch the main conversation's context* — the subagent gets the tools, the parent pays zero tokens. **[Documented]**
- **Built-in Explore/Plan agents skip CLAUDE.md and git status** to stay cheap — so restate critical constraints in the delegation prompt. **[Documented]**
- Caveat from Anthropic's own docs: recent Opus *over*-spawns subagents; for simple/sequential tasks, tell it to work directly. **[Documented]**

### Plan mode, rewind, context visibility

- **Plan mode** (`Shift+Tab` cycles default → acceptEdits → plan). The **`opusplan`** alias plans with Opus, then auto-switches to Sonnet to execute — premium planning, cheap execution. **[Documented]**
- **`/rewind`** (or double-Esc) restores code+conversation, with surgical **"Summarize from/up to here"** as a precise alternative to the blunt `/compact`. **Critical limitation:** it does *not* track files changed by bash (`rm`/`mv`) or external edits — it's local undo, not version control. **[Documented]**
- **`/context`** shows where your window goes. MCP tool schemas are **deferred by default** (only names load), so adding dozens of servers barely costs context. **[Documented]**

### The API/SDK layer — where the biggest cost levers live

These are documented features that most API users never touch:

- **Programmatic Tool Calling (PTC):** Claude writes Python that calls your tools in a sandbox; **intermediate results never enter context — only final stdout does.** Documented **~38% fewer input tokens on a 75-tool benchmark, no accuracy loss**; calling 10 tools programmatically can use ~1/10th the tokens of 10 separate model turns. **[Documented]** ([Anthropic docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling))
- **Tool Search Tool** (`defer_loading:true`): ~85% token reduction on large tool libraries *while preserving the prompt cache*. **[Documented]**
- **Prompt caching nuances most people miss:** invalidation is **tiered** — toggling `tool_choice` or `thinking` per request does **not** evict the tools+system cache. There's a **20-block lookback**, so agentic loops adding >20 tool blocks/turn silently lose caching (drop an intermediate breakpoint every ~15 blocks). `max_tokens:0` pre-warms the cache. For concurrent fan-out, warm one request to first token, *then* fan out, or every parallel call pays the write premium. **[Documented]**
- **Context editing + memory tool:** automatic tool-result clearing gave **−84% tokens** and the memory tool **+39% on complex tasks** in Anthropic's 100-turn evals. **[Documented]**
- **Batch API:** flat **50% discount on input and output**; caching works across a batch. **[Documented]**

### Claude apps — under-known power features

- **Claude-powered Artifacts** can call Claude from their own JavaScript via `window.claude.complete(prompt)`. The killer detail: when a *viewer* uses your shared AI artifact, **the API calls bill to the viewer's account — no API keys for anyone.** That's why "publish a free AI app" actually works. **[Documented]**
- **Projects** silently switch to RAG retrieval (~10× effective capacity) when knowledge approaches the 200K window — a full project changes strategy rather than breaking. **[Documented]**
- **Memory** (Pro/Max) is architecturally different from ChatGPT's: Claude *searches raw conversation history via transparent tool calls* rather than building an opaque profile. **[Documented]**
- **Claude Code on the web** runs on managed cloud VMs with **no separate compute charge**; **`/teleport`** pulls a running cloud session (history + branch) down to your local terminal. **[Documented]**

**Do this — your first three wins:**
1. Run `/init`, then prune your CLAUDE.md with the "would removing this cause a mistake?" test.
2. Convert your most-repeated multi-step instruction into a Skill.
3. If you build on the API, turn on prompt caching and (for multi-tool agents) programmatic tool calling — these two alone often cut spend 40%+.

---

## Part 4 — Agentic automation: MCP, multi-agent patterns, and parallel work

### MCP (Model Context Protocol) — the universal connector

By 2026, MCP is the de-facto interface between agents and tools/data, supported by Anthropic, OpenAI, Google, Microsoft, and AWS (~10,000+ public servers). It replaces N×M custom integrations with one protocol. The high-value starter set is small — **install 3–5, not 15:** Filesystem, GitHub, a database (Postgres), Notion/Obsidian, and a memory server; add Slack, Playwright (browser), and search as needed. **Fewer servers is better** — each one inflates the tool list and burns context. For larger setups, an **MCP gateway/aggregator** (MetaMCP, agentgateway) merges servers with namespacing and "filter inactive tools" middleware. **[Documented]**

Spec note (so you can read blogs critically): the **stable spec is `2025-11-25`** (added async Tasks, OAuth, an Extensions framework); a **release candidate `2026-07-28`** brings a *stateless core* and `.well-known` discovery. Several blogs conflate the dated RC work with the (deliberately date-free) official roadmap. Remote servers use **OAuth 2.1 with Dynamic Client Registration**. **[Documented]**

### The multi-agent debate — and the heuristic that resolves it

This is one of the most useful things to internalize:

- **Anthropic (multi-agent research system):** orchestrator + 3–5 parallel subagents, each with its own context window, plus a separate citation pass → **+90.2% over single-agent** on research evals. But it costs **~15× the tokens** of a normal chat. Crucially, *token usage alone explained most of the performance variance* — the value is largely **context isolation wearing a multi-agent hat.** **[Documented]**
- **Cognition ("Don't Build Multi-Agents"):** fragmenting context across agents causes conflicting assumptions; parallel writers produce work that won't merge. They prefer single-threaded agents with context compression. **[Documented]**
- **The reconciliation (LangChain):** the deciding axis is **read vs. write.** **Parallelize reads/research** (no shared-state conflict); **keep writes/decisions single-threaded** (avoid the merge-conflict failure mode). This read/write split is the single most useful heuristic in the whole debate. **[Documented]**

Anthropic's own escalation ladder — *use the simplest thing that works*: prompt chaining → routing → parallelization → orchestrator-workers → **evaluator-optimizer** (the highest-leverage single-agent loop when criteria are clear) → autonomous agents. The most common mistake is reaching for a multi-agent swarm when a 3-prompt chain would do. **[Documented]**

### Parallel agents on git worktrees — the throughput unlock

Git worktrees let you check out multiple branches from one repo (shared `.git`), so several agents work simultaneously without colliding. Claude Code has **first-class worktree support** (`claude --worktree feature-x`, or `claude --worktree "#1234"` to branch off a GitHub PR), and `.worktreeinclude` **auto-copies `.env`/secrets into every worktree** — killing the #1 pain point. Teams report 4–5 agents in parallel; the practical ceiling is **4–8 concurrent**, because above that *you're bottlenecked on review, not on the model.* Best subagent tasks "have clear inputs/outputs, touch a bounded set of files, and can be verified independently." The orchestrator integrates; don't ask subagents to integrate their own work (causes conflicts). **[Documented / practitioner]**

### Automation recipes

- **Scheduled agents without a server:** Claude Code "Routines" run on Anthropic infra (no terminal/glue) — best when you need *agentic reasoning*, not just data routing.
- **GitHub Actions cron:** cheap recurring AI tasks that live next to your code (PR review, triage, test-gen). The official action is `anthropics/claude-code-action@v1`.
- **n8n** (self-hosted): mature general automation, huge integration library — best when the job is mostly data routing.
- **Headless/CI:** `claude -p "..." --output-format json --allowedTools "Read,Edit,Bash"`; `--bare` skips auto-discovery for deterministic runs.

### Evals for agents — the non-obvious part

- **Trajectory evaluation** is the cheapest big quality win: agents pass **20–40% more cases on output-only eval than full-trajectory eval reveals.** Score the *path* (tool calls, intermediate decisions), not just the final answer, or you'll ship agents that look fine and fail in production. **[Practitioner]**
- Recommended evaluator mix: **~60% deterministic** (exact match, schema validation, latency) **+ ~30% LLM-as-judge + ~10% human.** Never rely on LLM-as-judge alone. Tools: Braintrust (CI regression gates), LangSmith, Langfuse, DeepEval.

**Do this:** Adopt the read/write heuristic today. Next time you reach for "many agents," ask: is this gathering (parallelize freely) or deciding/writing (keep it single-threaded)? Then set up one parallel-worktree run on two independent bugs and feel the throughput change.

---

## Part 5 — Context engineering & prompting (state of the art, with debunked myths)

The field renamed itself from "prompt engineering" to **context engineering**: curating the optimal set of tokens at inference, across many turns. The reason is one well-replicated fact.

### The load-bearing fact: context rot

**Every frontier model degrades as its context fills — well before the advertised limit.** Chroma's 2025 "Context Rot" study tested 18 frontier models; *all 18* showed monotonically decreasing performance as input grew, steepest in the 100K–500K range. A model with a 200K window can degrade significantly at 50K. Degradation is worse when the answer requires real inference (low lexical similarity), when distractors are present, and — counterintuitively — models sometimes score *higher* on a shuffled haystack than a logically coherent one. **[Documented]** ([Chroma](https://www.trychroma.com/research/context-rot))

Two more findings with direct tactical consequences:
- **Lost-in-the-middle** (U-shaped accuracy; >30% drop when key info sits in the middle) **flips at ~50% context fill**: below 50% favor the ends; above 50% a recency bias dominates (favoring the end). **Placement strategy should be fill-aware.** **[Documented]**
- For long (20K+ token) inputs, **put the data at the top and the query at the bottom** — Anthropic documents up to ~30% quality improvement on complex multi-doc tasks. **[Documented]**

The practical doctrine: treat context as a **scarce resource.** Prefer **just-in-time / agentic retrieval** (let the agent fetch with tools, keep lightweight identifiers like file paths) over pre-loading everything; hybrid often beats pure long-context at far lower cost. Use **context editing/compaction** to prune stale tool results (the −84% token result). And surprisingly, **starting a fresh context window often beats compaction** because modern Claude is excellent at rediscovering state from the filesystem/git. **[Documented]**

### Techniques with evidence

- **Reasoning effort is a "last-mile knob, not a quality dial"** (OpenAI's own guidance). It genuinely helps hard reasoning, but **overthinking hurts simple tasks.** **[Documented]**
- **Don't tell a reasoning model to "think step by step."** Wharton's controlled study: explicit chain-of-thought gave reasoning models only **~+3%** at **20–80% more time/cost** (they already reason internally). On some tasks CoT *hurts* — up to **−36% absolute** where deliberation hurts humans too. Use CoT mainly on non-reasoning models or as a fallback with thinking off. **[Documented]**
- **Few-shot examples are still excellent for format/tone/structure**, but **often *hurt* reasoning models** (OpenAI: o1-preview did worse with few-shot; "consistently degrades DeepSeek-R1"). Default to zero-shot + clear output spec for reasoning models. **[Documented]**
- **XML tags** (`<instructions>`, `<context>`, `<example>`) reliably disambiguate mixed content. Ask the model to **quote relevant passages first** to cut through noise. **[Documented]**
- **Output control:** tell it what *to* do, not what *not* to do ("write flowing prose" beats "don't use markdown"); match your prompt's style to the desired output. **Prefilling is removed on Claude 4.6+** — use Structured Outputs or enum/tool calling instead. **[Documented]**

### The genuine reversal you must know

> **Prior-generation "anti-laziness" prompting now backfires on current Claude.** "CRITICAL: you MUST…" and "if in doubt, always use [tool]" cause *over*-triggering and over-engineering on Claude 4.5/4.6, which are far more steerable. Replace emphatic nagging with calm, specific directives ("Use this tool when…"). **Motivate** constraints instead of shouting them — "the TTS engine can't pronounce ellipses" works better than a bare "NEVER use ellipses." **[Documented]**

### Debunked myths — stop doing these

- **Expert personas don't improve factual accuracy.** Controlled studies (EMNLP 2024; Wharton "Playing Pretend") found assigning an expert persona has **no reliable effect on accuracy**, and a *mismatched* persona can *degrade* it. Roles help **tone/style/format/audience** — not reasoning or facts. **[Documented]**
- **Politeness, rudeness, tips, and threats:** evidence is contradictory and model-dependent — **treat as noise, not a lever.** Emotional manipulation has even been shown to amplify undesirable behavior. **[Contested]**
- **Overlong "kitchen-sink" prompts and endless in-thread corrections** pollute context. `/clear` and re-prompt cleanly beats grinding on a long, polluted thread. **[Documented]**

### Measuring prompts

Anthropic's position: inability to measure is the biggest blocker to production. Treat prompts like software — deterministic graders where possible, LLM-judge + human review for open-ended output, offline eval gate then A/B/shadow-deploy on real traffic. Tooling: **promptfoo** (used by OpenAI/Anthropic), DeepEval. Don't carry an old prompt stack onto a new model family; start from the smallest prompt that preserves the contract. **[Documented]**

**Do this:** Audit your longest standing prompt/CLAUDE.md for (a) emphatic ALL-CAPS nagging and (b) expert-persona theater — strip both. Then apply data-first/query-last ordering to your biggest document prompt and watch quality rise.

---

## Part 6 — Building your personal AI operating system

What leading power users actually run, by layer:

### Knowledge base — notes as an agent-managed repo

The dominant 2025–26 pattern: **point Claude Code at a plaintext Obsidian/markdown vault.** Because the notes are local files, the agent reads, searches, links, and rewrites them like a codebase — filing into PARA/Zettelkasten, normalizing metadata, fetching titles for bookmarks. A root `CLAUDE.md` describing your structure turns the agent into a librarian that files new notes correctly without re-prompting. (Notion is project-shaped and cloud-locked, so agent access needs the API/MCP; Obsidian's local markdown makes the agentic pattern trivial.) Non-coder layer: Smart Connections (local embeddings, free, private) and Copilot for Obsidian. **[Practitioner]**

### Voice — remove the typing bottleneck

One of the highest-leverage, least-adopted tactics: **dictate your prompts.** Typing at ~40 wpm is the bottleneck; voice at ~150 wpm removes it. **Wispr Flow** (cloud, cross-device, auto-formats, reads editor context, hands-free mode for ~6-min multi-paragraph prompts, auto-chunks for the CLI). **superwhisper / MacWhisper + Ollama** for the privacy-first, fully-local route, with custom post-processing modes. The emerging category is **"agentic dictation"** — spoken commands orchestrating agents. **[Practitioner]**

### Coding — three paradigms, deliberately mixed

- **Claude Code** — deepest programmable harness (hooks, skills, subagents, worktrees); best for deep multi-file work.
- **Cursor** — strongest in-editor visual agent for everyday coding.
- **Codex / Claude Code for web** — async, fire-and-forget cloud sandboxes for parallel background batches.
- **The dual-track pattern:** a local agent for focused, policy-sensitive edits + a cloud agent for parallel background work. Plus **semantic model-routing** (e.g., one model to plan, another for long-context, another for fast code-gen). **[Practitioner]**

### Local models — privacy + flat cost

**Ollama** (CLI, has an airplane-mode toggle) or **LM Studio** (GUI), with **Continue.dev** in VS Code for a private, zero-per-token coding assistant. Models people actually run: **Qwen3 / Qwen Coder** (top local coding), **DeepSeek**, **gpt-oss-20b/120b**, **Gemma**, **Mistral**. Practical defaults: **Q4_K_M** quantization as the quality/VRAM sweet spot; a Mac with **64–128GB unified memory** runs 70B–120B-class quantized models. **Break-even reality:** a $2–4K rig pays off vs API only at sustained heavy volume — for most people, local is about *privacy/offline/control*, not pure savings. **[Practitioner]**

### Email/research/browser

Email: Superhuman (speed), Shortwave (AI-first), Fyxer (assistant model) — inbox triage reportedly reclaims 8–12 hrs/week. Research: OpenAI/Gemini/Perplexity Deep Research + Claude's multi-agent research; **always verify citations.** Browser: **Playwright MCP** (free, accessibility-tree based, the connective standard), Browserbase + Stagehand for hosted automation.

### The connective tissue & command center

**MCP `mcp.json` is your personal integration bus** — one config gives every agent the same tools (browser, mail, Notion, GitHub, filesystem). **[Documented]** On the desktop side, a launcher like **Raycast** (Pro) unifies Claude/ChatGPT/Gemini behind one hotkey with AI commands over your clipboard/selection, and pairs with **Granola** for browser-less AI meeting notes — the "glue" that makes the whole stack feel like one tool. **[Practitioner]**

**Do this:** Pick *one* layer to upgrade this week. The highest-ROI first move for most people is **voice input** (immediate, cheap, compounding) or **notes-as-a-repo** (turns your existing knowledge into agent fuel).

---

## Part 7 — High-leverage use cases, with real numbers

Where the time actually goes (numbers graded; vendor claims flagged):

- **Code (the biggest win):** savings cluster at **2–4 hrs/week**, concentrated in **debugging, refactoring, and review — not greenfield writing**. Anthropic-internal (vendor claims): engineers merging ~**8× more code/day** than 2024, **>80%** of production code Claude-authored, a crash that normally took 2–3 days fixed in **~2 hours**. **PR review fan-out** makes ~75% of suggestions actionable vs <50% for a single reviewer. **[Mixed: ~3.6 hr/wk peer-reviewed; multipliers are vendor claims]**
- **The plan-first pattern (load-bearing):** Claude is ~80% right *per decision*; a feature has ~20 decision points, so unreviewed error compounds. Draft a plan with **no implementation**, review/annotate the *spec*, then implement against it — collapsing 20 fuzzy decisions into one reviewed artifact. **[Practitioner]**
- **Writing:** voice-matching tools report up to 94% voice-match first drafts needing ~15% editing; treat AI as a drafting accelerator, not a creativity replacement. **[Vendor claim]**
- **Research:** multi-source literature synthesis in <8 minutes; ~50% research-time cuts — **but peer-reviewed work documents citation hallucination, including fabricated articles attributed to real authors. Verify every citation.** **[Peer-reviewed caveat]**
- **Data analysis:** complex SQL (5+ CTEs, window functions) that takes 30–45 min by hand generated in seconds; NL→SQL accuracy ~70–85% raw, ~86–95% with a semantic layer. **[Vendor/practitioner]**
- **Learning (non-obvious):** use the LLM as the *student* (Feynman technique) — teach it, let it find gaps in your explanation, then patch. Anthropic found people who used AI for *conceptual inquiry* scored 65%+ on comprehension vs <40% for those *delegating code generation*. **Use Learning/Explanatory modes for new domains.** **[Documented]**
- **Personal admin:** inbox triage reclaims 8–12 hrs/week; a custom travel itinerary in ~30 min vs ~4 hrs. **[Vendor claim]**

**Do this:** Adopt **plan-first** on your next non-trivial task — make Claude write the spec, you review the spec (not the code), then it implements. This one habit prevents the most common failure mode (compounding small errors).

---

## Part 8 — Evals: the real frontier skill

As raw "prompting skill" commoditizes, **the durable edge is being able to *measure* whether AI actually improves your outcomes.** "AI evals are the hottest new skill for builders" (Husain & Shankar via Lenny Rachitsky). The key ideas:

- **Build your own idiosyncratic benchmark.** Public benchmarks tell you the *average* best model; only *your* tasks tell you the best model *for you*. Mollick's "give your AI a job interview" (test a real, full-context task from your work); Willison's **pelican-on-a-bicycle SVG** as a novel, hard, repeatable personal probe to run on every new model. **[Documented]**
- **"Look at your data" is the highest-ROI activity** — and the moat. Hamel Husain: *"This is the highest ROI activity you can engage in and is often skipped."* Manually reviewing traces and categorizing failures is where you build understanding competitors can't copy. **[Documented]**
- **The Vibe-Eval loop (TDD for agents):** vibe-checking catches nuance but doesn't scale; when you find a failure by feel, **codify it as a repeatable eval** so you never re-test it manually. **[Practitioner]**
- **Treat prompts as code:** version them in git, label known-good versions, run each variant 10–20× (single runs mislead), and log the prompt's commit hash alongside results. **[Practitioner]**

A practical implementation: keep a **"golden set" of 20–50 real prompts/tasks** you actually care about, and re-run it whenever a new model drops to decide if it's genuinely better *for your work* — not for the leaderboard. A two-word prompt change can swing accuracy 10–15 points, so measure rather than guess. Tools: promptfoo, DeepEval, Confident AI.

**Do this:** Create one personal benchmark — a real task from your work with full context, plus one fun novel probe — and keep a tiny scorecard. Run it on every new flagship. You'll make model decisions from evidence while everyone else argues from vibes.

---

## Part 9 — Cost & ROI strategy for heavy users

The two structural moves: a **flat-rate subscription for interactive work** (Claude Pro/Max, etc.) + **API only for bulk/automated jobs**. On subscriptions, the value sweet spot for most heavy individuals is **Claude Max at ~$100/mo** (flagship coding model + Claude Code + large context, without crossing into the $200 tiers); step up to a $200 tier (ChatGPT Pro / Claude Max 20×) only if you need the extra multimodal stack or volume. One bundle worth knowing: **Lenny's Product Pass** packs free access to ~19 premium builder tools (Wispr Flow, Superhuman, Granola, Raycast, Perplexity, n8n, Replit, and more) — if you'd pay for even 3–4 of them, it pays for itself. **[Practitioner]** Then stack these levers:

- **Prompt caching** — ~90% cheaper cache reads (Anthropic ~0.1× base); the single highest-ROI tactic for repeated long prompts / agentic loops. **[Documented]**
- **Batch APIs** — flat **50% off** input *and* output for async jobs (Anthropic, OpenAI, Gemini all offer it). **[Documented]**
- **Model routing** — cheap/small models for cheap tasks (formatting, classification), flagships only for hard reasoning. Within Claude: Haiku for subtasks, Opus only for hard steps. Reported savings 30–50% on mixed workloads (RouteLLM's headline 85% is benchmark-specific). **[Documented]**
- **Aggregation layer** — **OpenRouter** (one endpoint/bill across 300+ models, ~5% top-up fee, per-token pass-through, automatic fallback) or self-hosted **LiteLLM** (budgets, virtual keys, cost tracking, no markup). This is also your **insurance against a single-model suspension** (see Part 1). **[Documented]**
- **Output discipline** — output tokens cost ~4–5× input, so cap `max_tokens` and request terse output; trim context aggressively. Prompt compression (LLMLingua) for long RAG prompts. **[Documented]**
- **Local models** — flat cost + privacy for high-volume routine/sensitive work, once volume justifies the hardware.

**Do this:** If you spend on the API, turn on caching and batch today, and route at least one cheap task class (summaries/classification) to Haiku or an open model. Put an aggregator (OpenRouter/LiteLLM) in front so model-switching is one line, not a rewrite.

---

## Part 10 — The traps (research-backed, not vibes)

Frontier usage means knowing the failure modes cold:

- **Cognitive debt / skill atrophy.** MIT Media Lab's EEG study (2025, preprint) found essay-writers using an LLM showed **up to 55% reduced neural connectivity** and **83% couldn't quote their own just-written essay**, with lingering under-engagement afterward. Gerlich (2025, peer-reviewed, n=666) found a **strong negative correlation (r = −0.68)** between AI use and critical-thinking scores, mediated by cognitive offloading. Fan et al.: ChatGPT improved short-term task scores but **not knowledge gain or transfer** ("metacognitive laziness"). *Caveats: small samples / correlational — suggestive, not conclusive.* The defense: use AI as tutor/collaborator and keep doing the thinking that matters. **[Peer-reviewed + preprint]**
- **Automation bias & complacency** (Parasuraman & Manzey, foundational). Over-trust of automation produces both omission and commission errors, **occurs in experts too, and isn't reliably fixed by training or warnings.** Bainbridge's "Ironies of Automation": automating the easy parts makes the hard residual parts *harder*, and the skills you'd need when automation fails are exactly the ones that atrophy. **[Documented]**
- **Trusting hallucinations.** *Mata v. Avianca*: a lawyer submitted six fabricated cases ("It just never occurred to me that it would be making up cases") and was sanctioned. By 2025, ~712 legal decisions worldwide addressed hallucinated content (~90% in 2025), including lawyers sanctioned for failing to catch the *opponent's* fake citations. **Verify, especially citations and anything security-adjacent.** **[Documented]**

**Do this:** Pick the categories where atrophy would hurt you most (for many, that's core reasoning/writing/security review) and deliberately keep those muscles warm — do the first draft yourself sometimes, and always review AI output in those domains rather than rubber-stamping.

---

## Part 11 — Security: the rules of agentic AI

Two rules to internalize before you wire agents to your real accounts:

- **The Lethal Trifecta (Simon Willison, June 2025):** *"Any time you combine access to private data with exposure to untrusted content and the ability to externally communicate, an attacker can trick the system into stealing your data."* LLMs can't reliably tell instructions from data, so any surface the agent reads (web page, email, GitHub issue, PDF) can redirect it. **[Documented]** ([source](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/))
- **The Agentic Rule of Two:** a workflow should never simultaneously hold all three of — processing untrusted input, accessing sensitive data, and the ability to change state / communicate externally. Break any one leg. **[Documented]**

Practical hygiene: least-privilege scopes per MCP server (read-only where possible), **never share tokens across servers**, human-in-the-loop approval for write/destructive tools, put untrusted content only in `tool_result` blocks (Claude is trained to be skeptical of instructions there), sandbox/container for untrusted work. Patch known issues (e.g., the `mcp-remote` CVE; a 2026 Claude Code GitHub Action secret-leak fixed in 2.1.128). Tool-*description* poisoning is a real MCP attack vector — review servers before installing. **[Documented]**

**Do this:** Audit your current agent setup against the Rule of Two right now. If any single agent has private data + untrusted input + external comms, split it.

---

## Part 12 — Staying current without drowning

The consensus of every credible practitioner (Karpathy, Willison, swyx): **you cannot read everything, and trying to is the failure mode. Read less, build more.** ~60–80% of daily AI news overlaps; the value is the 20–40% unique angle.

**The minimal high-signal diet** (cap yourself here):
- **One daily:** [AI News / smol.ai](https://www.latent.space/s/ainews) (agent-curated recap of AI Twitter/Discord — Karpathy-endorsed) *or* [TLDR AI](https://tldr.tech/ai) (pure compressed scan).
- **2–3 weeklies for depth:** [Latent Space](https://www.latent.space/) (AI engineering — top pick for builders), [The Batch](https://www.deeplearning.ai/the-batch/) (Andrew Ng), and one of [Interconnects](https://www.interconnects.ai/) (post-training/open models) or [Ahead of AI](https://magazine.sebastianraschka.com/) (technical depth). Plus **[Simon Willison's blog](https://simonwillison.net/)** whenever he posts — the most trustworthy hands-on practitioner voice.
- **For implications/skepticism:** [One Useful Thing](https://www.oneusefulthing.org/) (Ethan Mollick), [AI Snake Oil](https://www.aisnakeoil.com/) (hype-debunking), [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/) (how AI lands in real eng orgs).
- **1 podcast:** [Latent Space](https://www.latent.space/) or [Dwarkesh](https://www.dwarkesh.com/) (highest signal-per-episode).
- **1 community:** [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) (local/open models) or the Latent Space Discord + Paper Club.
- **YouTube when you want depth:** [Karpathy](https://www.youtube.com/@AndrejKarpathy) (gold standard), Yannic Kilcher (paper breakdowns).

**The sustainable weekly routine (~3–4 hrs):** daily 10–15 min skim of one source (save 1–3 items, archive the rest guilt-free); a mid-week 30–45 min read of your weeklies; a weekend podcast on a walk; and — the part that compounds — **monthly, pick one saved item and actually build with it.** Optionally maintain a Karpathy-style "research wiki": dump saved papers/threads into a folder and have an LLM compile a living summary that surfaces your knowledge gaps.

**Do this:** Unsubscribe down to one daily + three weeklies today. Put a recurring monthly "build something from the backlog" block on your calendar. That block, not the reading, is what makes you frontier.

---

## Part 13 — The maturity roadmap (intermediate → frontier)

Where you are, and what the next rung looks like:

**Stage 1 — Competent user.** Uses chat well; good one-off prompts. *Next:* stop one-shotting — adopt explore→plan→implement, and give the model a check it can run.

**Stage 2 — Power user.** Custom instructions, Projects, Artifacts; verifies output. *Next:* climb to **persistent context** (CLAUDE.md) and **on-demand procedures** (Skills); start a personal benchmark.

**Stage 3 — Builder.** Uses Claude Code/agents, MCP, version-controlled prompts. *Next:* **context engineering** (manage the window as a scarce resource), **subagents for isolation**, and your first real **eval harness**.

**Stage 4 — Orchestrator.** Runs parallel agents on worktrees; designs multi-agent read/write splits; ships custom Skills and hooks; routes models by cost. *Next:* the **Agent SDK** — turn your workflows into programmable, schedulable agents with evals as CI gates.

**Stage 5 — Frontier.** Treats agents as a managed team; designs systems with agents as first-class consumers; runs eval-driven development; maintains provider-agnostic infrastructure; contributes back (Skills, writeups). The defining trait isn't tool count — it's **judgment**: knowing what's worth building and what "good" means.

**The mindset shifts that gate each stage:** collaborator-not-tool → verification-over-generation → architect-not-coder → manager-of-agents → taste-as-the-bottleneck.

**Traps to avoid on the way up:** over-automation (automating things you should keep doing), tool-chasing (collecting tools instead of compounding one workflow), trusting hallucinations, and skill atrophy in your core domain.

---

## Your concrete 30/60/90-day plan

**First 30 days — foundations & habits**
- Try AI *first* on every task for one week to map the capability frontier.
- Set up Claude Code: run `/init`, prune CLAUDE.md, convert one repeated instruction into a Skill.
- Adopt **plan-first** (review the spec, not the code) and **voice input**.
- Cut your information diet to one daily + three weeklies.
- Build one personal benchmark task; run it on your current model.

**Days 30–60 — leverage & isolation**
- Install 3–5 MCP servers; put an aggregator (OpenRouter/LiteLLM) in front.
- Run your first **parallel-worktree** session on two independent tasks.
- Turn on **prompt caching** + **batch** (and programmatic tool calling if you build multi-tool agents).
- Point Claude Code at your notes vault; let it manage filing/linking.
- Audit your setup against the **Rule of Two**.

**Days 60–90 — systematize**
- Stand up a small **eval harness** (deterministic + LLM-judge) for your top workflow; version prompts in git.
- Build one **scheduled/CI agent** (GitHub Actions or Routines) for a recurring task.
- Codify three "vibe failures" into repeatable evals.
- Write up what worked (teaching forces mastery and plugs you into the community).
- Reassess models against your benchmark — decide from evidence, not headlines.

---

## Annotated sources

**Frontier landscape & tracking**
- [OpenRouter rankings](https://openrouter.ai/rankings) — real-usage model adoption by token volume (best "what people actually use" signal).
- [Artificial Analysis](https://artificialanalysis.ai/) — Intelligence Index + price-performance frontier.
- [llm-stats.com](https://llm-stats.com/) — per-benchmark leaderboards (HLE, ARC-AGI, Terminal-Bench).
- [OpenAI: why we no longer evaluate SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) — the critical read on benchmark contamination.
- [Stanford HAI AI Index 2026](https://hai.stanford.edu/ai-index/2026-ai-index-report) — macro cost/performance trends (~10×/yr).

**Advanced Claude / Claude Code (primary docs)**
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices) — agentic mindset, CLAUDE.md hygiene, context-as-scarce-resource.
- [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) — SKILL.md, progressive disclosure (3 levels).
- [Sub-agents](https://code.claude.com/docs/en/sub-agents) — context isolation, worktree isolation, inline MCP.
- [Hooks](https://code.claude.com/docs/en/hooks) — events, exit codes, updatedInput/Output, InstructionsLoaded.
- [Programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) — ~38% token cut benchmark.
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — tiered invalidation, 20-block lookback, pre-warming.
- [Simon Willison: Claude Skills, maybe a bigger deal than MCP](https://simonwillison.net/2025/Oct/16/claude-skills/) — the key outside endorsement.

**Agentic patterns & MCP**
- [Anthropic: building effective agents](https://www.anthropic.com/research/building-effective-agents) — the canonical pattern ladder.
- [Anthropic: multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) — +90.2%, ~15× tokens, context isolation.
- [Cognition: don't build multi-agents](https://cognition.ai/blog/dont-build-multi-agents) — the counter-case.
- [LangChain: how and when to build multi-agent systems](https://blog.langchain.com/how-and-when-to-build-multi-agent-systems/) — the read/write reconciliation.
- [OWASP MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) — prompt injection, tool poisoning, mitigations.

**Context engineering & prompting**
- [Anthropic: effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — the foundational reframe.
- [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) — XML, output control, anti-over-prompting (the "anti-laziness backfires" reversal).
- [Chroma: Context Rot](https://www.trychroma.com/research/context-rot) — 18 models all degrade with length.
- [Veseli et al., COLM 2025](https://arxiv.org/abs/2508.07479) — positional bias flips at ~50% context fill.
- [Wharton: chain-of-thought report](https://gail.wharton.upenn.edu/research-and-insights/tech-report-chain-of-thought/) — CoT gives reasoning models only ~+3%.
- [EMNLP 2024: "A Helpful Assistant" is not really helpful](https://aclanthology.org/2024.findings-emnlp.888/) — personas don't improve accuracy.

**Mindset, use cases & staying current**
- [Anthropic: how AI is transforming work at Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) — internal productivity multipliers (vendor).
- [Anthropic: agentic coding & persistent returns to expertise](https://www.anthropic.com/research/claude-code-expertise) — domain expertise amplifies the tool.
- [Karpathy: Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) — autonomy slider, keep AI on the leash.
- [Mollick: Co-Intelligence four rules](https://bigthink.com/business/principles-for-leading-with-ai/) — collaborator framing.
- [Lenny's: why AI evals are the hottest new skill](https://www.lennysnewsletter.com/p/why-ai-evals-are-the-hottest-new-skill) — Husain & Shankar.
- [Hamel Husain: your AI product needs evals](https://hamel.dev/blog/posts/evals/) — "look at your data."
- [swyx: ai-notes podcasts & newsletters list](https://github.com/swyxio/ai-notes/blob/main/Resources/Good%20AI%20Podcasts%20and%20Newsletters.md) — a living meta-index.

**The traps & security**
- [MIT Media Lab: Your Brain on ChatGPT](https://arxiv.org/abs/2506.08872) — cognitive debt (preprint).
- [Gerlich 2025: AI tools & critical thinking](https://www.mdpi.com/2075-4698/15/1/6) — r = −0.68 (peer-reviewed).
- [Bainbridge: Ironies of Automation](https://en.wikipedia.org/wiki/Ironies_of_Automation) — the deskilling paradox.
- [Simon Willison: the lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) — the core agentic-security rule.

*Method & caveats: this report synthesizes ~11 parallel research passes against official docs, lab cards, peer-reviewed papers, and practitioner writeups, with key surprising claims independently re-verified. Numbers from companies about their own products are flagged [Vendor claim]; cognitive-effect studies are small/early; benchmark scores are harness-dependent (±2–3 pts); and model availability can change overnight. Re-check anything load-bearing against the primary source before betting on it.*
