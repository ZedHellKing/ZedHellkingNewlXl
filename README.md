<div align="center">

<!-- ══════════════════ FIRE HEADER ══════════════════ -->

<img src="https://capsule-render.vercel.app/api?type=waving&height=260&text=ZEDHELLKING&fontSize=75&fontColor=ffffff&fontAlignY=40&desc=THE%20HELLKING%20IS%20AWAKE%20%E2%9A%A1&descAlignY=64&descSize=18&animation=twinkling&stroke=ff4500&strokeWidth=2&fill=fade&gradient=FF4500,FF0000,FF8C00,FFD700" alt="ZEDHELLKING — animated fire banner" width="100%" />

# 🔥 ZEDHELLKING 🔥

### ⚡ MULTI-ACCOUNT MESSENGER SYSTEM ⚡

<img src="https://readme-typing-svg.herokuapp.com?font=Gothic&size=30&pause=800&color=FF4500&center=true&vCenter=true&repeat=true&width=760&height=60&lines=ZEDHELLKING+%E2%80%94+THE+HELLKING+IS+AWAKE;MULTI+ACCOUNT+MESSENGER+SYSTEM;POWER+%E2%80%A2+CONTROL+%E2%80%A2+DOMINANCE" alt="ZEDHELLKING animated taglines" />

```
🔥═≈≈≈≈≈≈≈≈≈‗‗‗‗‗‗‗‗ 🔥 Z E D H E L L K I N G 🔥 ‗‗‗‗‗‗‗‗≈≈≈≈≈≈≈≈═🔥
```

![Node.js](https://img.shields.io/badge/Node.js-18%2B-FF4500?style=for-the-badge&logo=node.js&logoColor=white&labelColor=1a1a1a)
![Messenger](https://img.shields.io/badge/Facebook-Messenger-FF0000?style=for-the-badge&logo=messenger&logoColor=white&labelColor=1a1a1a)
![Railway](https://img.shields.io/badge/Deploy-Railway-FF8C00?style=for-the-badge&logo=railway&logoColor=white&labelColor=1a1a1a)
![Tests](https://img.shields.io/badge/Tests-node--test-FFD700?style=for-the-badge&logo=npm&labelColor=1a1a1a)

**POWER • CONTROL • DOMINANCE**

</div>

---

## 📑 Table of Contents

- [What is ZEDHELLKING?](#-what-is-zedhellking)
- [Architecture](#-architecture)
- [Multi-Account System](#-multi-account-system)
- [Message & Command Routing](#-message--command-routing)
- [Managing Each Account](#-managing-each-account)
- [Command Reference](#-command-reference)
- [Run Locally (Kali Linux / Linux)](#-run-locally-kali-linux--linux)
- [Deploy to Railway](#-deploy-to-railway)
- [Admin Panel](#-admin-panel)
- [Project Structure](#-project-structure)
- [Security & Troubleshooting](#-security--troubleshooting)

---

## 🔥 What is ZEDHELLKING?

**ZEDHELLKING** is a self-hosted **Facebook Messenger group bot** built on
Node.js and the `ws3-fca` library. It runs **multiple Facebook accounts at the
same time** — each with its own login session, connection state and command
loops — and lets you control Messenger groups with Arabic commands typed
directly in the chat.

It can pin and guard a group's image, send stylized "newspaper" messages on a
loop, protect nicknames and group names, kick-and-re-add members, download
YouTube songs as MP3, welcome new members, and report its own system status.

> **The King of Hell Has Returned** 👑

---

## 🏗 Architecture

The bot runs as a supervised Node.js process tree:

| Layer | File | Role |
|---|---|---|
| Supervisor | `bot/supervisor.js` | Parent process. Starts and restarts the main process if it dies. |
| Main process | `bot/index.js` | Wires config, logging, accounts store, engine, health server and admin panel together. |
| Accounts engine | `bot/accounts-engine.js` | Logs in every enabled account with `ws3-fca`, maintains one independent listener per account, and dispatches messages. |
| Account store | `bot/accounts-store.js` | Persists accounts with **AES-256-GCM encrypted cookies** (scrypt-derived key, per-record salt) on disk. |
| Health server | `bot/health-server.js` | HTTP endpoints: `/health`, `/ready`, `/status`, `/uptime`, `/ping`, plus admin routes. |
| Admin panel | `bot/admin-panel.js` | Web panel under `/admin/cookies` for managing accounts and YouTube cookies. |
| Commands | `bot/Commands/` | One file per command; each exports a name and an `execute()` handler. |
| Support modules | `bot/*.js` | Reconnect backoff, memory monitor, message dedup, timing store, newspaper store, keep-alive, process lock, remote control. |

### Message flow

```
Messenger group message
        │
        ▼
ws3-fca MQTT listener (per account)
        │
        ▼
accounts-engine.dispatchMessage()   ← mention / ID-prefix routing
        │
        ▼
per-account context.handleMessage() ← command parsing
        │
        ▼
bot/Commands/<command>.execute(api, event)
```

### Reliability layer

- **Auto-reconnect** — every account listener schedules its own reconnect with
  exponential backoff (`RECONNECT_INITIAL_DELAY` → `RECONNECT_MAX_DELAY`, with
  jitter). After `RECONNECT_STABLE_SECONDS` of quiet, the backoff resets.
- **Memory monitor** — warns at `MEMORY_WARNING_MB` and restarts the process at
  `MEMORY_RESTART_MB` after `MEMORY_CONFIRM_CHECKS` consecutive confirmations.
- **Silence detection** — if no event arrives for `LISTENER_SILENCE_WARN`
  seconds, the health snapshot flags it (`attentionReason`).
- **Health endpoints** — Railway (or any monitoring tool) can ping
  `/health` (always `alive`) and `/ready` (only `200` when the bot is logged in
  and its listener is active).
- **Message dedup** — repeated Messenger events with the same ID are dropped.

---

## 🧠 Multi-Account System

### How several Facebook accounts run at once

Every account saved in the admin panel is a separate entry with its own
encrypted session. On startup the engine calls `startAll()`, which:

1. Lists all accounts from the store and skips disabled ones.
2. Decrypts the account's cookies and calls `ws3-fca` login with them.
3. Creates a **fully independent context** for that account — its own command
   registry, its own pin/anti-attack state, its own spam loops.
4. Opens its own MQTT listener. Nothing is shared between accounts.

So 15 accounts can sit in the same group without interfering: each one's
`تثبيت` pin, `كاتش` protection and `قصف` loop live inside that account's own
context.

### Routing a message to the right account

Two routing rules are implemented in the engine, and both are supported:

| How you write the message | Who executes it |
|---|---|
| Command only — `قصف` | **Every running account** executes it, each inside its own state. |
| `@BotName command` — `@بوت قصف` | **Only the mentioned bot** executes it. The mention text is stripped before command parsing. |
| `<Facebook ID> command` — `123456789 قصف` | **Only the bot whose Facebook ID matches** the first token executes it. The ID prefix is stripped before parsing. |

> ⚠️ **Do not confuse IDs.**
> - **Facebook Account ID** — the bot account's own numeric ID. Used as the
>   routing prefix and in the admin panel.
> - **Group Thread ID** — the numeric ID of the conversation/group. Used for
>   `ALERT_THREAD_ID` and admin testing (`/testsend?thread=...`).
> - **Facebook Account ID ≠ Conversation ID.** Routing prefixes only accept
>   account IDs that are already logged into the bot.

---

## 👥 Managing Each Account

All account management happens in the **admin panel** (see [Admin Panel](#-admin-panel)).

### Add an account

1. Open the panel and log in with the panel password.
2. Enter a **display name** for the account (must be unique).
3. Paste the Facebook **AppState / cookies JSON** of that account
   (exported from a logged-in session; the panel validates its shape before saving).
4. Save — the account is stored **encrypted** and, if enabled, connects immediately.

### What is independent per account

| Aspect | Independent? |
|---|---|
| Login session (cookies / AppState) | ✅ its own encrypted record |
| Connection state (logged in, listener active, last error) | ✅ tracked per account |
| Start / stop / reconnect | ✅ controlled per account |
| Command loops (pins, spam, protection) | ✅ stopped only for that account |
| Facebook identity | ✅ separate account entirely |

### Account operations in the panel

| Action | What it does |
|---|---|
| **Enable / Disable** (`POST /api/accounts/:id/toggle`) | Toggles whether the account is allowed to run. Disabled accounts are skipped by `startAll()`. |
| **Reconnect** (`POST /api/accounts/:id/reconnect`) | Stops that account's listener and starts it again with its stored session. |
| **Update** (`POST /api/accounts`) | Replaces the account's name and/or cookies. |
| **Delete** | Stops the account's commands, closes its listener and removes it from the store. |

### Using multiple accounts in the same group

```text
# Start the newspaper spam on EVERY account:
قصف

# Start it only on the bot mentioned in the message:
@ZedBot قصف

# Start it only on the bot whose Facebook ID is 123456789:
123456789 قصف

# Stop only the second account's spam:
998877665 قصف ايقاف
```

Each stopped loop belongs to that account only — the other accounts keep
running theirs.

---

## 📜 Command Reference

Commands live in `bot/Commands/` (and the legacy `bot/commands/Bankai.js`
copy). All commands are typed directly in the group chat in Arabic. Unless
stated otherwise, **no admin permission is required** — the bot executes for
anyone who sends the command, subject to the routing rules above.

### 📌 تثبيت — Pin & guard the group image

| | |
|---|---|
| **Usage** | Send a photo in the group, then **reply** to it with `تثبيت`. |
| **What it does** | Downloads the photo, sets it as the group image, then watches it every 2 seconds. If anyone changes or removes the image, it is restored automatically after 4 seconds. |
| **Stop** | `تثبيت ايقاف` (or `تثبيت إيقاف`) — removes the pin and stops the guard. |
| **Notes** | Only works inside groups, not DMs. Photo must be ≤ 15 MB. Pin state is in-memory only — it is not restored after a bot restart. |

### 📰 قصف — Newspaper spam loop

| | |
|---|---|
| **Usage** | Send `قصف` in the group. |
| **What it does** | Starts an endless loop that simulates human typing (3–6 s) and then sends a stylized newspaper message. Delay between messages comes from the timing store (`المؤقت`). |
| **Stop** | `قصف ايقاف` (or `قصف إيقاف`). |
| **Notes** | One loop per group per account. It resumes automatically after the account reconnects. |

### 📰 ماهوراغا — Reactive newspaper mode

| | |
|---|---|
| **Usage** | Send `ماهوراغا` in the group. |
| **What it does** | After every message someone else sends, waits for the configured `mahoraga` delay, then replies with a newspaper (with typing simulation). |
| **Stop** | `ماهوراغا ايقاف` (or `ماهوراغا إيقاف`). |
| **Notes** | Group-only. Ignores the bot's own messages. |

### 📰 تغير جريدة — Change the newspaper text

| | |
|---|---|
| **Usage** | `تغير جريدة <new text>` |
| **Example** | `تغير جريدة ملك الجحيم عاد` |
| **Scope (all bots)** | The text above sets the shared newspaper for **all accounts**. |
| **Scope (one bot)** | `<bot Facebook ID> تغير جريدة <new text>` — sets it only for that bot. |
| **Notes** | The new text is persisted to disk and used immediately by both `قصف` and `ماهوراغا`. No stop command. |

### 👤 كاتش — Mass nickname change + protection

| | |
|---|---|
| **Usage** | `كاتش <nickname>` |
| **Example** | `كاتش مستر` |
| **What it does** | Changes every group member's nickname to the given text (2 s between members), then protects it: if anyone edits their nickname, it is reverted automatically. |
| **Stop** | `حذف كاتش` (see below). |

### 👤 مجموعة / جروب — Group name control

| Command | What it does |
|---|---|
| `مجموعة <name>` | Sets the group name and protects it — any change is reverted immediately. |
| `جروب <min>\|<max> <name>` | Sets the group name with **delayed** protection: restores it after a random delay between `min` and `max` seconds. Example: `جروب 6|9 ملك الجحيم`. |

### 🗑 حذف كاتش — Clear all nicknames

| | |
|---|---|
| **Usage** | `حذف كاتش` |
| **What it does** | Disables nickname protection first, then deletes every member's nickname (3 workers, 350 ms between requests). |

### ⚔️ بانكاي — Kick & re-add loop

| | |
|---|---|
| **Usage** | `بانكاي @العضو` or `بانكاي <user Facebook ID>` |
| **What it does** | Removes the target from the group and re-adds them, repeating every 4 seconds until stopped. |
| **Stop** | `بانكاي ايقاف` (or `بانكاي إيقاف`). |
| **Notes** | The bot needs permission to add/remove members in that group. |

### 🎵 يوت — YouTube song download

| | |
|---|---|
| **Usage** | `يوت <song name>` |
| **Example** | `يوت Imagine Dragons Believer` |
| **What it does** | Searches YouTube, downloads the first result as MP3 (via `yt-dlp` + ffmpeg, both bundled in the packages), and sends the audio file to the group. |
| **Notes** | Can be globally disabled/enabled from the admin panel's YouTube cookies page. If YouTube demands login, add cookies in the panel. |

### 🤖 زيد — Zed assistant (admin-only)

| | |
|---|---|
| **Usage** | `زيد تشغيل` / `زيد ايقاف` |
| **Who can use it** | **Group admins only** (or the bot's configured admin IDs). |
| **What it does** | Enables/disables the assistant for that group: it answers when mentioned and welcomes new members with a welcome card. |

### 📊 حالة — System status

| | |
|---|---|
| **Usage** | `حالة` |
| **What it does** | Sends a stylized report: bot ID, uptime, RAM (bot + system), CPU, platform, Node version, connection and activity counters. |

### ⏱ المؤقت — Timing menu (interactive)

| | |
|---|---|
| **Usage** | `المؤقت` — the bot sends a menu; **reply** to it with `1` or `2`, then send the new time. |
| **What it does** | Changes the delay used by `قصف` (option 1) and `ماهوراغا` (option 2). Time formats: `30ث` (seconds) or `2ق` (minutes). |
| **Notes** | Session expires after 10 minutes. |

### 💬 رد — Auto-reply rules

| Command | What it does |
|---|---|
| `رد <trigger>» <response>` | Registers an auto-reply. When a message equals the trigger, the bot answers with the response. Example: `رد سلام» عليكم السلام`. |
| `رد قائمة` | Lists all registered rules for the group. |
| `رد حذف <trigger>` | Deletes a rule. |

> Rules are kept **in memory per group** — they are cleared when the bot restarts.

### 🚪 السياجين — Bulk add members

| | |
|---|---|
| **Usage** | `السياجين` |
| **What it does** | Reads the numeric Facebook IDs in `bot/السياجين/ids.json` and adds each of them to the current group (800 ms between additions). Skips people already in the group and the bot's own ID. |

---

## 💻 Run Locally (Kali Linux / Linux)

### 1. Install Node.js 18+ and pnpm

```bash
# Node.js 18+ (via NodeSource)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs git

# pnpm (the repo root uses pnpm workspaces)
sudo npm install -g pnpm
```

### 2. Clone and enter the project

```bash
git clone https://github.com/ZedHellKing/ZedHellkingNewlXl.git
cd ZedHellkingNewlXl
```

### 3. Install dependencies

```bash
# From the repo root (workspace scripts, tests tooling, etc.)
pnpm install

# Enter the bot folder and install the bot's own dependencies
cd bot
npm install
```

The `postinstall` step inside `bot/` runs `scripts/patch-ws3-fca.js`
automatically. `yt-dlp` and `ffmpeg` are pulled in as npm packages — nothing to
install system-wide.

### 4. Configure (optional)

```bash
cd bot
cp ../.env.example .env
# edit .env — at minimum set BOT_ADMIN_TOKEN and COOKIE_PANEL_PASSWORD
# (16+ characters each) if you plan to use the admin panel
```

### 5. Run the bot

```bash
# still inside bot/
npm start          # runs: node supervisor.js
```

The supervisor starts the main process and restarts it if it crashes.

### 6. Run the tests

```bash
# still inside bot/
npm test           # runs: node --test "test/*.test.js"
```

### 7. Read the logs

- Process logs print to stdout with prefixed scopes (`[accounts]`, `[health]`, `[panel]`, …).
- The health server writes a snapshot at `GET /status` — connection state, memory, last error, login attempts.
- If something crashes, the supervisor's output shows the reason before it restarts.

### 8. Stop and restart

```bash
# Stop: Ctrl+C in the terminal (the supervisor shuts down its children).
# Restart: run npm start again.
# A process lock (bot/process-lock.js) prevents two bot instances from running at once.
```

---

## 🚀 Deploy to Railway

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "ZEDHELLKING AWAKENS"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git push -u origin main
```

### 2. Create a Railway project

1. Go to [railway.app](https://railway.app) and sign in with GitHub.
2. **New Project → Deploy from GitHub repo** and pick your fork.

### 3. Create the service

Railway detects the repository. Because the bot lives in `bot/`, set the service
up explicitly:

1. Open your **Service → Settings**.
2. **Root Directory**: `bot`
3. **Start Command**: `npm start`   (this runs `node supervisor.js`)

### 4. Environment variables

From the **Variables** tab — these are the actual names read by `bot/config.js`:

| Variable | Purpose | Default |
|---|---|---|
| `PORT` | HTTP port for the health/admin server | `3000` |
| `BOT_ADMIN_TOKEN` | Bearer token for admin API routes (`/testsend`, `/updatecookies`). Set to enable them. | empty (disabled) |
| `COOKIE_PANEL_PASSWORD` | Password for the web admin panel. **Set it to enable the panel.** | empty (disabled) |
| `PUBLIC_BASE_URL` | Public URL of this deployment (used by keep-alive). | empty |
| `KEEP_ALIVE_ENABLED` | `true`/`false` — self-ping to prevent sleeping. Requires `PUBLIC_BASE_URL`. | `false` |
| `KEEP_ALIVE_INTERVAL` | Seconds between keep-alive pings. | `600` |
| `HEALTH_CHECK_INTERVAL` | Seconds between internal health checks. | `30` |
| `RECONNECT_ENABLED` | `true`/`false` — auto-reconnect for listeners. | `true` |
| `RECONNECT_INITIAL_DELAY` | First reconnect delay (seconds). | `15` |
| `RECONNECT_MAX_DELAY` | Reconnect backoff ceiling (seconds). | `300` |
| `RECONNECT_JITTER` | Randomization of reconnect delays (0–1). | `0.2` |
| `RECONNECT_STABLE_SECONDS` | Quiet time after which the backoff resets. | `300` |
| `MAX_RESTART_ATTEMPTS` | Cap on restart attempts (0 = unlimited). | `0` |
| `SESSION_SAVE_INTERVAL` | Seconds between session saves. | `1800` |
| `MEMORY_WARNING_MB` | RSS that triggers a memory warning. | `512` |
| `MEMORY_RESTART_MB` | RSS that triggers a restart after confirmation. | `1024` |
| `MEMORY_RESTART_COOLDOWN` | Cool-down between memory restarts (seconds). | `1800` |
| `MEMORY_CONFIRM_CHECKS` | Consecutive checks before a memory restart. | `3` |
| `LISTENER_SILENCE_WARN` | Seconds of silence before a listener warning. | `3600` |
| `MONITORING_ENABLED` | `true`/`false` — monitoring hooks. | `true` |
| `ALERT_THREAD_ID` | Group thread ID for alerts. | empty |

Never commit real values — set them in the Railway dashboard or a local `.env`.

### 5. Deploy and verify

1. Click **Deploy**. The build installs the bot's dependencies automatically.
2. Watch **Deployments → View Logs**, then **Runtime Logs** once it boots.
3. Verify the health endpoint: open `https://<your-domain>/health` — you should
   see `{"status":"alive"}`.

### 6. Get the Public Domain

1. In your service, open **Settings → Networking → Generate Domain**.
2. Use that URL for `PUBLIC_BASE_URL` if you enable `KEEP_ALIVE_ENABLED`.

### 7. Add accounts after deploy

1. Open `https://<your-domain>/admin/cookies`.
2. Log in with `COOKIE_PANEL_PASSWORD`.
3. Add each Facebook account's AppState and enable it — each connects on its own.

### 8. Update the deployment

Every `git push` to the tracked branch triggers an automatic redeploy. Check
**Deployments** to confirm the new version is live.

---

## 🛠 Admin Panel

The panel is served by the same process as the health server, under
`/admin/cookies` (it is **disabled entirely** until `COOKIE_PANEL_PASSWORD` is
set):

| Path | What it does |
|---|---|
| `GET /admin/cookies` | The account-management panel page. |
| `GET /admin/cookies/youtube` | YouTube cookies page — view/save/delete cookies used by `يوت`. |
| `POST /admin/cookies/api/login` | Log in with the panel password. |
| `POST /admin/cookies/api/logout` | End the panel session. |
| `GET /admin/cookies/api/me` | Current session info. |
| `GET /admin/cookies/api/accounts` | List accounts and their connection status. |
| `POST /admin/cookies/api/accounts` | Add or update an account (name + AppState). |
| `POST /admin/cookies/api/accounts/:id/toggle` | Enable/disable one account. |
| `POST /admin/cookies/api/accounts/:id/reconnect` | Reconnect one account. |
| `GET /admin/cookies/api/settings` / `PUT` | Panel/system settings. |
| `GET/PUT/DELETE /admin/cookies/api/youtube-cookies` | Manage YouTube cookies. |

Separate **Bearer-token** API routes (not the panel) are guarded by
`BOT_ADMIN_TOKEN`:

| Route | What it does |
|---|---|
| `GET /status` | Full connection snapshot (no token needed). |
| `GET /ready` | `200` when ready, `503` otherwise. |
| `GET /testsend?thread=<threadID>` | Sends a test message to a thread. |
| `POST /updatecookies` | Updates cookies for the primary session. |

### Session protection

- Facebook sessions (AppState cookies) are stored on disk **encrypted with
  AES-256-GCM**, using a key derived from `COOKIE_PANEL_PASSWORD` via **scrypt**
  with a unique salt per record (`bot/accounts-store.js`).
- Decryption only happens in memory when an account starts.
- The panel's password comparison uses a constant-time check.

---

## 📁 Project Structure

```
bot/
├── supervisor.js          # Parent process — starts & restarts the bot
├── index.js               # Main process — wires everything together
├── accounts-engine.js     # Multi-account engine + mention/ID routing
├── accounts-store.js      # Encrypted persistence of account cookies
├── session-store.js       # Session validation, hashing and backups
├── health-server.js       # /health /ready /status + admin API routes
├── admin-panel.js/.html   # Web admin panel under /admin/cookies
├── admin-youtube.html     # YouTube cookies management page
├── config.js              # Typed env-var loader with validation
├── connection-state.js    # Connection snapshot used by /status
├── backoff.js             # Reconnect backoff with jitter
├── memory-monitor.js      # RAM watching + restart decisions
├── message-dedup.js       # Drops duplicate Messenger events
├── message-reactions.js   # Reaction handling
├── timing-store.js        # Delay settings for قصف / ماهوراغا
├── newspaper-store.js     # Persisted newspaper text (shared + per-bot)
├── bot-settings-store.js  # Persisted bot settings
├── keep-alive.js          # Self-ping to keep the service awake
├── process-lock.js        # Prevents two bot instances at once
├── remote-control.js      # Remote command hooks
├── listener-session.js    # Listener session lifecycle
├── login-errors.js        # Login error classification
├── facebook-utils.js      # Shared Facebook helpers
├── youtube-cookies-store.js # YouTube cookies persistence
├── atomic-file.js         # Safe atomic file writes
├── logger.js              # Scoped logging
├── Commands/              # One file per command (Arabic filenames)
│   ├── تثبيت.js           │   ├── قصف.js
│   ├── ماهوراغا.js        │   ├── تغير جريدة.js
│   ├── كاتش.js            │   ├── حذف كاتش.js
│   ├── بانكاي (Bankai.js) │   ├── يوت.js
│   ├── زيد.js             │   ├── حالة.js
│   ├── المؤقت.js          │   ├── رد.js
│   └── السياجين.js
├── data/                  # Pinned images, newspapers, encrypted accounts
├── test/                  # node:test suites (18 test files)
└── scripts/patch-ws3-fca.js # Applied automatically on npm install
```

---

## 🔒 Security & Troubleshooting

### Security

- 🚫 **Never commit cookies / AppState to GitHub.** They are full login
  credentials for a Facebook account. Keep them only in the encrypted store or
  Railway's variables.
- 🚫 **Never share `BOT_ADMIN_TOKEN` or `COOKIE_PANEL_PASSWORD`.** Anyone with
  them can read/update your accounts via the admin API.
- 🔐 **Protect the admin panel.** If `COOKIE_PANEL_PASSWORD` is unset, the panel
  is disabled — leave it that way on public deployments you don't need.
- ⏳ **Facebook session expired?** The account's snapshot will show login
  errors and the reconnect loop will keep failing. Fix: open the panel, replace
  the account's cookies with fresh ones, then press reconnect.
- 🔁 **Connection errors** are classified in `bot/login-errors.js`; the engine
  retries with backoff. Permanent errors (bad cookies) stop retrying.
- ☁️ **Railway issues** — check *Deploy Logs* for build failures and *Runtime
  Logs* for crashes. If the service sleeps, confirm `KEEP_ALIVE_ENABLED=true`
  and `PUBLIC_BASE_URL` are set. Use `/health` (liveness) and `/ready`
  (readiness) to distinguish "process up" from "logged in".

### Common problems

| Symptom | Likely cause |
|---|---|
| Panel returns 404 | `COOKIE_PANEL_PASSWORD` is not set. |
| Admin API returns 401 | Missing/wrong `Authorization: Bearer <BOT_ADMIN_TOKEN>`. |
| Account won't start | Cookies invalid/expired — re-add AppState in the panel. |
| `يوت` fails with a login warning | YouTube cookies missing or expired — update them in the panel. |
| Two bot instances conflict | Another copy of the process is running (process lock). Stop it first. |
| Bot restarts every few minutes | Memory restart threshold reached — raise `MEMORY_RESTART_MB` or reduce account count. |

---

<div align="center">

### ⚔️ 𝐙𝐄𝐃𝐇𝐄𝐋𝐋𝐊𝐈𝐍𝐆 — 𝐓𝐇𝐄 𝐃𝐄𝐕𝐈𝐋 𝐇𝐈𝐌𝐒𝐄𝐋𝐅 ⚔️

👑 ***𝐓𝐡𝐞 𝐇𝐞𝐥𝐥𝐤𝐢𝐧𝐠 𝐈𝐬 𝐀𝐰𝐚𝐤𝐞*** 👑

**🔥═≈≈≈≈≈≈≈‗‗‗‗‗🔥‗‗‗‗‗≈≈≈≈≈≈═🔥**

*The Hellking is awake. The fire never sleeps.* 🔥

</div>
