# Nihongo Michi — 道

A personal Japanese study PWA for working along one clear path from **N4 through MEXT prep, N3, N2, and N1**. It focuses on real retention across five skills (reading, listening, vocabulary, grammar, and kanji) rather than endless multiple-choice quizzes.

## What's inside

- **Works offline right away:** ships with bundled starter packs in `seed-data.js` and saves all progress locally in `localStorage`.
- **Adaptive daily sessions:** mixes due reviews, new material, short readings, and weak-point drills.
- **Weakness tests:** generates shareable, timed 30-question tests targeting specific gaps.
- **Content studio (`admin.html`):** add or edit lesson packs, bulk import, export backups, and view study stats.
- **Optional study extras:** cultural learning threads, Upstash Redis content sync, and Telegram session reports.

## Files

- `index.html` daily study hub, coach notes, practice modes, and badges
- `roadmap.html` rank ladder, study heatmap, and milestone projections
- `grammar-reference.html` quick grammar reference
- `admin.html` lesson editor and backup console
- `api/` optional Vercel serverless functions for Redis sync, Telegram reports, reminders, and content generation (`generate.js`, `thread.js`)

## Running locally

```bash
npx serve .
```

## Optional Vercel & Redis setup

Deploy the repo root to Vercel. If you want synced lesson editing and Telegram study reports, set these environment variables in Vercel:

| Variable | Purpose |
| :--- | :--- |
| `KV_REST_API_URL` | Upstash Redis REST URL |
| `KV_REST_API_TOKEN` | Upstash Redis REST token |
| `ADMIN_PASSWORD` | Password for admin endpoints and `/api/debug` |
| `RESULTS_SECRET` | Optional shared secret for `/api/results` |
| `TELEGRAM_TOKEN` | Telegram bot token (optional) |
| `TELEGRAM_CHAT_ID` | Telegram chat ID (optional) |
| `GEMINI_API_KEY` / `ANTHROPIC_API_KEY` | Optional keys for admin lesson/thread generation |
