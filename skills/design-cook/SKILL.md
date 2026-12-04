---
name: design-cook
description: Run a design job (fresh design, redesign, polish, or audit of a landing page, UI screen, component or site section) as a process instead of one long prompt - references first, mockups before code, a numeric quality bar, a slop ban list, motion last, and a build → screenshot → independent-judge → fix loop that repeats until the bar is hit. Use when the user says "design-cook", "cook this design", "make it not look AI-made", "iterate until it matches", or asks for a high-quality UI build from references.
---

# Design Cook

Good AI design comes from a process, not a long prompt. Run these phases in order. All run state lives in `design-cook/` in the project so a run survives a context reset.

## Phase 0 - Intake (ask once, then never again)

If `design-cook/brief.md` does not exist, invoke the `design-init` skill first; it asks the questions and writes the brief. Then treat the brief as the prompt for the whole run: goal, look, references, bar, round budget, motion and constraints all come from it.

Then follow the brief's **Mode**:

| Mode | Phases to run |
|---|---|
| Fresh design | all phases as written |
| Redesign | Phase 1-7. Score the baseline screenshots first as round 00 so progress is measured against it. Mockups must respect "Must keep". |
| Polish | Skip Phase 2 (no new directions). Round 00 = baseline score; each round fixes the lowest dimension and the slop hits inside the existing structure. Never break "Must keep". |
| Audit only | Phase 1 (references to compare against), Phase 3 and Phase 5, then one independent judge pass (Phase 6 step 3) on the baseline. Write `design-cook/audit.md`: score table, slop hits, and fixes ranked by impact, each with a concrete target and the file to change. Change no code. End by offering to continue as Polish or Redesign with the same brief. |

After intake, do not stop to ask again until the gate in Phase 7: pick a sensible default, add it to the brief's "Defaults chosen without asking", and keep going.

## Phase 1 - Short prompt, strong references

Keep the brief short. References carry the taste, not adjectives.

- Collect 3-5 references. Use what the user gave; otherwise search Dribbble/Awwwards/Mobbin, or any inspiration MCP the session has (21st `search`, Inspo, Awwwards), or browse with Claude in Chrome.
- Screenshot each into `design-cook/refs/` (`ref1.png` …). For each, write one line in the brief: what to take from it (layout, type scale, colour, density, a specific detail). References are the **minimum bar**, not loose inspiration.
- Borrow structure and craft, never a site's brand, logo, copy or exact look.
- Use the logo named in the brief. If there is none, set the product name as a plain text wordmark in the chosen type; never invent a symbol or icon logo during the run.

## Phase 2 - Mockups first

Do not write the real implementation yet. Explore cheaply:

- Produce 2-3 directions as fast static mockups: a generated image (if an image-generation tool is available) or a single throwaway HTML file per direction in `design-cook/mockups/`.
- Screenshot them, put them next to the references, and pick one (or let the user pick if they asked to be involved). Log why in `ROUNDS.md`.
- Only the chosen direction gets built properly. This saves the tokens a full build of a wrong direction would burn.

## Phase 3 - Set the bar with a number

Score each dimension 0-100 against the references:

| Dimension | What it checks |
|---|---|
| Layout & composition | grid, hierarchy, whitespace, alignment |
| Typography | scale, pairing, line length, rhythm |
| Colour | palette coherence, contrast (WCAG AA), no muddy greys or neon oversaturation |
| Detail & craft | borders, shadows, radii, icons, image treatment, states |
| Copy | specific, human, matches the product |
| Responsiveness | 375px and 1440px both hold up |
| Motion (only once enabled) | purposeful, smooth, matches motion refs |

Colour: build palettes and tint/shade ramps in OKLCH (perceptually even lightness, unlike HSL), and judge a palette by its character (pale, muted, vivid, deep, dark) rather than hue-wheel harmony. If a colour-expert skill is installed (e.g. `meodai/skill.color-expert`), use it when building the palette and when fixing the Colour dimension.

Models rate their own work too high. Expect a self-score of 99 to be worth about 66 to a human; this is why Phase 6 uses an independent judge and why the first round's scores get calibrated against the user's own opinion if they give one.

## Phase 4 - Give it run time

Quality needs rounds. Do not declare done after one or two passes. Run until every dimension meets the bar or the round budget is used up. If you hit the budget, stop and report the honest scores; never round up.

## Phase 5 - Ban the slop

Check every round against this list. Any hit is a fix, not a style choice:

- Purple/blue gradient hero, gradient text, glow blobs, glassmorphism cards for no reason
- Emoji as icons or section labels, "✨ New" pills, sparkle icons
- Generic copy: "Unlock the power of", "Seamless", "Elevate your", "Revolutionize", lorem ipsum
- Three identical feature cards with an icon, a title and two lines
- Uppercase letter-spaced eyebrow labels on every section
- Everything centred; uniform 16px radius and the same shadow everywhere
- Inter-on-white with no typographic decision; random font weights
- Uneven spacing that ignores a scale; stock-looking 3D illustrations
- Pulsing/bouncing elements and animation on everything

Add project-specific bans to the brief.

## Phase 6 - The loop

Each round:

1. **Build** the chosen direction (or fix the weakest dimension from last round). Touch one or two dimensions per round, not everything.
2. **Render**: run the app and screenshot at 1440px and 375px into `design-cook/rounds/NN/` (Claude in Chrome, Playwright, or whatever the project has).
3. **Judge independently**: spawn an `Agent` with **no conversation context**, ideally a different model (`model` override). Give it only the reference images, the screenshots, the bar table and the slop list, and ask for a score per dimension plus the three most specific fixes ("hero headline is 64px, refs use ~88px with tighter tracking"), not vague praise. The judge's score is the round's score, not yours.
4. **Feedback with targets**: turn the judge's notes into concrete targets with numbers (sizes, spacing, colours, positions), apply the fix for the lowest dimension first.
5. **Log** the round in `design-cook/ROUNDS.md` (use `templates/ROUNDS.md`): scores, what changed, next target.
6. Show the user the screenshots in a one-line update and keep going; do not wait for a reply.

## Phase 7 - Motion last, then the gate

- Only when the static design passes the bar: add motion, based on reference videos if any (describe their timing and easing first, then match it). Respect `prefers-reduced-motion`. Score motion with the same loop.
- Gate: present the final screenshots, the score table and the round log. Nothing is called final until the user approves.

## Resuming

If `design-cook/ROUNDS.md` exists, read it and the brief, and continue from the last round's "next target" instead of starting over.
