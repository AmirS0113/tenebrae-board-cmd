<div align="center">

<img src="docs/menu.png" alt="Tenebrae Board - main menu" width="760">

# 🎮 TENEBRAE BOARD &nbsp;·&nbsp; CMD EDITION

### Slide. Smash. Clear the board.

A tiny sliding-board puzzle that lives **in your terminal**.<br>
No install, no dependencies - one small file for Windows, macOS and Linux.

[![Download](https://img.shields.io/github/v/release/AmirS0113/tenebrae-board-cmd?style=for-the-badge&color=orange&label=download)](https://github.com/AmirS0113/tenebrae-board-cmd/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-333?style=for-the-badge)
![Levels](https://img.shields.io/badge/levels-9-blue?style=for-the-badge)
![Stars](https://img.shields.io/badge/stars-27-yellow?style=for-the-badge)
![Source](https://img.shields.io/badge/source-closed-red?style=for-the-badge)

**[⬇️ Download](https://github.com/AmirS0113/tenebrae-board-cmd/releases/latest)** &nbsp;·&nbsp; **[🐞 Report a bug](https://github.com/AmirS0113/tenebrae-board-cmd/issues)** &nbsp;·&nbsp; **[📄 License](LICENSE)**

<img src="docs/play.png" alt="Gameplay: a bomb is grabbed" width="760">

</div>

---

## 🕹️ Play in 30 seconds

| | |
|---|---|
| 🪟 **Windows** | unzip, then double-click `tenebrae.exe` (or run it in Windows Terminal / PowerShell / cmd) |
| 🍎 **macOS** | unzip, then in Terminal: `chmod +x tenebrae && ./tenebrae` |
| 🐧 **Linux** | `tar xzf tenebrae-board-cmd_*.tar.gz && ./tenebrae` |

Make the window at least **78 × 22** characters. That's it.

---

## 🧩 Meet the pieces

```
     ▄███▄          ███████           ▄█▄
    ███████         ███████          █████
      ███           ███████         ███████

      WOOD           BRICK            BOMB
```

| | Piece | What it does |
|---|---|---|
| 🌳 | **WOOD** | A big brown tree. It never moves - it is what you have to burn. |
| 🧱 | **BRICK** | A grey block. You push it, and it slides until it hits an edge or another piece. |
| 💣 | **BOMB** | A red pyramid. You push it too - and it burns everything that it stops next to. |

---

## 📜 Rules

1. **Grab** a Bomb or a Brick and **slide** it. It keeps going until it hits an edge or another piece.
2. A **Bomb** that stops beside **Wood** burns all of it. 🔥
3. A **Bomb** and a **Brick** that end up touching **destroy each other**. 💥
4. **Empty the board to win.** Run out of Bombs (or have only Bombs left) and you are stuck.
5. 🚫 **There is no undo.** Think first - `R` restarts the board.

---

## 🏆 Levels

Three tiers, three boards each, **27 stars** to collect. ⭐⭐⭐ = the fewest possible moves, ⭐⭐ = up to 2 extra moves, ⭐ = cleared.

| Tier | Board | Name | ⭐⭐⭐ needs |
|---|---|---|---|
| 🟢 EASY | 1 | Feng Shui | 3 moves |
| 🟢 EASY | 2 | Corner Plate | 4 moves |
| 🟢 EASY | 3 | Twin Spikes | 4 moves |
| 🟡 MEDIUM | 4 | Harbor | 6 moves |
| 🟡 MEDIUM | 5 | Crossroads | 7 moves |
| 🟡 MEDIUM | 6 | Wood Maze | 8 moves |
| 🔴 HARD | 7 | The Pillar | 9 moves |
| 🔴 HARD | 8 | Old Towers | 10 moves |
| 🔴 HARD | 9 | Lighthouse | 13 moves |

Pick any board of a tier from the level picker. Clear all three tiers for the ending.

---

## 🎛️ Controls

| Key | Action |
|---|---|
| <kbd>←</kbd> <kbd>↑</kbd> <kbd>↓</kbd> <kbd>→</kbd> | move the cursor / slide the grabbed piece |
| <kbd>Space</kbd> or <kbd>Enter</kbd> | grab or drop the piece under the cursor |
| <kbd>R</kbd> | retry the board |
| <kbd>S</kbd> or **click the SURRENDER window** | give up on this board |
| <kbd>M</kbd> or **click the sound label** | sound on / off |
| <kbd>Esc</kbd> | back |
| <kbd>Q</kbd> | quit (from the main menu) |

🖱️ The mouse works too: click menu items, the SURRENDER window and the sound label.

---

## 🔊 Sound & game feel

Every action has a sound **and** a visual signal, so the game is fun with the sound off too.

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/boom.png" width="400"><br><sub>💥 destruction: flash, then a white blink</sub></td>
<td align="center"><img src="docs/clear.png" width="400"><br><sub>⭐ perfect clear: the frame blinks gold</sub></td>
</tr>
</table>
</div>

* 🎯 the selected piece gets a **double frame** (green while grabbed)
* 💥 destruction flashes; a **blocked move** or a **dead end** blinks the board red
* ✅ clearing a board blinks it green (gold for 3 stars)
* 🔈 **Windows:** short tones through the system `Beep` call. **macOS:** the built-in system sounds. **Linux:** the desktop sound theme if `canberra-gtk-play`, `paplay` or `pw-play` is installed.
* 🔇 `tenebrae -mute` starts without sound; <kbd>M</kbd> switches it any time. If a sound can't play, the game just carries on quietly.

---

## 🏳️ Surrender

Stuck? Every board has a **SURRENDER** window. Press <kbd>S</kbd> (or click it) and confirm with <kbd>Y</kbd>.
A face appears - a **nerd** 🤓 or a **genius** 🧠, picked at random - to tell you how many moves it *should* have taken.

<div align="center">
<img src="docs/surrender.png" alt="The surrender screen" width="760">
</div>

---

## ⬇️ Download

Get the file for your system from the **[Releases page](https://github.com/AmirS0113/tenebrae-board-cmd/releases/latest)**:

| System | File |
|---|---|
| Windows 10/11 (Intel/AMD) | `tenebrae-board-cmd_v1.1.0_windows_amd64.zip` |
| Windows on ARM | `tenebrae-board-cmd_v1.1.0_windows_arm64.zip` |
| macOS Apple Silicon (M1/M2/M3...) | `tenebrae-board-cmd_v1.1.0_macos_arm64.zip` |
| macOS Intel | `tenebrae-board-cmd_v1.1.0_macos_amd64.zip` |
| Linux x86-64 | `tenebrae-board-cmd_v1.1.0_linux_amd64.tar.gz` |
| Linux ARM64 | `tenebrae-board-cmd_v1.1.0_linux_arm64.tar.gz` |

`SHA256SUMS.txt` lets you verify the download.

### 🛠️ If something looks off

* **Windows SmartScreen** warns (the file is not code-signed): *More info → Run anyway*.
* **macOS** blocks it: `xattr -d com.apple.quarantine tenebrae`, then run it again.
* **Broken boxes or shapes** (very old console font): run `tenebrae -ascii`.
* **"Please enlarge the window"**: make the terminal at least 78 × 22.
* Tested on Linux. The Windows and macOS builds use the same game code with native console and sound calls - if anything looks or sounds wrong, please open an **Issue**.

---

## ℹ️ About

Tenebrae Board is a small puzzle game written in **Go** as a tiny, dependency-free terminal program (about 1 MB download).
**Closed source:** this repository only contains the compiled releases - the source code is not published and is not licensed (see [LICENSE](LICENSE)).

Unofficial fan project; not affiliated with Rockstar Games or Take-Two Interactive.

© 2026 Amir Sela. All rights reserved.
