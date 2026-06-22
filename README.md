# FORGE — Daily Strength Tracker

A self-contained daily training + nutrition tracker that runs entirely in your browser. No accounts, no servers, no subscriptions. Everything is stored privately on your device.

---

## What it does

- **Onboarding wizard** — first-time setup asks your age, weight, height, goal (lose fat / gain muscle / maintain), and activity level, then auto-calculates your personal calorie and macro targets using the Mifflin-St Jeor formula
- **Exercise tracking with sliders** — tap the +/− buttons or drag the slider to log reps, km, seconds, or any unit. Going past your target unlocks ⚡ SUPER mode with a gold pulsing badge
- **Nutrition logging** — log food with calories, carbs, fat, and protein. Frequently used foods appear as one-tap quick-add chips
- **Day-complete fire** — when every exercise target and macro goal is met, confetti fires and a streak banner appears with your streak number
- **Level system** — your streak earns you ranks: Recruit → Trainee → Grinder → Forge Iron → Ironclad → Legendary. An XP bar in the top corner tracks progress to your next rank
- **Weight tracking with goal** — log your weight weekly, set a goal (lose/gain), and watch a progress bar fill toward your target
- **12-week heatmap + charts** — see your consistency visually in the Progress tab
- **Fully offline** — after the first visit, the app works with no internet at all (gym basement, mid-run, anywhere)
- **Private by design** — your data never leaves your phone. Use Settings → Export backup to save a copy

---

## Files in this project

```
index.html          ← the entire app (one file)
manifest.json       ← makes it installable as a home screen app
sw.js               ← service worker for offline support
icon-192.png        ← app icon (small)
icon-512.png        ← app icon (large)
icon-maskable-512.png ← adaptive icon for Android
README.md           ← this file
LICENSE.txt         ← Must Read
```

### On Android (Chrome)

1. Open the link in Chrome
2. Tap the **⋮** menu (three dots, top right)
3. Tap **Add to Home screen** or **Install app**
4. It installs as a standalone app with its own icon — no browser bar, just FORGE

### On iPhone (Safari)

1. Open the link in Safari (must be Safari, not Chrome)
2. Tap the **Share** icon (the square with an arrow at the bottom)
3. Tap **Add to Home Screen**
4. Tap **Add** in the top right

After the first open, the service worker caches everything — the app works offline forever after.

---

## Keeping your own data safe

Your data lives only in **your** browser's local storage. It does not sync between devices. To back it up:

1. Open the app → **Settings** tab → **Export backup**
2. Save the `.json` file somewhere safe (Google Drive, iCloud, etc.)
3. To restore on a new phone: **Settings → Import backup** and pick the file

The app will nudge you with a yellow banner if it's been more than a week since your last export.

---

## Privacy note for you

When I share FORGE, it's worth letting you know:

- All data is stored locally on their device — you (the repo owner) cannot see anything
- No analytics, no tracking, no ads
- The only network request the app makes is loading itself from GitHub Pages on first visit
- After that, it's 100% offline
