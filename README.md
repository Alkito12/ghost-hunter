# Ghost Hunter Online — Web version

A browser-playable version of the game (Three.js). **No install** — it runs in
any modern browser, and you can host it for free to get a **shareable link**.

This is the way to let anyone play from a link: it's a normal web page.

## What's in it
- 3D first-person ghost hunting (WASD + mouse, click to lock the mouse)
- Hold **left mouse** to fire the vacuum — drains the targeted ghost, pulls it in,
  and jails it in your on-screen storage
- 4 ghost types, currency, kills, score, game over on touch
- **Store** with the 6 weapons (equipped weapon drives suction power)
- Progress **saved in the browser** (localStorage): name, currency, owned
  weapons, high score

> Singleplayer only. Browser multiplayer needs a WebSocket server (a separate
> hosted service), which isn't included here.

## Play it locally
Just open `index.html` in a browser — or serve the folder:
```
cd web
python -m http.server 8170
```
then visit http://localhost:8170 . (Needs internet: Three.js loads from a CDN.)

## Publish it (get a public link)

### Option 1 — itch.io (easiest for games, free)
1. Zip the **contents** of the `web/` folder (so `index.html` is at the zip root).
2. Make an itch.io account → **Upload new project**.
3. Kind of project: **HTML**. Upload the zip, tick **"This file will be played
   in the browser"**.
4. Set the viewport size (e.g. 1280×720, or enable fullscreen). Save → your
   game has a public page you can share.

### Option 2 — GitHub Pages (free)
1. Create a GitHub repo and put `index.html` in it (at the repo root or `/docs`).
2. Repo **Settings → Pages → Source: main branch** (root or `/docs`).
3. After a minute it's live at `https://<you>.github.io/<repo>/`.

### Option 3 — Netlify / Vercel (free, drag-and-drop)
1. Go to app.netlify.com → **Add new site → Deploy manually**.
2. Drag the `web/` folder onto the page.
3. You instantly get a public URL like `https://your-name.netlify.app`.

Any of these give you a link anyone can open and play — no downloads.
