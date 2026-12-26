# Vanilla Extension

![Java Version](https://img.shields.io/badge/Java-21-orange)
![Target](https://img.shields.io/badge/Target-Paper-blue)
![Typewriter](https://img.shields.io/badge/Typewriter-0.9.0--beta--177-purple)

**Vanilla Extension** is a library of **346 entries** for **TypeWriter**, built for **BTC Studio** infrastructure. It bridges standard Minecraft mechanics with the Typewriter engine: react to vanilla events, count them in quests, read the player state and change it.

---

## 🧩 Available Entries

| Family | Count | Examples |
|---|---|---|
| Events | 106 | `bell_ring_event`, `villager_trade_event`, `player_fish_event`, `inventory_click_event` |
| Objectives | 73 | `barrel_open_objective`, `gather_objective`, `level_reach_objective`, `target_hit_objective` |
| Actions | 73 | `heal_action`, `gamemode_action`, `flight_action`, `set_movement_speed_attribute` (26 attribute actions) |
| Audience filters | 45 | `sneaking_audience`, `daytime_audience`, `in_vehicle_audience`, `coordinate_audience` |
| Facts | 26 | `player_health_fact`, `player_level_fact`, `weather_fact`, `time_of_day_fact` |
| NPC activities | 20 | `follow_player_activity`, `patrol_visibility_detection_activity`, `hearing_activity`, `orbit_activity` |
| Other | 3 | `on_player_input`, `on_player_visibility_detection`, `lock_npc_camera_bound` |

The complete catalogue, one page per entry, is in the documentation.

## ⌨️ Placeholders

`weather_fact` also provides a `weather` placeholder. The extension declares no command and no permission.

---

## 📋 Requirements

- **Typewriter** `0.9.0-beta-178`
- Typewriter extensions **Basic**, **Quest**, **Entity** and **RoadNetwork** (declared as dependencies)
- **Paper** (no Folia support is promised)

## ⚙️ Configuration

Nothing is configured in a file: add the entries you need in the Typewriter web panel and link them like any other entry.

## 🛠 Building & Deployment

Requires **Java 21**.

```bash
# Clone the repository
git clone https://github.com/RenaudRl/TypeWriter-VanillaExtension.git
cd TypeWriter-VanillaExtension

# Build the project
./gradlew clean build
```

Output: `build/libs/VanillaExtension-<version>.jar`

---

## 🤝 Credits & Inspiration
- **[TypeWriter](https://github.com/gabber235/Typewriter)** - The engine this extension is built for.
- **[BTC Studio](https://github.com/RenaudRl)** - Maintenance and specialized optimizations.

## 📖 Documentation

Full documentation: [BTC Studio Docs](https://docs.borntocraftstudio.net/extensions/free/vanilla/).

---

## 📜 Licence

**GNU General Public License v3.0 or later** — [LICENSE](LICENSE) — with a
**linking exception** for the Typewriter engine — [LICENSE-EXCEPTION.md](LICENSE-EXCEPTION.md).

| | |
|---|---|
| You may | Run it anywhere, **including on a monetised server**. Study it, modify it, use it as a base, and redistribute it — **even for a fee**. GPLv3 §4 explicitly allows charging for a copy. |
| You must | Publish the complete corresponding source of your version under GPLv3, preserve the copyright notices, and **state that you modified it and when** (§5(a)). |
| You may not | Ship a closed-source or proprietary version, relicense under stricter terms, or strip the attribution and present this work as your own — §8 terminates your rights automatically. |
| Marks | **"Born To Craft"** and **"BTC Studio"** are **not** covered by the GPL. Fork it freely, sell your fork if you like — but **rebrand it**. |

> Reselling this code is legally allowed and practically pointless: whoever buys a
> copy from you receives, under the GPL, the right to redistribute it for free.
> That is the protection — not a clause forbidding sale, which the GPL does not
> permit us to add.

### About Typewriter

This is a **third-party extension**. It uses the public extension API of the
[Typewriter](https://github.com/gabber235/Typewriter) engine by gabber235 and
contains none of its source. Born To Craft Studio is not affiliated with or
endorsed by the Typewriter project.

The engine itself is **not** free software — its licence forbids redistributing
it. **Get it from the Typewriter project, and never redistribute it**, including
inside a fork of this repository.

Full attribution, the statement of modifications required by §5(a), and the
trademark reservation are in **[NOTICE.md](NOTICE.md)**. Read it before
redistributing.

© 2026 Born To Craft Studio.
