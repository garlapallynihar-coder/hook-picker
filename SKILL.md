---
name: hook-picker
description: >-
  Writes a video hook for one topic in six different formats (Fortune Teller, Experimenter, Teacher,
  Magician, Investigator, Contrarian), says which is likely to land best, and lets the user pick the one that
  clicks before building it out into spoken line, on-screen text and opening visual. Based on Kallaway's hook
  frameworks. Use when the user types /hook-picker, says "give me hook options", "let me pick a hook",
  "which hook format", "Kallaway hooks", "hook in different formats", or wants to choose between hook styles
  for a reel, TikTok or Short. For captions, carousels, threads or email subjects use hook-writer; for a full
  video script use short-form-video-script.
---

# Hook Picker

One topic in, six hooks out, the user picks, then the winner gets built. The user's choice is the point of this
skill: never skip it and quietly choose for them.

Templates, examples and fit for every format are in `references/formats.md`. Read it before writing.

## Step 1: Get the raw material

You need four things. Take them from the request, the conversation or the project files first:

1. **Topic:** what the video is about.
2. **Viewer:** who it is for, and the pain or desire they have.
3. **Goal:** views and followers, or leads and sales.
4. **Facts:** real results, numbers, footage or stories available.

If the topic is missing, ask for it. For the rest, make a sensible assumption and state it in one line. If
`brand-profile.md` or `voice.md` exists in the project, follow it.

If the user already named a format, skip to Step 4 with that format.

## Step 2: Write one hook per format

Write all six, 1 to 3 short sentences each. Each must be a different angle on the topic, not the same line
reworded. If the goal is leads or sales, add a seventh: the **Desire hook**.

Every hook must:
- make the topic clear in the first sentence
- plant one question in the viewer's head
- contain contrast: what they believe now against what you are offering
- use simple words and active voice, and "you" where the format allows
- be true. Never invent a number, result, test or story. If a format needs a fact the user has not given, write
  `[your real number]` in its place and mark that hook "needs proof".

## Step 3: Show them and let the user pick

Show every hook in one numbered table: number, format, hook, and the question it plants. Under it, name your top
pick with a one-line reason, based on fit with the topic, strength of contrast, and whether there is a visual and
proof to back it. Call it a judgement, not a prediction of views.

Then ask which one clicks. If AskUserQuestion is available, use it:
- It holds at most 4 options, so offer your strongest 4, with your top pick first and marked "(Recommended)".
- Label = format name. Description = the full hook text, because the user may only see the dialog.
- Say in the question that they can type any other format's name, or two to combine.

Without that tool, ask them to reply with a number. Then stop and wait for the answer.

If none click, ask what felt off (too salesy, too vague, not their voice) and write a new set on new angles.

## Step 4: Build the chosen hook

Give:

1. **Three versions** of the chosen format: safest, boldest, shortest. Use the three-step structure where it fits:
   context lean, scroll-stop, contrarian snapback.
2. **The opening, for the best of the three:**

| Part | What goes here |
|---|---|
| On-screen text | 3 to 5 big words |
| Spoken line | The hook as said out loud |
| Opening visual | What is on screen in the first 3 seconds, filmable with what they have |
| Next line | The sentence right after the hook, which starts paying it off |

3. **Anything to fill in:** every placeholder or claim that needs a real fact.

If they picked two formats, combine them. Magician pairs with any other format as the visual opener.

## Step 5: Check before handing over

Fix any failure silently:
- **Delay:** is the topic clear within 1 to 2 seconds?
- **Confusion:** can it be read two ways?
- **Irrelevance:** does the viewer know it is for them?
- **Disinterest:** is there real contrast?
- **Alignment:** do the text, the spoken line and the visual all mean the same thing?
- **Payoff:** does the video actually deliver what the hook promises?

Offer the full script with `short-form-video-script` as the next step, in one line.
