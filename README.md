<h1 align="center">HorizonGuard Native</h1>

<p align="center">
  <b>Protect the information, not the client.</b><br>
  Native server-side anti-freecam, anti-X-ray, anti-ESP and automatic base protection for HorizonX.
</p>

<p align="center">
  <a href="https://github.com/badmasti2/HorizonGuard/releases/latest"><img src="https://img.shields.io/badge/Download-HorizonGuard-238636?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Download HorizonGuard"></a>
</p>

<p align="center">
  <sub>Windows x64 · Native DLL · No client-side anti-cheat required</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/benchmark-1.1.22%20admin-2563eb?style=flat-square" alt="Benchmark build 1.1.22 admin">
  <img src="https://img.shields.io/badge/language-Rust-c56a35?style=flat-square&amp;logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/status-maintenance-64748b?style=flat-square" alt="Maintenance">
</p>

<p align="center">
  <a href="https://github.com/badmasti2/HorizonGuard/releases"><b>Releases</b></a> ·
  <a href="https://github.com/SaphirePay/HorizonX"><b>HorizonX</b></a> ·
  <a href="https://github.com/badmasti2/HorizonGuard/issues"><b>Report an issue</b></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#performance-at-a-glance">Performance</a> ·
  <a href="#documentation">Features &amp; documentation</a>
</p>

---

<p align="center">
  HorizonGuard is a server-side Minecraft security plugin for HorizonX. It protects hidden resources, storage and player bases from X-ray, ESP and freecam by filtering concealed world information before it reaches each client. The actual world continues to operate normally.
</p>

## Installation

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

### Version compatibility

| Item | Version |
| --- | --- |
| Benchmark build | HorizonGuard 1.1.22 admin build |
| Minimum version for the documented commands | HorizonGuard 1.1.23 |
| Recommended download | [Latest release](https://github.com/badmasti2/HorizonGuard/releases/latest) |
| Minecraft target | Java Edition 26.3 |

The benchmark measures the 1.1.22 admin build specifically; it is not a new measurement of every subsequent release. Check the release notes for any build-specific requirements. The minimum version for all other protection features has not been established here.

<details>
<summary><b>Installation troubleshooting</b></summary>

| Problem | What to check |
| --- | --- |
| `paper_events` is missing | Confirm that your HorizonX build includes the required native component before loading HorizonGuard. |
| DLL does not load | Confirm that the server and DLL are Windows x64 builds, that the DLL is in the server's `plugins` directory, and that an older duplicate DLL is not present. |
| Startup or configuration errors | Check the server console and any logs provided by HorizonX for the relevant error messages. |
| Unsure whether protection is active | Check the startup confirmation, then use `/hgadmin status` on 1.1.23 or later and test concealment with a non-exempt client. |
| Unexpected chunk or visibility behaviour | Check exemptions and configuration, then test potentially conflicting plugins individually on a test server. |
| Problems through ViaProxy | Confirm that the required proxy-side block-entity and lighting filters are configured. |

If the issue persists, include the error messages, versions and reproduction steps when opening an issue.

</details>

<h2 align="center">Performance at a glance</h2>

<table align="center">
  <tr>
    <td align="center" width="25%"><h2>66</h2><b>Benchmark clients</b></td>
    <td align="center" width="25%"><h2>20.00</h2><b>Average TPS</b></td>
    <td align="center" width="25%"><h2>+3.44 ms</h2><b>Additional average tick time</b></td>
    <td align="center" width="25%"><h2>−58.4%</h2><b>Outbound bandwidth</b></td>
  </tr>
</table>

<p align="center"><sub>HorizonGuard 1.1.22 admin build, compared with vanilla HorizonX in one five-minute run per configuration.</sub></p>

<h2 align="center">Documentation</h2>

<p align="center"><sub>Click any section below to expand or collapse it.</sub></p>

<details>
<summary><b>How HorizonGuard blocks leaks</b></summary>

HorizonGuard decides what each player can see using their position on the server. It sends ordinary-looking terrain in place of hidden blocks. The real blocks stay in the world.

| What could leak | What HorizonGuard does |
| --- | --- |
| **Caves and bases through freecam** | Hides underground areas outside the player's view. It looks for enclosed rooms with signs of a build, such as placed blocks or groups of containers. A hidden base looks like solid rock until that player gets close enough or has a clear view inside. |
| **Ores through X-ray** | Sends ordinary rock in place of buried ore. Exposed ore can appear when it has an exposed face and meets the configured distance and visibility requirements. Ore inside a masked area stays hidden with the area. |
| **Chests and spawners through ESP** | Makes hidden containers and spawners look like ordinary blocks and filters the extra block data that could give them away. |
| **Clues through walls** | Filters supported lighting, particles, block activity, mob and locator updates that could give away a hidden room. Directional sounds can still give away their source when enabled. |

</details>

---

<details open>
<summary><b>Features</b></summary>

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

- Filters block-entity metadata and hides mobs inside concealed areas.
- Filters locator updates, supported particles, block events and redstone effects.
- Artificial block-light filtering with optional recurring Night Vision.
- Supported directional audio handling; received positional sound packets can still disclose their source coordinates.
- Optional per-player resource pack support. [Magic Anti Leak 5.3](https://modrinth.com/resourcepack/anti-leak-texturepack/version/DUxyp330) is one option for texture-based location privacy.

All protection operates on outgoing information. The saved world, inventories, mob AI and redstone continue operating normally.

**Gameplay trade-off:** HorizonGuard also prevents some vanilla base-finding methods, such as ender pearl glitches, because preserving these methods would expose information that cheat clients could exploit.

</details>

---

<details>
<summary><b>Performance — 66 clients, 20.00 average TPS</b></summary>

### HorizonGuard 1.1.22 admin build vs vanilla HorizonX

| Server metric | Vanilla, no plugin | HorizonGuard 1.1.22 admin build | Change vs vanilla |
| --- | ---: | ---: | ---: |
| Average tick time | 15.29 ms | 18.73 ms | +22.5% |
| Median tick time | 12.94 ms | 16.42 ms | +26.9% |
| P95 tick time | 33.91 ms | 39.67 ms | +17.0% |
| Average TPS | 20.00 | 20.00 | 0.0% |
| Lowest sampled TPS | 19.80 | 19.52 | −1.4% |
| Average CPU use | 3.26 cores | 3.46 cores | +6.1% |
| Peak sampled CPU use | 6.01 cores | 6.16 cores | +2.5% |
| Average resident RAM | 1,140 MiB | 1,412 MiB | +23.9% |
| Peak sampled resident RAM | 1,696 MiB | 1,987 MiB | +17.2% |
| Outbound bandwidth, average / peak | 10.99 / 27.63 Mbps | 4.57 / 12.63 Mbps | −58.4% / −54.3% |
| Inbound bandwidth, average / peak | 0.065 / 0.070 Mbps | 0.065 / 0.069 Mbps | 0.0% / −1.4% |
| Server GPU activity | None detected | None detected | — |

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

### Test environment and methodology

- AMD Ryzen 7 7800X3D, 16 GiB RAM.
- Same HorizonX engine, fresh worlds with identical seeds, view distance 10 and simulation distance 3.
- Five minutes per configuration; one measured run each.
- 22 stationary underground clients, 22 stationary surface clients and 22 moving into fresh terrain.
- All 66 clients remained connected throughout.

Tick-time percentiles use individual ticks across the full run. Lowest TPS is the lowest 10-second sample. CPU, RAM and GPU measurements cover only the server process; bandwidth covers only benchmark connections.

Vanilla means HorizonX without HorizonGuard, not Mojang's server. These single-run simulated-client results include normal run-to-run variation and do not establish maximum player capacity or long-term stability. Real-world performance may differ.

Pre-generating frequently explored terrain can reduce live chunk-generation costs.

</details>

---

<details>
<summary><b>Configuration and optimisation</b></summary>

Configuration is generated at `plugins/HorizonGuardNative/config.yml`. Legacy `config.cfg` values are carried over where applicable.

Configure protection toggles, reveal distances, disguises, scan budgets, update intervals and visibility behaviour. Valid changes apply live; invalid edits retain the previous working settings. Operators can also run `/hgadmin reload`.

HorizonGuard uses cached block facts and sightline results, bounded scan budgets, batched updates, adaptive background scheduling, prioritised reveals and chunk coverage checks. No dedicated GPU is required.

</details>

---

<details>
<summary><b>Commands</b></summary>

These commands are available in HorizonGuard 1.1.23 and later.

### Optional resource pack setup

1. Open the generated resource-pack settings at `plugins/HorizonGuardNative/resource-pack.json` in your server's plugins folder.
2. Set `url` to a direct HTTPS download for the pack ZIP. Set `sha1` to the optional SHA-1 checksum to verify the download.
3. Save the file, then run `/hgpack on` in-game. You can remove the pack with `/hgpack off`.

### All players

| Command | Description |
| --- | --- |
| `/hgpack` or `/hgpack on` | Offers the configured resource pack to your client. |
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

---

<details open>
<summary><b>Security, limitations and compatibility</b></summary>

HorizonGuard is distributed as a compiled native Windows DLL written in Rust. Its source code is private to make the protection logic less straightforward to study and target, and may be shared with trusted reviewers.

A modified client cannot directly display protected block data that it has never received. The primary security mechanism is server-side filtering, not implementation secrecy; compiled binaries can still be reverse-engineered.

### Known limitations

- Protection depends on configuration, correct filtering and compatibility. No system guarantees the absence of undiscovered bugs or information leaks.
- Some vanilla base-finding techniques, including ender pearl glitches, no longer work as expected.
- Supported positional audio remains audible at normal hearing distances and can disclose sound source coordinates to modified clients.
- Texture-based location privacy depends on players using an appropriate optional resource pack.
- The tested ViaProxy setup requires separate block-entity and lighting filters on the proxy.
- An interaction with an unidentified plugin has previously been observed during chunk-hiding tests. Test plugins that modify chunk data, lighting or entity tracking before deploying to production.

Use the developer testing section below to distinguish tested protections from the intended behaviour described in the feature list.

</details>

---

<details>
<summary><b>Protection testing and information leaks</b></summary>

HorizonGuard has been tested using a feature-rich modified Minecraft client with dedicated ESP and information-leak detection tools.

Testing has covered:

- Freecam and concealed underground terrain and bases.
- X-ray, ore ESP, storage ESP and spawner visibility.
- Block-entity metadata and debug overlays.
- Hidden mob tracking and locator updates.
- Artificial lighting, particles, block updates and redstone effects.

Developer testing has not identified unintended leaks in the successful tests of the protections listed above. Supported positional audio remains an intentional limitation, and texture-based location privacy depends on the optional resource pack.

Supported sounds from hidden bases remain audible within their normal gameplay hearing range to preserve the vanilla experience. Modified clients can still read the source coordinates of positional sound packets they receive.

These are developer-run tests, not an independent security audit. Results apply to the tested configurations and do not guarantee protection against undiscovered bugs or leaks.

### Protection testing matrix

| Protection | Testing status |
| --- | --- |
| Freecam and underground terrain / base concealment | Developer-tested |
| X-ray and ore ESP | Developer-tested |
| Storage ESP and spawner visibility | Developer-tested |
| Block-entity metadata and debug overlays | Developer-tested |
| Hidden mob tracking and locator updates | Developer-tested |
| Artificial lighting and particles | Developer-tested |
| Block updates and redstone effects | Developer-tested |
| Directional audio | Known limitation |
| Texture-based location privacy | Optional resource pack required |

Developer-tested means the protection was included in the reported tests; it does not imply independent verification or exhaustive coverage. No separate partial-pass results have been documented.

</details>

---

<details>
<summary><b>Development and support</b></summary>

**Maintenance mode.** Future work primarily focuses on bug fixes, security issues, compatibility and performance regressions.

Open a [GitHub issue](https://github.com/badmasti2/HorizonGuard/issues) with your HorizonGuard and HorizonX versions, relevant configuration, installed plugins, reproduction steps and logs. Remove private information before sharing logs. Report sensitive security issues privately where possible.

### Credits

- HorizonGuard development and testing.
- [HorizonX](https://github.com/SaphirePay/HorizonX) — native server engine.
- OpenAI Codex and Anthropic Claude — AI-assisted development.
- Magic Anti Leak — optional resource pack.

</details>

---

<p align="center">
  <b>HorizonGuard Native</b><br>
  <sub>Server-side world information protection for HorizonX</sub>
</p>

<p align="center">
  <a href="https://github.com/badmasti2/HorizonGuard/releases"><b>Releases</b></a> ·
  <a href="https://github.com/badmasti2/HorizonGuard/issues"><b>Issues</b></a>
</p>
