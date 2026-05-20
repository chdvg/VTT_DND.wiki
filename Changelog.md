# Changelog

## v3.7.0 — Runtime Fog Toggle + Projector Hardening

### New Features
- **🌫 Fog button** in Map Control toolbar — any map can have fog enabled/disabled at runtime regardless of the Scene Builder setting.
  - ON: renders fog editor + broadcasts `set-fog-key` with the active fogKey.
  - OFF: clears fog editor + broadcasts `set-fog-key: null`.
  - Button is hidden while no map is loaded; green-tinted when fog is active.
- `SET_FOG_KEY` server handler + `SET_FOG_KEY` player handler update `currentFogKey` and re-render fog and tokens.
- **🔄 Sync button** on player screen — visible to all clients (no login needed); fixed top-right below fullscreen; sends `request-sync` or force-reconnects; green spin animation confirms action.

### Projector Hardening
- `scheduleReconnect` duplicate guard — only one reconnect timer ever pending at a time.
- Max reconnect backoff reduced to **3 seconds**.
- **35-second watchdog** — detects zombie WebSocket connections and reconnects.
- `visibilitychange` → sync if connected, reconnect immediately if not (on tab wake).
- `online` → instant reconnect when device regains network.
- Guest tap memory (`dnd_guest_tapped` in `sessionStorage`) — tap overlay auto-dismisses on page refresh so the projector never needs a physical walk-over to re-tap.

---

## v3.6.0 — Token UX + WS Zombie Fix

- **💀 Death / KO state** — `tok.dead` boolean on any token; 💀/💚 button in TOKEN PLACEMENT list; red ✕ overlay drawn on the token dot for all clients.
- **Collapsible token list** — TOKEN PLACEMENT list collapses to a single-line count header to keep the center panel tidy.
- **Right-click context menu** — right-clicking a token dot on the DM map opens an inline menu with: toggle visibility, toggle death, remove, and jump-to-initiative.
- **WS zombie fix (3-layer)**:
  - Server-side `isAlive` / `terminate` ping-pong (30 s interval).
  - Client watchdog (35 s no-message timeout).
  - `request-sync` sent on every reconnect to guarantee state is current.

---

## v3.5.0 — Bug Fixes

- 👁️ eye toggle added directly to center-panel token list (was only in the sidebar).
- Item tokens also have an eye toggle (not just mob/player tokens).
- `UPDATE_FOG` handler now calls `renderTokenOverlay(currentTokens)` after re-rendering fog — fixes tokens showing through fog when fog is first enabled.

---

## v3.4.0 — Persistent Map State

- `data/state.json` written synchronously on every mutation via `saveState()`.
- `allTokenStates` holds ALL maps' token arrays (not just active).
- `sync-all-tokens` WS action: DM sends full `tokenState` → server stores + saves.
- `DM_STATE_RESTORE` includes `allTokenStates`; `restoreDmState` merges into local `tokenState`.
- `saveState()` called after: `show-scene-view`, `update-fog`, `update-tokens`, `update-drawing`, `toggle-grid`, `sync-all-tokens`, `clear`, `clear-scene`.
- `clear` / `clear-scene` also reset `allTokenStates = {}`.
- `data/` added to `.gitignore`.

---

## v3.3.0 — Invisibility Toggle

- `tok.hidden` boolean on any token type (players, mobs, items).
- DM sees hidden tokens at 35–45% opacity with a purple border and 🙈 badge.
- Players: hidden tokens are skipped entirely — never rendered on player screens.
- 👁️ eye button on every token row in the TOKEN PLACEMENT list (center panel).
- Also available in the collapsible "Tokens on Map" section in the right sidebar.

---

## v3.2.0 — Token Placement UI Overhaul

- Enemy picker split into **Monsters** optgroup (25 mob types) + **Classes** optgroup (Rogue, Wizard, Fighter, etc.).
- Optional **Name** field for enemies (named NPCs); deduped with counter suffix if multiple are placed.
- Friend/Unknown: simple optional name text field; no mob type picker required.

---

## v3.1.0 — Item Tokens

- Item tokens: `type: 'item'`, `itemType` field, 20 types (Chest, Gold, Sword, Shield, Potion, etc.).
- Square shape, gold border; hidden by fog like mob tokens; not targetable; never added to initiative.
- `ITEM_ICONS` map defined in both `app.js` and `player.js`.

---

## v2.5.0 — Combat Targeting System

- Players tap any mob token on their screen to set it as their combat target (`set-target` WS action). Tapping the same token again clears the target.
- Targeted tokens show a pulsing red ring + 🎯 badge on all screens.
- When DM clicks **Next Turn**, attack animations fire automatically:
  - Player's turn → sword/spell animation on their chosen target.
  - Mob's turn → animation on every player token targeting it.
- Animation type is class-aware: Sorcerer / Wizard / Druid / Cleric / Priest / Bard → ✨ spell flash; all others → ⚔️ sword swipe.
- DM initiative list shows `🎯 TargetName` next to each player and `⚔️ PlayerA, PlayerB` on targeted mobs.
- All targeting state survives reconnect via `sendFullState` + `DM_STATE_RESTORE`.
- Clearing a scene resets all targeting state.

### New WS Messages (v2.5.0)

| Direction | Action / Type | Payload |
|-----------|--------------|---------|
| Player → Server | `set-target` | `{ target: label \| '' }` |
| DM → Server | `trigger-attack` | `{ attacker, targets[] }` |
| Server → All | `SET_TARGET` | `{ player, target }` |
| Server → All | `ATTACK_ANIMATION` | `{ attacker, targets[] }` |

---

## v1.0.0 — Electron Edition

Original desktop app built with Electron. Tagged `v1.0-electron` / `v1.0` in the repository. Superseded by the web edition which requires no client installs.
