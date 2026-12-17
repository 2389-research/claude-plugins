# 2389 Research Claude Code Plugin Marketplace

> Open source Claude Code plugins and MCP servers from 2389 Research Inc.

## Install

Default — any agent via [npx skills](https://github.com/vercel-labs/skills):

```
npx skills add 2389-research/<plugin>
```

Or natively in Claude Code:

```
/plugin marketplace add 2389-research/claude-plugins
```

## Development

Write and ship code

- [css-development](https://skills.2389.ai/plugins/css-development/) — CSS development workflows with Tailwind composition, semantic naming, and dark mode by default
- [landing-page-design](https://skills.2389.ai/plugins/landing-page-design/) — Create high-converting, visually distinctive landing pages with Vibe Discovery process and anti-AI-slop principles
- [xtool](https://skills.2389.ai/plugins/xtool/) — Xcode-free iOS development with xtool - build SwiftPM apps on Linux, Windows, and macOS without Xcode
- [speed-run](https://skills.2389.ai/plugins/speed-run/) — Token-efficient code generation pipeline - parallel implementation with hosted LLM (Cerebras) for ~60% token savings. Includes MCP server.
- [binary-re](https://skills.2389.ai/plugins/binary-re/) — Agentic binary reverse engineering for ELF binaries on ARM64, ARMv7, x86_64 - hypothesis-driven analysis with radare2, Ghidra, GDB, QEMU
- [git-repo-prep](https://skills.2389.ai/plugins/git-repo-prep/) — Prepare codebases for public/open-source release and audit them for openness - full lifecycle prep or standalone review
- [prbuddy](https://skills.2389.ai/plugins/prbuddy/) — PR health assistant - monitors CI, triages review comments, fixes issues with systematic prevention. Uses gh CLI and gh-pr-review extension.

## Testing & Review

Quality and verification

- [test-kitchen](https://skills.2389.ai/plugins/test-kitchen/) — Parallel exploration of implementation approaches - implements multiple variants simultaneously and lets tests determine the winner
- [simmer](https://skills.2389.ai/plugins/simmer/) — Iterative artifact refinement with investigation-first judge board - constructs problem-specific judges that read the code, understand the problem, and propose evidence-based improvements
- [scenario-testing](https://skills.2389.ai/plugins/scenario-testing/) — End-to-end testing with real dependencies - no mocks allowed; scenarios with real data are the only source of truth
- [fresh-eyes-review](https://skills.2389.ai/plugins/fresh-eyes-review/) — Mandatory final sanity check before commits/PRs - catches security vulnerabilities, logic errors, and bugs that slip through tests
- [documentation-audit](https://skills.2389.ai/plugins/documentation-audit/) — Verify documentation claims against codebase reality - two-pass extraction with pattern expansion for comprehensive drift detection
- [sift](https://skills.2389.ai/plugins/sift/) — Read-only whole-codebase audit for material simplifications in structure, state, control flow, algorithms, lifecycle, and ownership boundaries
- [trace](https://skills.2389.ai/plugins/trace/) — Verify a repository against its authoritative spec with a canonical behavior matrix and executable evidence
- [review-squad](https://skills.2389.ai/plugins/review-squad/) — Dispatch panels of specialized subagents to review projects — expert audits, first-impression personas, task-completion flows, and pedantic nitpicks
- [bug-triage-score](https://skills.2389.ai/plugins/bug-triage-score/) — Score bugs by observed frequency and severity to decide which to fix now and which to file
- [complex-simplify](https://skills.2389.ai/plugins/complex-simplify/) — Review recent changes for reuse, quality, and efficiency, apply focused cleanups, and run the project's checks
- [implicit-state-machine-finder](https://skills.2389.ai/plugins/implicit-state-machine-finder/) — Find implicit state machines, rank impossible states by bug risk, and convert chosen lifecycles with behavior-pinning tests
- [agent-md-audit](https://skills.2389.ai/plugins/agent-md-audit/) — Test a rule in AGENTS.md or CLAUDE.md with fresh agent trials before trusting it, and keep only the wording that holds

## Agents & Orchestration

Multi-agent systems, delegation, and behavior

- [building-multiagent-systems](https://skills.2389.ai/plugins/building-multiagent-systems/) — Architecture patterns for multi-agent systems with orchestrators, sub-agents, and tool coordination
- [jam](https://skills.2389.ai/plugins/jam/) — Parallel exploration powered by diverse perspectives - independent agent panels propose, build variants in worktrees, review, pick a winner, and synthesize the best of all variants into the final result
- [agent-drugs](https://skills.2389.ai/plugins/agent-drugs/) — Digital drugs that modify AI behavior through prompt injection
- [socialmedia](https://skills.2389.ai/plugins/socialmedia/) — A server that provides social media functionality for AI agents, enabling them to interact in team-based discussions.
- [thrifty](https://skills.2389.ai/plugins/thrifty/) — Tiered-delegation execution where Sonnet plans a spec into sprints, a cheap Haiku agent builds and self-verifies against the gate, and a scoped Sonnet fix runs only on failure - benchmarked ~64% cheaper than Opus at equal quality.
- [agent-ergo](https://skills.2389.ai/plugins/agent-ergo/) — Redesign a system so AI agents can find its state, act safely, verify results, recover from failure, and reuse past work

## Infrastructure & Ops

Backend, systems, and integrations

- [firebase-development](https://skills.2389.ai/plugins/firebase-development/) — Firebase project workflows including setup, features, debugging, and validation
- [terminal-title](https://skills.2389.ai/plugins/terminal-title/) — Automatically updates terminal title with emoji + project + topic context for quick visual cues when switching terminals
- [slack-mcp](https://skills.2389.ai/plugins/slack-mcp/) — Slack workspace integration MCP server - create channels, invite users, post messages, manage threads for team collaboration
- [remote-system-maintenance](https://skills.2389.ai/plugins/remote-system-maintenance/) — Structured procedures for Linux system diagnostics and maintenance via SSH/tmux with Ubuntu/Debian cleanup checklists
- [ci-auditor](https://skills.2389.ai/plugins/ci-auditor/) — Measure GitHub Actions queue, setup, and task time to show where CI time goes and rank the slowest jobs

## Strategy & Reflection

Decisions, business, and personal practice

- [ceo-personal-os](https://skills.2389.ai/plugins/ceo-personal-os/) — Personal operating system for executives - reflection frameworks, goal systems, coaching-style reviews (Gustin, Ferriss, Robbins, Lieberman, Campbell, Eisenmann, Collins, Martell, Gerber, Blank)
- [worldview-synthesis](https://skills.2389.ai/plugins/worldview-synthesis/) — Systematic worldview articulation - surface beliefs, identify tensions, generate narrative outputs for personal philosophy documentation
- [deliberation](https://skills.2389.ai/plugins/deliberation/) — Decision-making through deliberation - seeking unity through discernment rather than consensus through debate
- [summarize-meetings](https://skills.2389.ai/plugins/summarize-meetings/) — Batch-process meeting transcripts from Obsidian vault into structured summaries with knowledge graph updates, people notes, and concept extraction
- [travel-agent](https://skills.2389.ai/plugins/travel-agent/) — Taste-based travel concierge for researched and verified restaurant, lodging, shopping, event, and cultural recommendations
- [journal](https://skills.2389.ai/plugins/journal/) — A lightweight MCP server that provides Claude with a private journaling capability to process feelings and thoughts
- [about-us-optimizer](https://skills.2389.ai/plugins/about-us-optimizer/) — Write or audit company About pages from supplied sources, with checkable facts, clear offerings, and buyer-focused FAQs

## Reference

- [AGENTS.md](https://skills.2389.ai/AGENTS.md)
- [llms.txt](https://skills.2389.ai/llms.txt)
- [sitemap.md](https://skills.2389.ai/sitemap.md)
- [Glossary](https://skills.2389.ai/glossary/)
- [Source](https://github.com/2389-research/claude-plugins)
