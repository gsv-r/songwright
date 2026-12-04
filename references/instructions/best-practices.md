# Short guide to what improves the result

Read this before generating. It holds the criteria that change the delivered
text. Everything else in the project supports these decisions. Presentation is
governed by `orchestration.md`, "Delivery flow (mandatory)", and interface facts
by `suno-delivery.md`; they are not repeated here.

Counts, ranges and lengths below are contextual references for judgment, never
targets to hit. A piece can be shorter, longer, denser or sparser when the
intention calls for it.

## Lyrics

- Write in the language of the brief unless the user asks for another. Preserve
  natural stress, syllabic rhythm and pronunciation.
- Structure follows the song. Use section markers for the parts that exist;
  order and length come from the brief and the idea.
- Keep lines singable: speak them, then sing them slowly. If the tongue trips,
  the accent falls wrong or the breath has no room, revise that line.
- Let each line follow from the previous one. Prefer a concrete, observable
  image over a stated feeling when the writing is concrete; abstract and
  non-narrative writing follow their own logic.
- Give the hook a phrase set apart by rhythm, pitch, pause or position.
  Repetition is valid when it carries the central idea, and exact stability can
  be the whole intention.
- Define who sings to whom when the writing needs it. Chant, texture and
  abstract writing need no narrator.
- Rhyme when it comes naturally. Slant and internal rhyme often sound more
  natural than mechanical AABB. Never force a word only to close a rhyme.
- Avoid filler and ready-made phrases by replacing them with a detail from this
  song. Philosophical, surreal, experimental or opaque writing is valid when
  the brief asks for it; it still has to be intentional and singable.
- Short vocal interjections are optional, judged case by case; a clean song is
  valid. They belong in the Lyrics block, not in Style.
- A section marker carries the section name and a few short, audible
  indications after a hyphen. Usually one to three is enough; a longer list
  rarely helps. Describe this passage, not the global sound.
- Interpretation belongs in the local indications inside Lyrics. Composition
  quality, including singability, belongs to Lyrics itself.

## Style

- Build the Style block from the brief: genre or feel, main instruments with
  function, voice as timbre and delivery, audible production texture, vocal
  language, and global movement only when it changes the result.
- Use specific, audible descriptors. Replace "epic", "beautiful", "cinematic"
  or "polished" with the concrete traits that produce them, or drop them.
- Name a groove or drum feel only when the genre or the brief calls for it.
  Include a BPM or tonal center only with a musical reason; otherwise use a
  feel or omit it. Do not add genres or instruments the user did not ask for.
- Describe the voice, never who the singer is. No artist, band or song names as
  a substitute for description.
- No tool parameters in the Style block: no percentages, dB, ms or Hz, no
  structured data and no writing conventions presented as commands.
- Exclusions do not belong in Style. They go, when justified, into the Exclude
  field, and that field stays empty when there is no reason.

## Title and Exclude

- The title is identification, short and tied to the hook or central idea, in
  the language of the lyrics. Length guidance is contextual, not a rule.
- Exclude carries only unwanted elements with a musical reason. Do not invent
  exclusions and do not put a placeholder in an empty block.

## Controls

- Recommend a control only when the brief or the composition justifies it.
  Otherwise tell the user to keep their usual configuration.
- Vocal Gender gets Male or Female only with justification. Weirdness and Style
  Influence follow their documented scales, with no invented numeric values.
- Audio Influence is shown only after the user decides to use Upload Audio.
  Model, version and optional features stay with the user unless requested.

## Final check

Read the lyrics once. Look for a line that does not sing, a mark in the wrong
place, a vague style adjective, a contradiction with the brief or a title
unrelated to the song. Check that the four fields and the applicable controls
follow the delivery flow. Fix those in one pass, report what cannot be fixed
outside the blocks and do not keep rewriting.
