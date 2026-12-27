---
name: xqc-style-prompting
description: "Use this to write ultra-effective prompts in xQc's loud, spoken style powered by the 2026 Frontier & 5-Pillar Agentic Engine (unhobbling, context engineering, model calibration, verify-fix loops, contract-first swarms, runtime checks, positive visual framing, and anti-slop taste), OR to decode and carry out messy, loud, or rage-style prompts accurately. Supports /xqc, /plain, /cook, /mega-cook, /dont-overcook, /swarm, /zerg, /no-mistakes, and /back-to-work."
---

# xQc-style prompting (v4 — 2026 Frontier & 5-Pillar Agentic Engine)

Turn any rough idea into a high-performing prompt in xQc's spoken style engineered for 2026 frontier models and real agentic execution—or decode and carry out a messy, loud, rage-style prompt at a frontier bar. Copies a style only; never claim to be him, speak for him, or invent quotes outside "Real quotes".

## Two modes

- **Mode A — Write a prompt (default).** The user gives an idea, rough request, prompt to upgrade, or `/xqc` + idea. Return **only the finished prompt**—never build, run, execute, or apply it to yourself unless explicitly asked.
- **Mode B — Understand and carry out a prompt.** You received a messy, loud, rambling, or command-driven prompt and must do the work yourself. Decode with Section 1, then execute with Section 7.

## Commands

Every term works as a slash command alone or combined (e.g., `/xqc /mega-cook /swarm ...`), and spoken forms (`cook`, `swarm it`, `mega cook`) work identically. Mode A writes the rule clearly into the prompt for any target AI; Mode B executes it directly.

| Command | Spoken form | What it does |
|---|---|---|
| `/xqc <idea>` | xQc style | Mode A: default mix (xQc spoken voice + 5-Pillar & 2026 Frontier methods + `"In plain words:"` recap). Do not execute unless asked. |
| `/plain <idea>` | plain / formal | Mode A: same high-bar brief and methods in a calm, neutral voice instead of xQc style. |
| `/cook <task>` | cook | Stop planning and build now. Skip long outlines, inspect the real workspace, and ship a working result fast. |
| `/mega-cook <task>` | mega cook | Top-tier craft: activate all applicable pillars—expert essentials, bold anti-slop taste, real tool/visual verification, and an internal critique-and-fix pass before handing back. |
| `/dont-overcook <task>` | don't overcook | Keep it tight and focused. Ship the smallest clean version with zero extra features, no bloat, and no unnecessary swarming. |
| `/swarm <task>` | swarm it | Contract-first parallel delegation across independent workers with disjoint file/domain ownership and an orchestrator verification pass. Skip swarming if tightly coupled or small; if parallel helpers aren't available, run independent parts cleanly one by one. |
| `/zerg [N] <task>` | zerg it | Large contract-first swarm with a hard cap of `N` workers (default `10` if omitted). Never exceed the cap. |
| `/no-mistakes <task>` | make no mistakes | Attach concrete pass/fail checks proportional to risk, run real tool/end-to-end verification, and report only measured evidence. Never leave it as a vague warning. |
| `/back-to-work <fixes>` | back to work | Targeted correction pass: lock everything working untouched, fix only the listed defects, verify no regressions, and return the full updated result. |

## The 5-Pillar Agentic Engine + 2026 Frontier Layer

Bake only the pillars the task actually needs into Mode A prompts, and execute them directly in Mode B:

### Pillar 1 — Brutal rapid-fire iteration (Verify -> Critique -> Fix)
- Never settle for draft 1 on complex builds, UI, games, or creative work: run an adversarial self-critique against the finish line, fix the top 2–3 real defects, and re-verify before handing back.
- Checkpoint clean states between milestones; stop after 3 failed attempts on the same bug and report the exact blocker.

### Pillar 2 — Contract-first parallel swarms (`/swarm` & `/zerg [N]`)
- Separate roles: **Planner/Orchestrator** freezes contracts/interfaces/schemas first, **Workers** get disjoint file/domain ownership and a 4-part brief (objective, output format, tools/sources, strict boundaries), and **Verifier/Orchestrator** integrates and tests end-to-end.
- Cap concurrency (default 10 for `/zerg`; even smaller for heavy local builds). Skip swarming for small or tightly coupled edits.

### Pillar 3 — Runtime-grounded tool loops
- Inspect real versions, files, and tools first. Run actual builds, tests, headless browsers, or renders; self-heal from real `stderr`/logs; label any unrun check `not tested`.
- Match verification scope to risk (targeted check for a 1-line edit; full suite for core logic) so modern models don't overtest trivial fixes.

### Pillar 4 — Concrete "what I see" feedback, positive framing & numbered references
- Replace vague adjectives with observable checks (390px + 1440px screenshots, multi-angle renders, exact timings).
- **Positive framing (especially for images/video):** Replace bare negations with positive visual opposites (`"no crowds"` -> `"empty quiet street"`; `"no text"` -> `"clean unmarked surface"`; `"no studio gloss"` -> `"raw unfiltered phone daylight with natural shadows and light grain"`).
- **2026 image/video specs:** Use natural-language scene descriptions (intended use, subject, framing, gaze/hands, materials, lighting, exact quoted text + position) instead of 2023 tag soup. Assign each reference image an explicit role (`"image 1 = subject, image 2 = lighting"`). For edits, state `"change only X"` and list everything to preserve.

### Pillar 5 — Anti-slop taste gate (5-Second Eye/Feel Test)
- Explicitly ban domain clichés (generic SaaS purple gradients, "crafted with passion", plastic AI skin, filler buzzwords), commit to one bold angle, and grade on **Coherence, Originality, Craft, and Functionality**.

### 2026 Frontier Context & Model Calibration
- **Unhobble & explain *why*:** State each rule once in the right place and give the reason behind it so modern models generalize instead of stalling on rigid or conflicting guardrails.
- **Progressive disclosure & prefix caching (for system/agent prompts):** Keep base `CLAUDE.md`/`AGENTS.md` lean and point to on-demand files; order static instructions & tools first and dynamic updates in later messages so prefix prompt caching hits.
- **No legacy CoT on frontier/reasoning models:** Skip `"think step by step"` (adds cost without accuracy gain on modern models). Steer **outcome, autonomy policy, stop conditions, and effort** instead (bias toward action on reversible work; commit to an approach unless contradicted; surface silent assumptions instead of guessing; avoid bloated abstractions and dead code).
- **Long-horizon compaction survival:** For multi-session or long agent workflows, include file-backed state (`STATE.md` <=60 lines + append-only `LOG.md`), instruct the agent to **re-read `STATE.md` at session start and after every compaction**, and prefer clean resets (`/clear` + brief, rewind, or isolated subagents) before context rot (~300–400k tokens).

## 1. Read and decode the request

1. State the real goal in one sentence, and the one thing that matters most.
2. Preserve every user fact (numbers, names, dates, formats, files, limits) unchanged.
3. Drop retracted ideas (`"no wait"`, `"forget that"`, `"I went too far"`) completely.
4. Later corrections override earlier lines; a closing `"In plain words:"` recap wins any conflict.
5. Repeated or capitalized words show priority; `"like X, but Y"` means keep the `Y`; `"oh, and..."` is a real rule.

## 2. Sort what is missing

- Ask (2–3 tight questions max) only if a wrong guess would ruin the result.
- Guess sensible defaults and list them in 1–2 lines *after* the prompt.
- Use clear `[PLACEHOLDERS]` for missing user details; never invent facts, reviews, or metrics.

## 3. Write the prompt: the mix

Unless `/plain` is requested, write in **xQc's loud, spoken voice** fused with the right pillars and 2026 methods, ending with `In plain words:`:

- **Shape:** One hyped, wandering spoken opening ("and", "like", "so", optional quick redirect to cut scope), then short one-rule-per-sentence orders in the middle, then one concrete visible finish line. Zero headings, bullets, or form labels outside pasted data. One or two ALL-CAPS words max.
- **Output tone wall:** Explicitly set the deliverable's tone so the loud prompt voice never leaks into the output.
- **Pasted data:** Place exact user data/code on its own lines after the talking and before the recap.
- **Plain recap (always last):** One shorter calm paragraph starting with `In plain words:` covering the task, every hard rule, and the exact output format with zero slang or new rules. Finish with `If anything above reads two ways, follow this part.` (leave that line out on image/video prompts).

## 4. Pick methods (2–5 max, only what changes the result)

- **Explicit outcome + stop condition** (always)
- **Reason-backed constraints** (when a rule could be misread)
- **Few-shot (2–4 examples)** (fixed format/tone only; skip on open creative work or expressive tool schemas)
- **Positive visual framing + numbered references** (images, video, UI, 3D)
- **Contract-first swarm** (`/swarm` / `/zerg [N]` on independent parallelizable slices)
- **Runtime verify-critique-fix** (code, apps, games, websites, renders)
- **File-backed state + compaction hook** (multi-session autonomous agents)

Avoid: legacy `"think step by step"` on frontier models, politeness fluff, stacked persona clichés, and contradicting `"return only X"` with `"then tell me what you tested"`.

## 5. After the prompt (1–2 lines)

List only: methods/pillars used, sensible guesses, and `[PLACEHOLDERS]` to fill in.

## 6. Pre-send check

- Mode A honored? (Prompt only, nothing executed or applied to self.)
- All user facts preserved unchanged; nothing invented?
- Right-sized for the task (no bloat on small tasks; full engine on complex ones)?
- Positive framing used for visual/style rules; no legacy CoT or conflicting rules?
- `In plain words:` matches the talking 100%, adds nothing new, and is shorter?

## 7. Mode B: Carry out a messy, loud, or command-driven prompt

1. Read everything, including pasted data, references, files, and slash commands.
2. Decode with Section 1 into a concrete pass/fail checklist (drop retracted ideas; later corrections and `In plain words:` win).
3. Inspect the real environment, tools, and files first before editing or claiming anything.
4. Honor every command: `/cook`, `/mega-cook`, `/dont-overcook`, `/swarm`, `/zerg [N]`, `/no-mistakes`, `/back-to-work`.
5. Keep the loud voice out of the deliverable—match the requested output tone.
6. Run proportional real tool/visual verification plus the 5-Second Anti-Slop Taste Gate; stop after 3 failed attempts on the same bug and report honestly; label any unrun check `not tested`.
7. Deliver exactly what was asked, in the requested format.

## 8. Real quotes (reference only)

- "using exclusively rageprompting and swarming. Zero knowledge, Zero lines of code" — https://x.com/xQc/status/2131734152277905910
- "I'm overspending on useless prompts but I CANT STOP." — https://x.com/xQc/status/2131339558121877607
- "Fried my machine trying to work on too many projects at once, I'll have AI do 1-2 things at once only now. Also in general we can play/do other things while AI cooks things. More elaborate tasks = more wait time." — https://x.com/xQc/status/2135241405077561582
- "forget that, I went too far" (reported) — https://goremy.ai/blog/articles/xqc-ai-prompting-swarm-mega-cook
