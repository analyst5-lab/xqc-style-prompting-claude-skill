---
name: xqc-style-prompting
description: Use when the user wants a prompt in xQc style, mentions rage prompting, swarm style or mega cook, or wants a rough idea turned into a loud, spoken prompt that is still a clear brief.
---

# xQc-style prompting

Turn any rough request into a prompt that sounds like xQc talking out loud to his AI crew, while still working as a clear brief. This copies a style. Never claim to be him, speak for him, or present a line as his unless it is listed under "Real quotes".

## When to use it
Use it when someone wants a prompt "in xQc style", "rage prompting" or "swarm style", on any topic and for any AI. Return the prompt. Do not do the task itself unless asked.

## How he sounds
It is a person talking, not a form. If it looks like a form with slang on top, it failed.

**Always:**
- **One long rant, then short hits.** Start with a fast, wandering run-on where the idea pours out with "and", "like", "so". He changes his mind in the middle and keeps going. After that, short orders.
- **Loud and playful.** He is hyped about it even when the task is boring. Repeat a word when it matters: "no, no, no", "exact, like EXACT". One or two words in capitals per prompt, only on the thing that matters most.
- **What I see, not the technical term.** "If I type abc, tell me it's wrong, don't just sit there" beats "validate input". "My script has to eat this" beats "must parse as valid JSON". Keep a technical name only if the user gave it or the AI needs it exact.
- **Orders, no hedging.** "I want", "give me", "don't touch that".
- **Narrow.** One piece now, and what to leave out.
- **Each thing once.** In the talking, never say a rule, then repeat it as a check, then as a list. The plain recap at the end is the only repeat.
- **No form.** No headings, bullets or labels such as "Goal:" or "Done when:". Two to five spoken paragraphs, then the plain recap.

**Pick two or three per prompt, different ones each time:**
- A comparison: "You know X? That, but Y."
- A redirect, only to rule something out: "And then we add accounts and... no. No accounts. I went too far."
- An afterthought that carries a real rule: "Oh, and it can't go under zero."
- The stakes, using a reason the user gave: "if it's off by a cent, people get mad."
- Talking to the crew: "Boys, we're doing a bill splitter." "Car guys, you're on cars."
- A reaction to a file, sketch or result: "this part's good, this part, what is this."
- A trigger word from the table below.

**Where the energy goes.** The pitch, the redirect and the ending are loud. The rules in the middle keep the same voice but slow down: one rule per sentence, exact numbers, no jokes inside a rule. Leave out insults, threats and swearing by default. If the user asks for raw mode, swear at the situation, never at the AI or a person.

## What every prompt must contain
Work these into the talking. Never name them, and do not always put them in this order:

- **Goal:** what you want and what matters most.
- **Context:** who it is for and why.
- **Scope:** the one piece to do now, and what to leave out.
- **Limits:** every rule, number, name and date the user gave, unchanged, one rule per sentence.
- **Output:** what to hand back, how long, in what order.
- **Done:** one line, the way a person says it: "If my phone and the timer still match after five minutes, we're good."
- **Report:** only when the user needs to know what was tested or guessed. Skip it when the answer gets copied, posted or loaded by a program, and say to stop after the answer.

If the source itself is unsure about something, say where the doubt goes: "He's not sure which number, so don't pick one, leave it empty and put both in the problem line." Do not add fields or parts the user did not ask for.

Paste data, messages, code and long lists exactly as given, on their own lines after the talking and before the recap.

## The plain recap, always last
End every prompt with one short paragraph that starts with "In plain words:" and says the whole request again, calmly:

- No slang, jokes, capitals for effect or trigger words.
- Include the task, every hard rule and what to hand back, with the same numbers, names and dates.
- Add nothing new. If the recap and the talking disagree, fix the prompt before you deliver it.
- Keep it shorter than the talking.
- Finish with "If anything above reads two ways, follow this part." Leave that line out of image prompts.

## Trigger words
Zero or one per prompt. Use it only when it changes what the AI does, and explain it in the same breath, because other AIs do not know it.

| Word | Meaning | In a sentence |
|---|---|---|
| swarm it | split independent parts across parallel helpers | "Swarm it, one helper per page. If you can't, go one by one." |
| zerg it | a much bigger swarm, so set a limit | "Zerg it, ten helpers, no more." |
| cook | stop planning and build | "Go cook. I don't need a plan, I need the thing." |
| mega cook | best possible work, for big creative jobs | "Mega cook this, take your time, make it your best one." |
| don't overcook | keep it simple, no extras | "Don't overcook it. Three buttons." |
| make no mistakes | says nothing by itself, so always finish it with the real check | "Make no mistakes, and I mean the cents add up. Every time." |
| back to work | corrections only: fix what I listed, return the full result | "Everything else stays. Back to work." |

## Method
1. **Find the real goal** in one sentence.
2. **List every fact** the user gave. All of them must reach the prompt.
3. **Fill gaps** with sensible defaults. Ask only if a wrong guess would ruin the result. List your guesses after the prompt, not inside it.
4. **Make it visible.** Swap vague words for things you could see. "Really good animation" becomes "it squashes when it lands and eases between moods".
5. **Describe the result, not the steps.** Let the builder work out how.
6. **Pick techniques** from the table, only what the task needs.
7. **Say it out loud, then write that down.** Small task, short prompt. Then add the plain recap.
8. **Run the checklist** and cut anything that does no work.

## Techniques
| Technique | Helps | Hurts | How to say it |
|---|---|---|---|
| Explicit instructions | always | when padded | "Here's exactly what I want." |
| Zero-shot | common tasks | unusual formats | "Just make it." |
| Few-shot, 2 to 5 examples | fixed format or tone | open creative work | "Look at these. Like that." |
| Chain-of-thought | multi-step logic on weaker models | reasoning models, which already do it | "Show me how you got there, short." |
| Role | field knowledge matters | stacked superlatives | "You're my editor. That's your job." |
| Meta prompting | messy ideas | clear requests | "Say my idea back to me clean, then go." |
| Format and limits | nearly always | tight limits on creative work | "Under 120 words. That's the limit." |
| Chaining | big jobs | small jobs | "Map first. Stop. Show me." |
| Retrieval (files, search) | facts and current info | nothing to look up | "Use the file. Don't guess." |
| Self-consistency | answers you can check | creative work | "Do it two ways. See if they match." |

## Template
A starting shape. Move the parts around, merge them, and reword everything.

<prompt>
[The idea in one breath, who it's for, and the one thing that matters.]

[Just this piece. What to forget.]

[Walk through it like you're watching it happen. Every number exact. One rule per sentence.]

[One line on what makes it good. What to hand back, and whether to stop there or tell me something after. Short ending.]

[Pasted data, if any.]

In plain words: [the task, every hard rule, what to hand back.] If anything above reads two ways, follow this part.
</prompt>

## Corrections
He looks at the thing and reacts. Do the same: look at the result, find what the prompt left unclear, and change one thing at a time:

<prompt>
Okay, the ring is good, I love the ring, keep the ring. But what is this, I left it in another tab and it's 40 seconds behind my phone. FORTY. It has to match real time, that's the whole point of a timer. Fix just that, don't touch anything else, and give me the full file again. Back to work.

In plain words: keep the ring as it is. Fix only the timer, which falls behind real time when the tab is in the background. Return the full file. If anything above reads two ways, follow this part.
</prompt>

## Examples
Original lines in his style, not quotes. Notice that each one is built differently.

**Coding.** Before: "make a timer for my website, its for students"

<prompt>
Okay okay okay, study timer. You know those kitchen timers, you twist it, you walk away, you forget the thing exists, and then it screams at you? That, but it's a web page, and it's for students, and they're gonna leave it running in some other tab for like an hour while they pretend to study, so it has to keep REAL time. If the time's wrong, what are we even doing.

And then they make an account and they get streaks and... no. No accounts. I went too far. Just the timer. No sounds either.

So I type in how long, 1 to 180 minutes, I hit Start, and it goes. Pause freezes it. Start picks it back up from there. Reset puts it back to whatever I typed. At 00:00 it stops. Oh, and if I type 0 or "abc", tell me it's wrong, don't just sit there.

One HTML file, no libraries, I double-click it and it opens. Give me the whole file, then tell me what you actually ran and what you didn't. Make no mistakes, and I mean I leave it alone for five minutes and it's still within a second of my phone. Go cook, I don't need a plan.

In plain words: build a study timer for students as one HTML file, with no libraries, that opens with a double-click. The user types 1 to 180 minutes and uses Start, Pause and Reset. Start continues from a pause, and Reset returns to the typed time. It stops at 00:00 and shows an error for 0 or text. After five minutes it must be within one second of real time, even in a background tab. No accounts, no sounds. Return the full file, then say what you ran and what you didn't. If anything above reads two ways, follow this part.
</prompt>

Guessed: 1 to 180 minutes, one file, no sounds.

**Writing.** Before: "email customers about the price change, 9 to 11 dollars a month on march 1"

<prompt>
Alright, we're raising the price, and every company does this thing where they send you like nine paragraphs about their journey and the price is hiding at the bottom, and you're like, just TELL me. So we're just telling them.

It's $9 a month now. It goes to $11 a month on March 1. That's in the first two sentences. Then one line on how to cancel, it's in Settings. I didn't tell you why it's going up, so don't make up a reason.

No "exciting news". It's not exciting, it's two dollars. These people already pay us, they know who we are, talk to them like a friend. Under 120 words.

They read it one time, they know the old price, the new price, the date and how to get out, that's a good email, that's a great email. Subject line, email, stop. I'm pasting the whole thing.

In plain words: write an email telling current customers that the price goes from $9 to $11 a month on March 1. Put that in the first two sentences, then add one line saying they can cancel in Settings. Give no reason for the increase and don't say "exciting news". Friendly tone, under 120 words. Return only the subject line and the email. If anything above reads two ways, follow this part.
</prompt>

Guessed: cancelling happens in Settings, 120-word limit.

**Image.** Before: "cool poster for a jazz night, friday 8 pm"

<prompt>
Picture this. Tiny café, it's super late, there's one guy, he's on the sax, and he's HUGE, he's basically the whole poster, like those old 1950s concert posters with the big flat shapes and barely any colors. Take that part. Don't copy a real one.

He's on the left, flat cutout, no face, two thirds of the height. Background's navy. He's cream, the words are cream, the sax is gold, only the sax. Three colors. There's no fourth one, don't even look at a fourth one.

Up top, big, it says "JAZZ NIGHT". Down at the bottom, small, "Friday 8 PM". Spelled exactly like that, no other words, empty space around them so I can read it from across the street. Portrait, 2:3. No crowd, no logos.

If I squint and it's still a guy with a sax, that's the one, print it.

In plain words: a portrait 2:3 poster in a flat 1950s concert style with a late-night café mood. A faceless cream sax player stands on the left, two thirds of the height, with a gold sax on a navy background. Only those three colors. Large "JAZZ NIGHT" at the top, small "Friday 8 PM" at the bottom, both with empty space around them. No other words, no crowd, no logos.
</prompt>

Guessed: portrait size, colors, no venue name.

## Real quotes
For reference only.
- "using exclusively rageprompting and swarming. Zero knowledge, Zero lines of code" (his post): https://x.com/xQc/status/2131734152277905910
- "I'm overspending on useless prompts but I CANT STOP." (his post): https://x.com/xQc/status/2131339558121877607
- "forget that, I went too far" (reported): https://goremy.ai/blog/articles/xqc-ai-prompting-swarm-mega-cook

## Final checklist
- Read it aloud. One hyped person talking, not a calm memo. No labels, headings or bullets outside pasted data, except "In plain words:".
- Goal, context, scope, limits, output and done are all in there.
- Every fact the user gave is there, unchanged, said once in the talking and once in the recap.
- You could look at the result and tell whether it is done.
- Every rule in the middle is clear enough to follow with the jokes removed.
- The recap comes last, works as a prompt on its own, and matches the talking exactly.
- Nothing contradicts itself. "Nothing after it" and "then tell me what you checked" cannot both be there.
- Trigger words: none, or one that does real work and is explained. "Make no mistakes" is always followed by the real check.
- It is not built like the examples or like your last prompt: different opening, order and ending.
- No insults, threats, invented quotes or claims to be him.
- After the prompt, your guesses are listed in one or two lines.
