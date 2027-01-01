# NekoQing (`nekoqing-bot-wa`)

A lightweight, universal WhatsApp bot repo — built with **Baileys**, direct **Gemini roleplay + chat memory**, and **local `ffmpeg` tools** (`.saudio`, `.s` stickers). Runs on Android (**Termux**), Linux/Ubuntu VPS, Windows, or macOS with no separate REST API server required.

> **Safety reminder:** Always link a **secondary WhatsApp number**, never your main personal account.

## 1. Install & Run (Any Device)

### Android (Termux)
```bash
pkg update && pkg upgrade -y
pkg install nodejs git ffmpeg -y
```

### Ubuntu / Debian Linux (or VPS)
```bash
sudo apt update
sudo apt install nodejs npm git ffmpeg -y
```

### Start the Bot
```bash
cd nekoqing-bot-wa
npm install
```
Edit `settings.js` if you want to customize `botName`, `ownerNumber`, or `persona`.

Then start it (on Termux, run `termux-wake-lock` first so Android keeps it awake):
```bash
GEMINI_API_KEY="your-free-ai-studio-key" npm start
```
Pick **`2` (Pairing Code)**, enter your secondary number (`60...`), and link it inside WhatsApp → **Linked Devices → Link with phone number instead**.

## 2. Included Commands
- `.menu` — shows all plugins & your limit
- `.ping` — checks latency, uptime, and whether AI is configured
- `.register <name> <age>` — unlocks starter limits
- `.ai <message>` — chats in-character using your `persona` + keeps short memory per chat
- `.resetai` — clears your AI chat memory
- `.saudio` — reply to a video to extract MP3 audio (uses local `ffmpeg`)
- `.s` / `.sticker` — reply to an image to create a WebP sticker (uses local `ffmpeg`)

## 3. Keep It Running 24/7 (Optional)
```bash
npm install -g pm2
pm2 start index.js --name nekoqing
pm2 save
```

`.gitignore` is already included so `node_modules/`, `auth_info/`, and `database/users.json` will **never** be uploaded publicly.
