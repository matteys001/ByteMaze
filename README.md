# BYTE MAZE 🤖

**A retro maze-chase arcade game that runs in your browser.**
It's a single file: no install, no engine, no internet needed.

Guide **Byte** the robot through a neon maze. Collect every data bit, dodge the glitches, and grab a power core to turn them blue and eat them.

<p align="center">
  <img src="docs/title.png" width="300" alt="Byte Maze title screen">
  &nbsp;&nbsp;
  <img src="docs/gameplay.png" width="300" alt="Byte Maze gameplay: glitches turned blue after a power core">
</p>

---

## ▶️ Play in 3 steps
1. Click the green **Code** button above, then **Download ZIP**.
2. Extract the ZIP.
3. Double-click **`index.html`** and press **Enter**.

It works on Windows, Mac and Linux in any modern browser (Chrome, Edge, Firefox, Safari), and it works offline.

## 🎮 Controls
| Key | Action |
|---|---|
| Arrow keys / WASD | Move |
| Enter / Space | Start |
| P / Esc | Pause |
| M | Sound on/off |
| Swipe | Move (touch screens) |

## 🏆 Scoring
| Item | Points |
|---|---|
| Data bit | 10 |
| Power core | 50 |
| Glitches eaten in one power-up | 200 → 400 → 800 → 1,600 |
| Bonus item (appears twice per level) | 100 to 5,000 |
| Extra life | at 10,000 |

Your high score is saved in your browser.

## 👾 Meet the glitches
Each one hunts you in its own way:

| Glitch | Behaviour |
|---|---|
| 🔴 **GLITCH** | Chases you directly, and speeds up near the end of a level |
| 🟣 **VIRUS** | Tries to get in front of you |
| 🟢 **BUG** | Flanks you, using GLITCH's position |
| 🟠 **LAG** | Chases you from afar, but backs off when close |

They switch between **chasing** and **scattering** to the corners. When you grab a power core they turn **blue** and run. Eat them and they fly home as a little `<>` data packet. Each level makes them faster and shortens power-ups.

## ✨ Features
- Original neon maze with a wrap-around side tunnel
- 4 enemies with their own chase behaviour, plus scatter and frightened modes
- Bonus items, extra life, levels that speed up
- Chiptune sound effects made in code (no audio files)
- Pause, mute, touch/swipe support, saved high score
- One `index.html` file, plain JavaScript and HTML canvas

## 📁 What's in this repo
```
index.html   the whole game
docs/        screenshots for this README
LICENSE      MIT licence
```

## 📜 License
MIT. See [LICENSE](LICENSE).

Byte Maze is an original game inspired by classic 1980s maze-chase arcade games. It doesn't use any characters, names, mazes or artwork from other games.
