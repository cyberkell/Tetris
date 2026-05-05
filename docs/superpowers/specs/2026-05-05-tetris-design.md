# Tetris Clone — Design Spec

**Date:** 2026-05-05
**Stack:** Phaser 3 + TypeScript
**Platform:** Web browser
**Style:** Modern Glow (dark navy, gradient blocks, soft glow effects)

---

## Architecture

Three Phaser scenes, each with one responsibility:

- **PreloadScene** — loads all assets (spritesheets, audio) before entering menu
- **MenuScene** — title screen, high score display, start button
- **GameScene** — all gameplay: board, pieces, input, scoring, audio
- **GameOverScene** — final score, name entry for leaderboard, play again

### File Structure

```
src/
  scenes/
    PreloadScene.ts
    MenuScene.ts
    GameScene.ts
    GameOverScene.ts
  game/
    Board.ts        — 10×20 grid state, line clear logic
    Tetromino.ts    — piece shapes, rotation matrices, colors
    GameLogic.ts    — spawn, move, lock, level/speed progression
  ui/
    ScorePanel.ts   — score, level, lines display
    NextPanel.ts    — next piece preview
    HoldPanel.ts    — hold piece display
  audio/
    AudioManager.ts — music + SFX wrapper around Phaser audio
  main.ts           — Phaser config, scene registration
```

---

## Game Logic

### Board
- 10×20 grid represented as a 2D array
- Each cell is `null` (empty) or a hex color string
- Line clear: scan full rows bottom-up, remove and shift rows down
- Spawn blocked → game over

### Tetrominoes
- 7 pieces: I, O, T, S, Z, J, L
- Each defined as a 4×4 rotation matrix with 4 rotation states
- Colors match the Modern Glow palette (gradient pairs per piece)

### Movement
- Arrow keys: left/right/soft drop
- DAS (Delayed Auto Shift): ~170ms initial delay, ~50ms repeat — holding a key feels responsive
- Hard drop: Space bar (instant lock)

### Rotation
- Super Rotation System (SRS) with standard wall-kick tables
- Prevents pieces getting stuck at walls/floor

### Locking
- Lock delay: ~500ms after piece lands — allows last-moment slides and rotations
- Resets on successful move/rotate while on the floor

### Ghost Piece
- Calculated each frame by projecting current piece downward until collision
- Rendered as faint outlined version of current piece color

### Hold
- Key: C
- Swaps current piece into hold slot
- Can only hold once per piece drop (resets on lock)
- If hold is empty, next piece spawns immediately

### Levels & Speed
- Level increases every 10 lines cleared
- Drop interval: 1000ms at level 1, scaling down to ~50ms at level 20+
- Uses Tetris guideline gravity formula

### Scoring
| Action | Points |
|--------|--------|
| Single | 100 × level |
| Double | 300 × level |
| Triple | 500 × level |
| Tetris | 800 × level |
| Soft drop | 1 per cell |
| Hard drop | 2 per cell |

---

## UI Layout

**Classic 3-Panel:**
- **Left panel**: Hold piece box, Score, Level, Lines cleared
- **Center**: 10×20 game board
- **Right panel**: Next piece preview, High score

---

## Audio

- **Music**: Single looping synthwave/chiptune track, toggle with M key
- **SFX events**: move, rotate, soft drop, hard drop, lock, line clear, Tetris (4-line), level up, game over
- `AudioManager` wraps Phaser's audio system
- All assets preloaded in `PreloadScene`

---

## High Score / Leaderboard

- Top 10 scores stored in `localStorage`
- On game over: if score qualifies, prompt for 3-character name entry
- Displayed on MenuScene

---

## Controls Summary

| Key | Action |
|-----|--------|
| ← → | Move left/right |
| ↓ | Soft drop |
| Space | Hard drop |
| ↑ or X | Rotate clockwise |
| Z | Rotate counter-clockwise |
| C | Hold piece |
| M | Toggle music |
| P | Pause |
