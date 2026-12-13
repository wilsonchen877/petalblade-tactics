# 🌸 Petalblade Tactics

[![make.fun competition](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600) [![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/wilsonchen877/petalblade-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600) [![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/wilsonchen877/petalblade-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

A complete, original turn-based tactics game in **one self-contained HTML file**.
Four cute cat knights defend Blossom Valley's picnic from six mischievous
tanuki bandits on a hand-drawn storybook tile map.

**Play:** open `game/index.html` in desktop Chrome (or any modern browser).
It runs fully offline — zero network requests, no external assets or fonts.
All art is drawn on canvas; all sound is WebAudio oscillators.

## How to play

- **Objective:** defeat all 6 tanuki bandits before your 4 cat knights fall.
- **Click a cat** to select it — **blue tiles** show where it can move
  (with a dotted path preview on hover), **red tiles/rings** show enemies
  it can strike from its current position.
- **Click a blue tile** to move there, then **click a red enemy** to open the
  **damage forecast** (damage, hit %, HP before/after, counterattack) and
  confirm with **Attack!** Enemies counterattack if you are in their range.
- Each cat acts once per Player Phase. Press **End Turn** and the bandits
  take their Enemy Phase — they advance on your cats, prefer cover, and
  gang up on your weakest unit.
- **Wait** ends a cat's turn in place. **Undo Move** (or `U`) takes back a
  move before attacking. Victory shows turns used and a 1–3 star rating;
  defeat offers a retry. **Restart** is always available.

## Your squad

| Cat | Class | Role | Special |
|---|---|---|---|
| Sir Biscuit | ⚔️ Sword Cat | Front-line tank, range 1 | **Brave Heart** — +3 damage below half HP |
| Pip | 🏹 Archer Cat | Sniper, range 2–3 | **Piercing Arrow** — ignores forest/village defense |
| Mochi | 🔮 Mage Cat | Burst damage, range 1–2 | **Petal Splash** — enemies beside the target take 3 |
| Pudding | 💗 Healer Cat | Support, range 1–2 | **Warm Milk** — click a hurt ally in range to heal 10 HP |

The bandits field melee bandits, pebble slingers (range 2), a leaf-magic
trickster (range 1–2), and Big Mame, a very tough brute.

## Terrain (10×8 map)

- 🌸 **Cherry forest** — costs 2 movement, +2 defense, attackers hit less often
- ⛰️ **Hill** — costs 2 movement, +1 defense, +2 attack and better aim from the top
- 🏠 **Village** — +2 defense and heals 6 HP at the start of your turn
- 🌊 **River** — impassable; cross only at the 🌉 **bridge** (the chokepoint!)
- 🌿 **Meadow / path** — plain ground, cost 1

## Controls

| Input | Action |
|---|---|
| Mouse click | Select unit / move / target enemy or ally |
| Arrow keys + Enter | Move cursor and confirm (full keyboard play) |
| `E` | End turn |
| `Esc` | Cancel forecast / deselect |
| `U` | Undo move (before attacking) |

## Features

- Turn order panel (sorted by speed), selected-unit card with portrait,
  stats and ability, battle log, phase banners (Player/Enemy Phase + turn
  counter), HP bars, floating damage numbers, lunge attack animations,
  screen shake, falling cherry petals, animated river sparkle
- Enemy AI: pathfinds around the river, seeks attack positions, prefers
  forest/hill cover, targets your weakest reachable cat
- **Normal** and **Hard** difficulty (bandits get +6 HP, +2 ATK)
- Sound effects via WebAudio (select / move / hit / miss / heal / victory)
- Demo staging for screenshots: `?demo=1` mid-battle with ranges +
  damage forecast, `?demo=2` enemy phase, `?demo=3` victory screen

## Files

- `game/index.html` — the entire game (inline CSS + JS, canvas rendering)
- `screenshots/` — 1280×800 renders of the demo scenes and start screen
