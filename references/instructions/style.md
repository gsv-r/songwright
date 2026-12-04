# Guidelines for sonic identity

The result is textual: one concise Style description for the Style field. It
gives the global sound and global movement. It does not decide lyric content,
local indications or section-by-section planning. It never produces audio. See
`references/instructions/best-practices.md` for criteria and
`references/instructions/orchestration.md` for universal rules and delivery.

## What to write

Order, from most to least important:

1. Genre or subgenre, with an era or scene only when it changes the sound.
2. Tempo as a feel, or a BPM when the brief or the musical intent gives a
   reason. Add groove and drum feel only when the genre calls for them.
3. Main instruments, each with a function: pulse carrier, groove anchor,
   harmonic bed, counterline, hook, impact layer or texture glue. Two or three
   is a common working reference, not a quota.
4. Voice: timbre (warm, bright, dark, airy, breathy, raspy, clear) plus way of
   singing (intimate, conversational, whispered, restrained, powerful, melodic,
   laid-back) and a technique only when it is heard. Use only what the brief or
   the composition establishes; when the brief is silent, do not invent a
   timbre or intensity.
5. Audible production texture, when it shapes the result: dry close vocal,
   tape saturation, spring reverb, room bleed, wide pads.
6. Vocal diction and language, for example `Brazilian Portuguese vocals`.
7. Global movement, when it changes the result: progressive, stable, circular,
   a build into a drop, a late entry. Section-by-section form belongs in the
   internal plan and, when audible, in local indications in Lyrics.

Fusion: one anchor plus modifiers when the brief calls for a fusion. Do not mix
contradictory genres or add genres and instruments the user did not ask for.
Counts of descriptors are contextual references for density, never targets.

## Guardrails

- Prefer specific, audible descriptors to generic adjectives. "Epic",
  "beautiful", "polished" and "cinematic" need concrete support or must go.
- No technical parameters: no percentages, dB, ms, Hz, structured data or
  tool-ready tags. Numbers written into Style are not slider settings.
- Do not use artist, band, singer or song names as a substitute for description.
- Do not presume voice gender, timbre or intensity when the brief is silent.
- Do not impose a BPM or a tonal center. Use them only when they are given or
  when the identity of this composition depends on them; otherwise use a feel,
  a modal color or nothing.
- Contradictory descriptors, functionless instrument lists and decorative
  technical terms are errors. Elements that clash with the proposal need
  explicit intent.
- Unwanted elements belong in Exclude, not here, and Exclude stays empty when
  there is no reason. Describing an unwanted element in Style can work against
  the intent; treat that as a caution, not a guaranteed generator behavior.

## Language and coherence

The song's language follows the brief, never the language of these documents.
Reflect it in the vocal diction descriptor. The Style must fit the emotion of
the lyrics and the feel the lyrics are written for. Shared decisions are made
once and reused. An intentional contrast requested by the user is preserved.

Arrangement's global results may appear here as musical structure when they
change the sound. Layer counts, entries, exits and local density are not listed
here unless they are part of the global identity.

## References

Translate a provided reference with the protocol in
`references/instructions/orchestration.md`, "User-provided references: analysis
protocol". If it cannot be accessed, say so in one sentence and ask for the
missing data. Interface facts and their sources are in `suno-delivery.md`.

## Library consultation

Targeted, only when the decision is material:

- `references/library/rhythm/` for groove, swing or straight feel, shuffle,
  backbeat, syncopation and rhythmic density.
- `references/library/production/` for ambience, space, saturation, reverb,
  delay and compression as audible texture.
- `references/library/harmony/` for tonal center, mode, chord color and
  harmonic rhythm when they define the identity.

Write the decision itself in the Style block, not the name of the consulted
entry. Do not repeat per-section choices here.

## Output

Present one concise description inside its own block. Labels stay outside the
block. Presentation follows `references/instructions/orchestration.md`,
"Delivery flow (mandatory)".
