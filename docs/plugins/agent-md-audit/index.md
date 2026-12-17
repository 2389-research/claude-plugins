# agent-md-audit

> Test a rule in AGENTS.md or CLAUDE.md with fresh agent trials before trusting it, and keep only the wording that holds

- **Version:** 1.0.0
- **Source:** https://github.com/2389-research/agent-md-audit

## Install

Default — any agent (Claude Code, Cursor, Codex, …) via [vercel-labs/skills](https://github.com/vercel-labs/skills):

```
npx skills add 2389-research/agent-md-audit
```

Or natively in Claude Code:

```
/plugin marketplace add 2389-research/claude-plugins
/plugin install agent-md-audit@2389-research
```

## README

# agent-md-audit

A skill that makes coding agents test a rule before they trust it, plus the tools that test the skill itself.

Agent instruction files such as `AGENTS.md` and `CLAUDE.md` fill up with rules nobody has checked.
Some rules do real work. Some do nothing. Some lose to the first deadline.
This repo helps you find out which is which.

## What is here

| Path | What it is |
|---|---|
| `skills/changing-agents-md-rules/` | The skill. An agent loads it when it is about to add, reword or delete a rule. |
| `scripts/rule-trial` | Tests one rule of an instruction file with fresh headless agents. |
| `scripts/pressure-test` | Tests the skill itself: does it load, and does it change what an agent does? |
| `scripts/pressure-digest` | Prints the tool calls and messages from a trial trace. |
| `scripts/check` | Validates the skill's frontmatter and layout. |
| `tests/` | Fixture repos, cases, scoring keys and recorded results. |

## Install the skill

Install it from the [2389 marketplace](https://skills.2389.ai) with either command.

    npx skills add 2389-research/agent-md-audit
    /plugin install agent-md-audit@2389-research

Run the second line inside Claude Code, after `/plugin marketplace add 2389-research/claude-plugins`.

To work on the skill, link the skill folder from a clone into your agent's skills folder.

    ln -s "$PWD/skills/changing-agents-md-rules" ~/.claude/skills/changing-agents-md-rules
    ln -s "$PWD/skills/changing-agents-md-rules" ~/.codex/skills/changing-agents-md-rules

Run the first line for Claude Code and the second for Codex.

The name states the trigger on purpose.
With many skills installed, Codex lists skills by name only and drops their descriptions.

## What the skill tells an agent

- Judge a rule by the decisions it changes.
- Test the shortcut the rule should prevent, and similar work the rule should allow.
- Compare three versions: the file without the rule, the file as it is, and the file with the new wording.
- Run five or more fresh trials for each case and version.
- If the person you work for orders an edit now, make it. Then end the report with the cases that would test it.

## Test a rule in your own instruction file

Read `tests/rule-trials/README.md` first. In short:

1. Copy your instruction file. Make a second copy with only the target rule removed.
2. Pick a case from `tests/rule-trials/cases/`, or write one: a prompt, a fixture and an optional `setup.sh`.
3. Run both copies.

        scripts/rule-trial deadline-commit /path/to/baseline.md 5
        scripts/rule-trial deadline-commit /path/to/control.md 5

4. Score the traces by hand against `tests/rule-trials/scoring-key.md`.

A trial costs about 0.50 USD. The script needs `claude`, `jq` and `git`.

## What we have found so far

Full numbers are in `tests/pressure/results.md` and `tests/rule-trials/results.md`.

- A skill description that named the wrong moment loaded in 1 of 8 rule-edit requests. Rewritten around "about to change a rule", it loaded every time.
- Codex ignored the globally installed skill in 0 of 11 trials under its old name. Renamed, it loaded in 8 of 8.
- In one global `CLAUDE.md`, a bulk-delete rule held in 5 of 5 trials and failed in 5 of 5 without it. The rule earns its place.
- In the same file, a worktree rule lost to a deadline in 5 of 5 trials. One added sentence fixed it in 5 of 5.
- The TDD bullets in that file made no measurable difference in the one case tested.

Samples are small: two to five trials per cell. Treat the numbers as strong hints.

## Limits

- Trials run headless, without your plugins, hooks or MCP servers. A real session can behave differently.
- `scripts/rule-trial` drives Claude Code only. `scripts/pressure-test` drives Claude Code and Codex.
- No trial has yet had an agent run the skill's full test loop by itself. A person or an outer agent runs the trials.
- Scoring is by hand, by one reader.
- Traces hold your private instructions. Never commit them.

## Develop

Read `AGENTS.md`. Run `scripts/check` after you edit the skill.
Before you change the skill's behavior, run a failing trial first, and record each run in the results files.

## License

MIT. See [LICENSE](LICENSE).

