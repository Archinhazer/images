# Run the weekly AI-usage audit on your own machine

This repo can't reach your computer (it runs in an isolated cloud container), so here's the kit to do it yourself. It takes ~2 minutes to set up, then one command does the rest: scans your past week, compares it to the **Frontier AI Usage Playbook**, and implements the upgrades — with your approval on every change.

## Option A — Install the slash command (recommended, reusable)

From your terminal:

```bash
# 1. Get this branch's files (in whatever folder you keep this repo)
git fetch origin claude/frontier-ai-usage-research-4xaw85
git checkout claude/frontier-ai-usage-research-4xaw85

# 2. Make the command + playbook available to Claude Code everywhere
mkdir -p ~/.claude/commands
cp .claude/commands/ai-usage-audit.md ~/.claude/commands/
cp frontier-ai-usage-playbook.md ~/.claude/        # so the audit can read it anywhere
```

Then, **in the work folder you actually used this week** (your main code repo, or a parent folder containing several repos):

```bash
claude
```
and inside the session run:
```
/ai-usage-audit
```
Optionally scope it: `/ai-usage-audit ~/code/project-a ~/code/project-b` or `/ai-usage-audit focus on my coding workflow`.

It will investigate read-only first, show you a prioritized plan, and only change things after you say go. It finishes by writing an `AI-USAGE-AUDIT.md` with a 30/60/90 plan tailored to *your* actual setup.

## Option B — Just paste a prompt (no install)

Open Claude Code in your work folder (`claude`) and paste this:

> Act as my personal AI-workflow coach. **Read-only first:** reconstruct what I did over the past 7 days from git across this repo and any sibling repos (`git log --since="1 week ago" --author="$(git config user.name)" --all --stat`), and inventory my current Claude setup (CLAUDE.md files, `.claude/skills/`, `.claude/agents/`, `.mcp.json`, settings/hooks, and any LLM/agent code — checking whether it uses prompt caching, batch, programmatic tool calling, model routing, and evals). Then: (1) place me on a maturity stage 1–5, (2) give me a gap table of what I do today vs frontier practice, each tied to a specific thing you saw this week, (3) flag any security "lethal trifecta" violations (one agent with private data + untrusted input + external comms) and any over-automation / unverified-output / skill-atrophy traps, (4) propose the top 3–5 highest-leverage fixes ranked by impact and effort. Get my approval, then implement them for real (scaffold/prune a CLAUDE.md, extract a Skill from my most-repeated instruction, turn on caching/batch/routing in my agent code, set up a 20–50 task golden-set eval, introduce a git-worktree parallel workflow, fix any Rule-of-Two violation). Finish by writing `AI-USAGE-AUDIT.md` with a 30/60/90 plan tailored to my real stack.

## What you'll get
- A read of where your week's time actually went.
- A maturity-stage assessment and a personalized gap list.
- Real changes made to your setup (CLAUDE.md, a starter Skill, cost levers, an eval harness, a worktree workflow) — each gated on your approval.
- An `AI-USAGE-AUDIT.md` with your own 30/60/90 plan.

> Tip: run `/ai-usage-audit` every Friday. The compounding part isn't the reading — it's turning one real pattern from each week into a durable skill, command, or eval.
