# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Murphy's Valentine Mission** — a self-contained pixel art adventure game in a single HTML file (`valentines-game.html`, ~2200 lines). Canvas-based, Stardew Valley-inspired, built for browser with no dependencies or build tools.

## Running & Testing

- **Open in browser**: `open valentines-game.html`
- **Syntax check** (no browser needed): `node -e "new Function(require('fs').readFileSync('valentines-game.html','utf8').split('<script>')[1].split('</script>')[0])"`
- There are no tests, linter, or build system. Manual browser testing is the only verification method.

## Architecture

Everything lives in one `<script>` block inside `valentines-game.html`. The game uses a standard update/draw loop via `requestAnimationFrame`.

### Game Flow (state machine)
`title` → `scene1_intro` → `scene1` → `scene2` → `scene3_intro` → `scene3_card` → `montage` → `ending`

Each state has paired `updateX()` / `drawX()` functions dispatched from the main `update()` and `draw()` functions (~line 2185).

### Major Sections (by line region)
| Section | Purpose |
|---|---|
| Constants & palette (`PAL`) | 32px tiles, 25x19 grid (800x608), color definitions |
| Input system | `keys`/`justPressed` maps, `wasPressed()` with Space/Enter support |
| Pixel font (`FONT_CHARS`) | 5x7 bitmap glyphs, uppercase only (all text runs through `.toUpperCase()`) |
| Sprite functions | `drawMurphy()`, `drawMusen()`, `drawMandkat()`, etc. — pure drawing, no state |
| Dialogue system | Queue-based typewriter with speaker names, advanced via Space/Enter |
| Fade system | Alpha-based transitions with callbacks for scene changes |
| Particle system | Array of `{x, y, vx, vy, life, color}` objects for sparkles/stars |
| Scene 1: Home | Tile map collision, NPC interaction, card pickup mechanic |
| Scene 2: Tivoli Chase | Side-scrolling chase with horizontal scroll offset, dog NPCs, squirrel event |
| Scene 3: Airport + Montage | Cutscene sequence, montage slides with vignettes, ending card |

### Key Conventions
- **Tile collision**: Tiles are 32px. Collision checks use `homeMap[ty][tx]` where non-zero = blocked. Scene 2 uses `scene2Map`.
- **Dialogue data**: Objects with `{text, speaker, italic}` pushed to `dialogueQueue[]`.
- **Montage data**: Objects with `{text}`, `{vignette: name}`, or `{text, heart: true}` in `montageTexts[]`.
- **NPC positions**: Stored as `{x, y}` in pixel coordinates (not tile coords).
- **Scene transitions**: Always use `startFade(callback)` to avoid jarring cuts.

### Characters
| ID | Character | Role |
|---|---|---|
| Murphy | Black doodle dog | Player-controlled protagonist |
| Musen | Louise | Murphy's target — delivers valentine to her |
| Mandkat | Peter | NPC in home scene |
| Uffe | Erika | Energetic NPC, chases Murphy |
| Sheika | Angel chihuahua | Memorial character (appears as angel sprite) |

## Modification Guidelines

- All changes happen in `valentines-game.html`. There are no other source files.
- The pixel font only supports uppercase letters, digits, and basic punctuation. Any new text must work within this charset.
- When adding collision zones, verify that exit paths remain reachable (wall tiles can accidentally block transitions).
- Scene 2 scrolls horizontally — object positions are relative to the world, not the viewport. Draw calls must subtract `scene2Scroll`.
