# Tenebrae Board - CMD edition

A light, fast sliding-board puzzle that runs **in your terminal** - Windows, macOS and Linux, one small file, nothing to install.

Slide Spikes and Stacks across a 4x4 board, smash the Plates, clear the board in as few moves as you can.
Three tiers (EASY / MEDIUM / HARD), nine boards, three stars each.

```
   TENEBRAE BOARD                                                 CMD EDITION

    ┌───────┬───────┬───────┬───────┐     EASY  1/3
    │ █████ │       │       │ ▄▄▄▄▄ │     Feng Shui
    │ █████ │       │       │ █████ │
    │ █████ │       │       │ ▀▀▀▀▀ │     MOVES  0
    ├───────┼───────┼───────┼───────┤     BEST   3
    │       │ █████ │       │       │
    │       │ █████ │       │       │     ARROWS  move / slide
    │       │ █████ │       │       │     SPACE   grab / drop
    ├───────┼───────┼───────┼───────┤     R       retry level
    │       │       │   ▲   │       │     M       back
    │       │       │  ▲▲▲  │       │
    │       │       │ ▲▲▲▲▲ │       │
    ├───────┼───────┼───────┼───────┤     ┌──────────────────────────┐
    │   ▲   │       │       │ ▄▄▄▄▄ │     │ [S]  S U R R E N D E R   │
    │  ▲▲▲  │       │       │ █████ │     └──────────────────────────┘
    │ ▲▲▲▲▲ │       │       │ ▀▀▀▀▀ │
    └───────┴───────┴───────┴───────┘

    Clear the board.
   no undo - think first!
```

## Download

Grab the file for your system from the **[Releases](../../releases)** page:

| System | File |
|---|---|
| Windows 10/11 (Intel/AMD) | `tenebrae-board-cmd_v1.0.0_windows_amd64.zip` |
| Windows on ARM | `tenebrae-board-cmd_v1.0.0_windows_arm64.zip` |
| macOS Apple Silicon (M1/M2/M3...) | `tenebrae-board-cmd_v1.0.0_macos_arm64.zip` |
| macOS Intel | `tenebrae-board-cmd_v1.0.0_macos_amd64.zip` |
| Linux x86-64 | `tenebrae-board-cmd_v1.0.0_linux_amd64.tar.gz` |
| Linux ARM64 | `tenebrae-board-cmd_v1.0.0_linux_arm64.tar.gz` |

`SHA256SUMS.txt` lets you verify the download.

## Run

* **Windows:** unzip, then double-click `tenebrae.exe`, or run it from **Windows Terminal / PowerShell / cmd**.
  If SmartScreen warns you (the file is not code-signed), choose *More info -> Run anyway*.
* **macOS:** unzip, open Terminal and run `chmod +x tenebrae && ./tenebrae`.
  If Gatekeeper blocks it: `xattr -d com.apple.quarantine tenebrae` and run again.
* **Linux:** `tar xzf <file>.tar.gz && ./tenebrae`

The window needs to be at least **78 x 22** characters.
If the board looks broken (very old console font), run `tenebrae -ascii`.

## Controls

| Key | Action |
|---|---|
| Arrow keys | move the cursor / slide the grabbed piece |
| Space / Enter | grab or drop the piece under the cursor |
| R | retry the level |
| **S** or **click the SURRENDER window** | give up on this board |
| M / Esc | back |
| Q | quit (from the main menu) |

The mouse works too: click menu items and the SURRENDER window.

## Rules

* **Plate** - never moves. **Spike** and **Stack** - you push them; a pushed piece slides until it hits an edge or another piece.
* A Spike that stops beside Plates destroys all of them.
* A Spike and a Stack that end up touching destroy each other.
* Win by emptying the board. **There is no undo** - think first, `R` restarts the level.
* Stars: 3 = fewest possible moves, 2 = up to 2 extra moves, 1 = cleared.

## Surrender

Stuck? Every level has a **SURRENDER** window. Press `S` (or click it), confirm with `Y`,
and a face appears - a nerd or a genius, picked at random - to tell you how many moves it *should* have taken.

```
                   ┌────────────────────────────────────────┐
                   │         S U R R E N D E R E D          │
                   └────────────────────────────────────────┘
                              _.-"""""""""""""-._
                            .'                   '.
                           /                       \
                          |   .-------. .-------.   |
                          |   |       | |       |   |
                          |   |   O   |-|   O   |   |
                          |   |       | |       |   |
                          |   '-------' '-------'   |
                          |            ^            |
                          |      \___________/      |
                          |          |_|_|          |
                           \                       /
                            '.                   .'
                              '-._____________.-'

                    "Well, ACTUALLY, it only takes 3 moves."
              You gave up after 0 move(s). The shortest way is 3.

                                 press any key
```

## About

Tenebrae Board is a small puzzle game written in Go as a tiny, dependency-free terminal program.
**Closed source:** this repository only contains the compiled releases - the source code is not published and is not licensed (see [LICENSE](LICENSE)).

Unofficial fan project; not affiliated with Rockstar Games or Take-Two Interactive.

(c) 2026 Amir Sela. All rights reserved.
