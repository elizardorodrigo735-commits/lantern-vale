# 🏮 Lantern Vale · 星灯谷

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/elizardorodrigo735-commits/lantern-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/elizardorodrigo735-commits/lantern-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

A complete, browser-playable **open-world mini game** in a single HTML file.
No dependencies, no build step — open `index.html` and play.

Built for the make.fun bounty **"Make the best open world game"**
(https://make.fun/bounty/best-open-world-game-20261224-0000).

## The story

The valley's 12 Star Lanterns have gone dark, and shadow wisps now hunt
anyone who walks at night. You are the lantern-bearer. Explore the whole
vale — village, orchard, pine forest, river and lake, old ruins, flower
fields, mushroom grove and the mountaintop shrine — relight every lantern,
help the villagers, and return to the shrine to win.

## How to play

| Action | Keyboard | Touch |
|---|---|---|
| Move | WASD / Arrow keys | Virtual joystick |
| Sprint | Shift (uses stamina) | Joystick pushed fully |
| Talk / interact / light lantern | E | ACT button |
| Starlight pulse (repel wisps) | Space | Pulse button |
| Pause | P / Esc | Pause button |

- **Main quest:** relight all **12 Star Lanterns** scattered across the
  2600 × 1900 world. Lit lanterns become safe zones that wisps won't enter.
- **Side quests:** three villagers — 梅阿婆 (Grandma Mei), 渔夫老伯
  (Old Fisher) and 小灯 (Little Lantern) — each ask you to collect items:
  月光草 (moonpetals), 河贝 (river shells) and 星星果 (star fruit).
- **Enemies:** shadow wisps chase you at night. A hit costs a heart;
  drive them off with the starlight pulse or hide in lantern light.
- **Win:** light all 12 lanterns and return to the shrine.
  **Lose:** run out of hearts. Either way you get a results screen with
  time, score and a rating.

## Open-world features

- **Big explorable map** (2600 × 1900, several screens across) with a
  smooth following camera and eight distinct regions
- **Day/night cycle** with dawn, dusk, darkness, lantern light pools,
  fireflies and stars
- **Weather:** random rain showers with visible rain and rain sound
- **Living world:** named NPCs with dialogue and fetch quests, enemy AI
  (wander / chase / flee from light)
- **HUD:** hearts, stamina, lantern count, score, timer, quest tracker
  and a live **minimap**
- **Start / pause / win / lose screens** with scoring and rating
- **Synthesized sound effects** (Web Audio, no audio files)
- **Mobile support:** virtual joystick + ACT + pulse buttons, responsive
  canvas

## Tech

Pure HTML/CSS/JavaScript with Canvas 2D. All art, animation, AI, UI and
sound are generated in code. No external assets, fonts, libraries or
network calls — the whole game is this one `index.html` (~73 KB).

## Run it

Just open `index.html` in any modern browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server
```
