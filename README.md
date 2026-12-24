# Emberfall Vale

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000) [![rank](https://make.fun/badge/best-open-world-game-20261224-0000/jiucheng-lin/emberfall-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000) [![reward](https://make.fun/badge/best-open-world-game-20261224-0000/jiucheng-lin/emberfall-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

An open-world adventure in a single offline HTML file. Explore a 2600×1900 vale of
villages, pine woods, desert, snowfields and a lake under a full day/night cycle.
Take three quests from the villagers: gather 12 fallen Star Shards, fell 6 slimes
plaguing the roads, and light the 3 shrines at the edges of the world.

## Play

Open `game/index.html` in a desktop browser — no network, no build step.
Or run `node serve.ts` and open http://localhost:8080.

- **WASD / arrows** — move
- **Shift** — sprint (stamina)
- **Space** — sword attack
- **E** — talk to villagers / light shrines
- **P** — pause

Features: five biomes, procedurally scattered forest, a village with named NPCs
and quest dialogue, roaming slime enemies with health bars, collectible shards,
a live minimap with quest markers, hearts + stamina HUD, dawn/dusk/night lighting,
and synthesized WebAudio sound. Everything is drawn in code on canvas.

## Build dossier

`MAKEFUN_OUTPUT_DIR=out node main.ts` copies `game/` and `screenshots/` and writes
`dossier.json` via the kit's `vendor/makefun-game.ts` (unchanged).

MIT licensed. Entry for make.fun's "Make the best open world game".
