# agent-swarm

[![skills.sh](https://img.shields.io/badge/skills.sh-agent--swarm--reveal-111111?style=flat-square)](https://www.skills.sh/asius09/agent-swarm/agent-swarm-reveal)
[![Live Demo](https://img.shields.io/badge/demo-asius.in-0066cc?style=flat-square)](https://www.asius.in)

Agent skills for deterministic, autonomous wireframe-to-UI construction sequences on minimal portfolios.

## Proof of Work

https://github.com/asius09/agent-swarm/raw/main/assets/demo.mp4

> Recorded from [asius.in](https://www.asius.in) — autonomous agent cursors drafting hairline rails, typography frames, and theme-aware UI settlement. ([Direct video](./assets/demo.mp4))

## Install

```bash
npx skills add asius09/agent-swarm --skill agent-swarm-reveal
```

Or browse on [skills.sh](https://www.skills.sh/asius09/agent-swarm/agent-swarm-reveal).

## Skills

| Skill | Description | Reference |
|---|---|---|
| [`agent-swarm-reveal`](./skills/agent-swarm-reveal/SKILL.md) | Autonomous-agent wireframe-to-UI construction sequence: cursor choreography, structural line drawing, localized blur materialization, section handoffs, and responsive opening motion. | [`choreography.md`](./skills/agent-swarm-reveal/references/choreography.md) |

## Construction Sequence

```mermaid
flowchart LR
  A["0.0s · Empty<br/>Pre-paint gate"] --> B["0.2s · Agent<br/>Cursors enter"]
  B --> C["0.4s · Structure<br/>Hairline rails & corners"]
  C --> D["0.9s · Wire<br/>Dotted type & UI frames"]
  D --> E["2.1s · Text<br/>Measured line reveal"]
  E --> F["2.5s · Material<br/>Cross-blur swap"]
  F --> G["4.2s · Verified<br/>Section handoff"]
  G --> H["5.8s · Settled<br/>Marks removed"]
```

## Core Principles

- **Semantic HTML first:** Server-rendered content remains intact; decorative overlays are `aria-hidden` and `pointer-events: none`.
- **Single source of geometry:** Construction wireframes and settled UI share the exact same measured DOM bounds.
- **Graceful recovery:** Scrolling, input, `visibilitychange`, resize, or `prefers-reduced-motion` settle the page immediately without blocking interaction.
