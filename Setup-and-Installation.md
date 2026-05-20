# Setup & Installation

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm (included with Node.js)

---

## Install

```bash
git clone <repo-url>
cd DND_App
npm install
```

---

## Run

```bash
node server.js
```

Or double-click **`Start DnD Server.bat`** on Windows.

The server listens on port **3000** on all interfaces (`0.0.0.0`).

| URL | Who accesses it |
|-----|----------------|
| `http://localhost:3000` | DM (local machine only) |
| `http://<your-ip>:3000/remote/player` | Players / projector on the LAN |
| `http://localhost:3000/map-builder` | DM — tile-based map editor |

To find your LAN IP on Windows:

```
ipconfig
```

Look for **IPv4 Address** under your active network adapter (typically `192.168.x.x`).

---

## DM Password

The DM panel is password-protected. The default password is `dm1234`.

### Change the password — environment variable (recommended)

```powershell
$env:DM_PASSWORD="yournewpassword" ; node server.js
```

This only applies for that server run. Omit it next time and the default is used again.

### Change the password — edit source

Edit line 13 of `server.js`:

```js
const DM_PASSWORD = process.env.DM_PASSWORD || 'dm1234';
```

Replace `dm1234` with your password. Do **not** commit this to a public repository.

### Log out

Click the **🔒 Lock** button in the top-right of the DM panel header. Your session is cleared and you are redirected to the login page.

> Sessions are in-memory. Restarting the server logs everyone out automatically.

---

## Persistent State

Token positions, fog state, and scene data all survive server restarts:

- `data/state.json` — written on every mutation; contains all token positions for every map.
- `seeds/scenes.json` — scene definitions (maps, audio, fog settings).
- `seeds/players.json` — player roster.

The `data/` folder is created automatically and is excluded from git (`.gitignore`).

---

## NordVPN Note

If NordVPN is running on the DM machine, enable **Allow LAN Traffic** in the NordVPN settings. Without it, player devices on the same network will be unable to reach port 3000.

---

## Docker (optional)

A `Dockerfile` and `docker-compose.yml` are included. To run with Docker:

```bash
docker compose up
```

The app is available on port 3000. Mount `./data` and `./seeds` as volumes to persist state across container restarts.

---

## Adding Content

### Maps

Drop image files (`.jpg`, `.png`, `.webp`, `.gif`) into `public/assets/maps/`. They appear immediately in the Scene Builder file picker — no server restart needed.

### Audio

Drop audio files (`.mp3`, `.ogg`, `.wav`) into `public/assets/audio/`. Use this naming convention so the server groups them automatically:

```
Category - Title.mp3
```

| Filename | Category | Title |
|----------|----------|-------|
| `Battle - Epic Battle.mp3` | Battle | Epic Battle |
| `Atmosphere - Tavern Night.ogg` | Atmosphere | Tavern Night |
| `Dungeon Ambience.mp3` | *(ungrouped)* | Dungeon Ambience |

---

## Project Structure

```
├── server.js               # Express + WebSocket server (port 3000)
├── dm/
│   ├── index.html          # DM control panel UI
│   ├── app.js              # DM panel logic
│   └── styles.css          # DM panel styles
├── map-builder/
│   ├── index.html          # Map Builder UI
│   ├── builder.js          # Map Builder logic
│   └── styles.css          # Map Builder styles
├── remote/
│   ├── player.html         # Player screen layout
│   └── player.js           # Player screen logic
├── public/assets/
│   ├── maps/               # Map images
│   └── audio/              # Audio files
├── seeds/
│   ├── scenes.json         # Scene / view data
│   └── players.json        # Player roster
└── data/
    └── state.json          # Runtime state (auto-generated, not committed)
```
