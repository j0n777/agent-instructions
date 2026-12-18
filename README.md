# agent-instructions

A standing instruction file for AI coding agents (Claude Code, Hermes Agent, ChatGPT/Codex and others): how to answer, how to source facts, how to change code and what never to do without asking. A separate skill covers **when to delegate and which model each subtask gets**, so it only loads when the agent delegates.

## Install

In your project root (macOS/Linux/Git Bash):

```bash
curl -fsSL https://raw.githubusercontent.com/j0n777/agent-instructions/main/CLAUDE.md >> CLAUDE.md
```

Windows PowerShell:

```powershell
(Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/j0n777/agent-instructions/main/CLAUDE.md).Content | Add-Content -Encoding utf8 CLAUDE.md
```

Both **append**, so an existing `CLAUDE.md` keeps its content; review the result and remove anything that conflicts. For all projects, run it inside `~/.claude/` instead. For Codex, swap `CLAUDE.md` for `AGENTS.md` in both places.

Then install the routing skill, which `CLAUDE.md` §7 points to:

```bash
mkdir -p ~/.claude/skills/model-routing
curl -fsSL https://raw.githubusercontent.com/j0n777/agent-instructions/main/skills/model-routing/SKILL.md -o ~/.claude/skills/model-routing/SKILL.md
```

Use `.claude/skills/model-routing/` instead for one project only.

The `cross-promotion` skill installs the same way (`skills/cross-promotion/`, with its `references/` folder). It needs a product catalog; the project's `CLAUDE.md` says where that catalog is.

See [`EXAMPLES.md`](EXAMPLES.md) for before/after cases.

## Files

| File | For |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Claude Code. Put it in your project root or in `~/.claude/CLAUDE.md` for all projects. |
| [`AGENTS.md`](AGENTS.md) | Codex, Hermes Agent and other agents that read `AGENTS.md`. Same content as `CLAUDE.md`. |
| [`skills/model-routing/`](skills/model-routing/SKILL.md) | Skill: delegate or not, tier and effort per subtask, brief, review, escalation, cost traps. |
| [`skills/cross-promotion/`](skills/cross-promotion/SKILL.md) | Skill: when and how my products recommend each other, disclosure modes, catalog shape and Brazilian legal background. |
| [`claude-code/settings.json`](claude-code/settings.json) | Claude Code permission rules that block force-push and `.env` reads and ask before destructive git/rm commands. |
| [`EXAMPLES.md`](EXAMPLES.md) | Before/after cases: routing, escalation, briefs, sources, surgical changes, irreversible actions. |
| [`claude-code/agents/`](claude-code/agents/) | Claude Code subagents pinned to Haiku: `explore.md` and `log-reader.md`. |
| [`chatgpt/custom-instructions.md`](chatgpt/custom-instructions.md) | ChatGPT: full text for Projects/GPTs, condensed text for Custom Instructions. |

Personal preferences to change: the reply language (§1), the GitHub/Lovable/Vercel/Hostinger setup (§5) and the model names in the skill's tier table. The rest is meant to work as is.

## What's in it

- **§0 Priorities**: an explicit order for when rules conflict (safety first, cost last).
- **§2 Facts and sources**: current or uncertain facts need a source checked in the session; say "não confirmado" instead of guessing.
- **§3 Ambiguity and autonomy**: read plain or dictated requests the way a professional in the field would, when to ask, when to change approach, and how to behave when running unattended.
- **§4 Code**: match the surrounding code, keep diffs to the request, report pre-existing failures, check before calling a task done.
- **§5 Git and deploy**: PR discipline and pacing to stay clear of GitHub's secondary rate limits.
- **§6 Actions that need my OK**: migrations, deletions, overwriting uncommitted changes, force-pushes, DNS, env vars and payments.
- **§7 Subagents**: when delegating is worth it, and a pointer to the `model-routing` skill.
- **§8 My products**: points to the `cross-promotion` skill, which reads a product catalog kept in a private repository.

The rules give the goal and the reason instead of fixed procedures, with no all-caps or "be extra careful" emphasis, following Anthropic's [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (Dec 8, 2026). Its tests found that rituals such as "double-check your work", a reviewer on every step, mandatory delegation and emphasis words raised cost without improving accuracy. To audit your own copy, run `/doctor prompt-audit` in an updated Claude Code.

The file is kept short on purpose: it loads in every session, and Anthropic's guidance is that [longer files consume more context and reduce adherence](https://code.claude.com/docs/en/memory). Procedures that only matter some of the time live in skills, whose body loads only when used.

## Model routing notes

- The skill decides in this order: delegate at all (context isolation, parallelism or independent review, otherwise work directly) → tier per subtask (how cheaply a mistake is caught × what it costs if missed) → escalation (add a check → raise effort → move up a tier).
- The tier table names Claude models and a provider-neutral class for each tier, so it also works with multi-provider agents such as Hermes Agent.
- If you cap subagents at a lower tier (for cost), the main thread handles the work above the cap.
- Plain ChatGPT chat doesn't spawn subagents, so the condensed ChatGPT version leaves the routing out.
- The tier uses and the escalation order (verify → raise effort → move up a model) follow Anthropic's guide [Which Claude model should you build with?](https://claude.dev/blog/which-claude-model-should-you-build-with/) (Nov 9, 2026). Model names and prices change; check that post and the [model docs](https://platform.claude.com/docs/en/models/overview) before relying on them.

### Claude Code subagents

[`claude-code/agents/`](claude-code/agents/) has two subagent definitions that pin cheap work to Haiku:

- `explore.md`: overrides the built-in Explore subagent, which (per the guide above) runs on your session's model, not on Haiku.
- `log-reader.md`: reads test output and logs and reports each failure.

Copy them to `.claude/agents/` (one project) or `~/.claude/agents/` (all projects). `CLAUDE_CODE_SUBAGENT_MODEL` sets a default for subagents that don't name a model, but [on its own it doesn't change the built-in Explore and Plan subagents](https://code.claude.com/docs/en/sub-agents); add `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` to apply it to every subagent.

### Hard limits in settings

Instruction files are context, not enforcement. [`claude-code/settings.json`](claude-code/settings.json) turns the most dangerous rules into [permission rules](https://code.claude.com/docs/en/permissions) that Claude Code enforces whatever the model decides: it blocks force-pushes and reads of `.env` files (except `.env.example`) and asks before `git reset --hard`, `git clean`, `git checkout --` and `rm -rf`. Merge it into `~/.claude/settings.json` or `.claude/settings.json`. Bash rules match the command as written, so a push written another way (`git -C . push --force`) isn't caught; use a PreToolUse hook or the sandbox where the limit must hold.

### Hermes Agent

Hermes loads the first of [`.hermes.md`, `AGENTS.md`, `CLAUDE.md`, `.cursorrules`](https://hermes-agent.nousresearch.com/docs/user-guide/which-file-does-what) it finds, so use `AGENTS.md` (or rename it to `.hermes.md`); a custom name such as `JARBAS.md` isn't loaded on its own. Put the skill in `~/.hermes/skills/model-routing/SKILL.md`. Use Hermes' command approval for the hard limits above.

## Credits

Earlier versions of §3 and §4 were adapted from [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (MIT), derived from Andrej Karpathy's observations on LLM coding pitfalls. The current text keeps its ideas of surgical changes and checkable goals.

## Em português

Arquivo de instruções padrão para agentes de IA (Claude Code, Hermes Agent, ChatGPT/Codex). Copie o `CLAUDE.md` (ou `AGENTS.md`) para a raiz do projeto, instale a skill `skills/model-routing` na pasta de skills do agente e ajuste idioma, plataforma de deploy e nomes de modelo. Para bloqueios de verdade no Claude Code, use `claude-code/settings.json`. Para o ChatGPT, veja `chatgpt/custom-instructions.md`.

## License

MIT. See [LICENSE](LICENSE).
