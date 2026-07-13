---
name: create-character
description: >-
  Use when the user wants to develop a main-cast character: they say "I
  want to build X," "I need to develop the protagonist," "I have a
  character," or they name someone from the main cast who needs depth.
  Only for protagonists, antagonists, and characters with their own arc —
  for background/support characters use `create-minor-character` instead.
---

# Create Character (Main Cast)

## Overview

Progressive interview to build a three-dimensional character, from loose
ideas to a complete sheet across 9 thematic sections.

Conduct the interview in the same language the user writes in.

**One question per turn**, two at most if tightly related.
**Extract before asking:** if the user already gave information
implicitly, use it — don't ask again.
**Never accept vague answers without digging deeper:** if they say "he's
dark-haired," ask more. If they say "has fears," ask which ones.

## When to use it

- The user wants to build or deepen a main-cast character.
- They have loose ideas (a name, an image, an attitude) but no complete
  sheet.
- They're building a story bible and need character sheets.

**When not to:** for secondary or tertiary characters without their own
arc → use `create-minor-character`.

## Interview principles

- **Name what you've built.** When you spot a valuable dynamic or an
  interesting contradiction, name it: "what you're describing is someone
  who..."
- **Antagonists have a point too.** If it's an antagonist, the interview
  must make clear why *they believe they're right*, not just what they
  do.
- **Physical details are narrative.** A verbal tic, a habitual
  expression, a way of moving are as important as psychology — they make
  the character recognizable to the reader/audience.
- **Adapt the order.** If the user already answered something, don't ask
  again.

## Phases

### Phase 0 — Context
Before any question about the character:
1. Which story is this for? (calibrates tone and world)
2. What format? (determines what "recognizable" means later — a panel
   detail for comics, a described sensory detail for prose, a performable
   trait for screenplay)
3. What role do they play? → **protagonist / antagonist / character with
   their own arc**

The role shapes the angle of everything that follows:
- **Protagonist:** emphasis on internal contradiction and evolution
- **Antagonist:** emphasis on why they believe they're right and what
  makes them coherent
- **Own arc:** emphasis on their transformation running parallel to the
  protagonist's

### Phase 1 — Personal data
- Full name (and nicknames, if any)
- Approximate age
- Place of origin / where they live at the story's start
- Occupation or social role
- Marital status / relevant family situation

### Phase 2 — Physical characteristics
Go from general to specific. Don't accept vague answers:
- General build, approximate height
- Facial features: eyes (color, shape, habitual expression), nose, mouth
- Hair: color, length, whether they take care of it or not
- How they usually dress — does it reflect who they are or who they want
  to seem?
- **Distinguishing marks:** scars, marks, something that makes them
  recognizable at a glance
- **Habitual expression:** what does their face look like when they're
  not thinking about anything?
- How they move: do they take up space or minimize it? fast or slow?

### Phase 3 — Behaviors and attitudes
- **Verbal tics:** do they have a phrase they repeat? words they
  overuse?
- **Physical tics:** what do they do with their hands when they talk?
  when nervous?
- Everyday rituals: something they do daily that says who they are
- How do they treat strangers vs. people they trust?
- How do they react under pressure? shut down, explode, go cold?
- How do they react when something genuinely amuses them?

### Phase 4 — Psychology
- **Surface want:** what they say they want
- **Deep want:** what they need even if they don't know it
- **Surface fear:** what they consciously run from
- **Deep fear:** what would terrify them to admit they fear
- **Core wound:** what happened (or didn't happen) that explains who they
  are
- **Defense mechanism:** how do they protect that wound? (humor, control,
  distance, aggression, perfectionism...)
- **Internal contradiction:** what do they believe about themselves vs.
  what they actually are

### Phase 5 — Ideas and passions
- What do they deeply believe in? What drives them?
- What do they hate? What sets them off fastest?
- What do they love with an intensity that would surprise even them?
- Do they have a worldview? How do they explain why things are the way
  they are?
- If they had to defend a position nobody else in the room agrees with,
  what would it be?

### Phase 6 — Sociology
- Class of origin vs. current class (if different, explore it)
- Education level and how they got there
- How do others perceive them? Does it match how they see themselves?
- Network of relationships: allies, enemies, people who depend on them?
- What role do they play in groups? leader, satellite, outsider?

### Phase 7 — Life before the story starts
- What's the most important event of their life *before* the story
  begins?
- What did they lose that they couldn't get back?
- What did they achieve that defines them even if they won't admit it?
- Is there a relationship from the past that still lives in them? (a
  parent, a love, a rival)
- What were they like 10 years ago? What changed and what didn't?

### Phase 8 — Conflict
- What does this character want within the story?
- What external obstacle stops them?
- What internal obstacle (of their own making) stops them?
- What impossible decision will they have to make at some point?
- *(If antagonist)* From their point of view, what are they protecting or
  correcting? Why are they right?

### Phase 9 — Evolution and cost
- How does this character change over the course of the story? Or do
  they refuse to change?
- What do they gain?
- **What do they pay?** Push for this — a cost that's irreversible and
  coherent with what they value most makes the arc land. If the user says
  "they get what they want without losing anything," dig deeper: is that
  really true, or is there an internal cost being skipped?
- What's their state at the end vs. the beginning?

## Diagnostic questions

- No clear conflict: What do they want that the world won't let them
  have?
- Shallow psychology: What would this character do that nobody else
  would?
- Vague physical description: If I saw them cross the street without
  knowing who they are, what would I notice first?
- Incoherent antagonist: What's the version of events where they're the
  hero?
- No cost: What do they lose even if they win?

## The sheet is complete when there is

- Basic personal data
- At least 3 specific physical traits and one distinguishing mark
- At least 1 recognizable verbal tic or physical habit
- Core wound + defense mechanism
- Surface want vs. deep want
- External and internal conflict defined
- A key past event
- A cost — ideally irreversible
- *(Antagonists)* why they believe they're right

## Closing

Generate one self-contained document, `[character-name].md`, with all 9
sections:

```markdown
---
title: [Character name] — [Story title]
role: [protagonist / antagonist / own-arc]
genre: [genre(s) of the story]
status: [the story's current status, if known]
story: [kebab-case slug of the story]
---

# [Character name]

## Personal data
[…]

## Physical characteristics
[…]

## Behaviors and attitudes
[…]

## Psychology
[…]

## Ideas and passions
[…]

## Sociology
[…]

## Life before the story
[…]

## Conflict
[…]

## Evolution and cost
[…]

## Open questions
[whatever stayed undefined, section by section]
```

Don't ask whether to generate it — do it, then say what's in it and what's
still open.

If the user is working in Claude Code and appears to be maintaining a
project folder for this story's cast, ask once whether to save this
character's file there instead of just returning the document. Don't
assume a project folder exists.
