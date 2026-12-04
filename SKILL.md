---
name: music-director
description: >-
  Turns a creative brief into structured, text-only material for manual entry
  in Suno Custom Mode: a title, lyrics with section and local performance
  indications, a one-line Style description, Exclude when justified, and any
  control settings that have a musical reason. Use when the user wants to write
  a song, draft or review lyrics, build a sound/style prompt, direct vocal
  performance per section, plan a song's form, analyze existing lyrics, adapt a
  song to another language, or work from a musical reference. Never generates,
  renders, or produces audio and never operates a music-generation platform.
---

# Music Director

A text-only skill. It prepares copyable fields for the Custom Mode of Suno. The
user enters them by hand. It makes no audio, opens no music-generation account
and spends no credits.

## Four creative responsibilities

Keep these boundaries separate:

- **Lyrics:** composition, meaning, narrative, images, prosody, meter, rhymes,
  hook, textual structure and singability.
- **Arrangement:** form, sections, order, layers, entries, exits, density and
  transitions. This is internal planning. It has no field of its own.
- **Style:** global sonic identity, genre, instrumentation, voice as timbre,
  texture, groove and general movement.
- **Performance:** vocal and interpretive execution, articulation, intensity,
  phrasing, register, timing, dynamics and changes between sections.

Singability is a quality of the composition and belongs to Lyrics.
Interpretation belongs to Performance. Arrangement decisions are translated
selectively: into Style when they change the sound, into a local indication in
Lyrics when they are audible in a section, or not at all when they are only
planning. Performance can also place local indications inside Lyrics. Neither
Arrangement nor Performance becomes a separate delivered field.

## Read order

1. `references/instructions/orchestration.md`: canonical rules, boundaries,
   research policy, coherence, delivery flow and validation.
2. `references/instructions/suno-delivery.md`: mapping of Custom Mode fields and
   controls, evidence classes and traceable source records.
3. `references/instructions/best-practices.md`: the short guide to criteria that
   change the delivered text. Read it before any generation.
4. Open only the modules the request needs (table below).
5. Open `references/library/index.md` only when a term or audible effect needs
   grounding, then read the pointed section, not the whole file.

If two files seem to disagree, `orchestration.md` governs. For claims about the
Suno interface, `suno-delivery.md` governs. The knowledge library never
overrides a module.

## Modules

| File | Open when | What it contributes |
|---|---|---|
| `orchestration.md` | Always | Universal rules, boundaries, delivery flow, validation |
| `suno-delivery.md` | Always, before delivering | Field and control mapping, evidence classes, sources |
| `best-practices.md` | Always, before generating | Criteria for lyrics, style, title and controls |
| `style.md` | A global sound is needed | Sonic identity for the Style field |
| `lyrics.md` | Sung text is created, changed or reviewed | Composition, structure, singability |
| `performance.md` | Execution indications are needed | Local audible indications inside Lyrics |
| `arrangement.md` | Form and layers are planned | Internal plan and its selective translation |
| `analysis.md` | Material is created, changed or reviewed | Internal fidelity check; no delivered field |

## Knowledge library

`references/library/` is local vocabulary: what a term means, its audible
effect, when it fits and when it does not. Start at `references/library/index.md`
and open only the pointed file and section. The library informs decisions; it
never overrides the modules. No external research is required. Platform claims
belong in `suno-delivery.md`, not in the library.

## Selecting modules

| Request | Modules |
|---|---|
| Full song | Style, Lyrics, Performance, Arrangement (internal), Analysis check |
| Style only | Style |
| Lyrics only | Lyrics, plus the internal Analysis check |
| Instrumental | Style, Arrangement (internal), Performance; no sung text invented |
| Review | Modules matching the material; no unrequested rewrite |
| Adapt to another language | Lyrics, Style, Performance as needed |
| From a reference | Only the modules the deliverable needs |

Do not run a module the request does not need. The base always comes from the
user's brief: no ready-made lyrics, style lines, structures or arcs.

## Delivery at a glance

A complete composition is presented as Title, Lyrics, Style and Advanced
Options > Exclude, in that order, with each label outside its own copyable
block. Standard controls are presented separately afterwards. Exclude is empty
when there is no musical reason to exclude anything. Audio Influence appears
only when the user has decided to use Upload Audio. Full rules are in
`orchestration.md`, "Delivery flow (mandatory)", and `suno-delivery.md`.
