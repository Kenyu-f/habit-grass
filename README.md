# habit-grass

A minimal, GitHub-contribution-graph-style habit tracker. Log daily minutes for anything you're trying to build a habit around — strength training, mathematics, Persian — and watch the grass fill in.

No accounts, no backend, no build step. It's a single HTML file that runs entirely in your browser.

## Why

Streak counters punish you for missing a day by resetting to zero. A contribution graph doesn't — one pale square just sits there, and every day after it makes the gap smaller. That bias toward *getting back on* rather than *starting over* is, borrowed from how GitHub visualizes commits, arguably the best interface anyone has designed for behavior tracking. habit-grass applies it to whatever you're trying to stick with.

## Features

- **Multiple habits, tracked independently** — each gets its own name, color, and heatmap
- **Minutes-based logging** — record how long you spent, not just a checkbox
- **A full year of history at a glance** — 371-day contribution-style grid per habit, shaded by relative effort
- **Streak tracking** — current consecutive-day streak per habit
- **Click any past square to edit it** — no separate date picker to fight with
- **Local-only storage** — everything is saved to your browser via `localStorage`; nothing leaves your device
- **YAML export** — download your full history as a structured `.yaml` file at any time

## Getting started

Clone the repo and open `index.html` in a browser:

```bash
git clone https://github.com/<your-username>/habit-grass.git
cd habit-grass
open index.html   # or just double-click it
```

Or host it anywhere that serves static files — GitHub Pages, Netlify, a personal server. There's nothing to build.

## Data and privacy

All data lives in your browser's `localStorage`, scoped to whatever origin you're viewing the page from. Nothing is sent to a server. Clearing your browser data will clear your history, so export regularly if you want a backup.

## Exporting your history

Click **YAMLでエクスポート** to download a snapshot of everything you've logged:

```yaml
habits:
  - id: h3k9dq2
    name: "筋トレ"
    color: "#2da44e"
entries:
  "筋トレ":
    2026-08-15: 15
    2026-08-16: 20
    2026-08-18: 10
```

Useful for backups, migrating machines, or feeding your own analysis scripts.

## Roadmap ideas

- [ ] Import from a previously exported YAML file
- [ ] Weekly/monthly summary view
- [ ] Configurable reminder notifications
- [ ] Multi-device sync (would require a backend — currently out of scope)

Contributions and issues welcome.

## License

MIT
