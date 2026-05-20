# Token System

Tokens are colored markers placed on the active map. They appear on the DM map, all player screens, and the projector simultaneously.

---

## Token Shape

```js
{
  id: string,           // unique identifier
  x: number,           // 0–1 fraction of rendered image width (letterbox-corrected)
  y: number,           // 0–1 fraction of rendered image height (letterbox-corrected)
  type: 'player' | 'mob' | 'item',
  label: string,       // display name (e.g. "Goblin 2", "Elara")
  color?: string,      // hex color for the dot
  cls?: string,        // player class (player tokens)
  mobType?: string,    // mob type key (mob tokens)
  itemType?: string,   // item type key (item tokens)
  conditions: [],      // array of active conditions
  hidden?: boolean,    // true = invisible to players
  dead?: boolean       // true = 💀 red ✕ overlay
}
```

`x` and `y` are normalized fractions (0–1) of the rendered image dimensions after letterbox correction, so positions remain accurate regardless of browser window size or image fit mode.

---

## Token Types

### 🟢 Player Tokens

- Type: `player`
- Color and icon come from the player roster (`seeds/players.json`).
- Class icons: 🗡️ Rogue, 🛡️ Fighter, 🔮 Sorcerer, ✨ Wizard, 🌿 Druid, ⚔️ Barbarian, etc.
- The logged-in player can drag their own token; all other player tokens are locked for them.
- A 🟢 indicator in the DM token list shows which players are currently logged in.

### 🔴 Enemy / Mob Tokens

- Type: `mob`
- 25 standard monster types (Goblin 👺, Dragon 🐉, Skeleton 💀, Vampire 🧛, Orc 💪, etc.) each with a distinct icon and color.
- Also supports a **Classes** optgroup (Rogue, Wizard, Fighter, etc.) for humanoid NPCs.
- Tokens auto-number: placing three Goblins produces Goblin 1, Goblin 2, Goblin 3.
- **Named enemies** — optional Name field when placing an enemy token. Deduped with a counter suffix if multiple are placed (e.g. *Glasstaff*, *Glasstaff 2*).

### 🔵 Friend / Unknown Tokens

- Simple optional name text field; no mob type picker.
- Color: 🔵 Friend, 🟡 Unknown.

### 📦 Item Tokens

- Type: `item`, `itemType` field.
- Square shape with gold border and emoji icon.
- Never targetable by players; never added to initiative.
- Hidden automatically by fog of war.
- 20 item types: Chest, Gold, Sword, Shield, Potion, Scroll, Bow, Staff, Dagger, Amulet, Ring, Helmet, Boots, Gloves, Spellbook, Bomb, Key, Gem, Bag, Unknown.

---

## Token Placement

### Placement Modes

Token placement starts in **🚫 Off** mode by default — no tokens are placed accidentally when loading a map. Click a color to activate placement; click the active color again (or **🚫 Off**) to disable it.

### Add Party (one-click)

When 🟢 Player color is active, click **🧑‍🤝‍🧑 Add Party** then click anywhere on the map to place all party members in a compact grid centered on that point with no overlapping. Existing tokens are moved rather than duplicated.

### 👥 Move Party (group move)

A **👥 Move Party** toggle appears in the token header:

- While active, click any player token dot to select/deselect it (gold highlight).
- **☑ All Players** selects every player token; **✕ Clear** deselects all.
- Lasso-drag on empty map space to box-select multiple tokens.
- Dragging any selected token moves the entire selection by the same delta, keeping relative positions.
- The button label shows a count of selected tokens, e.g. *👥 Move Party (3)*.

---

## Invisibility Toggle

Every token has an eye button in the TOKEN PLACEMENT list (and in the sidebar "Tokens on Map" section):

| State | Icon | Behavior |
|-------|------|----------|
| Visible | 👁️ | Token renders normally on player screens (default). |
| Hidden | 🙈 | Token is skipped entirely on player screens. DM sees it at 35–45% opacity with a purple border and 🙈 badge. |

Toggle is also accessible via the **right-click context menu** on any token dot on the DM map.

---

## Death / KO State

Each token row in the TOKEN PLACEMENT list has a **💀/💚** button:

| State | Icon | Behavior |
|-------|------|----------|
| Alive | 💚 | Normal rendering (default). |
| Dead / KO | 💀 | A red ✕ overlay is drawn over the token on the DM map and all player screens. |

Toggle is also available via the right-click context menu.

---

## Right-Click Context Menu

Right-clicking a token dot on the DM map opens an inline context menu with:

- Toggle visibility (👁️ / 🙈)
- Toggle death (💀 / 💚)
- Remove token (✕)
- Jump to that token's initiative entry

---

## Condition Rings

When a combatant in the initiative tracker has active conditions, their map token displays colored rings:

- 🟢 Green ring — buff
- 🔴 Red ring — debuff
- Multiple conditions stack as concentric rings outward.
- Rings update instantly when conditions are added, removed, or expire on turn advance.
- The token list below the DM map shows condition badges with icon, name, and rounds remaining.
- **💫 Rings: ON/OFF toggle** — show or hide rings on player/projector screens without affecting the DM view.

---

## Movement Lock

- **Per-player lock** — each player token row in the DM token list has a 🔒/🔓 button.
- **🔒 Lock All** — locks every player at once; click again (**🔒 All Locked**) to unlock all.
- Lock state is enforced server-side — a locked player's `move-player-token` messages are silently dropped.
- Locks persist until the DM unlocks them or the server restarts.

---

## Auto-Add to Initiative

Enable the **Auto-add to initiative** toggle in the TOKEN PLACEMENT header. When active, placing any new non-item token automatically adds it to the current initiative round.

---

## Persistent Token State

All token positions across every map survive server restarts:

- `allTokenStates` (mapKey → tokens array) is stored in server memory and written to `data/state.json` on every update.
- `sync-all-tokens` WS action from the DM sends the full `tokenState` map to the server.
- `DM_STATE_RESTORE` on reconnect merges `allTokenStates` back into the DM's local state.
- `clear` / `clear-scene` WS actions also reset `allTokenStates` to `{}`.

---

## Fog Interaction

- Mob, item, and hidden player tokens in fogged cells are automatically hidden from player screens.
- Token overlay is re-rendered whenever `UPDATE_FOG` is received, so tokens never bleed through a newly revealed fog cell.
