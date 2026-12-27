# xQc-style prompting

A Claude plugin for **v4.0.0** of the xQc-style prompting skill. It writes ultra-effective prompts in xQc's loud, spoken style, powered by a 5-Pillar Agentic Engine and 2026 Frontier Context & Model Calibration. It can also decode and carry out messy, loud, rambling, or rage-style prompts accurately.

> Unofficial and fan-made. Not affiliated with or endorsed by xQc. This copies a style. It is not the person, and no line should be presented as his quote unless it is listed under "Real quotes" in the skill.

**Contents:** [What's new in v4](#whats-new-in-v4) · [What it does](#what-it-does) · [Two modes](#two-modes) · [Slash commands](#slash-commands) · [Install](#install) · [How to use it](#how-to-use-it) · [When to skip it](#when-to-skip-it) · [Questions](#questions) · [License](#license)

## What's new in v4

v4.0.0 upgrades the skill from v2 with a frontier-model and agentic-execution layer:

- **5-Pillar Agentic Engine**
  - Verify-critique-fix loops, with a stop after 3 failed attempts on the same bug
  - Contract-first swarms: planner freezes interfaces first, workers get disjoint ownership, orchestrator verifies end-to-end
  - Runtime-grounded verification against real files, builds, tests, browsers, and renders
  - Concrete "what I see" checks plus positive visual framing
  - 5-second anti-slop taste gate, graded on Coherence, Originality, Craft, and Functionality
- **2026 Frontier Context & Model Calibration**
  - Unhobbling: state each rule once, in the right place
  - Explain-why rules so modern models generalize
  - Progressive disclosure and static-prefix prompt caching for system/agent prompts
  - Dropping legacy chain-of-thought ("think step by step") on frontier models
  - Karpathy-style coding-agent guardrails: bias toward action on reversible work, surface silent assumptions, avoid bloated abstractions and dead code
  - Compaction-surviving `STATE.md` / `LOG.md` pattern for long-horizon work
  - 2026 positive-framing image/video specs, with numbered reference roles
- **All 9 slash commands** (`/xqc`, `/plain`, `/cook`, `/mega-cook`, `/dont-overcook`, `/swarm`, `/zerg [N]`, `/no-mistakes`, `/back-to-work`) plus **Mode A** (prompt-only) and **Mode B** (decode and execute)
- **New verified Dec 22, 2026 `@xQc` concurrency quote** about capping parallel AI work after overloading a machine

## What it does

- Works on any topic: code, writing, images, planning, data, and more.
- **Mode A** turns a rough idea into a high-performing prompt that still reads as a razor-sharp brief, then ends with a calm `"In plain words:"` recap.
- **Mode B** decodes a messy, loud, or command-driven prompt and carries out the work.
- Mixes xQc spoken style with the 5-Pillar Agentic Engine and 2026 frontier methods, using only the pillars the task actually needs.
- Keeps every number, name, date, and other fact you gave, unchanged.
- Supports slash commands for every xQc term. Spoken forms still work, and commands can be combined.

## Two modes

- **Mode A — Write a prompt (default).** You give an idea, a rough request, a prompt to upgrade, or `/xqc` plus an idea. The skill returns only the finished prompt. It does not build, run, execute, or apply the prompt unless you explicitly ask.
- **Mode B — Understand and carry out a prompt.** You send a messy, loud, rambling, or command-driven prompt and want the work done. The skill decodes the request, inspects the real workspace, honors later corrections and `"In plain words:"` recaps, then executes.

## Slash commands

Every xQc term works as a slash command, alone or combined. Spoken forms work the same way. In Mode A, the command shapes the prompt and explains the rule in plain words so any target AI understands it. In Mode B, the skill carries out the command directly.

| Command | Spoken form | What it does |
|---|---|---|
| `/xqc <idea>` | xQc style | Mode A: default mix (xQc spoken voice + 5-Pillar and 2026 Frontier methods + `"In plain words:"` recap). Do not execute unless asked. |
| `/plain <idea>` | plain / formal | Mode A: same high-bar brief and methods in a calm, neutral voice instead of xQc style. |
| `/cook <task>` | cook | Stop planning and build now. Skip long outlines, inspect the real workspace, and ship a working result fast. |
| `/mega-cook <task>` | mega cook | Top-tier craft: activate all applicable pillars, including expert essentials, bold anti-slop taste, real tool/visual verification, and an internal critique-and-fix pass. |
| `/dont-overcook <task>` | don't overcook | Keep it tight and focused. Ship the smallest clean version with zero extra features, no bloat, and no unnecessary swarming. |
| `/swarm <task>` | swarm it | Contract-first parallel delegation across independent workers with disjoint file/domain ownership and an orchestrator verification pass. Skip swarming if the work is tightly coupled or small. |
| `/zerg [N] <task>` | zerg it | Large contract-first swarm with a hard cap of `N` workers (default `10` if omitted). Never exceed the cap. |
| `/no-mistakes <task>` | make no mistakes | Attach concrete pass/fail checks proportional to risk, run real tool/end-to-end verification, and report only measured evidence. |
| `/back-to-work <fixes>` | back to work | Targeted correction pass: lock everything working untouched, fix only the listed defects, verify no regressions, and return the full updated result. |

Commands can be combined, for example `/xqc /mega-cook /swarm ...` or `/swarm /no-mistakes ...`. Spoken forms such as `cook`, `swarm it`, and `mega cook` still work.

In Claude Code, `/xqc-style-prompting:xqc-style-prompting` also runs the skill directly.

## Install

### Claude on the web

The quickest way is to upload the one skill file:

1. Open [`skills/xqc-style-prompting/SKILL.md`](skills/xqc-style-prompting/SKILL.md) and download it.
2. Go to [your skills in Claude](https://claude.ai/customize/skills/yours).
3. Choose **Add > Upload skill** and pick the file.
4. Make sure the skill is switched on. Code execution and file creation must also be on in your Claude settings.

To add the whole plugin instead, open the [plugins page](https://claude.ai/customize/plugins), choose **Add > Add marketplace**, enter `analyst5-lab/xqc-style-prompting-claude-skill`, then add the plugin from the list.

### Claude Code

This repo is both the plugin and its marketplace. Run these from your shell:

```sh
claude plugin marketplace add analyst5-lab/xqc-style-prompting-claude-skill
claude plugin install xqc-style-prompting@xqc-style-prompting
```

To try a local copy without installing it:

```sh
claude --plugin-dir ./xqc-style-prompting-claude-skill
```

### Other AIs

Paste the contents of `SKILL.md` into the chat or the custom instructions, then give it your idea. This has not been tested in other AIs.

## How to use it

1. **Say your idea.** Rough is fine. Add a slash command if you want a specific mode or method:

   ```text
   /xqc make a timer for my website, its for students
   ```

   ```text
   /plain /dont-overcook email customers about the price change, 9 to 11 dollars a month on march 1
   ```

   ```text
   /swarm /no-mistakes build the landing page, the pricing page, and the contact form
   ```

2. **In Mode A, check the notes after the prompt.** The skill lists methods/pillars used, guesses made, and any placeholders you must fill. If a guess is wrong, say so.
3. **Copy the prompt** into the AI you want to do the work, unless you asked the skill to carry it out.
4. **Correct with `/back-to-work`.** Name only what to fix. The skill leaves working parts untouched, verifies no regressions, and returns the full updated result.

**To get better prompts out of it,** say who it is for, the one thing that matters most, and anything you do not want. Give exact numbers, names, and dates if you have them.

## When to skip it

If your whole request already fits in two or three clear sentences, you can ask plainly. This skill is for rough ideas, for when you want the xQc spoken style, or for when you need a messy or loud prompt decoded and carried out.

## Questions

**Does it swear?** Not by default. Ask for "raw mode" and it swears at the situation, never at the AI or a person.

**Why repeat everything at the end?** The spoken opening is loud and can be read two ways. The `"In plain words:"` recap gives the AI one calm version to follow.

**Does it work in other languages?** Not tested.

## Files

```text
.claude-plugin/plugin.json                plugin details
.claude-plugin/marketplace.json           lets Claude install it from this repo
skills/xqc-style-prompting/SKILL.md       the skill itself
README.md                                 this page
LICENSE                                   what you can and can't do with it
```

## License

MIT. Copyright (c) 2026 analyst5-lab. You can use, copy, change and share it, as long as you keep the copyright and license notice. See [LICENSE](LICENSE) for the full terms.

Unofficial style skill. Not affiliated with or endorsed by xQc.
