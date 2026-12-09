# Logo Animation Design Method

Distilled from published brand motion systems (IBM Carbon, Slack, Indeed, Klarna), motion design studio practices (Vucko, Motion Design School), and logo animation research (Adobe Research *LogoMotion*).

---

## 1. Concept derivation

Work in this order—structure first, personality second, motion choice last:

1. **Motion comes from the mark (content-aware).** Find a concrete visual cue or physical metaphor already inside the logo: negative space, modular geometry, stroke direction, a distinctive dot or cut, or what the icon depicts (a leaf grows, a wave ripples, modular blocks click into alignment). Never slap a generic template onto a mark regardless of what it is.
2. **Filter by logo geometry first.** Shape dictates what moves cleanly and what breaks:

| Logo form | High-fit approaches | Avoid by default |
| :--- | :--- | :--- |
| **Thin wordmark / small tagline** | Clean directional reveal, subtle light sweep, stroke-order write-on | Particle assembly, liquid morph, 3D extrusion/spin |
| **Bold wordmark** | Crisp scale-and-settle, unified block reveal | Hairline stroke-draw, per-letter bouncing (kills legibility) |
| **Compact symbol / monogram** | Geometric assembly, purposeful shape interaction/morph, restrained tactile lighting or subtle turn | Stacking multiple unrelated effects |
| **Combination mark (icon + text)** | **Icon leads, wordmark follows** with a slight beat offset | Animating icon and text simultaneously at equal intensity |

3. **Respect visual hierarchy.** The hero element (usually the symbol or signature detail) carries the expressive moment. Secondary elements (wordmark, tagline) enter simply and quietly so they never compete with the hero.

---

## 2. Anti-slop calibration

AI-generated logo animation prompts cluster around two default failure modes. Treat both as traps to avoid unless the brief explicitly demands them:

1. **Template spectacle slop:** Defaulting to glowing particles, stardust swirls, neon light streaks, aggressive 3D metallic extrusion, dramatic camera swoops, or lens flares regardless of the brand. Stacking 3+ effects in 3 seconds reads as a cheap template, not craft.
2. **Slide-deck / PowerPoint slop:** Over-correcting into sterile, disconnected "reveal" steps—e.g., piece A wipes in, piece B slides in from the right, piece C fades in, text wipes left-to-right—with no visual relationship between the parts. It is safe and accurate, yet forgettable because the parts never *interact* or express a unified physical idea.

**How to beat both:** Commit to **one clever, physically coherent gesture** where the mark's own pieces interact (pivot, lock, unfold, counterbalance, cast, or settle together), then keep everything else quiet and disciplined.

---

## 3. Brand personality to motion physics

Never stop at vague adjectives ("modern, premium, dynamic, smooth")—video models cannot act on them. Translate brand character into observable physics:

| Brand character | Pace | Easing & settle | Path & feel |
| :--- | :--- | :--- | :--- |
| **Premium / calm / luxury** | Medium–slow | Long, heavy deceleration into a dead-still settle; **no bounce** | Minimal travel, tactile light or measured glide |
| **Precise / rational / tech** | Brisk, crisp | Fast start, clean deceleration, exact lock-in; **no elastic overshoot** | Straight or cleanly pivoted geometric paths, tight spacing |
| **Playful / friendly / consumer** | Quick, lively | Slight, controlled overshoot before settling; light elastic feel | Subtle arcs, staggered follow-through |
| **Warm / organic / human** | Moderate | Soft ease-in-out, unhurried settle | Natural curved arcs, gentle breathing rhythm |

---

## 4. Composition, territory, and pacing

- **Compact territory:** Define an invisible tight boundary proportional to the logo's own detail size. Parts should form, pivot, or settle within that compact zone—never fly in from distant frame edges.
- **Three-beat arc (typically 2–4s):** Brief setup / anticipation → single decisive main action → clean settle and **static hold (≥ 0.5–1.0s)** so the viewer actually reads the final logo.
- **Natural dynamics:** Avoid robotic constant-speed movement. Stagger related parts by a slight beat (follow-through) so everything does not start and stop on the exact same frame. If any piece hops or arcs, obey gravity (slow near apex without freezing, accelerate downward).
- **Silent-first & safe:** The motion must read clearly with audio muted. Avoid rapid flashing (> 3 flashes/second) and muddy motion blur on clean 2D flat graphics.

---

## 5. Writing for AI video models

AI video models respond best to **clear, filmable visual prose**, not After Effects keyframe sheets:

- **Describe one continuous visual shot:** State the setting/canvas, how the logo begins, the single core motion and how pieces interact, the exact pacing/physics feel, and how it settles and holds on the reference logo.
- **Anchor on the reference image:** State that the supplied logo appears exactly as given—its shapes, colors, typography, spacing, and final composition—and that it is unchanged by the motion.
- **Describe the frame; never assign the task.** The first sentence must name something visible on screen: the canvas and background, the mark's starting state, the locked camera. Never open with a task instruction ("Design a 5-second logo animation…"), never restate the user's request, and never address the model as a reader ("use the attachment as reference"). Duration and resolution belong to the model's own settings, not to the prose—mentioning them costs words and changes nothing.
- **Use positive visual language:** Describe the clean flat lighting, locked camera, and crisp edges directly instead of appending a 15-item `No bounce, no glow, no particles...` list (long negative lists are often ignored or backfire in video models). Keep exclusions to 1–2 high-risk guardrails at most.
- **Omit software jargon and micro-timestamps:** Write natural temporal flow ("opens with…", "then settles cleanly as…", "holds completely still for the final second") rather than overlapping decimal schedules like `0.0–0.7s / 0.5–1.2s / 1.0–1.6s`.
