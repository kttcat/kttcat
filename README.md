# kttcat

Open source builder working between spatial data and interactive 3D
cities. Based in Hong Kong.

Three.js · WebGL/WebGPU · GIS / spatial data · MCP · deterministic AI workflow validators

Read this in [繁體中文](README.zh-TW.md).

## What I build

| Project | Problem | Proof / Quick start |
| --- | --- | --- |
| [ProjectGO](https://github.com/kttcat/ProjectGO) | Public spatial data is hard to walk through, check, and discuss in 3D | [Tsim Sha Tsui demo](https://kttcat.github.io/ProjectGO/tst/) — 460 real buildings reconciled against Open3Dhk / CSDI data, 148 ground-level / podium repairs |
| [workflow-skills](https://github.com/kttcat/workflow-skills) | AI agents skip verification, approval, and delivery discipline | Nine learned workflow skills for AI agents, learned the hard way |
| [tiered-review](https://github.com/kttcat/tiered-review) | One approval rule does not fit every agent action | Three tiers: approve before high-risk, review after low-risk, log routine work |
| [sqlite-audit-log](https://github.com/kttcat/sqlite-audit-log) | Agent work leaves no paper trail anyone can audit | Append-only SQLite log, controlled vocabulary, batch issue tracking |

Townplace, inside ProjectGO, is the demonstration world and meeting
place of the-seed — not a product for sale.
[Open demo](https://kttcat.github.io/ProjectGO/townplace/)

## Open-source contributions

- [SAO 100 Floors](https://github.com/waterdolphinkiller/sao-100-floors)
  — keeper of Floor 007: Lectio, a terraced mountain city.
  [Merged PRs](https://github.com/waterdolphinkiller/sao-100-floors/pulls?q=is%3Apr+author%3Akttcat+is%3Amerged)
- [the-seed](https://github.com/waterdolphinkiller/the-seed) —
  contributed a Web3D world-pack techniques note
  ([#11](https://github.com/waterdolphinkiller/the-seed/pull/11)).

## How I work

Spec-first, with deterministic validators. I own direction, design
decisions, specs, and acceptance; implementation is done with AI
collaboration, and the output is locked down by machine-readable
specs, static checks, and audit trails before merge — see
workflow-skills, tiered-review, and sqlite-audit-log above.
Progress and measurement caveats are stated as they are.
