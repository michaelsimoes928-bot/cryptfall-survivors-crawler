# Cryptfall — Survivors Floor Crawler

A zero-dependency, single-file HTML5/Canvas/JavaScript reverse bullet-hell (survivors-style) floor-crawling dungeon game.

## Play / Embed

Open [`survivors-floor-crawler.html`](./survivors-floor-crawler.html) directly in any desktop or mobile browser. No build step, server, or external CDN dependencies are required.

## Highlights

- **Controls:** `WASD` / `Arrow Keys` on desktop, or a **floating anywhere-touch virtual joystick** + `ACT` button on mobile (portrait & landscape supported).
- **Procedural Floors & Zelda-Style Exploration:** BFS-verified reachable dungeons with safe spawn buffer, shadow-casting fog-of-war + minimap, mandatory **Boss Key** & locked **Boss Door**, **Dungeon Map**, persistent **Regular Keys** for bonus vaults, rare cracked-wall secret rooms (`0–1`/floor), and rare optional mini-bosses (`0–1`/floor).
- **Auto-Fire Stacking Arsenal:** Starter Pistol (`2`-shot burst every `3.0s`), Scatter Shotgun, Orbiting Blades, Homing Missiles, Prism Laser, and Ricochet Chakram — all firing simultaneously on independent cooldowns with per-weapon damage/DPS tracking and dynamically weighted level-ups.
- **Unique Floor Bosses & Inter-Floor Shop:** 4 distinct telegraphed boss archetypes with Phase 2 at 50% HP, Boss Reward Chest, unlocked stairwell, and an inter-floor Sanctuary Shop.
