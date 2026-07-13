---
name: write-synopsis
description: >-
  Use when the user wants to write or structure a synopsis, pitch,
  logline, or outline for a story: they say "I want to write the synopsis
  for X," "I need the outline for X," "I want a pitch for X," or they
  have the story bible ready and need to distill it into different levels
  before writing the manuscript.
---

# Write Synopsis and Outline

## Overview

Generates development documents at four levels: logline, pitch, full
synopsis, and a beat-by-beat outline sized to the format.

Conduct the interview in the same language the user writes in.

**Extract before asking:** if a story bible or other story documents
exist, read them first. Only ask what isn't already documented.
**Everything in the outline must be concrete and perceivable** — visible
actions and sensory detail, not unstaged internal states.
**The outline thinks in the story's real narrative unit** — see Phase 0.

## When to use it

- The user wants a logline, pitch, synopsis, or outline for a story.
- They have the story bible ready and want it distilled before writing
  the full manuscript.
- They need to pitch the story to a collaborator, editor, or artist.
- They want to plan the structure before writing the complete
  script/manuscript.

**When not to:** if the story has no bible or basic elements defined yet
→ use `new-story` first.

## The four levels

| Level | Length | Audience | Spoilers |
|---|---|---|---|
| **Logline** | 1-2 sentences | Quick pitch, first contact | No |
| **Pitch** | 1 paragraph | Editor, artist, submission | Partial |
| **Synopsis** | 1-2 pages | Bible, close collaborators | Yes |
| **Outline** | 1 entry per narrative unit | For writing the manuscript | Yes |

## Phase 0 — Context

Before generating anything:
1. Which story? → read the bible if one exists
2. Which level is needed? (logline / pitch / synopsis / outline / all)
3. Who is it for? (myself / an artist / an editor)
4. What format? — this decides the outline's narrative unit:

| Format | Outline unit |
|---|---|
| Comic, graphic novel | Page |
| Prose novel | Chapter (or scene, for a finer-grained outline) |
| Screenplay | Scene |
| Series (comic issues or prose volumes) | Episode/issue, then pages/scenes within it |

If an outline is requested, also confirm total length (pages, chapters,
scenes, or episodes, per the table above).

## Logline

**Base formula:** [Protagonist with a defining trait] [wants X] but
[central obstacle], and will have to [impossible action or decision]
before [irreversible consequence].

**Criteria:**
- One sentence, two at most
- Don't name secondary characters
- The irony or hook must be present
- Don't reveal the ending

**If it doesn't land on the first try:** ask what central question the
story is asking. The answer is usually the logline.

## Pitch

**Structure:**
1. The protagonist and their ordinary world (one sentence)
2. The inciting incident that breaks that world (one sentence)
3. What's at stake and why it matters (one sentence)
4. The tone and why this story, now (one sentence)

**Criteria:**
- Don't reveal the ending — leave an open question
- Consistent tone: don't sell the story as something it isn't
- Comparisons ("it's X meets Y") only if precise and useful

## Synopsis

**Structure:**
1. Protagonist and ordinary world
2. The inciting incident
3. Second act: escalating conflict, decisions, and consequences
4. The crisis: the moment everything seems lost
5. The climax: the impossible decision
6. The resolution and its cost

**Criteria:**
- Full spoilers — this document is for internal work
- The cost must be named explicitly
- Every action the protagonist takes has a visible consequence
- Avoid unstaged internal states: "feels bad" → doing what, exactly?
- One paragraph per beat, not per chapter

## Outline

*(The document the manuscript gets written from.)*

**Per narrative unit (page / chapter / scene, per Phase 0):**

```
### [Unit type] [N] — [Title or central beat]
[2-4 sentences. What we see, not what characters feel internally. The
narrative beat this unit covers. How it ends.]
[Comics only: Estimated panels: [N]]
```

**For a series — per episode/issue first:**

```
### Episode/Issue [N] — [Title or theme]
Main beat: [what advances in the overall arc]
Opening: [what image or situation it opens on]
Closing: [cliffhanger or promise for the next installment]
Estimated length: [pages/scenes/chapters]
Synopsis: [3-5 sentences]
```

**Outline criteria:**
- Each unit does ONE central narrative thing
- If a unit only "connects" without advancing anything, merge it with the
  one before or after
- Concreteness check: if the description can't be translated into a few
  static images or a filmable/writable beat, rewrite it
- Cliffhangers go at the close of an episode/issue, not mid-unit

**Scope by format:**
- Short story / short comic (up to ~24 pages or ~10 scenes): full
  unit-by-unit outline
- Graphic novel / novel: outline in blocks of 10-15 units + breakdown of
  key units (opening, climax, closing)
- Series: outline by episode/issue first, then internal breakdown of the
  current one

## Diagnostic questions

- Logline with no hook: what makes this story different from others with
  the same premise?
- Pitch that doesn't sell: why this protagonist and not another?
- Synopsis with no cost: what does the protagonist lose even if they win?
- Filler unit in the outline: what would happen if we cut it? If the
  answer is "nothing," cut or merge it.
- Not concrete enough: could someone else (an artist, a director, a
  reader) act on this without asking me anything else?

## Closing

Generate one self-contained document, `synopsis-and-outline.md` (or just
the level(s) requested, in the same document):

```markdown
---
title: Synopsis and outline — [Story title]
format: [format from Phase 0]
genre: [genre(s) of the story]
status: [the story's current status, if known]
story: [kebab-case slug of the story]
---

# [Story title]

## Logline
[…]

## Pitch
[…]

## Synopsis
[…]

## Outline
[…]
```

If only one level was generated, only include that section. Don't ask
whether to save it — do it, then say what was generated.

If the user is working in Claude Code and appears to be maintaining a
project folder for this story with an existing synopsis/outline document,
ask once whether to update that file in place instead of returning a new
one. Don't assume a project folder exists.
