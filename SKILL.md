---
name: logo-animation-design
description: Design a bespoke logo animation concept and write a copy-ready prompt for an AI video generation model. Use when animating a brand logo, planning a logo reveal or sting, or turning a static logo and brief into a video-model prompt.
license: MIT
---

# Logo Animation Design

Design a distinctive, brand-faithful logo animation concept and translate it into a self-contained prompt for an AI video generation model.

## Invocation behavior

When explicitly invoked (for example, `/logo-animation-design` in Hermes or `$logo-animation-design` in Codex), run the full workflow and return the final design in the format below. Follow any narrower user instruction if provided; otherwise proceed from the supplied logo image and brief.

## Workflow

Read [`references/design-method.md`](references/design-method.md) before designing. Follow these steps:

1. **Inspect the mark and brief.** Read the actual logo geometry, parts, proportions, colors, and typography (never guess details not visible). Identify brand character, usage, and duration if given. Ask clarifying questions only when missing facts would materially change the concept; bundle them in one turn.
2. **Derive and select one core gesture.** Follow `references/design-method.md` ("Concept derivation" and "Anti-slop calibration"). Explore 2–3 genuinely different motion ideas rooted in the logo's own visual structure or physical metaphor—not surface effects. Then name the chosen gesture from [`references/motion-vocabulary.md`](references/motion-vocabulary.md), which is indexed by what moves rather than by effect: every entry states the measurable property of the mark that admits it, and when not to use it. It is a vocabulary, not a menu—take **one** primary gesture plus at most one quiet accent. Discard any candidate that no entry admits, or whose admitting property you cannot point to on this mark: that candidate is decoration. Reject both flashy template clichés and flat slide-deck reveals. Then deliver the strongest fit in `## Output format`, and keep the rest out of the answer unless the user asks to compare directions.
3. **Translate personality into motion physics and pacing.** Apply `references/design-method.md` ("Brand personality to motion physics" and "Composition, territory, and pacing") to define speed, easing feel, element hierarchy, spatial bounds, and final hold. Take order, offsets, and the clean final hold from the choreography rules in `references/motion-vocabulary.md`, and pick one intensity tier (productive or expressive) for the whole animation.
4. **Write the video-model prompt.** Follow `references/design-method.md` ("Writing for AI video models") to turn the chosen gesture into a single, natural, filmable prompt.
5. **Audit against hard constraints and deliver.** Check the draft against `## Hard constraints` below, then output the single design in `## Output format`.

## Hard constraints

- **No fan art or added props.** Animate only elements present in the supplied logo. Do not invent new icons, characters, hands, objects, or literal business illustrations. Any subtle transitional accent (if truly needed) must match the logo's exact palette and stroke/detail scale.
- **Exact final frame fidelity.** The animation must resolve cleanly onto the supplied static logo with identical geometry, proportions, typography, spacing, and brand colors—then hold completely still for at least 0.5–1.0 seconds.
- **Derivable, not decorative.** Every moving part must trace back to a measurable property of the supplied mark—orientation, axis, symmetry, negative space, part count, stroke terminal, grid (`references/motion-vocabulary.md`). If the same motion would work unchanged on an unrelated logo, it is not content-aware; replace it.
- **One idea, one focal point.** Never stack unrelated effects (glow + particles + 3D spin + lens flare). Keep secondary elements (wordmark, tagline) quiet while the hero element moves; animate symbol first, wordmark second on combination marks.
- **Compact territory.** Keep all movement within a tight, intentional boundary around the logo's footprint; do not scatter small pieces from screen corners.
- **No AE timelines or negative-prompt walls.** Describe continuous, observable motion in plain visual language. Do not write fragmented millisecond/decimal timestamp blocks (e.g., `0.0–0.7s`, `0.5–1.2s`), editing-software jargon (`trim paths`, `mask keyframe`), or long comma-separated `No X, Y, Z...` prohibition lists. State what *does* happen positively; keep necessary exclusions brief and specific.
- **No invented facts or out-of-scope steps.** Do not fabricate brand history or unstated constraints. Do not write code, rendering instructions, or software tutorials.

## Output format

Return the single strongest design—no preamble, no closing summary, no extra sections:

```text
**Gesture:** <gesture name exactly as listed in references/motion-vocabulary.md>
**Why this motion:** <one sentence naming something visible in the supplied logo that admits this gesture>
**Video prompt:**
<one continuous paragraph>
```

Rules:

- **Gesture** — a name from the vocabulary list, never a style label (minimal, liquid, 3D, cinematic, glitch).
- **Why this motion** — the test, not decoration, in the reader's language: no jargon, no terms like "admission" or "gesture family". Name something actually visible in the supplied logo—orientation, axis, symmetry, negative space, part count, stroke terminal, grid—in words a client would understand. If you cannot, this gesture is not admitted; choose another before writing the prompt.
- **Video prompt** — the motion itself, in the viewer's terms, as one paragraph so it can be copied as a whole. No design rationale inside it. It must open on something visible on screen (canvas, background, the mark's starting state), never on a task instruction such as "design a 5-second logo animation", and it must not restate the user's brief.

**Only when the user asks to compare directions**, return up to three candidates instead: same three parts each, headed `**Option N — <gesture name>**`, followed by `**Recommended:** Option <n> — <the property the winner exploits that the others do not>`. Then each candidate must be a genuinely different gesture, and any candidate that cannot state its admitting property is dropped rather than kept to fill a slot.

Write in the user's language by default; write the video prompt in English when the user asks for an English prompt or when targeting English-first video models.
