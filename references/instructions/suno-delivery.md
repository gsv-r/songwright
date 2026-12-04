# Suno Custom Mode delivery: mapping and evidence

This file concentrates the mapping between Music Director material and the
fields and controls of Suno Custom Mode. It also records the evidence classes
and the traceable sources used for interface claims. It is reference
documentation, not a generation step and not an instruction to operate Suno.
Universal rules are in `references/instructions/orchestration.md`.

## Field mapping

| Custom Mode element | Content prepared by Music Director | Notes |
|---|---|---|
| Title | Definitive title only | From the brief or the central idea/hook. No commentary in the block. |
| Lyrics | Structured lyrics with section markers and local Performance indications | Arrangement's sung structure is translated here. Instrumental pieces carry section structure and instrumental execution indications, never invented sung text. |
| Style | Concise global sonic identity | Style module owns it. Selective arrangement translation enters only when it changes the sound. No exclusions, parameters or artist names. |
| Advanced Options > Exclude | Only elements with a musical reason to be absent | Keep the block empty when there is no reason. Do not invent content. |

Labels are written outside the blocks. Each block contains only the text for
its field. The only presentation order for a complete composition is Title,
Lyrics, Style, Advanced Options > Exclude.

## Standard controls

| Control | Rule for Music Director |
|---|---|
| Instrumental | On or off according to the composition. |
| Vocal Gender | Male or Female only with a justification; otherwise no indication. |
| Weirdness | Documented scale Safe to Chaos; 50% is a documented normal reference, not an obligation. |
| Style Influence | Documented scale Loose to Strong; no invented numeric value. |

## Conditional control

| Control | Rule for Music Director |
|---|---|
| Audio Influence | Present only when the user has decided to use Upload Audio; otherwise omit it. Never recommend Upload Audio automatically. |

Model, version, Variety, Max Mode and other optional features stay under the
user's decision unless the request asks for a specific choice.

When no control has a justification, tell the user to keep their usual
configuration. A number typed into Style is not a slider setting.

## Evidence classes

Every claim about the interface belongs to one class:

1. **Officially documented:** stated in Suno's own help center or suno.com
   documentation. Use as description of the interface, not as a promise about
   the generated result.
2. **Reported or observed by third parties:** described in independent guides,
   tests or user reports. Useful as context, never as an official guarantee.
3. **Hypothesis, not confirmed:** plausible but unverified. Label it as such or
   leave it out. Do not present it as documented behavior.

Writing conventions such as bracketed section markers, local indications or a
convenient number of descriptors are working habits, not documented guarantees
that the generator will obey them. Conflicting instructions stay conflicting at
any slider value. The user's live interface prevails if it differs from these
records.

## Source records

Consultation date for every source below: **2026-12-04**. Where the page does
not state a publication or update date, that is recorded as "not stated"; a
date seen only in a search listing is identified as such.

| Claim | Class | Source title | URL | Publication / update | Consulted |
|---|---|---|---|---|---|
| Custom Mode gives separate fields for the user's own lyrics, Styles and a Title; Instrumental is a toggle | Official | Can I use my own lyrics? | https://help.suno.com/en/articles/2415873 | Not stated on page; search listing on 2026-12-04: "Edited 11 months ago" | 2026-12-04 |
| Mobile Custom Mode flow: toggle Custom, enter lyrics or toggle Instrumental, enter Styles and Advanced options, add Title | Official | iOS Create: Custom Mode; Android Create: Custom Mode | https://help.suno.com/en/articles/3197377 ; https://help.suno.com/en/articles/3726721 | Not stated on iOS page; Android search listing on 2026-12-04: "Edited 11 months ago" | 2026-12-04 |
| Advanced Options opens with Exclude, where unwanted elements are entered | Official | How do I exclude elements of a song? | https://help.suno.com/en/articles/3161921 | Not stated on page; search listing on 2026-12-04: "Edited 11 months ago" | 2026-12-04 |
| Vocal Gender is selected as Male or Female under Advanced Options; voice style is further described in the Style field | Official | Can I choose the gender of the singer in my song? | https://help.suno.com/en/articles/10153473 | Not stated on page; search listing on 2026-12-04: "Edited 2 months ago" | 2026-12-04 |
| Weirdness runs Safe to Chaos and 50% is described as the "normal" expected result; Style Influence runs Loose to Strong; Audio Influence appears with an Audio Upload | Official | How to Use: Creative Sliders | https://help.suno.com/en/articles/6141377 | Not stated on page; search listing on 2026-12-04: "Edited last year" | 2026-12-04 |
| Custom Mode takes own lyrics, a detailed Style of Music and a title; Instrumental generation and Audio Uploads are supported; Creative Sliders are Weirdness, Style Influence and, with an upload, Audio Influence | Official | Suno: Make a Full Song From a Simple Idea (llms.txt) | https://suno.com/llms.txt | Last updated: May 29, 2026, stated in the document | 2026-12-04 |
| Reuse Prompt reopens Lyrics, Style of Music and Title for a new version | Official | Can I change the voice or lyrics in my song? | https://help.suno.com/en/articles/2417409 | Not stated on page | 2026-12-04 |
| Section names such as Verse, Chorus, Bridge, Pre-Chorus, Intro and Outro are recognized musical terms in Suno's glossary; bracket syntax and generator behavior are not specified there | Official | Music Glossary for Suno | https://help.suno.com/en/articles/9010177 | Not stated on page | 2026-12-04 |
| Variety adjusts and updates style prompts; 0 retains control of style tags. Max Mode is an optional paid setting for longer or closer-to-source generations; model choice is separate | Official | v6 FAQ | https://help.suno.com/en/articles/13924481 | Not stated on page | 2026-12-04 |
| Bracket section tags such as [Verse] and [Chorus] are a common writing convention; the same article describes them as hints rather than commands and says Suno publishes no tag specification | Third party | Suno AI Custom Mode: Style of Music, Lyrics and Every V6 Setting | https://undetectr.com/blog/suno-ai-custom-mode-guide | Updated 25 September 2026; V6 note dated 11 September 2026 | 2026-12-04 |
| There is no established universal slider preset; comparisons should change one variable at a time and Audio Influence is tied to an upload | Third party | Suno creative sliders: Weirdness, Style Influence and Audio Influence | https://www.musicprompt.ai/guides/suno-creative-sliders | Published 19 September 2026; updated 15 November 2026 | 2026-12-04 |
| "A fixed numeric slider value guarantees the requested style" | Hypothesis, not confirmed | None; no source supports this as an interface fact | Not applicable | Not applicable | 2026-12-04 |

## Use during a composition

- Do not operate Suno. Prepare text only; the user fills the fields manually.
- Do not report a third-party observation as an official statement, or a
  convention as a guarantee of output.
- If the user supplies their own interface details, follow them and note that
  the stored record may be out of date.
- If a setting has no reason in the brief or the composition, advise the user to
  keep their usual configuration instead of inventing one.
