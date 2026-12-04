# Music Director

Music Director turns a brief into musical direction written as text. It
prepares material for manual entry into the Custom Mode of Suno. It makes no
audio, operates no music-generation platform and spends no credits.

## What it helps with

- Developing a vocal or instrumental piece from a brief.
- Writing a title and a Style description, or reviewing one you already have.
- Writing or reviewing lyrics: prosody, imagery, singability, hook, structure.
- Planning section order, layers and transitions. This stays internal and is
  translated selectively into Style or local indications in Lyrics.
- Writing audible performance indications into the lyric sections.
- Analyzing a finished piece or adapting lyrics into another language.
- Translating a musical reference into generic descriptors, without copying it.

## Four responsibilities

| Responsibility | Owns |
|---|---|
| Lyrics | Composition, meaning, narrative, images, prosody, meter, rhymes, hook, text structure, singability |
| Arrangement | Form, sections, order, layers, entries, exits, density, transitions; internal plan only |
| Style | Global sound: genre, instrumentation, voice as timbre, texture, groove, general movement |
| Performance | Execution: articulation, intensity, phrasing, register, timing, dynamics, section variations |

Singability is part of composition, so it belongs to Lyrics. Interpretation
belongs to Performance. Arrangement produces no field of its own: its decisions
are translated into Style, into a local indication in Lyrics, or left out when
they are only planning. Performance indications are placed locally inside
Lyrics.

## Delivery format

For a complete composition the answer has four copyable fields, in this fixed
order: **Title**, **Lyrics**, **Style**, **Advanced Options > Exclude**. The
label sits outside its block; the block contains only the text for that Suno
field. Exclude stays empty when nothing should be excluded. No field is filled
just to fill it.

Standard controls are then presented separately: Instrumental, Vocal Gender,
Weirdness, Style Influence and, only when the user has chosen Upload Audio,
Audio Influence. Model, version and other optional features remain the user's
choice unless they asked for a specific recommendation. When no setting has a
musical justification, keep your usual configuration.

Partial requests present only the pertinent elements. See
`references/instructions/orchestration.md`, "Delivery flow (mandatory)", and
`references/instructions/suno-delivery.md` for the full mapping and evidence
rules.

## How it works

The brief supplies the material. The agent decides what the piece needs, writes
the fields and follows the delivery flow. `best-practices.md` holds the criteria
that matter; `orchestration.md` holds the universal rules. Each module owns one
responsibility. The local library supplies vocabulary when a term needs
grounding. External research is optional and is never required for the skill to
work.

## Getting started

Put this folder where your agent looks for skills and give it a brief. Say what
the music should communicate, how it should sound, what must survive, what to
avoid and how finished the result should be. Keep the folder intact. The
documentation is in English. The language of the song follows the brief.

## Repository structure

```text
music-director/
├── AGENTS.md
├── README.md
├── SKILL.md
└── references/
    ├── instructions/
    │   ├── analysis.md
    │   ├── arrangement.md
    │   ├── best-practices.md
    │   ├── lyrics.md
    │   ├── orchestration.md
    │   ├── performance.md
    │   ├── style.md
    │   └── suno-delivery.md
    └── library/
        ├── README.md
        ├── index.md
        ├── arrangement/
        ├── harmony/
        ├── lyrics/
        ├── performance/
        ├── production/
        └── rhythm/
```

`AGENTS.md` is a short pointer for tools that load that file automatically. It
holds no separate rules.
