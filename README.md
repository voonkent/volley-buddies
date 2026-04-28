# 🐥 Volley Buddies 🐰

A cute single-file volleyball game — chick vs bunny on a sunset beach. Plays in any modern browser.

**Modes:** 1P vs CPU · 2P local (same keyboard)

**Controls:**
- **P1:** `A` / `D` move · `W` jump · `S` or `Space` spike
- **P2:** `←` / `→` move · `↑` jump · `↓` spike
- **P** or **Esc** pause · **R** restart

Spike = jump near the ball, then hit the spike key while airborne. Yellow glow = ready.

---

## Deploy to GitHub Pages

It's literally one file. Three steps:

### 1. Create a repo

On [github.com](https://github.com) → **New repository**. Name it whatever (e.g. `volley-buddies`). Public repo is required for free GitHub Pages.

### 2. Push `index.html`

If you're using git locally:

```bash
git init
git add index.html
git commit -m "first volley"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/volley-buddies.git
git push -u origin main
```

Or just drag-and-drop `index.html` into the repo via the GitHub web UI (**Add file → Upload files**).

### 3. Enable Pages

In your repo: **Settings → Pages** (left sidebar).

- **Source:** Deploy from a branch
- **Branch:** `main` · **Folder:** `/ (root)`
- Click **Save**

Wait ~1 minute. Your game will be live at:

```
https://YOUR_USERNAME.github.io/volley-buddies/
```

That's it. Share the URL.

---

## Want online multiplayer later?

The game has hidden online multiplayer code, ready to go. Two things you'd need:

1. **Re-enable the UI:** in `index.html`, find this CSS block and delete it:
   ```css
   .mode-btn[data-mode="online"] { display: none !important; }
   #onlinePanel { display: none !important; }
   ```

2. **Run a WebSocket server** somewhere (Render, Railway, Fly.io). Ask me and I can hand you the `server.js` again.

GitHub Pages itself can't host the server — it only serves static files — so the server has to live elsewhere.

---

## License

MIT. Vibe on.
