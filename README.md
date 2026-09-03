# writers-toolkit

Progressive-interview [Agent Skills](https://agentskills.io/specification)
for developing narrative fiction — any format: comics, graphic novels,
prose novels, screenplays, short stories, illustrated series.

Each skill runs a structured interview (one question at a time, never
accepting vague answers) and hands back a single, self-contained markdown
document you can keep, edit, or feed into the next skill.

Works with any agent that implements the format: OpenCode, Claude Code,
Cursor, Codex, Copilot, and others.

## Skills

| Skill | What it does |
|---|---|
| `new-story` | Takes a vague premise to a concrete story: format, tone, protagonist, conflict, arc, theme, structure. |
| `worldbuilding` | Builds a story's world: a universal core (premise, rules, sensory identity, pressure on the story) plus optional lenses for whatever the world leans on. |
| `plan-story` | Turns a conceived story into its development documents: logline, pitch, synopsis, and a structure-driven outline. |
| `create-character` | Deep 9-section sheet for protagonists, antagonists, and characters with their own arc. |
| `create-minor-character` | Quick sheet for supporting/background characters. |

## Install

```
npx skills add RubenOAlvarado/writers-toolkit
```

Then talk naturally — e.g. "I have an idea for a story" triggers
`new-story`, "I want to build the world of X" triggers `worldbuilding`.

Each folder under `skills/` is also a standalone skill: zip any one of
them and upload it in a client that accepts a single skill file.

### Claude Code plugin

```
/plugin marketplace add RubenOAlvarado/writers-toolkit
/plugin install writers-toolkit@writers-toolkit
```

Skills can also be invoked explicitly as `/writers-toolkit:new-story`.

## Language

Skill files are written in English, but every skill conducts its interview
in whatever language you write in.

## License

MIT — see [LICENSE](LICENSE).
