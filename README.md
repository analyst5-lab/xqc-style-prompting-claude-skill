# xQc-style prompting

A Claude plugin for **v2** of the xQc-style prompting skill. It writes ultra-effective prompts in xQc's loud, spoken style mixed with proven prompting methods, and it can also understand and carry out messy, loud, rambling, or rage-style prompts accurately.

> Unofficial and fan-made. Not affiliated with or endorsed by xQc. This copies a style. It is not the person, and no line should be presented as his quote unless it is listed under "Real quotes" in the skill.

**Contents:** [What it does](#what-it-does) · [Two modes](#two-modes) · [Slash commands](#slash-commands) · [Install](#install) · [How to use it](#how-to-use-it) · [When to skip it](#when-to-skip-it) · [Questions](#questions) · [License](#license)

## What it does

- Works on any topic: code, writing, images, planning, data, and more.
- **Mode A** turns a rough idea into a high-performing prompt that still reads as a razor-sharp brief, then ends with a calm `"In plain words:"` recap.
- **Mode B** decodes a messy, loud, or command-driven prompt and carries out the work.
- Mixes xQc spoken style with method-backed prompting: format and limits, few-shot examples, retrieval, verification, staged builds, and other techniques that change the result.
- Keeps every number, name, date, and other fact you gave, unchanged.
- Supports slash commands for every xQc term. Spoken forms still work, and commands can be combined.

## Two modes

- **Mode A — Write a prompt (default).** You give an idea, a rough request, a prompt to upgrade, or `/xqc` plus an idea. The skill returns the finished prompt, not the finished task, unless you explicitly ask it to execute the work.
- **Mode B — Understand and carry out a prompt.** You send a messy, loud, rambling, or command-driven prompt and want the work done. The skill decodes the request, honors later corrections and `"In plain words:"` recaps, then carries it out.

## Slash commands

Every xQc term works as a slash command, alone or combined. Spoken forms work the same way. In Mode A, the command shapes the prompt and explains the rule in plain words so any target AI understands it. In Mode B, the skill carries out the command directly.

| Command | Spoken form | What it does |
|---|---|---|
| `/xqc <idea>` | xQc style | Mode A: write the prompt in the default mix (xQc spoken opening + best-fitting prompting methods + `"In plain words:"` recap). Do not execute unless asked. |
| `/plain <idea>` | plain / formal | Mode A: write the same high-bar brief and methods in a calm, neutral voice instead of xQc style. |
| `/cook <task>` | cook | Stop planning and build now. Skip long outlines and go straight to a working result. |
| `/mega-cook <task>` | mega cook | Top quality: take time, include what an expert would never skip, test, and polish weak spots. |
| `/dont-overcook <task>` | don't overcook | Keep it simple and tight. Ship the smallest clean version with no extras. |
| `/swarm <task>` | swarm it | Split independent parts across parallel helpers/subagents. If parallel helpers aren't available, run each independent part cleanly one by one. |
| `/zerg [N] <task>` | zerg it | Large parallel swarm with a hard cap of `N` helpers (default `10` if omitted). Never exceed the cap. |
| `/no-mistakes <task>` | make no mistakes | Attach a concrete pass/fail check and verify it with real evidence before finishing. Never leave it as a vague warning. |
| `/back-to-work <fixes>` | back to work | Correction pass only: fix only what is listed, leave everything else untouched, and return the full updated result. |

Commands can be combined, for example `/xqc /mega-cook ...` or `/swarm /no-mistakes ...`. Spoken forms such as `cook`, `swarm it`, and `mega cook` still work.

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

2. **In Mode A, check the notes after the prompt.** The skill lists methods used, guesses made, and any placeholders you must fill. If a guess is wrong, say so.
3. **Copy the prompt** into the AI you want to do the work, unless you asked the skill to carry it out.
4. **Correct with `/back-to-work`.** Name only what to fix. The skill leaves everything else untouched and returns the full updated result.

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
