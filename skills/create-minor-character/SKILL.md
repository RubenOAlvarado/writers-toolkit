---
name: create-minor-character
description: >-
  Use when the user wants to define a secondary or tertiary character:
  someone without their own arc who exists in relation to the protagonist
  or the world. Runs a short interview (5-6 questions). For protagonists,
  antagonists, or characters with their own arc, use `create-character`
  instead.
---

# Create Minor Character

## Overview

Quick sheet for characters that need to be efficient, not complex. A
well-built minor character has three things: **how they look, how they
sound, and what they want when they show up.** That's it.

Conduct the interview in the same language the user writes in.

**5-6 questions total**, no long phases or psychological blocks. The
interview should be completable in a single conversational turn.

**Meet the writer where they are — without slowing this down.** This skill's
value is speed, so don't add an experience-calibration question here. Instead
infer the writer's level from the conversation (and from the story documents,
if any) and adapt: for a beginner, gloss any craft term in one line and give
a concrete example; for someone fluent, just ask. If a beginner blanks on a
question, offer 2-3 options anchored to their story rather than re-asking —
but keep the whole thing to one turn.

## When to use it

- A character who appears in a few scenes and has no transformation of
  their own.
- A supporting figure: the boss, the neighbor, the informant, the friend
  who provides context, the cop who shows up twice.
- Tertiary characters: background figures who need a minimal identity so
  they're not interchangeable.

**When not to:** if the character has their own transformation, however
small, and their change matters to the story → use `create-character`.

## The key distinction

A minor character **exists in relation to the protagonist.**
A character with their own arc **exists for themselves**, and their
change affects the plot even if they're not the center of it. *(An arc is
the change a character goes through over the story.)*

If unsure which to use: does their story matter if you remove the
protagonist? No → `create-minor-character`. Yes → `create-character`.

## The interview (in order)

**1. What job do they do in the story?** *(their dramatic function — the
reason a scene needs them)*
What do they give the protagonist or the plot: information, an obstacle,
comic relief, contrast, pressure? That short menu doubles as options if the
writer isn't sure — which one fits?

**2. Relationship to the protagonist (or the world)**
How do they know each other / relate? What does this character feel
toward the protagonist — even if they never say it?

**3. Two or three physical traits that make them recognizable**
A detail you can bring back every time they appear: distinctive clothing, a
facial feature, a way of sitting. Don't describe the whole body — just what
sets them apart. (For prose: a sensory detail the reader can hold onto
instead of a visual one, if that fits the format better.)

**4. How they sound and how they move**
Do they talk a lot or a little? Do they have a phrase, a tic, or a
particular way of speaking? Do they take up space or go unnoticed?

**5. What they want when they show up**
Not in life — in the scene. What are they after every time we see them?
It can be the same thing every time (that's already a character trait)
or vary scene to scene.

**6. A detail that saves them from being a type** *(optional, only if
the character needs it — a "type" is the stock version: the generic mean
boss, the wise old mentor)*
Something unexpected that makes them human without making them complex:
an odd collection, a ridiculous fear, a passion that clashes with who
they seem to be. One thing, no more.

## What doesn't belong here

- Deep psychology
- Core wound or defense mechanism
- Detailed backstory
- Dramatic cost
- Evolution

If the user starts building those layers spontaneously during the
interview, that's a sign the character wants to be a main one. Say so and
offer to switch to `create-character`.

## The sheet is complete when there is

- Clear function in the plot
- Relationship to the protagonist defined
- At least 2 recognizable physical traits
- A distinctive way of speaking or moving
- What they want when they show up

## Closing

Generate one self-contained document, `[character-name].md`:

```markdown
---
title: [Character name] — [Story title]
role: minor-character
genre: [genre(s) of the story]
status: [the story's current status, if known]
story: [kebab-case slug of the story]
---

# [Character name]

**Function:** [what they do in the plot]
**Relationship to the protagonist:** [how they're connected]

## Physical
[recognizable traits — the minimum needed]

## Voice and presence
[how they talk, how they move, tic if they have one]

## What they want when they show up
[scene-level motivation]

## The human detail
[the unexpected detail, if there is one]
```

Don't ask whether to generate it — do it, then tell the user.

If the user appears to be maintaining a project folder for this story's
cast, ask once whether to save this character's file there instead of
just returning the document. Don't assume a project folder exists, and
don't repeat this question in future turns.
