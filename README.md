# WeekGrid — Weekly Commitment Matrix

A paper-journal style **weekly commitment matrix** that runs as a single-file web app.
Plan the week as promises to yourself, track them in a bullet-journal grid, carry unfinished items across weeks, and review — with zero backend and zero running cost.

**▶ Live demo: https://d1damien.github.io/weekgrid/**

Open it in iPhone Safari → Share → **Add to Home Screen**, and it runs full-screen like a native app.

![status](https://img.shields.io/badge/type-single--file%20PWA-brightgreen) ![backend](https://img.shields.io/badge/backend-none-blue) ![hosting](https://img.shields.io/badge/hosting-GitHub%20Pages-black)

## What it does

- **MY WEEK** — a 2-D commitment matrix: commitment lanes (projects / habits / metrics / reviews) × 7 days, with a frozen first column, a highlighted "today" column, and a NOTICEABLE EVENTS row. One screen, no vertical scrolling.
- **Bullet-journal states** — every cell item is `todo / ◐ doing / ✓ done / → carried / × cancelled`, with italic micro-notes.
- **CALENDAR** — month view for navigation only (jump to any week).
- **COMMITMENTS** — the week's promises, self-marked `✓ / ✗ / ◐` at review time.
- **REVIEW** — read-only matrix + one-line quantified review, one-tap cross-week carry-over (items *move*, never duplicate), and week locking.
- **ME** — data management: Google Drive sync settings, JSON import/export backup.
- **Local-first** — all data persists in `localStorage`; nothing leaves the device except the optional Drive sync below.

## Google Drive auto-sync (optional)

The app can sync its data JSON to the user's own Google Drive — still with **no server**:

- Google Identity Services (GIS) token flow + Drive API v3, called directly from the browser.
- **Least-privilege scope**: only `drive.file` — the app can see and touch *only files it created itself* (one folder, one JSON file).
- **Conflict guard**: every save stamps `updatedAt`; before each upload the remote file's timestamp is compared, and if the cloud copy is newer it is pulled and applied instead of overwritten — so phone and desktop never clobber each other.
- Debounced auto-sync after edits, plus a silent alignment pass on page load.

Setup: create a Google Cloud OAuth client (Web type), add the Pages origin under *Authorized JavaScript origins*, paste the Client ID into the ME tab once. The consent screen can stay in "Testing" mode for personal use — no Google verification review needed.

## Tech notes

| Aspect | Choice |
|---|---|
| Format | One self-contained `index.html` (~100 KB), no build step, no framework |
| UI | Tailwind CSS (CDN) + hand-rolled CSS variables, paper-journal aesthetic |
| State | Plain JS object model (`commitments / tasks / events / weeks`), single `persist()` write path |
| Storage | `localStorage` + optional Google Drive JSON sync |
| Hosting | GitHub Pages (static, HTTPS) |
| Install | iOS PWA via `apple-mobile-web-app-capable` meta + inline SVG touch icon |

## My role

Product definition, requirements, design direction and iteration were directed by me; the app was built through AI-assisted development, and I reviewed, integrated (Drive sync, OAuth setup) and deployed it. A personalized edition for legal practice is maintained separately: [lawyernickgao](https://github.com/D1damien/lawyernickgao).

## 中文简介

周承诺矩阵：把一周写成对自己的承诺。左侧固定承诺泳道、上方七天横轴的子弹笔记式矩阵，配合跨周结转（只移不抄）、周锁定与一线量化复盘。单文件 HTML、零后端、零成本托管在 GitHub Pages，可添加到 iPhone 主屏幕全屏使用；数据本地存储，并可通过 Google Drive API（仅 `drive.file` 最小权限 + 时间戳防覆盖）在自己的云盘自动同步。

## Files

- `index.html` — the entire app
- `PRD.md` — product requirements & data model
- `HANDOFF_FOR_MUSE.md` — deployment / sync handover notes
