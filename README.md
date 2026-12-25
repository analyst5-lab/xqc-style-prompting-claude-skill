# xQc-style prompting

A Claude plugin that turns a rough idea into a loud, spoken prompt in the style of xQc talking to his AI crew. Under the energy it is still a clear brief, and every text prompt ends with a calm "In plain words:" paragraph that says the whole request again.

You type one messy sentence. You get back a prompt you can paste into any AI.

> Unofficial and fan-made. Not affiliated with or endorsed by xQc. The example prompts are original lines written in his style, not quotes.

**Contents:** [What it does](#what-it-does) · [Install](#install) · [How to use it](#how-to-use-it) · [Examples](#examples) · [Trigger words](#trigger-words) · [Fixing a result](#fixing-a-result) · [When to skip it](#when-to-skip-it) · [Limits](#limits) · [Questions](#questions)

## What it does

- Takes a vague or short idea on any topic: code, writing, images, planning, data.
- Writes it as one person talking: a fast run-on first, then short orders.
- Works in what a good brief needs: the goal, who it is for, what to leave out, the hard rules, what to hand back and how to tell it is done.
- Keeps every number, name and date you gave, unchanged.
- Swaps vague words for things you can see. "Really good animation" becomes "it squashes when it lands and eases between moods".
- Fills gaps with sensible guesses and lists them after the prompt, so you can correct them.
- Ends with a plain recap, so the jokes never hide the instructions.

It returns the prompt. It does not do the task itself unless you ask.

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

1. **Say your idea and ask for the style.** Rough is fine:

   ```text
   xqc style prompt: make a timer for my website, its for students
   ```

2. **Check the guesses** listed under the prompt. If one is wrong, say so: "no, 60 minutes max".
3. **Copy the prompt** into the AI you want to do the work.
4. **Look at the result and change one thing at a time.** See [Fixing a result](#fixing-a-result).

You can also mention "rage prompting", "swarm style" or "mega cook". In Claude Code, `/xqc-style-prompting:xqc-style-prompting` runs it directly.

**To get better prompts out of it,** say who it is for, the one thing that matters most, and anything you do not want. Give exact numbers, names and dates if you have them.

## Examples

All of these come straight from the skill.

### Coding

You type:

```text
make a timer for my website, its for students
```

You get:

```text
Okay okay okay, study timer. You know those kitchen timers, you twist it, you walk away, you forget the thing exists, and then it screams at you? That, but it's a web page, and it's for students, and they're gonna leave it running in some other tab for like an hour while they pretend to study, so it has to keep REAL time. If the time's wrong, what are we even doing.

And then they make an account and they get streaks and... no. No accounts. I went too far. Just the timer. No sounds either.

So I type in how long, 1 to 180 minutes, I hit Start, and it goes. Pause freezes it. Start picks it back up from there. Reset puts it back to whatever I typed. At 00:00 it stops. Oh, and if I type 0 or "abc", tell me it's wrong, don't just sit there.

One HTML file, no libraries, I double-click it and it opens. Give me the whole file, then tell me what you actually ran and what you didn't. Make no mistakes, and I mean I leave it alone for five minutes and it's still within a second of my phone. Go cook, I don't need a plan.

In plain words: build a study timer for students as one HTML file, with no libraries, that opens with a double-click. The user types 1 to 180 minutes and uses Start, Pause and Reset. Start continues from a pause, and Reset returns to the typed time. It stops at 00:00 and shows an error for 0 or text. After five minutes it must be within one second of real time, even in a background tab. No accounts, no sounds. Return the full file, then say what you ran and what you didn't. If anything above reads two ways, follow this part.
```

Guesses listed after the prompt: 1 to 180 minutes, one file, no sounds.

### Writing

You type:

```text
email customers about the price change, 9 to 11 dollars a month on march 1
```

You get:

```text
Alright, we're raising the price, and every company does this thing where they send you like nine paragraphs about their journey and the price is hiding at the bottom, and you're like, just TELL me. So we're just telling them.

It's $9 a month now. It goes to $11 a month on March 1. That's in the first two sentences. Then one line on how to cancel, it's in Settings. I didn't tell you why it's going up, so don't make up a reason.

No "exciting news". It's not exciting, it's two dollars. These people already pay us, they know who we are, talk to them like a friend. Under 120 words.

They read it one time, they know the old price, the new price, the date and how to get out, that's a good email, that's a great email. Subject line, email, stop. I'm pasting the whole thing.

In plain words: write an email telling current customers that the price goes from $9 to $11 a month on March 1. Put that in the first two sentences, then add one line saying they can cancel in Settings. Give no reason for the increase and don't say "exciting news". Friendly tone, under 120 words. Return only the subject line and the email. If anything above reads two ways, follow this part.
```

Guesses listed after the prompt: cancelling happens in Settings, 120-word limit.

### Image

You type:

```text
cool poster for a jazz night, friday 8 pm
```

You get:

```text
Picture this. Tiny café, it's super late, there's one guy, he's on the sax, and he's HUGE, he's basically the whole poster, like those old 1950s concert posters with the big flat shapes and barely any colors. Take that part. Don't copy a real one.

He's on the left, flat cutout, no face, two thirds of the height. Background's navy. He's cream, the words are cream, the sax is gold, only the sax. Three colors. There's no fourth one, don't even look at a fourth one.

Up top, big, it says "JAZZ NIGHT". Down at the bottom, small, "Friday 8 PM". Spelled exactly like that, no other words, empty space around them so I can read it from across the street. Portrait, 2:3. No crowd, no logos.

If I squint and it's still a guy with a sax, that's the one, print it.

In plain words: a portrait 2:3 poster in a flat 1950s concert style with a late-night café mood. A faceless cream sax player stands on the left, two thirds of the height, with a gold sax on a navy background. Only those three colors. Large "JAZZ NIGHT" at the top, small "Friday 8 PM" at the bottom, both with empty space around them. No other words, no crowd, no logos.
```

Guesses listed after the prompt: portrait size, colors, no venue name.

## Trigger words

The skill uses one of these at most, only when it changes what the AI does, and explains it in the same breath.

| Word | What it means |
|---|---|
| swarm it | split independent parts across parallel helpers |
| zerg it | a much bigger swarm, with a limit |
| cook | stop planning and build |
| mega cook | best possible work, for big creative jobs |
| don't overcook | keep it simple, no extras |
| make no mistakes | always followed by the real check, such as "the cents add up" |
| back to work | corrections only: fix what I listed, return the full result |

## Fixing a result

Tell it what you saw and it writes a correction prompt that changes only that:

```text
Okay, the ring is good, I love the ring, keep the ring. But what is this, I left it in another tab and it's 40 seconds behind my phone. FORTY. It has to match real time, that's the whole point of a timer. Fix just that, don't touch anything else, and give me the full file again. Back to work.

In plain words: keep the ring as it is. Fix only the timer, which falls behind real time when the tab is in the background. Return the full file. If anything above reads two ways, follow this part.
```

## When to skip it

If your whole request fits in two or three clear sentences, just ask plainly. A plain prompt did as well in the test below with far less text. This is for rough ideas, or for when you want the voice.

## Limits

- **It is not proven to beat a plain prompt.** In one small test, an earlier version (v4) averaged 9.8 out of 10 and a plain prompt averaged 9.9. That was five tasks, one run each, graded by AI. The current version (v5), which adds the plain recap, has not been tested.
- It copies a speaking style, not the person. No line should be presented as his unless it is listed under "Real quotes" in the skill.
- Results depend on the AI you use, so read the prompt before you send it.

## Questions

**Does it swear?** Not by default. Ask for "raw mode" and it swears at the situation, never at the AI or a person.

**Why repeat everything at the end?** The rant is fun but can be read two ways. The recap gives the AI one calm version to follow.

**Does it work in other languages?** Not tested.

## Files

```text
.claude-plugin/plugin.json                plugin details
.claude-plugin/marketplace.json           lets Claude install it from this repo
skills/xqc-style-prompting/SKILL.md       the skill itself
README.md                                 this page
LICENSE                                   what you can and can't do with it
icon.png                                  plugin icon
```

## License

All rights reserved. You can install it and use it as it is, and the prompts you make with it are yours. You can't copy, share, sell or change it without permission. See [LICENSE](LICENSE) for the full terms.
