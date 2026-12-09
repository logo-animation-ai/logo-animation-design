# Logo Animation Design

Logo animation is normally commissioned work: a motion designer, a timeline, and hours of labour per mark. This skill reduces that cost. It takes a static logo and a one-line brief and produces a bespoke animation concept together with a copy-ready prompt for an AI video model (Veo, Kling, Runway, Seedance, Wan, Gemini Omni and comparable), without design or motion work in between.

Generation alone does not resolve the quality problem. Left to itself, a video model favours a small set of familiar moves—assembling particles, a wipe across the wordmark, a 3D flip, a closing lens flare—and applies them irrespective of the mark, so the result is inexpensive but interchangeable. This skill derives the motion from the logo's own structure instead, so the saving in production does not come at the cost of distinctiveness.

## How it works

| Step | What happens |
| :--- | :--- |
| 1. Inspect | Read the mark's actual geometry, parts, proportions, colours, and typography. Nothing is guessed. |
| 2. Derive | Generate 2–3 candidate motions, then name each one from a 26-gesture vocabulary that is indexed by **what moves** rather than by effect. Every entry states the measurable property of a mark that admits it, and when not to use it. A candidate that cannot point at such a property is decoration and gets dropped. |
| 3. Physics | Translate brand character into observable physics: pace, easing, settle, hierarchy, spatial bounds. |
| 4. Prompt | Write one continuous, filmable paragraph — no keyframe sheets, no negative-prompt walls. |
| 5. Audit | Check against seven hard constraints, including exact final-frame fidelity and a clean static hold. |

## Output

```
**Gesture:** <gesture name from the vocabulary>
**Why this motion:** <the visible property of this mark that admits it>
**Video prompt:**
<one continuous paragraph>
```

The prompt is one paragraph so it can be copied whole, and it opens on something visible on screen rather than on a task instruction.

## Install

Copy the folder into your skills directory:

```bash
# Claude Code
git clone git@github.com:logo-animation-ai/logo-animation-design.git ~/.claude/skills/logo-animation-design

# Codex
git clone git@github.com:logo-animation-ai/logo-animation-design.git ~/.agents/skills/logo-animation-design
```

Hermes and other Agent Skills hosts: point them at `SKILL.md` and keep the `references/` folder next to it.

Then invoke it with a logo image and a brief:

> Animate this logo for a 4-second end card. Premium, calm.

## License

MIT. See [LICENSE](LICENSE).

---

Built by the team behind [logoanimationai.com](https://logoanimationai.com).
