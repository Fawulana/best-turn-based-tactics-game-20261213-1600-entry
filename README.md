# 🏮 Lanterns of the Ashen Tide

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Fawulana/best-turn-based-tactics-game-20261213-1600-entry/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Fawulana/best-turn-based-tactics-game-20261213-1600-entry/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

A complete, original **turn-based tactics campaign** that plays offline in a desktop browser — no downloads, no network, no libraries. Six lantern-keepers hold a drowning coast against the Ashen Tide, the drowned court that came ashore wearing the faces of the lost.

![Title and campaign](screenshots/1-title.jpg)
![Mid-battle forecast](screenshots/2-battle.jpg)

## The campaign

Four hand-built missions, each with its own objective:

1. **Embers on the Shore** — rout every husk that climbs out of the sea.
2. **The Sunken Shrine** — cross the old bridge and seize the glowing shrine.
3. **Hold the Great Lantern** — survive six rounds of surging waves while the tide batters the lantern itself.
4. **The Ashen Regent** — defeat the Voice of the Drowned Court, who enters a summoning **second phase** below half health.

Progress unlocks missions on the campaign screen and is remembered between visits.

## Tactics, properly

- **Initiative turn order** — every unit acts in speed order, shown on the turn-order ribbon; keepers and tide interleave.
- **Move + act in any order** — blue reachable tiles respect terrain cost and blockers (Dijkstra movement); red targets show attack range.
- **Damage forecast before every strike** — hit %, damage, crit chance, lethal warning, and the counterattack you would eat. Click again to commit.
- **Terrain that matters** — pinewood cover (+2 DEF, +20 evade), high ground, tide marsh, deep water, ruined walls, bridges, and lantern shrines that heal and shelter.
- **Six keeper classes**, each with a signature ability on cooldown: Knight *Bulwark*, Archer *Arrow Rain*, Mage *Ember Nova* (3×3), Healer *Mend*, Scout *Venom Step* (dash + poison), Warden *Tidewall* (knockback slam).
- **Five tide kinds + a boss** — husks, poison spitters, wreck brutes that knock you back, fog wraiths that ignore terrain, ash cultists with area hexes, and the two-phase Regent.
- **An enemy AI that plays to win** — it scores every reachable tile × attack, prefers kills, values cover, uses area abilities when they pay, and goes for the Great Lantern.
- Poison, shields, criticals, counterattacks, floating damage, particles, screen shake, a battle log, and WebAudio sound (mutable) — all drawn and synthesized in code, zero external assets.

## How to play

- **Mouse:** click your active keeper, then a blue tile to move or a red foe to see the forecast; click again to strike. Buttons for Move / Attack / Ability / End.
- **Keyboard:** WASD or arrows move the cursor, `Enter` selects, `1` Move, `2` Attack, `3` Ability, `4`/`Space` end activation, `Tab` inspect units, `Esc` cancel, `M` mute.

## Run it

```sh
node serve.ts          # then open http://localhost:8080
# or simply open game/index.html in a desktop browser — it is fully offline.
```

Screenshot scenes (deterministic): `game/index.html?shot=title|battle|ability|boss&seed=1` — see `shots.json`.

The make.fun entry point copies `game/` and `screenshots/` to the output directory and writes `dossier.json`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `game/index.html` — the whole game: engine, AI, painterly canvas rendering, UI (vanilla, offline).
- `main.ts` — Node 22 entry point; `vendor/makefun-game.ts` — vendored make.fun dossier library, unchanged.
- `screenshots/` — four real renders of the game's own code.
- `serve.ts` — tiny local static server for play-testing.

MIT licensed — see `LICENSE`.
