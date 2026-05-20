# Map Builder Guide

The Map Builder is a full tile-based map editor accessible from the DM machine at `http://localhost:3000/map-builder` (linked from the DM panel header).

---

## Grid

Configure the grid before painting:

| Setting | Range | Default |
|---------|-------|---------|
| Columns | 4–60 | — |
| Rows | 4–40 | — |
| Cell size | 16–96 px | 40 px |

Changes apply without losing painted tiles.

---

## Tile Palette

**50 procedural tile types** rendered from canvas code (no external files) across 10 groups:

| Group | Tiles |
|-------|-------|
| **Ground** | Stone Floor, Wood Floor, Dirt, Cave |
| **Terrain** | Grass, Sand, Snow, Swamp, Lava |
| **Water** | Water, Deep Water |
| **Walls** | Wall, Stone Wall, Ruined Wall, Door, Cave Opening, Pit |
| **Buildings** | Cabin, Ruined Cabin, Tent, Well |
| **Roads** | Road ─ │ + ↗ ↖ ↘ ↙ (corners), Road T-N/S/E/W (11 variants) |
| **Nature** | Tree, Large Tree, Pine, Palm, Hill |
| **Mountains** | Mountain, Scree, Alpine, Earthy, Tundra, Slate |
| **Animals** | Horse, Cow |
| **Effects** | Aura (orange/red/blue), Fire (orange/blue) |

**132 Kenney pixel-art tiles** (K-0000 – K-0131) from the [Kenney Tiny Dungeon](https://kenney.nl/assets/tiny-dungeon) pack, served from `public/assets/tiles/`. Rendered with `image-rendering: pixelated` for crisp scaling.

> Kenney Tiny Dungeon is released under **CC0 1.0 Universal** (public domain). No attribution required.

---

## Tools

### 🖌 Tile Tool

Click or drag to paint tiles from the selected palette entry. Use **Stamp** mode for non-floor tiles.

### 👤 Token Tool

Place token markers on the map:

- **Player tab** — pick a player from your saved roster; their class icon and color are applied automatically.
- **NPC tab** — choose from 25 standard mob types (each with a unique icon and color) or enter a custom label. Tokens auto-number (e.g. Goblin 1, Goblin 2…).

### 🌫 Fog Tool

Click **🌫 Fog** to enter fog-painting mode. The fog layer appears as a dark semi-transparent overlay.

- Paint fog cells by clicking or dragging to reveal or hide individual cells.
- **👁 Reveal All** / **🌑 Hide All** shortcuts appear while fog mode is active.
- **📡 Send Live** broadcasts the built map as a PNG to all connected player screens with live fog applied.
- Mob tokens in fogged cells are automatically hidden from the player view.

### 🎯 Feature Tool

Define named overlay regions (traps, puzzles, reveals, effects) on the map:

1. Switch to the Feature tool.
2. Paint cells onto the map.
3. Click **+ Add Feature from Selection** to open the feature editor.
4. Assign a name, type, color, and optional description.

Feature types and their player animations:

| Type | Player Animation | Notes |
|------|-----------------|-------|
| **Pit** | Cells stagger open with a spreading darkness animation | Permanent reveal |
| **Trap** | Snap/spring flash on cells + screen shake | One-shot style |
| **Puzzle** | Continuous pulsing blue glow; clicking opens a linked sub-map lightbox | Linked map optional |
| **Reveal** | Dark overlay drops away; cells fade into view | Area reveal |
| **Effect** | Sub-type picker: 🔥 Fire / ✨ Sparks / 💥 Explosion / 🌀 Aura — looping animations | Environmental |

Features are saved inside `.map.json` and are invisible on the player screen until the DM triggers them from the Map Control panel.

### 🔧 Object Tool

Place interactive or decorative objects on the map:

1. Switch to the Object tool.
2. Click any cell to open the object editor.

**Object settings:**

| Setting | Options |
|---------|---------|
| Icon | Emoji (e.g. 🪨 🚪 🪵) or tile ID from the builder tile library |
| Size | 0.5× / 0.75× / 1.0× / 1.3× relative to a grid cell |
| Auto-animation | Spin / Sway (horizontal or vertical) / Float — at Slow / Normal / Fast speed |

**Interactive objects** (check *Interactive* to enable):

| Setting | Options |
|---------|---------|
| Interact by | Players / DM only / Both |
| Click action | *Rotate* — rotates by 90°/180°/270° on click |
| | *Slide* — moves from A-state cell to B-state cell (pick B-state on map) |
| Can Reset | A↔B toggle (default) or one-way to B |
| Blocks movement | Flag for future pathfinding |

At runtime, object positions and states are tracked server-side and replayed to reconnecting clients. The DM can drag any object to a new cell directly on the DM map.

---

## Undo / Clear

| Button | Effect |
|--------|--------|
| **↩ Undo** | Steps back one paint action. |
| **🗑 Clear** | Resets the entire canvas. |

---

## Saving a Map

Click **💾 Save Map** to open the save dialog:

1. Enter a filename.
2. By default, saving does **not** add the map to a scene. Check **Add to scene list** only when you want it to appear in the DM panel.
3. When adding to a scene, the **Area** and **Scene label** dropdowns show existing areas/scenes. Choose **＋ New…** to create a new one.
4. Saving the same image path to an area it already belongs to is silently de-duplicated.

The map is exported as a PNG to `public/assets/maps/`. A `.map.json` file is saved alongside it with the full editable state (tiles, tokens, fog, features, objects).

---

## Opening a Map for Editing

Click **📂 Open Map** — two tabs:

| Tab | Contents |
|-----|---------|
| **🗂 Builder Maps** | Maps saved from the builder (have a `.map.json`). Restores tiles, tokens, labels, fog, features, and objects exactly. |
| **🖼 Any Image** | Every image in `public/assets/maps/`. Opens it as a background on a blank grid — add tiles, features, fog, and overlays on top, then save as a new builder map. |

---

## Feature Overlay on DM Map

When a map with builder features is loaded in the DM panel:

- Feature cell boundaries are shown as dashed outlines in each feature's color on both the fog map preview and the token map.
- Triggered feature cells fill solid so the DM can see exactly what players see without needing a second screen.
- The **🎯 Map Features** section in the Map Control panel shows ⚡ Trigger and ↩ Reset buttons per feature.
- Puzzle features with a linked sub-map also show a **🗺 Sub-map** button that opens the image in a fullscreen DM lightbox.
