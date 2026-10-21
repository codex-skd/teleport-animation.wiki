# Teleport Animation

A cinematic camera transition when you teleport through Waystones (or Create: Kinetic Waypoints on NeoForge 1.21.1).

Teleporting normally is an instant cut. This replaces the cut with a staged camera move — zoom out,
glide, zoom in — so arriving somewhere reads as movement rather than as a teleport.

Source: <https://github.com/codex-skd/teleport-animation>
Issues: <https://github.com/codex-skd/teleport-animation/issues>

## Versions

| Minecraft | Loader | Version | Date |
| --- | --- | --- | --- |
| 1.21.1 | NeoForge 21.1.259+ | 1.4.3 | 2026-10-21 |
| 26.2 | NeoForge 26.2.0.57 | 1.3.0 | 2026-09-28 |
| 26.1.2 | NeoForge 26.1.2.78 | 1.1.0 | 2026-09-28 |
| 26.3 | NeoForge 26.3.0.42-beta | 1.0.0 | 2026-10-03 |
| 1.21.1 | Fabric 0.19.5 | 1.0.1 | 2026-10-15 |
| 26.1.2, 26.2 | Fabric 0.19.5 | 1.0.0 | 2026-09-29 |
| 26.3 | Fabric 0.19.5 | 1.0.0 | 2026-10-03 |
| 1.21.1 | Forge 52.1.16 | 0.0.0-beta.1 | 2026-10-15 |
| 26.1.2 | Forge 64.1.4 | 0.0.0-beta.1 | 2026-10-15 |
| 26.2 | Forge 65.1.4 | 0.0.0-beta.1 | 2026-10-15 |
| 26.3 | Forge 66.0.11 | 0.0.0-beta.1 | 2026-10-15 |

The Forge builds are new betas, built and server-tested but not yet tested on a client.

Note that the **NeoForge and Fabric lines version independently**, and not in step with each other:
NeoForge is on 1.4.2 while Fabric is on 1.0.0. Fabric also lags by a release on 26.2. Read the table
literally rather than assuming the versions track.

## At a glance

| | |
| --- | --- |
| Supported mods | **Waystones** (all builds), **Create: Kinetic Waypoints** (NeoForge 1.21.1 only) |
| Trigger | teleporting via a supported mod; vanilla `/tp` is not animated |
| Dependencies | all optional; on NeoForge 1.21.1 either Waystones or Kinetic Waypoints is enough |
| Commands | 4, all under `/ta` |
| Blocks or items added | **none** |

## How it works

The animation fires automatically when you teleport through a Waystone — a warp plate, a warp
stone or a scroll. There is nothing to set up and nothing to remember.

```
/ta off
```

…and it stops interfering with your teleport entirely.

## Requirements

- **Waystones** — a hard dependency. This mod hooks its teleports, so without Waystones it does
  nothing.
- NeoForge, Forge or Fabric, depending on the branch.
- Java 21.

## Where to start

- [Getting Started](Getting-Started) — install, and the one thing it needs.
- [The Transition](The-Transition) — what you actually see, stage by stage.
- [Commands](Commands) — the four subcommands.
- [Configuration](Configuration) — every option, with defaults and ranges.
- [Compatibility](Compatibility) — the mods it is tested against, and version quirks.
- [Credits and License](Credits-and-License) — **read this one**: the code and the sounds have
  different licences.

---

Teleport Animation is by Stalking Dragons. Code is MIT licensed; the bundled sound effects are third-party audio from Grand Teleport, included for non-commercial in-game use only. Originally a fork of Grand Teleport by Codex, with contributions by hookuru_. Not affiliated with the original authors.
