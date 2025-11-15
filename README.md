# MIPS Platformer Assembly Game

A retro single-screen platformer written entirely in MIPS assembly as the final project for CSCB58 (Winter 2024) at the University of Toronto Scarborough. This project demonstrates low-level graphics rendering, keyboard polling via memory-mapped I/O, state-based gameplay, collision detection, and simple animation — all without a high-level runtime.

> Demo Video: https://drive.google.com/file/d/1iuyiDxy0tpuYqMQSArPMI28lJWRybFHq/view?usp=sharing

## Overview
This game renders a custom level, moving enemy, player avatar, health bars, and win/lose screens directly into a framebuffer mapped at `0x10008000`. All input is polled from the MARS Keyboard & MMIO simulator. Gameplay includes horizontal movement, jumping with gravity, enemy collision that reduces lives, a flag-based win condition, and water / zero-health fail states. A start menu (press `1` to play, `2` to quit) and multiple UI screens (start, win, game over) are drawn from precomputed RGB word arrays.

## Display Configuration
| Setting | Value |
|--------|-------|
| Unit width / height | 8 × 8 pixels |
| Framebuffer dimensions (pixels) | 516 × 516 (approx.) |
| Base address | `0x10008000` |
| Memory layout | Row-major; each 4-byte word is one colored unit (`0x00RRGGBB`) |

> Note: Standard MARS examples often use widths/heights divisible by 256; this project uses a custom dimension (516) defined to match data arrays. If desired, you can adapt to 512 × 512 by trimming or regenerating art assets.

## Core Features (Milestones 1–3)
- Player sprite (multi-layer, >3 units tall).
- Static platforms + ground + hazardous water.
- Enemy entity with horizontal patrol and periodic direction change (cooldown mechanic).
- Gravity and jump arc (cap height = 16 vertical units; prevents jumping off-screen).
- Collision logic:
  - Platform checks block horizontal/vertical movement.
  - Flag collision triggers win screen.
  - Water or zero lives triggers game over.
  - Enemy collision decrements lives and resets state.
- Health / lives display (bars removed as lives decrease).
- Immediate reset (`r`) and quit (`q`).
- Menu screen before play.

## Additional Implemented Features (Milestone 4)
- Moving enemy object (patrol logic with cooldown & direction flip).
- Start menu with selectable actions (Start / Quit).
- Disappearing / dynamic platforms (embedded in pre-rendered map data and updated during play — represented by conditional redraw / sky overwrites).

## Controls
| Key | Action |
|-----|--------|
| `1` | Start game (from menu) |
| `2` | Quit (from menu) |
| `a` | Move left |
| `d` | Move right |
| `w` | Jump (if on/just above platform) |
| `s` | Stop horizontal motion / descend (sets stationary) |
| `r` | Restart (at any time) |
| `q` | Quit program |
| `Enter` | Advance from win / game-over polling loop |

## Memory & State Layout (Selected Offsets)
`game_data` (word array) stores runtime state:
- `+8`  Player location address in framebuffer
- `+12` Enemy location address
- `+16` Enemy facing (0 = left, 1 = right)
- `+20` Player facing (0 = left, 1 = right)
- `+24` Player moving flag (0 = idle, 1 = moving)
- `+28` Jump progress counter (0–16)
- `+32` Enemy dash cooldown / direction change timer
- `+36` Player lives / health units remaining

## Key Routines
- `keyboard_value` – Polls and dispatches key events.
- `handle_move` / `jump_handle` / `gravity` – Movement + vertical physics & collision gating.
- `draw_character` / `undraw_character` – Multi-layer sprite rendering & erasure.
- `draw_enemy` / `enemy_facing` / `enemy_collision` – Enemy AI, direction switching, collision-driven health decrement.
- `start_win_screen` / `start_game_over` – Full-screen bitmap blits for terminal states.
- `render_menu_screen` / `menu_input_loop` – Menu draw and selection loop.
- `unset_one_bar` / `unset_two_bar` – Health bar updates via selective undraw.

## Collision Strategy
Instead of coordinate structs, the game checks colors in memory at addresses relative to the player’s base pointer (e.g., offsets of ±4 horizontally, ±256 vertically for row shifts). Platform and flag detection rely on symbolic color constants (`BROWN`, `FLAG_COLOR`, etc.). This reduces branch depth and keeps performance acceptable in the interpreted environment.

## Running the Game (MARS)
1. Open `game.asm` in MARS.
2. Tools → Bitmap Display:
   - Unit width: 8
   - Unit height: 8
   - Display width: 516 (or 512 if adapting)
   - Display height: 516
   - Base address: `0x10008000`
   - Connect to MIPS.
3. Tools → Keyboard and MMIO Simulator:
   - Connect to MIPS.
4. Assemble (Run → Assemble) then Run → Go.
5. Menu appears. Press `1` to start.
6. Play using controls above; press `r` to restart; on win/game over press Enter to return/restart.

## Screenshots

### Start Menu
![Start Menu](start%20screen.png)

### In-Game
![In-Game](set%20up.png)

### Win Screen
![Win Screen](you%20win.png)

### Game Over
![Game Over](game%20over.png)

## File Structure
```
assembly game/
├── game.asm          # Full source (preamble, data tables, routines, logic)
├── README.md         # This documentation
├── start screen.png  # Start/menu screen capture
├── set up.png        # In-game screenshot
├── you win.png       # Win screen capture
├── game over.png     # Game over screen capture
```

## Building / Modifying
Because this is bare assembly:
- To tweak physics: adjust jump max (`li $t2, 16`) or gravity step (vertical offsets).
- To change enemy speed: modify movement increment (`±4`) or cooldown reset (`li $t0, 18`).
- To add more enemies: duplicate enemy state slots after `game_data` and replicate `draw_enemy` / movement logic.
- To resize display: regenerate bitmap arrays to match new width × height; ensure loops terminate at `MAX_ADDRESS`.

## Performance Notes
- Direct pixel writes minimize overhead—only changed regions are redrawn (player/enemy sprites & bars).
- Input polling is non-blocking except in menu or win/lose loops (explicit polling loop waits for keypress). This preserves deterministic frame pacing.
- Sleep (`syscall 32`) with ~65ms delay stabilizes update rate; tune for smoother motion vs CPU load.

## Potential Future Improvements
- Multiple enemy types with varied movement / acceleration.
- Refined sprite art & color palette compression (grouped patterns to shrink `.data`).
- Double-jump / ladder mechanic (extend vertical movement logic).
- Sound stub (write to another MMIO device / console log representation).
- Level switching: load different `game_rgb` asset banks into framebuffer.
- Automated test harness (Python script driving MARS via command-line for regression on movement state).
- Refactor into macro-driven assembly for readability (parameterized drawing functions).
- Add score system (coins / pickups) + HUD row.

## What I Learned
- Memory-mapped device interaction (keyboard & framebuffer) without syscalls for input.
- Building a tiny game loop & state machine in pure assembly.
- Managing sprite erasure vs full-screen redraw for flicker reduction.
- Using color encoding (`0x00RRGGBB`) as collision metadata.
