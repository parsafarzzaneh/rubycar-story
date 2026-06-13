# RubyCar — Instagram Story Maker (local server)

A self-contained web tool for creating RubyCar inventory stories (1080×1920).
Open it as a **web page on a local server** so it runs fully — including on iPhone.

The whole app is one file: `index.html`.

---

## Why a local server?

iOS Safari will **not** open a local file (`file://`) with full functionality.
But it **will** open a server address (`http://...`). Running a tiny local server
gives the file a real URL that any phone on the same Wi-Fi can open in Safari and
use completely (photo picker, drag/zoom, Save to Photos, Add to Home Screen).

---

## Option A — Run it with Claude Code (recommended if you want to keep iterating)

Claude Code is Anthropic's terminal/desktop coding agent. It can start the server
for you and help you keep improving the template.

1. **Install Claude Code** (pick one):
   - macOS / Linux:  `curl -fsSL https://claude.ai/install.sh | bash`
   - macOS (Homebrew):  `brew install --cask claude-code`
   - Windows (PowerShell):  `irm https://claude.ai/install.ps1 | iex`
   - Or, if you already use Node.js 18+:  `npm install -g @anthropic-ai/claude-code`
   - Prefer no terminal? There is a Claude Code **Desktop app** for macOS/Windows.
   - Requires a paid Claude plan (Pro/Max/Team) or Console API access, and an internet connection.

2. **Open this folder** in a terminal and start Claude Code:
   ```
   cd path/to/rubycar-story
   claude
   ```

3. **Ask Claude Code:**
   > Start a local web server for index.html and tell me the exact URL I can open
   > from my iPhone on the same Wi-Fi network.

   It will launch the server and give you both the localhost address and your
   computer's network address.

---

## Option B — Run it with a one-line server (no Claude Code needed)

From inside this folder, run ONE of these:

- Python (built into macOS/Linux):
  ```
  python3 -m http.server 8000
  ```
- Node.js:
  ```
  npx serve -l 8000
  ```

Then open `http://localhost:8000` on the same computer to confirm it works.

---

## Open it on your iPhone (the part you wanted)

1. Make sure your **computer and iPhone are on the same Wi-Fi**.
2. Find your computer's local IP address:
   - macOS:  `ipconfig getifaddr en0`   (or Wi-Fi → Details)
   - Windows:  `ipconfig`  → look for "IPv4 Address"
   - Linux:  `hostname -I`
3. On the iPhone, open **Safari** and go to:
   ```
   http://YOUR_COMPUTER_IP:8000
   ```
   (example: `http://192.168.1.40:8000`)
4. Use the tool normally. To save a finished story: tap the export button, then
   **press and hold the image → Save to Photos**.
5. Optional: Safari **Share → Add to Home Screen** to get an app-style icon that
   opens full-screen.

---

## Notes

- The computer must stay **on and running the server** while phones use it.
- This is great for testing and for in-showroom use on one network. For the whole
  team to use it anywhere, you'll eventually want real hosting (e.g. an Iranian
  provider like Liara/ArvanCloud) — same single file, just uploaded.
- The tool currently loads the Persian font and the image-export engine from the
  internet on first use, so keep a connection available.
- Editable contact phone defaults to the dealership number; each salesperson can
  type their own before exporting.
