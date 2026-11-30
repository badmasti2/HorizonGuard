<div align="center">

# HorizonGuard Native

**Server-side anti-ESP, anti-X-ray and base protection for HorizonsX.**

Native Windows plugin that conceals hidden world information before it reaches the client.

[Download latest release](https://github.com/badmasti2/HorizonGuard/releases/latest) · [HorizonsX](https://github.com/SaphirePay/HorizonX) · [Report an issue](https://github.com/badmasti2/HorizonGuard/issues)

`Windows x64` · `Minecraft Java 26.3` · `Native DLL`

[Features](#features) · [Installation](#installation) · [Configuration](#configuration) · [Performance](#performance) · [Source and security](#source-and-security)

</div>

---

##### The version that is currently out is very good and i will stop working on this for a while, But if theres any bugs or anything that could be improved put it in issues and il fix/change if its a good idea.

## Overview

HorizonGuard is a native server-side protection plugin for HorizonsX. It filters the world information sent to each player, making concealed bases, buried ores and hidden storage harder to discover using client-side cheats.

Unlike a client-side cheat detector, HorizonGuard focuses on limiting the information available to the client in the first place.

## Features

| Protection | Description |
| :--- | :--- |
| **Anti-freecam & base concealment** | Masks concealed underground areas and likely bases individually for each player. Hidden areas can appear as deepslate until the configured visibility conditions are met. |
| **Anti-X-ray & ore ESP** | Conceals buried ores and ancient debris until the configured reveal rules are satisfied. Supports exposure-based rules and additional culling. |
| **Storage & spawner protection** | Disguises hidden chests, other containers and spawners as ordinary blocks until the server determines that they should be visible. |
| **Overworld terrain protection** | Masks eligible terrain below configurable height cutoffs. |
| **Live configuration** | Adjust protection toggles, reveal distances, scan limits, timings and disguise materials without restarting the server. |

## Installation

### Requirements

| Component | Requirement |
| :--- | :--- |
| Operating system | Windows x64 |
| Server | [HorizonsX](https://github.com/SaphirePay/HorizonX) |
| Minecraft | Java Edition 26.3 (documented target) |
| Native component | `paper_events` |

### Setup

1. Download the Windows x64 build from the [HorizonsX releases page](https://github.com/SaphirePay/HorizonX/releases), extract it and launch `HorizonX.exe`.
2. For a new server, launch Minecraft Java Edition 26.3 once on the host PC, then create a HorizonsX server through the launcher.
3. Confirm that the server has the native `paper_events` component available.
4. Stop the server and download the DLL from the [latest HorizonGuard release](https://github.com/badmasti2/HorizonGuard/releases/latest).
5. Place the DLL in the server's `plugins` directory. If upgrading, replace the existing HorizonGuard DLL.
6. Start the server and check the console for the following message:

   ```text
   HorizonGuard Native applied config.yml
   ```

7. Join using a matching Minecraft client and confirm that protection is working.

> [!NOTE]
> Direct connections use HorizonGuard's built-in filters. If using ViaProxy, the tested proxy setup also requires separate block-entity and lighting filters on the proxy.

> [!WARNING]
> An interaction with another plugin has been observed during chunk-hiding tests. The specific plugin has not yet been identified. Test compatibility with your own plugin setup before deploying.

## Configuration

HorizonGuard automatically creates its configuration file at:

```text
plugins/
└── HorizonGuardNative/
    └── config.yml
```

Edit and save `config.yml` to apply changes while the server is running. Existing values from `config.cfg` are carried over when applicable.

Available settings include protection toggles, reveal distances, scanning limits, update timings and disguise materials.

---

## Performance

HorizonGuard is designed to provide server-side world concealment while keeping server tick times within a practical budget.

### HorizonGuard 1.1.22 — 66-client stress test

<div align="center">

| Connected clients | Median TPS | Median tick time | Additional tick time |
| :---: | :---: | :---: | :---: |
| **66** | **20.00** | **16.42 ms** | **+3.63 ms** |

</div>

Both configurations used fresh worlds with identical seeds. The workload consisted of 22 stationary underground clients, 22 stationary surface clients and 22 clients sprinting into newly generated terrain at simulated player speeds.

| Version | Median TPS | Median tick time | CPU usage | RAM |
| :--- | ---: | ---: | ---: | ---: |
| Vanilla (HorizonsX) | 20.00 | 12.79 ms | 3.05 cores | 1,080 MiB |
| **HorizonGuard 1.1.22** | **20.00** | **16.42 ms** | **3.33 cores** | **1,366 MiB** |
| Difference | 0.00 | +3.63 ms (+28.4%) | +9.2% | +286 MiB (+26.5%) |

The median tick time remained below the 50 ms budget for 20 TPS, leaving approximately 67% of that budget unused at the median. All 66 clients remained connected at every measurement, and moving clients covered the same average distance in both configurations. Each configuration was tested once, so these results are indicative rather than definitive.

### Historical tick-time benchmarks

![HorizonGuard historical tick-time bar chart](performance-history.svg)

Lower is better. Historical tests use different client counts, terrain conditions and tick-time statistics, so the chart shows recorded results rather than a controlled speed comparison between every version. The broken 1.0.58 build is excluded.

<details>
<summary><strong>View historical benchmark data</strong></summary>

These results come from different tests and were measured using different statistics. Some historical tests suggest performance improvements, but the data does not establish a consistent version-to-version speed increase. The 66-client test indicates an additional 3.63 ms of median tick time over vanilla.

| Version | Simulated clients | Statistic | Tick time |
| :--- | ---: | :--- | ---: |
| 1.0.29 | 7 | Mean | 11.36 ms |
| 1.0.30 | 7 | Mean | 11.70 ms |
| 1.0.45 | 10 | Mean | 90.62 ms |
| 1.0.46 | 10 | Mean | 47.16 ms |
| 1.0.47 | 20 | P95 | 43.09 ms |
| 1.0.47 | 30 | P95 | 74.46 ms |
| 1.0.48 | 30 | P95 | 53.19 ms |
| Vanilla (HorizonsX) | 66 | Median | 12.79 ms |
| **1.1.22** | **66** | **Median** | **16.42 ms** |

The listed 30-client P95 result decreased from 74.46 ms (1.0.47) to 53.19 ms (1.0.48), but an alternate 30-client test reported an increase from 54.46 ms to 63.19 ms. These mixed results do not establish a consistent improvement. Only the final two rows are a matched vanilla-versus-plugin comparison.

</details>

<details>
<summary><strong>View test environment and methodology</strong></summary>

<br>

| Component | Test configuration |
| :--- | :--- |
| CPU | AMD Ryzen 7 7800X3D (8 cores, 16 threads) |
| RAM | 16 GiB |
| OS | Windows 11 Pro, 64-bit |
| Server | HorizonsX |
| View distance | 10 chunks |
| Simulation distance | 3 chunks |
| Test duration | 5 minutes per configuration |

The server and simulated clients ran on the same PC. For the 66-client test, each configuration was tested once, with 30 average tick-time samples collected at 10-second intervals. The reported median is the median of those samples. CPU and memory measurements represent the entire server process.

Simulated clients are not a substitute for all real-player interactions. Actual performance may vary with hardware, player activity, world complexity and other plugins.

</details>

### Performance recommendations

Pre-generate frequently explored terrain where practical. This reduces live chunk-generation costs and leaves more processing capacity for gameplay and protection.

## Source and security

HorizonGuard is distributed as a compiled Windows DLL. The source code is kept private to make the protection logic less straightforward to study and target.

A compiled binary can still be reverse-engineered. The primary security mechanism is server-side filtering of hidden information, not the secrecy of the implementation.

Source code may be shared with trusted reviewers for inspection. As with any third-party server plugin, use a trusted release and test it before deploying to a production server.

## Support

If you encounter a compatibility issue, performance regression or protection bug, open a [GitHub issue](https://github.com/badmasti2/HorizonGuard/issues) with your HorizonGuard version, HorizonsX version, relevant configuration and reproduction steps. Remove any private information before posting logs.
### Development

Developed using OpenAI Codex (GPT-6.2 Sol),
with lots testing and optimisation.
---

<div align="center">

**HorizonGuard Native** · Server-side world protection for HorizonsX

[Releases](https://github.com/badmasti2/HorizonGuard/releases) · [Issues](https://github.com/badmasti2/HorizonGuard/issues)

</div>
