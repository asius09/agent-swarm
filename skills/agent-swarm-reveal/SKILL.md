---
name: agent-swarm-reveal
description: Design, implement, and verify a deterministic autonomous-agent wireframe-to-UI construction sequence for a minimal portfolio. Use for agent cursor choreography, structural line drawing, materialization, localized blur, section handoffs, and responsive opening motion.
---

# Agent Swarm Reveal

![agent-swarm-reveal demo](https://raw.githubusercontent.com/asius09/agent-swarm/main/assets/demo.gif)

Read `references/choreography.md` before implementation. Inspect the repository, current branch, dirty files, actual UI, and motion dependencies before editing. Establish the approved static composition first, limit changes to the active brief, and preserve existing behavior outside scope.

## Workflow

1. Inventory real DOM targets and responsive bounds across `320`, `375`, `768`, `1024`, and `1440` CSS pixels (both themes, longest copy). Capture baseline screenshots.
2. Specify a dependency graph and time-coded storyboard (line, cursor, selection, handoff, material transition).
3. Implement a single normalized `0–6s` timeline clock and DOM geometry adapters using existing motion libraries where practical.
4. Implement the opening, section handoffs, and settlement; keep the underlying UI usable throughout.
5. Verify real browser playback (cold/warm reloads, reduced motion, resize, scroll interruption), refine at least twice, and report actual evidence and limitations.

## Creative contract

Agents are autonomous task executors, not human collaborators. Every cursor action must produce or inspect an artifact—no random cursor paths, generic loading screens, fake progress meters, or unrelated decoration. Use a minimal warm-white/dark canvas, crisp typography, hairline borders, and crosshairs. Temporary construction marks must vanish after their task completes; blur must be localized and temporary. Opening wireframes and final UI share the exact same physical geometry.

## Execution & first-paint model

- **Single clock & dependency graph:** Represent each task with `id`, `owner`, `dependencies`, `target`, `start/end`, `action`, and completion condition. Reuse an owner only after its earlier task retires.
- **Pre-paint gate:** Arm one pending marker per top-level homepage load before first paint, show a tiny four-column registration scan at the first intersection, and retire it when the first rail attaches. Consume the marker in a cancellable frame after mount (Strict Mode safe); never persist completion across reloads.
- **Text & geometry measurement:** Measure after layout/font readiness via text-node `Range` fragments merged on a common baseline (never approximate wrapped lines). Recompute on resize/font change or settle immediately if geometry shifts mid-sequence.
- **Inert overlays:** Separate decorative overlays from semantic DOM (`aria-hidden="true"`, `pointer-events: none`). Never duplicate accessible headings or hide keyboard focus.
- **Scope limit:** Limit construction to the mast and hero. Never hide later sections, replay construction on scroll, or attach loaders to the footer. Exchange skeletons/copy over ~400 ms with ~2 px localized cross-blur.

## Precision pass

For every visible mark, verify its source of truth and the frame in which it vanishes:

| Mark | Source of truth | Invariant |
|---|---|---|
| Width × height | Current drag extents in CSS pixels | Round displayed numbers only; keep labels outside scaled frames; suppress below `108px` width |
| Dotted type silhouettes | Text-node ranges in rendered font | Preserve each line's offset and length; erase behind live text |
| Surface boundary | Live DOM geometry in same frame | Align selection edges, mask boundaries, and projected content |
| Header brackets | Measured brand, nav, and toggle rects | Enter behind navigation cursor; dissolve into each control |
| Moving scan edge | Exact mask progress of the asset | Move across unclipped overlay; hide endpoint circles at both ends |
| Snap markers | Origin and corners of measured selection | Single local pulse; never a flashing global highlight |

## Interruptions, accessibility & performance

- **Immediate settlement:** Scroll, pointer/key input, focus, resize, `pagehide`, `visibilitychange`, or `prefers-reduced-motion: reduce` must settle the hero immediately, cancel clocks/observers, and leave clean hit areas and zero construction overrides.
- **Watchdogs:** Give bootstrap (`2.4s`) and active playback (`8s`) separate recovery deadlines. Canceled/recovered runs skip optional secondary motion.
- **Performance:** Server-render real content immediately. Animate transforms/opacity rather than layout properties, cap DPR/particle budgets, and pause offscreen or hidden-tab loops.

## Verification gates

Record and inspect desktop and mobile playback at each choreography checkpoint, plus at least **5 normal reloads** and **5 cache-bypassing hard reloads** (cold and warm caches) in both dev and production. Confirm: first paint, agent-before-output ordering, single start/completion, zero horizontal overflow, usable skipped sections, and settled layout matching reduced-motion captures. Run `lint`, `tsc --noEmit`, and `build`.
