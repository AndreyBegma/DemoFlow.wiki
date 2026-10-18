# Status and Roadmap

What DemoFlow can do today, what ships in the next npm release, and what is planned but **not built**. The source of truth is the [roadmap](https://github.com/AndreyBegma/DemoFlow/blob/develop/docs/product/roadmap.md) and the [spec index](https://github.com/AndreyBegma/DemoFlow/blob/develop/docs/specs/README.md); this page summarises them.

## Overview

| Area | Status |
|---|---|
| Scenario format, validation, JSON Schema | built |
| `demoflow run`, `validate`, `setup` | built, in `0.1.0` |
| `demoflow mcp` (Claude Code) | built, in `0.1.0` |
| Secrets from env and masked fields | built, in `0.1.0` |
| Cursor, click rings, zoom, captions, idle compression, failure card | built, in `0.1.0` |
| `press` step and key badge | built on `develop` — next release |
| `devCommand`: `run` starts the app | built on `develop` — next release |
| `demoflow record` | built on `develop` — next release ([#103](https://github.com/AndreyBegma/DemoFlow/issues/103) open) |
| Rounded window frame and background | built on `develop` — next release |
| Intro, scene and outro cards | **not built** — in progress ([#108](https://github.com/AndreyBegma/DemoFlow/issues/108)) |
| Fade transitions | **not built** |
| GIF, WebM and 9:16 export | **not built** |
| Website, accounts, projects, library | **not built** (scaffolding only) |
| Runner pairing | **not built** |
| Luna Player playback | **not built** |
| SDK and GitHub Action | **not built** |

## How it works

The roadmap runs in phases; each phase is split into small issues with one spec each.

1. **Phases 1–3 — done.** Core contracts, engine, renderer, CLI and the MCP server; the first npm release `demoflow@0.1.0`.
2. **Between 3 and 4 — done on `develop`.** `demoflow record`, the `press` step, visual baselines for rendered output.
3. **Phase 4 — Video quality (in progress).** Screen Studio-like look: frame and background (done), then cards and transitions, then export formats.
4. **Phase 5 — Website and Runner pairing.** Personal accounts, sign-in, pairing a local Runner, projects and the demo library; production at the end of the phase.
5. **Phase 6 — Playback** through Luna Player behind an adapter.
6. **Phase 7 — SDK and integrations**: mask attributes, a ready signal, annotations, Playwright tests as scenarios; a GitHub Action in a separate repository.

```mermaid
flowchart LR
  P13["Phases 1–3<br/>run · MCP · npm 0.1.0"]:::done --> PR["record · press<br/>visual baselines"]:::done
  PR --> P4["Phase 4<br/>video quality"]:::wip
  P4 --> P5["Phase 5<br/>website · Runner"]:::todo
  P5 --> P6["Phase 6<br/>playback"]:::todo
  P6 --> P7["Phase 7<br/>SDK · integrations"]:::todo
  classDef done fill:#d3f9d8,stroke:#2b8a3e,color:#000
  classDef wip fill:#fff3bf,stroke:#e67700,color:#000
  classDef todo fill:#f1f3f5,stroke:#868e96,color:#000
```

## Using it

- Track work in [open issues](https://github.com/AndreyBegma/DemoFlow/issues); each feature issue links its spec under `docs/specs/`.
- Check what an npm version contains with `npx demoflow --help` — commands missing there are not in that release.

## Limits / what it never does

- A planned item has no date. The [product vision](https://github.com/AndreyBegma/DemoFlow/blob/develop/docs/product/vision.md) describes more than the roadmap commits to (for example `demoflow login` and `demoflow runner …`); none of those commands exist.
- The website will have no public share links and no pricing in Phase 5 (roadmap).

## See also

- [Home](Home) · [Architecture](Architecture) · [FAQ](FAQ)
- [Roadmap](https://github.com/AndreyBegma/DemoFlow/blob/develop/docs/product/roadmap.md) · [Spec index](https://github.com/AndreyBegma/DemoFlow/blob/develop/docs/specs/README.md) · [ADR index](https://github.com/AndreyBegma/DemoFlow/blob/develop/docs/adr/README.md)
- Planned design: [ADR-0006 — accounts](https://github.com/AndreyBegma/DemoFlow/blob/develop/docs/adr/0006-accounts-github-oauth-and-email-password.md), [ADR-0007 — Runner pairing](https://github.com/AndreyBegma/DemoFlow/blob/develop/docs/adr/0007-runner-pairing-and-connection.md), [ADR-0009 — playback](https://github.com/AndreyBegma/DemoFlow/blob/develop/docs/adr/0009-playback-relay-and-luna-player-adapter.md)
