  # HorizonGuard Native

Native anti-ESP, anti-X-ray, and base-concealment plugin for HorizonsX.

### in testing a plugin can effect the chunk hiding im not sure witch one keep that in mind.

## Installation guide

1. Download the Windows x64 build from [HorizonX Releases](https://github.com/SaphirePay/HorizonX/releases), extract it, and run `HorizonX.exe`. For a new server, launch Minecraft Java Edition 26.3 once on the host PC, then create a HorizonsX server in the launcher. [HorizonX on GitHub](https://github.com/SaphirePay/HorizonX)
2. Check that your server has the native `paper_events` component available. HorizonGuard 1.0.58 targets Windows x64 with Minecraft Java Edition 26.3.
3. Stop the server. Download the current HorizonGuard DLL from the [latest HorizonGuard release](https://github.com/badmasti2/HorizonGuard/releases/latest) and put it in your server's `plugins` folder. If upgrading, replace the previous HorizonGuard Native DLL.
4. Start the server. Look for **HorizonGuard Native applied config.yml** in the console. Join with a matching client to check the installation.
5. Edit `plugins/HorizonGuardNative/config.yml` to change settings. HorizonGuard creates the file automatically and carries over values from an existing `config.cfg`. Save to apply changes while the server is running.

Direct connections use the DLL's built-in filters. If you use ViaProxy, matching the tested proxy setup also requires separate block-entity and lighting filters on the proxy.

## Features

- **Anti-freecam and base hiding** — Masks concealed underground areas and likely bases separately for each player it does this by searching for something that looks like a base and when there is nobody there or nobody could physically see into your base it shows up as deepslate so it doesnt show up on and base finders/freecams.

- **Anti-X-ray and ore ESP** — Hides buried ores and ancient debris until the reveal rules are met - sutch as (this is changable) currently touching air (aka vissable to someone not cheating) + other culling to minamize xray.

- **Storage and spawner protection** — Masks hidden chests, other containers, and spawners. This masks storage blocks as normal blocks so they cant be seen with an esp unless your next to them and there visible by you serverside.

- **Overworld surface protection** — Masks eligible terrain below configurable height cutoffs.

- **Live configuration** — Documented settings for toggles, reveal distances, scan limits, timings, and disguise materials.

## Why the source is private

HorizonGuard is distributed as a compiled Windows plugin. The source is kept private so the protection logic is less straightforward to study and target. A compiled DLL can still be reverse-engineered. HorizonGuard's primary protection is filtering hidden information on the server before it reaches clients, Im doing this to attempt to minamise the bypassability of this plugin to keep servers safe from cheaters finding your base and if your mad your a cheater.

to keep this trusted i will send the Source code to trusted people to inspect.

## Performance

HorizonGuard is designed to provide server-side anti-ESP, anti-X-ray, and base protection while maintaining stable server performance.

### Test environment

- **CPU:** AMD Ryzen 7 7800X3D (8 cores, 16 threads)
- **RAM:** 16 GiB
- **OS:** Windows 11 Pro 64-bit
- **Server:** HorizonsX
- **View distance:** 10
- **Simulation distance:** 3
- **Test duration:** 5 minutes per configuration

The server and simulated clients ran on the same PC.

### HorizonGuard 1.1.22 — 66-client stress test

Both tests used fresh worlds with identical seeds and the following client distribution:

- 22 stationary underground clients.
- 22 stationary surface clients.
- 22 clients sprinting into newly generated terrain.

| Version | TPS | Tick time | CPU | RAM |
| :--- | :---: | :---: | :---: | :---: |
| Vanilla | 20.00 | 12.79 ms | 3.05 cores | 1080 MiB |
| HorizonGuard 1.1.22 newer| 20.00 | 16.42 ms | 3.33 cores | 1366 MiB |

### Performance impact of 1.1.22 versus the no-plugin baseline

- **TPS:** Unchanged at 20.00 median TPS.
- **Tick time:** Increased by 3.63 ms (+28.4%).
- **CPU usage:** Increased by 9.2%.
- **RAM usage:** Increased by 286 MiB (+26.5%).

HorizonGuard maintained full median TPS throughout the
stress test, with median tick times remaining comfortably
below the 50 ms tick budget.

All 66 clients remained connected at every measurement,
and moving clients covered the same average distance
with and without HorizonGuard.

### Recommendations

Pre-generating frequently explored terrain is recommended
to reduce live chunk-generation costs and leave more
processing capacity for gameplay and server-side protection.

### Benchmark notes

Tick times are based on 30 average tick-time samples
collected at 10-second intervals. CPU and memory measurements
represent the entire server process.

Each configuration was tested once using simulated clients.
Actual performance may vary depending on hardware, player
activity, world complexity, and other installed plugins.

## Historical tick-time benchmarks

![HorizonGuard historical tick-time bar chart](performance-history.svg)

Selected historical README benchmarks, including every version with recovered tick-time figures. Lower is better. The broken 1.0.58 build is excluded.

| Version | Simulated clients | Tick-time statistic | Tick time |
| :--- | ---: | :--- | ---: |
| 1.0.29 | 7 | Mean | 11.36 ms |
| 1.0.30 | 7 | Mean | 11.70 ms |
| 1.0.45 | 10 | Mean | 90.62 ms |
| 1.0.46 | 10 | Mean | 47.16 ms |
| 1.0.47 | 20 | P95 | 43.09 ms |
| 1.0.47 | 30 | P95 | 74.46 ms |
| 1.0.48 | 30 | P95 | 53.19 ms |
| Vanilla | 66 | Median | 12.79 ms |
| 1.1.22 | 66 | Median | 16.42 ms |

Historical workloads, world generation conditions and measurement methods differ; these results should not be interpreted as a controlled version-to-version speed comparison. An alternate 30-client test reported P95 times of 54.46 ms for 1.0.47 and 63.19 ms for 1.0.48. The latest median values are based on sampled average tick times. Only the final two 66-client rows are the matched vanilla-versus-plugin comparison.
