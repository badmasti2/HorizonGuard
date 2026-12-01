<div align="center">

# HorizonGuard Native

**Protect the information, not the client.**

![Version](https://img.shields.io/badge/benchmark-1.1.22-blue) ![Rust](https://img.shields.io/badge/language-Rust-orange) ![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue) ![Status](https://img.shields.io/badge/status-maintenance-inactive)

Native server-side anti-freecam, anti-X-ray, anti-ESP and automatic base protection for HorizonX.

[Download latest release](https://github.com/badmasti2/HorizonGuard/releases/latest) · [HorizonX](https://github.com/SaphirePay/HorizonX) · [Report an issue](https://github.com/badmasti2/HorizonGuard/issues)

</div>

---

HorizonGuard filters the world information sent to each player before it reaches their client, without changing the actual world simulation.

| 66 benchmark clients | Average TPS | Additional average tick time | Outbound bandwidth |
| :---: | :---: | :---: | :---: |
| **66** | **20.00** | **+3.44 ms** | **−58.4%** |

*Version 1.1.22, compared with vanilla HorizonX in one five-minute run per configuration.*

Click any section below to expand or collapse it.

<details>
<summary><strong>Features</strong></summary>

### Terrain and bases

- Per-player anti-freecam and underground terrain masking using server-side position, cave connectivity and sightlines.
- Surface-aware protection and dimension-aware block disguises.
- Automatic base detection, individual reveals, block-change rescans and persistent classification.
- Enhanced underground join scanning with bounded work.

### Ores, storage and spawners

- Anti-X-ray and ore ESP protection, including ancient debris.
- Exposure and distance-based ore reveals, including cross-chunk updates.
- Storage ESP protection for chests, barrels, shulker boxes, ender chests, hoppers, dispensers and droppers.
- Movement prediction and placement grace periods to reduce pop-in.
- Individual spawner protection and optional natural dungeon-room masking.

### Secondary information filters

- Block-entity metadata and hidden mob tracking.
- Locator updates, supported particles, block events and redstone effects.
- Artificial block-light filtering with optional recurring Night Vision.
- Supported directional audio handling; received positional sound packets can still disclose their source coordinates.
- Optional **Magic Anti Leak 5.3** resource pack for texture-based location privacy.

All protection operates on outgoing information. The saved world, inventories, mob AI and redstone continue operating normally.

</details>

<details>
<summary><strong>Performance — 66 clients, 20 TPS</strong></summary>

### HorizonGuard 1.1.22 vs vanilla HorizonX

| Server metric | Vanilla, no plugin | HorizonGuard 1.1.22 |
| --- | ---: | ---: |
| Average tick time | 15.29 ms | 18.73 ms |
| Median tick time | 12.94 ms | 16.42 ms |
| P95 tick time | 33.91 ms | 39.67 ms |
| Average TPS | 20.00 | 20.00 |
| Lowest sampled TPS | 19.80 | 19.52 |
| Average CPU use | 3.26 cores | 3.46 cores |
| Peak sampled CPU use | 6.01 cores | 6.16 cores |
| Average resident RAM | 1,140 MiB | 1,412 MiB |
| Peak sampled resident RAM | 1,696 MiB | 1,987 MiB |
| Outbound bandwidth, average / peak | 10.99 / 27.63 Mbps | 4.57 / 12.63 Mbps |
| Inbound bandwidth, average / peak | 0.065 / 0.070 Mbps | 0.065 / 0.069 Mbps |
| Server GPU activity | None detected | None detected |

**Average tick time** (lower is better)

```text
Vanilla       ███████████████      15.29 ms
HorizonGuard  ███████████████████  18.73 ms
```

**Average outbound bandwidth** (lower is better)

```text
Vanilla       ██████████████████████  10.99 Mbps
HorizonGuard  █████████                4.57 Mbps
```

### Methodology

- AMD Ryzen 7 7800X3D, 16 GiB RAM.
- Same HorizonX engine, fresh worlds with identical seeds, view distance 10 and simulation distance 3.
- Five minutes per configuration; one measured run each.
- 22 stationary underground clients, 22 stationary surface clients and 22 moving into fresh terrain.
- All 66 clients remained connected throughout.

Tick-time percentiles use individual ticks across the full run. Lowest TPS is the lowest 10-second sample. CPU, RAM and GPU measurements cover only the server process; bandwidth covers only benchmark connections.

Vanilla means HorizonX without HorizonGuard, not Mojang's server. These single-run simulated-client results include normal run-to-run variation and do not establish maximum player capacity. Real-world performance may differ.

Pre-generating frequently explored terrain can reduce live chunk-generation costs.

</details>

<details>
<summary><strong>Installation</strong></summary>

| Component | Requirement |
| --- | --- |
| OS | Windows x64 |
| Server | [HorizonX](https://github.com/SaphirePay/HorizonX) |
| Minecraft | Java Edition 26.3 (documented target) |
| Native component | `paper_events` |

1. Download the Windows x64 build from [HorizonX releases](https://github.com/SaphirePay/HorizonX/releases), extract it and launch `HorizonX.exe`.
2. For a new server, launch Minecraft Java Edition 26.3 once on the host PC, then create a server through the HorizonX launcher.
3. Confirm that the native `paper_events` component is available.
4. Stop the server and download the DLL from the [latest HorizonGuard release](https://github.com/badmasti2/HorizonGuard/releases/latest).
5. Place the DLL in the server's `plugins` directory, replacing the existing HorizonGuard DLL if upgrading.
6. Start the server and check the console for `HorizonGuard Native applied config.yml`.
7. Join with a matching client and confirm protection works.

The tested ViaProxy setup additionally requires separate block-entity and lighting filters on the proxy.

</details>

<details>
<summary><strong>Configuration and optimisation</strong></summary>

Configuration is generated at `plugins/HorizonGuardNative/config.yml`. Legacy `config.cfg` values are carried over where applicable.

Configure protection toggles, reveal distances, disguises, scan budgets, update intervals and visibility behaviour. Valid changes apply live; invalid edits retain the previous working settings. Operators can also run `/hgadmin reload`.

HorizonGuard uses cached block facts and sightline results, bounded scan budgets, batched updates, adaptive background scheduling, prioritised reveals and chunk coverage checks. No dedicated GPU is required.

</details>

<details>
<summary><strong>Commands</strong></summary>

### All players

| Command | Description |
| --- | --- |
| `/hgpack` or `/hgpack on` | Offers the optional Magic Anti Leak resource pack. |
| `/hgpack off` | Removes the optional pack. |

### Operators only

| Command | Description |
| --- | --- |
| `/hgadmin` or `/hgadmin help` | Lists admin commands. |
| `/hgadmin status` | Shows tick time, scan queues and chunk filter totals. |
| `/hgadmin exemptions` | Lists exempt players. |
| `/hgadmin inspect <username>` | Shows player protection and filtering diagnostics. |
| `/hgadmin refresh <username>` | Queues a nearby chunk refresh. |
| `/hgadmin chunk` | Samples mob and block-entity tick cost; run again after a few seconds for results. |
| `/hgadmin reload` | Validates and applies configuration. |
| `/hgexempt <username>` | Temporarily bypasses filtering for an online player. |
| `/hgunexempt <username>` | Restores filtering and refreshes the online player's view. |
| `/hgbase` or `/hgbase status` | Shows tracked bases, scan queues and deferred chunks. |
| `/hgbase here` | Shows tracked bases intersecting your chunk. |
| `/hgbase rescan` | Queues a local base rescan. |
| `/horizonguardnative` or `/horizonguardnative status` | Shows chunk rewrite and base scan totals. |

Exemptions expire on restart and can be used with spectator mode for investigations. Tab completion is available for supported commands, subcommands and usernames.

</details>

<details>
<summary><strong>Source, security and compatibility</strong></summary>

HorizonGuard is distributed as a compiled native Windows DLL written in Rust. Source code is private and may be shared with trusted reviewers.

A modified client cannot directly display protected block data that it has never received. The primary security mechanism is server-side filtering, not implementation secrecy; compiled binaries can still be reverse-engineered.

Protection depends on configuration, filtering correctness and compatibility. No system guarantees the absence of undiscovered leaks. The optional resource pack and supported positional audio have their own limitations.

**Compatibility notice:** An interaction with an unidentified plugin has previously been observed during chunk-hiding tests. Test plugins that modify chunk data, lighting or entity tracking before deploying to production.

</details>

<details>
<summary><strong>Development and support</strong></summary>

**Maintenance mode.** Future work primarily focuses on bug fixes, security issues, compatibility and performance regressions.

Open a [GitHub issue](https://github.com/badmasti2/HorizonGuard/issues) with your HorizonGuard and HorizonX versions, relevant configuration, installed plugins, reproduction steps and logs. Remove private information before sharing logs. Report sensitive security issues privately where possible.

### Credits

- HorizonGuard development and testing.
- [HorizonX](https://github.com/SaphirePay/HorizonX) — native server engine.
- OpenAI Codex and Anthropic Claude — AI-assisted development.
- Magic Anti Leak — optional resource pack.

</details>

---

<div align="center">

**HorizonGuard Native** · Server-side world information protection for HorizonX

[Releases](https://github.com/badmasti2/HorizonGuard/releases) · [Issues](https://github.com/badmasti2/HorizonGuard/issues)

</div>
