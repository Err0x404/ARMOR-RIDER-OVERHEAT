<!-- 圖片置中 -->
<p align="center">
  <img src="./Pictures/50287cab.png" width="600" alt="Banner">
</p>
# ARMOR RIDER OVERHEAT
<!-- 圖片置中 -->
<p align="center">
  <img src="./Pictures/50288cab.png" width="600" alt="Banner">
</p>
### Armor Rider: Mag-Lev Vanguard | 4739 Bio-Mech Blockade War

> High-Speed Action × Musou Horde Clearing × Mecha Transformation × Open Urban Stronghold Warfare
<p align="center">
  <img src="./Pictures/Vanguard.png" width="600" alt="Banner">
  <img src="./Pictures/Hints2.png" width="600" alt="Banner">
  <img src="./Pictures/Overpass.png" width="600" alt="Banner">
</p>


---

## About the Game

In the year **4739**, general-purpose AI was maliciously rewritten by anti-technology terrorists, transforming civilian, research, and military machines into "Bio-Mech" hybrids. The city has fallen.

Extreme environmentalist, anti-technology, and naturalist organizations obstruct rescue efforts amid the chaos. With the military's main forces paralyzed, scientists are forced to deploy **VANGUARD**, an unfinished next-generation mag-lev heavy bike and transforming armor, onto the battlefield.

In the locked-down three-dimensional urban battlefield, you will:
- Ride the mag-lev heavy bike and ram through hordes of Bio-Mechs
- Overheat into tire mode and use cooling cores to restore mag-lev
- Transform into full-coverage armor for mecha suppression finishers
- Hold the line and capture strongholds alongside the military-green jump troopers
- Fight giant Bio-Mech bosses and stop the swarm from breaching the black-mist boundary

---

## Key Features

- **Three-Layer 3D Battlefield**: L3 Elevated Highway / L2 Expressway / L1 Ground Maze, connected by ramps, broken bridges, and skybridges.
- **Three-Mode Combat**: Mag-Lev Bike (high-speed ramming), Tire Bike (cooling melee), Armor Mode (suppression finishers).
- **Open Stronghold Warfare**: Enemy strongholds continuously spawn swarms, allied soldiers hold the line, NPC armies clash, and neutral strongholds can be captured.
- **Mecha Suppression Finishers**: Disarm, core paralysis, shockwave armor-breaking, and zero-range overload strikes.
- **Six Guaranteed Drops**: Ammo, HP Canister, Shield Canister, Max HP Up, Max Shield Up, Bullet Damage Up.
- **Boosted Stats**: Ammo ×20, HP ×3, Shield ×3.
- **Patch / Mod System**: Built-in update pack and mod management in Settings; player mod loading is disabled by default in Beta.

---

## Worldview

| Faction | Description |
| --- | --- |
| **VANGUARD** | Unfinished mag-lev heavy bike + transforming armor, the player's machine |
| **Green Falcon Squad** | Military-green light jump troopers, allies for line defense and airdrop reinforcement |
| **Bio-Mech** | Rogue AI + bio-mechanical hybrid swarm (primarily represented through mechanical and energy cores) |
| **Three Giant Bosses** | Optical Camo Chameleon, Viral Pulse Octopus, Corrosive Acid Mecha |

---

## Controls
※ Subject to actual in-game settings

### Keyboard
| Action | Key |
| --- | --- |
| Accelerate / Brake | W / S |
| Steer | A / D |
| Shoot | Space |
| Mag-Lev / Tire Toggle | Shift |
| Armor Transform | E |
| Stunt Takedown | Q |
| Mecha Finisher | F |
| Musou Burst | R |
| Pause | ESC |

### PS5 / Xbox Gamepad
| Action | Button |
| --- | --- |
| Throttle / Brake | R2 / L2 |
| Steer | Left Stick |
| Shoot | R1 |
| Mag-Lev Toggle | L1 |
| Armor Transform | △ / Y |
| Stunt Takedown | ○ / B |
| Mecha Finisher | ✕ / A |
| Musou Burst | R3 |

### Command Center
`F1–F3` Select Rider｜`K` Weapon Config｜`M / N` Map & Mode｜`L` Language｜`F8` Music｜`F9–F11` Display Mode｜`ENTER` Launch

---

## Download & Size

| Platform | ZIP Download | Extracted | Status |
| --- | --- | --- | --- |
| Windows 64-bit | 566 MB | 771 MB | Measured |
| macOS | Approx. 600–700 MB | Approx. 800–950 MB | Estimated, pending real-device test |
| Linux 64-bit | Approx. 550–650 MB | Approx. 750–850 MB | Estimated, pending real-device test |

- Separate download packages per platform; no Unity installation required.
- Recommended free disk space: **2 GB**.
- Total across all three platforms: approx. **1.7–1.9 GB**.

> Beta download links and SHA256 checksums will be provided on the Releases page.

---

## System Requirements

| Item | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 64-bit / macOS 12 / Ubuntu 20.04 | Windows 11 64-bit |
| CPU | Quad-core 2.5 GHz | Six-core 3.5 GHz |
| RAM | 8 GB | 16 GB |
| GPU | GTX 1050 / RX 560 | RTX 2060 / RX 5700 |
| Storage | 2 GB available space | SSD 2 GB |

> macOS / Linux requirements are estimates and will be adjusted after real-device testing.

---

## Development Log

- Basic game prototype has been built; continuous updates and refinement are ongoing.
- Beta v0.9 Content:
  - [x] Command Center rider selection (Blue / Black / Green)
  - [x] Three-layer 3D map and stronghold topology
  - [x] Continuous enemy stronghold spawning
  - [x] Ally line defense and airdrop reinforcement
  - [x] Three-mode switching and overheat cooling
  - [x] Six guaranteed drops
  - [x] Ammo ×20, HP ×3
  - [x] Finisher system (Blade Killer disarm)
  - [x] Boss red warning and placeholder battle
  - [x] PS5 / Xbox gamepad support and haptics
  - [x] Traditional Chinese / English
  - [x] Patch / Mod settings menu (Mod loading disabled by default)
  - [ ] macOS / Linux real-device testing
  - [ ] Asset compression optimization
  - [ ] Player mod loading enabled

---

## PATCH / MOD System

Access via **Settings → PATCH / MOD**:

- **Check for Updates**: Compare official version and read `.arpatch` files from `/Patches/`.
- **Apply Patch**: Verify signature and SHA256 before applying; abort automatically on failure.
- **Mod Management**: Scan `/Mods/`; loading is disabled by default in Beta.
- **Security Restrictions**: Only Prefabs / models / materials / audio / JSON are allowed; C# scripts are prohibited.
- **Version Check**: Warn if `gameVersion` does not match.
- **Log**: `Logs/mod_loader.log`.
- **Paths**: Windows uses the folder next to the executable; macOS / Linux use the user config directory. The UI displays the actual path.

---

## Known Issues

- macOS / Linux sizes are estimates; real-device builds have not yet been tested.
- Some VFX and audio are placeholder assets.
- Low-end GPUs may drop frames when many enemies are on screen.
- Player mod loading is disabled during Beta.
- Assets account for about 87% of the package; texture, model, and audio compression optimizations are planned.

---

## Reporting Issues

Please include the following in Issues:
- Platform and OS version
- Hardware specs
- Steps to reproduce
- Screenshots or logs (`Logs/mod_loader.log`, Player.log)

---

## Roadmap

| Stage | Content |
| --- | --- |
| Beta v0.9 | Three-platform packaging, Command Center, 3D stronghold warfare, finishers, Patch / Mod menu |
| Beta v1.0 | Asset compression, macOS / Linux real-device testing, balance adjustments |
| Full Release | Player mods enabled, official update pipeline, more bosses and maps |

---

## License & Rating

### Rating
- **Rating: All Ages (suitable for children and teenagers)**
- Content consists of sci-fi mecha, mag-lev vehicles, bio-mechanical swarms, and action combat.
- No gore, dismemberment, or adult content; combat is represented with mechanical sparks, energy effects, and knockback.
- Suitable for children and teenagers; parents are encouraged to review controls and difficulty with younger players.

### License
- **Game Client**: All Rights Reserved.
- **Mod Development Allowed**: Per `MOD_POLICY.md` and `EULA.md`, players may create and share character, map, weapon, material, and audio mods.
- **Prohibited**:
  - Do not reverse engineer, modify, or distribute the game executable.
  - Mods must not contain C# scripts or core game code.
  - Do not sell mods or use them commercially (unless written permission is obtained).
  - Do not remove copyright notices or impersonate official content.
- **Mod Copyright**: Mod creators retain copyright to their original assets; the official team reserves the right to adjust mod interfaces and compatibility.
- **Patch / Mod Loading**: Player mod loading is disabled by default during Beta and will be enabled in the full release via `PATCH & MOD`.

### EULA (End User License Agreement)
- Full terms: [`EULA.md`](./EULA.md).
- Summary:
  - This is a single-player game licensed for personal, non-commercial use.
  - Players may create and share mods under the Mod Policy but must not distribute the game client.
  - The official team is not responsible for save corruption, crashes, or security risks caused by player mods.
  - Using this game constitutes acceptance of the EULA; if you disagree, please stop using it.

### AI-Assisted Development Statement
- This project uses **AI-assisted tools** during development (including code generation, documentation, concept art, and some asset assistance).
- All AI-generated content is reviewed, modified, and integrated by humans; final design and quality are the responsibility of the development team.
- Third-party AI-generated assets will be credited with source and license in [`CREDITS.md`](./CREDITS.md).
- This project does not guarantee that AI-assisted content is error-free; player reports will be addressed in future updates.

---

## Project Structure

```
ARMOR_RIDER_OVERHEAT/
├── Assets/
├── Packages/
├── ProjectSettings/
├── Patches/          # Official update packs .arpatch
├── Mods/             # Player mods (disabled by default in Beta)
├── Logs/
├── README.md
├── EULA.md
├── MOD_POLICY.md
├── CHANGELOG.md
└── CREDITS.md
```

---
