# Bumble Simulator 🐝

A single-file web app that simulates a chat conversation inside the Bumble dating app.
Built for **screen recording** — a realistic, cinematic mobile-phone view you can play back
message-by-message with typing indicators, read receipts, and configurable timing.

## Run it

No build, no dependencies. Just open the file:

```bash
open bumble_simulator/index.html      # macOS
```

Or serve it (nicer for recording / avoids any file:// quirks):

```bash
cd bumble_simulator
python3 -m http.server 8080
# then visit http://localhost:8080
```

Deploy anywhere static (GitHub Pages, Netlify, Vercel, S3) — it's one HTML file.

## Recording (easiest — built-in, correct colors)

Use the **● Record** button in the Director panel. It records *inside the browser*,
so the video is always plain **SDR/sRGB** — this sidesteps the macOS "screen recording comes
out washed-out" problem, which happens because `cmd+shift+5` captures the physical display in
**HDR** (BT.2020 + PQ) and Instagram/most players don't tone-map it.

1. Configure your script, choose bare/framed (**`F`**) and the vibe you want.
2. Click **● Record**. When the browser asks what to share, pick **"This Tab"**.
3. It hides the panel, auto-crops to the record-area box, plays your script from the start,
   then **auto-stops and downloads** an `.mp4` (Instagram-ready). Hit **■ Stop & save**
   (top-left) to end early.

Chrome recommended (it supports tab capture + mp4). The download is named `bumble-reel-<name>.mp4`.

## Recording with an external screen recorder

If you'd rather use `cmd+shift+5` or another recorder, first turn off HDR:
**System Settings → Displays → uncheck High Dynamic Range** (otherwise colors wash out).
Then:

1. Configure your script in the **Director panel** (right side).
2. Press **`H`**, the ✕, or the ⚙ button to hide the panel for a clean phone view
   (the ⚙ and Frame buttons stay visible so you can always toggle back — they only
   disappear while the built-in **Record** is actively capturing).
3. Optionally press **`F`** (or the **Frame** button, top-left) to switch to **screen-only**
   mode — this drops the phone bezel and dynamic island so the chat content fills the full
   9:16 frame, ideal for a full-bleed Instagram Story / Reel recording.
4. A dashed **`RECORD AREA · 9:16`** box frames the exact region to capture — set your
   screen recorder's crop to it for a perfect Reel fit. The dashes sit just outside the
   capture zone, so they never appear in the video. Press **`G`** to toggle the guide off.
5. Start your screen recorder, then press **▶ Play**.
   Messages reveal on their configured delays, the match gets a typing indicator,
   the chat auto-smooth-scrolls, and read receipts appear as the match "sees" your messages.

## Director panel

Toggle it with the ⚙ button (top-right) or the **`H`** key.

- **Editor tab** — form UI: match name / status / avatar URL, playback toggles
  (typing indicator, timestamps, read receipts), and a message list you can add to,
  reorder (↑ ↓), and delete (🗑). Each message has a **side** (Me / Match), text,
  a **delay** (ms, the pause *before* it appears), and an optional **timestamp** divider.
- **Raw JSON tab** — edit the entire script as JSON. **Apply** loads it into the sim;
  switching back to the Editor tab applies it too. Invalid JSON is reported inline and
  blocks the switch so you never lose work.

The two tabs are two views of the **same** script — edit in whichever you prefer.

## Transport

- **▶ Play / Resume** — runs from the start (or resumes after a pause).
- **⏸ Pause** — freezes playback; Play resumes where it stopped.
- **⟲ Reset** — clears the timeline back to the full static preview.

## Script format

```jsonc
{
  "match":   { "name": "Meshi", "status": "Active now", "avatar": "" },
  "options": { "typingIndicator": true, "showTimestamps": true, "showReadReceipts": true },
  "messages": [
    { "side": "match", "text": "Hey!",        "delay": 800  },
    { "side": "me",    "text": "Hi there 👋", "delay": 1500, "time": "20:51" }
  ]
}
```

- `side` — `"me"` (yellow, right) or `"match"` (grey, left). **Required.**
- `text` — the message body (RTL languages like Hebrew/Arabic auto-align). **Required.**
- `delay` — ms to wait before this message appears. Defaults to 1000.
- `time` — optional; renders a centered timestamp divider before the message
  (only shown when "Show timestamps" is on).

## Notes

- The phone frame targets a 390×844 (iPhone-ish) aspect ratio and scales to fit your window
  height — record the browser window/tab for a crisp mobile look.
- Fonts load from Google Fonts (Nunito / Poppins) for the closest Bumble feel; if offline it
  falls back to a rounded system stack.
- The input bar at the bottom is decorative (for looks only) — the app is driven entirely
  from the Director panel.
