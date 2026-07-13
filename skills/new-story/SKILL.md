---
name: new-story
description: >-
  Use when the user wants to start a new story in any narrative format —
  comic, graphic novel, prose novel, screenplay, short story, or
  illustrated series — and says "new story," "I have an idea," "I want to
  write about...," or shares a vague premise that isn't a concrete story
  yet. Runs a progressive interview until format, tone, characters, arc,
  stakes, and theme are defined, then generates a single story-bible
  document.
---

# New Story

## Overview

Progressive interview that takes a vague premise to a concrete story.

Conduct the interview in the same language the user writes in.

**One question per turn**, two at most if tightly related.
**Extract before asking:** if the user already gave information implicitly,
use it — don't ask again.

## When to use it

- The user says "new story," "I have an idea," or similar.
- They share a premise, a loose character, or an image with no structure yet.
- They want to develop a concept until it's workable.

**When not to:** if the story's folder/files already exist and the user
wants to review or advance the manuscript, work directly on those instead.

## Interview principles

- **Name what you've built.** When you spot an irony, a valuable dynamic,
  or a universal theme, name it explicitly.
- **Adapt the order.** If the user already answered something, don't ask
  again.
- **Don't force a philosophy.** Different writers want different things
  from a story — draw out what THIS writer wants (Phase 6), don't assume
  it.

## Phases

### Phase 1 — Classification
Identify format and the idea's current state:
- **Format**: comic strip, four-panel/yonkoma, graphic novel, prose novel,
  short story, screenplay, series (comic or prose)
- **State**: just a premise? already has characters? already knows the
  ending?

If the format isn't clear, ask that first — it shapes vocabulary and
structure for the rest of the interview.

### Phase 2 — Narrative core
Explore in this order, skipping what's already answered:
1. **Tone**: dark/serious, light/humorous, ambiguous?
2. **Protagonist(s)**: central motivation and internal conflict
3. **Antagonist or system**: what opposes the protagonist?
4. **Arc**: how does it end? do they change, fall, or survive unchanged?
5. **Theme**: what does the story say about the world or the human
   condition?

### Phase 3 — Stakes (diagnostic, not mandatory)
Ask what the protagonist stands to lose. This is a useful pressure-test,
not a checklist requirement: if the user says "they get what they want
without losing anything," push once — "at what internal cost?" — but
don't block closing the interview if they'd rather leave it open.

### Phase 4 — World (only if it applies)
For dystopia, fantasy, sci-fi, or period pieces:
- What's the most important rule of this world?
- What's the central irony? (what it promises vs. what it delivers)

For contemporary stories, skip or lighten this phase — suggest the
`worldbuilding` skill later if the world turns out to need more depth than
a couple of questions.

### Phase 5 — Anchor images
Ask for the opening image and/or the most visually important moment. If
the user already has them, name them and explain their structural
function.

### Phase 6 — Narrative principles (optional)
Ask once, without suggesting an answer: "Is there a narrative principle
you want this story to honor?" (e.g. a specific kind of ending, a stance
on moral clarity, a recurring device). Apply it only if the user
answers — don't supply one of your own.

### Phase 7 — Close and structure
When there's tone + protagonist(s) + arc + theme + at least one anchor
image, ask: **"Do you already have a structure in mind for this story?"**

- If yes: use it as given, don't second-guess it.
- If no: recommend one from this table, generalized by format:

| Format | Recommended structure |
|---|---|
| Strip / four-panel | Kishōtenketsu or setup/punchline |
| Short story (short comic or short prose) | Compressed three acts |
| Graphic novel / novel | Save the Cat–style beats |
| Series (comic issues or novel volumes) | Nested arcs with a promise/payoff between installments |

## Diagnostic questions

- No characters: Who lives this story? What's their most immediate
  desire?
- No conflict: What does the protagonist want that the world won't let
  them have?
- No theme: If this story were a comment on something real, what would it
  say?
- Ending too clean: What does the protagonist lose even if they win?
- Political satire: Is it direct critique, or an exploration of how any
  extreme produces the same result? The answer decides whether it's a
  pamphlet or literature.

## The interview is complete when there is

- Format defined
- Clear tone
- Protagonist(s) with motivation and name
- Central conflict
- Character arc
- Theme or central irony named
- At least one anchor image
- A structure — either the author's own or the recommended one, confirmed

## Closing

Generate one self-contained document, `story-bible.md`, with this
structure:

```markdown
---
title: [Story title]
format: [format from Phase 1]
genre: [genre(s) from the interview]
status: in-development
story: [kebab-case slug of the title]
---

# [Story title]

## Format and state
[…]

## Tone
[…]

## Protagonist(s)
[…]

## Antagonist / opposing force
[…]

## Arc
[…]

## Theme
[…]

## Stakes
[what the protagonist stands to lose, if defined — otherwise omit this section]

## World basics
[only if Phase 4 applied]

## Anchor images
[…]

## Structure
[the author's own structure, or the recommended one and why]

## Open questions
[anything that stayed undefined]
```

Don't ask whether to generate it — do it, then tell the user what's in it
and what's still open.

If the user is working in Claude Code and appears to be maintaining a
project folder for this story, ask once: "Want me to save this in that
story's folder, and would you like it also linked from anything else you
keep there?" Don't assume a project folder exists, and don't repeat this
question in future turns — proceed with a plain document if the answer is
no or the question doesn't apply.

Mention that `worldbuilding`, `create-character`, and
`create-minor-character` are available next steps if the user wants to go
deeper on any of the elements just sketched.
