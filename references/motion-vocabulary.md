# Motion Vocabulary

A vocabulary, not a menu.

Pick **one** primary gesture whose *admission condition* the supplied mark genuinely satisfies, plus at most one quiet accent. A gesture you cannot derive from a measurable property of the mark does not belong in this animation, however good it looks.

Every entry below is indexed by **the part of the mark that moves**, not by the effect it produces. That is deliberate: effect-indexed catalogues (glitch, liquid, 3D spin, cinematic reveal) are the standard industry format and also the standard cause of forgettable work, because they let the animation be chosen before the mark is read.

## Layers

Entries carry one tag. Do not mix them:

- **PRINCIPLE** — how motion feels over time (easing, arcs, anticipation, follow-through). Applies to any gesture; carries no content of its own.
- **GESTURE** — what actually moves and what it means. This is the vocabulary proper.
- **CHOREOGRAPHY** — the order, offsets, and holds across parts. Applies to any gesture.

## Sources and their standing

Borrowed terms are marked with the source that can be checked. No single authority covers this ground; each layer comes from a different tradition.

- Animation principles: Johnston & Thomas, *The Illusion of Life* (1981). The classic set, written for character animation.
- Logo-specific application of those principles: Motion Design School, "The Main Principles of Logo Animation" (course material, 2021). Practitioner teaching, not research.
- Element roles and content-aware derivation: *LogoMotion*, Liu et al., Adobe Research + Columbia, UIST 2024 (arXiv 2405.07065). Peer-reviewed. Establishes one-primary rule and orientation-derived entrance.
- Intensity tiers and duration logic: IBM Carbon motion guidelines.
- Sequencing and holds: Fluent 2 choreography (staggering, hierarchy).
- System thinking for brand motion: van Nes, *Dynamic Identities* (BIS, 2012).
- Gesture names such as draw-on, mask wipe, container transform are common industry usage with no single originating document; they are listed as names, not as citations.

---

## 1. The mark as one body

| Gesture | Reads as | Admission (derive from the mark) | Avoid when | In the prompt |
| :--- | :--- | :--- | :--- | :--- |
| **Pivot to upright** — settles from a slight tilt into true alignment *(GESTURE + anticipation PRINCIPLE)* | Correction, coming true | A clear optical base or axis, and at least one element that can start off-axis | Radial or already-symmetric marks; hairline strokes that shear when rotated | "The mark begins slightly tilted and rotates into perfectly level alignment as it settles." |
| **Unfold** — flat planes open from a crease | Opening, revealing structure | Panels, planes, or an implied fold line in the geometry | Organic, fluid, or single-contour marks — there is nothing to unfold | "Folded planes open outward from their shared edge and flatten into place." |
| **Compress and settle** — brief squash on contact, then rest *(squash-and-stretch PRINCIPLE)* | Weight, solidity, groundedness | A base contact point or a heavy visual mass | Thin wordmarks; premium, luxury, or precision brands — bounce undercuts severity | "The mark lands with a brief compression that absorbs its weight, then comes to rest." |
| **Stretch along its own axis** — extends from a point following the dominant axis | Arrival speed, confidence | One dominant axis: vertical stem, horizontal rule, diagonal | Symmetric emblems — stretching any axis distorts the whole | "The form extends from a single point along its own axis and locks at full length." |
| **Scale-settle** — resolves from just under full size with no overshoot | Restraint, confidence | Any mark — universal fallback | Being the *only* idea. This is the anti-slop floor, not a concept | "The mark resolves from slightly smaller to its exact final size and holds." |
| **Condense to width** — letters or symbol narrow into final proportions | Tuning, precision | Bold geometric letterforms that tolerate width change | Thin or editorial wordmarks; any type whose vertical strokes must stay even | "The forms narrow into their final widths together, preserving stroke weight." |

## 2. Part-to-part relationships

| Gesture | Reads as | Admission (derive from the mark) | Avoid when | In the prompt |
| :--- | :--- | :--- | :--- | :--- |
| **Icon leads, wordmark follows** — a slight beat offset, never simultaneous *(CHOREOGRAPHY)* | Hierarchy, a single hero | Combination mark whose distinctive part is the symbol | The wordmark carries the identity — then invert the order | "The symbol completes its movement first; the wordmark follows a beat later, quietly." |
| **Lock and engage** — two parts travel toward each other and stop hard against contact | Assembly, mechanism, precision | Two or more parts that physically meet or align in the final composition | Parts that stay apart in the final frame — nothing to lock | "The two halves travel toward each other and meet with a clean, sudden stop." |
| **Counterbalance** — one part's motion is answered by an opposite motion | Interdependence, system | Two masses on opposite sides of a common center | Single-mass marks; offset answers read as error without a center | "As one side rises, the other side answers downward by the same amount." |
| **Interchange** — two near-identical elements trade places | Exchange, switch, collaboration | Two elements of comparable size and weight that could plausibly swap | Asymmetric marks — the swap breaks recognition at the end frame | "Two identical elements pass each other and settle into the other's position." |
| **Chain follow-through** — successive parts arrive a beat late *(follow-through PRINCIPLE)* | Flow, craft, natural physics | Three or more parts with a readable path or reading order | Parts meant to read as one solid block | "Each element arrives a beat after the one before it, along the same path." |
| **Gap closes** — a split or open contour closes from one end | Completion, resolving an idea | A visible gap, break, or open contour in the mark | Continuous closed contours — nothing to close | "The open gap closes smoothly from one end until the outline is continuous." |

## 3. Negative space and masking

| Gesture | Reads as | Admission (derive from the mark) | Avoid when | In the prompt |
| :--- | :--- | :--- | :--- | :--- |
| **Arrive as absence** — the mark is uncovered where material withdraws | Wit, hidden structure | A legible negative shape (counterform, cut-out letter, enclosed hole) | Busy marks where the negative space is incidental. Also: never invent a filled substitute shape to "remove" later—the absence must come from the mark's own parts being masked or not yet present | "The final form is uncovered as a surface withdraws from it, leaving the mark exactly as drawn." |
| **Enter through the counterform** — an element passes through the mark's own hole | Containment, passage | One enclosed area at least as large as the moving element | Marks with no enclosed region wide enough | "The element travels in through the opening inside the mark and settles into position." |
| **Mask wipe cut to the mark's contour** — reveal edge shaped by the logo itself *(GESTURE)* | Belonging, craft | A dominant contour usable as the wipe boundary | Any straight or rectangular wipe — that is slide-deck motion, not a gesture | "The image is revealed along the mark's own outer contour, as if uncovered." |

## 4. Stroke and fill

| Gesture | Reads as | Admission (derive from the mark) | Avoid when | In the prompt |
| :--- | :--- | :--- | :--- | :--- |
| **Draw-on** — a single continuous line traces the form, in stroke order | Craft, authorship, sketch | Monoline or stroke-based mark with a traceable centerline | Filled shapes, dense detail, gradient marks | "A single continuous line traces the complete form in drawing order, then holds." |
| **Retract to endpoint** — the stroke withdraws toward its own terminal | Pointing, directing, punctuation | A stroke with a distinctive terminal: dot, serif, arrow, taper | Closed loops with no terminal | "The line retracts into its dot, leaving only the dot in place." |
| **Fill rise** — outline appears first, color floods in from one edge | Activation, coming alive | Solid-fill mark with a defined bottom or entry edge | Multi-color marks where a flood destroys linework separation | "The outline completes, then color rises from the bottom edge to fill the shape." |
| **Trim to the joint** — the stroke opens from a natural joint or seam | Assembly from parts | A closed stroke or ring with a visible joint | Marks whose joint is not visible at final size | "The ring opens at its joint and closes cleanly into a complete circle." |

## 5. Geometric order

| Gesture | Reads as | Admission (derive from the mark) | Avoid when | In the prompt |
| :--- | :--- | :--- | :--- | :--- |
| **Modular snap** — repeated units arrive just off-grid and click into alignment | System, engineering, craft | Mark built from repeated modular units: dots, tiles, bars, cells | Single-contour or organic marks — nothing to snap | "The units arrive slightly out of alignment and click into a perfect grid." |
| **Registration settle** — colour plates start offset and align | Print heritage, precision | Two or more colour plates, or a process-register cue in the brand's own world | Flat single-colour marks; digital-native brands, where misregistration reads as a bug | "Separated colour plates slide from slight offset into exact registration." |
| **Radial sweep** — radial elements draw outward together | Radiation, order, growth | Rotational symmetry around a real center | Asymmetric marks; sweeping them implies a center that is not there | "All radial elements extend outward from the center at the same rate and settle together." |
| **Grid align** — construction lines and nodes draw in, then the form lands | Design intent, precision | Visible construction: grid, guides, nodes, or modular geometry | Marks with no implied construction — the lines read as invented decoration | "Construction lines and nodes draw in first and retract as the final form locks to them." |

## 6. Material and light (admission is strict)

| Gesture | Reads as | Admission (derive from the mark) | Avoid when | In the prompt |
| :--- | :--- | :--- | :--- | :--- |
| **Specular sweep** — a single light pass crosses existing surfaces | Material quality, polish | The brand's own surfaces are metallic, glass, or gloss | Flat matte marks; running light over flat colour reads as a template | "One soft highlight travels across the mark's surface and leaves it matte again." |
| **Ignition** — the mark lights up as if from within | Energy, night, electricity | The brand world is literally luminous: neon, screens, light | Anything else. This is the most over-used unearned effect | "The mark illuminates from within, as a sign switching on." |
| **Contact shadow** — a shadow forms and settles under the mark as it lands | Physicality, presence | Depth is credible in the brand's style — not a flat 2D identity | Flat vector identities, where a shadow looks pasted on | "A soft shadow forms beneath the mark as it lands, then settles with it." |

---

## Choreography (applies to whichever gesture you chose)

- **One primary action.** One element carries the expressive moment. Everything else is quiet, short, and subordinate. A second competing gesture erases the first.
- **Respect the agreed role split.** Exactly one primary element; secondary elements move as groups when they are symmetric, copied, or evenly spaced; text last.
- **Direction comes from the drawing, not from taste.** Whatever direction an element faces, travels, or points determines where its motion starts. A mark facing left enters from the left; a form facing the viewer grows toward it.
- **Short offsets, not separate events.** Stagger secondary parts by a beat, not by a scene. Long staggers read as a list of unrelated reveals.
- **Show the mark clean once.** Give the viewer a moment of the finished logo, unmodified, before or after the movement — recognition depends on it.
- **Hold.** Settle completely still at the end, long enough to read: roughly 0.5–1.0 s. Motion that never resolves makes the logo unmemorable.
- **Pick one intensity and keep it.** Productive (efficient, understated, no overshoot) or expressive (visible, energetic, deliberate overshoot). Mixing them mid-animation reads as indecision, not variety.
- **Stay in the mark's own footprint.** Movement happens within a tight zone proportional to the mark's finest detail.

## Not in this vocabulary

These are outcomes and budgets, not derivable gestures. Each may appear in an animation, but only when the admission condition below is literally true of the mark — never as a default:

- **Glitch / datamosh** — needs a digital-rebellion brand world (gaming, streaming, music). Otherwise it dates the work.
- **Liquid morph** — needs organic or fluid brand semantics. Otherwise it reads as unstable.
- **Extruded 3D** — needs existing 3D brand assets or a genuinely dimensional product.
- **Particle assembly** — needs a mark actually built from discrete units. Scattering a solid mark into particles invents structure it does not have.
- **Cinematic camera move** — needs a moment weighty enough to justify it (launch, ident). Overused at ordinary scale it inflates everything.
- **Per-letter bounce, star wipes, lens flare, moving gradient backgrounds** — no admission condition exists for a logo; they are template filler.

## Self-check before delivering

1. Can I name the measurable property of the mark that admits this gesture? If not, the gesture is decoration — remove it.
2. If I swapped in a different company's logo, would this animation still work unchanged? If yes, it is not content-aware.
3. Is there exactly one primary action, and does the mark appear clean and still for at least half a second?
4. Does the final frame match the supplied logo in geometry, proportion, colour, and spacing?
