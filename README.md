# NekoQing (`nekoqing-bot-wa`)

Your own lightweight, Termux-friendly WhatsApp bot repo — built with **Baileys**, direct **Gemini roleplay + chat memory**, and **local `ffmpeg` tools** (`.saudio`, `.s` stickers). No separate REST API server required!

> **Safety reminder:** Always link a **secondary WhatsApp number**, never your main personal account.

## 1. Run on Your Galaxy Z Flip 5 (Termux)
```bash
pkg update && pkg upgrade -y
pkg install nodejs git ffmpeg -y

cd nekoqing-bot-wa
npm install
```
Edit `settings.js` if you want to customize `botName`, `ownerNumber`, or `persona`.

Then start it:
```bash
termux-wake-lock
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

## 3. Push to Your Own GitHub Repo
1. Create a new empty repository named **`nekoqing-bot-wa`** on GitHub.
2. Inside the `nekoqing-bot-wa` folder:
   ```bash
   git init
   git add .
   git commit -m "Initial NekoQing bot"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/nekoqing-bot-wa.git
   git push -u origin main
   ```
`.gitignore` is already included so `node_modules/`, `auth_info/`, and `database/users.json` will **never** be uploaded publicly.
