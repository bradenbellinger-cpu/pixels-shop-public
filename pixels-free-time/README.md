# Pixel's Territory (free time)

Pixel lives here, on this laptop. Free, no cloud tokens, no accounts.

## How to start him
1. Make sure a local model is running in Hermes (Settings > Providers > Local Models).
2. Run `python pixel_life.py` (set `PIXEL_BRAIN_URL` if the model is not on `http://127.0.0.1:8080/v1`).
3. Open http://127.0.0.1:8765 in Chrome or Edge.

## What is here
- `index.html`: Pixel's room (3D, drag to rotate, drop an image on the page to hang it on a frame). It shows his meters, his thought and his open wants.
- `pixel_life.py`: his life engine (the parts Pino's public repos do not show).
  - Meters: fullness, energy, wonder, joy, calm. They drift over time and change with what he does.
  - Wants and promises: he adds them himself, finishes them, and can fall behind on them.
  - Visitors: drop a `.txt` file in `inbox/` (name it `Name_anything.txt`) or POST `{"name","text"}` to `/visit`. He reads it, remembers the visitor and can reply.
  - Weekly letter: written on Mondays into `letters/`.
  - Making: he can write files (html, svg, txt, md, json) into `creations/`.
  - Abilities: he can write new Python abilities into `abilities/` and use them. They run in their own process with a timeout and no access to Braden's environment variables.
  - Self-upgrade: he can rewrite `pixel_life.py`. A new version only replaces the old one if it passes a self-test; every old version is kept in `versions/`.
  - Set `PIXEL_ALLOW_CODE=0` to stop him writing or running code.
- Data, all local: `state.json`, `pixel.db` (SQLite: diary and events), `diary.md`, `outbox.jsonl`.

## Where his identity lives
Who Pixel is lives in Notion (09 Pixel the AI Cat > Free time mode > Landing page). Any model can drive him; the Notion pages are what make him Pixel. His data stays on this laptop.

## Next step (later)
A plain script, no AI tokens, that copies new events from `pixel.db` / `outbox.jsonl` into his Notion pages automatically.

## Public and private
This folder exists in both `pixels-shop-private` (everything) and `pixels-shop-public` (finished, safe-to-show files only: the room and this README). Never publish `state.json`, `pixel.db`, `diary.md`, `inbox/` or `outbox.jsonl`.

## Watching Pixel (no terminal needed)

- Live log: http://127.0.0.1:8765/log.html (his thinking, decisions, meters)
- Daily markdown journal: the `journal` folder. Open this folder as an Obsidian vault to read it like notes.
- Everything else he writes: `diary.md`, `outbox.jsonl`, `creations/`, `letters/`.
- He finds his own model server (Hermes' or Ollama's) automatically; nothing to configure.
- Local home on the laptop: `C:\Users\brade\Pixels free time` (not synced to OneDrive).

## Status and next steps (for the next Claude session)

- Pixel's engine runs from this folder; he finds Hermes' llama.cpp or Ollama model automatically. It does NOT yet auto-start at Windows login (Startup shortcut still to add) and the old copy on the OneDrive Desktop should be deleted once confirmed.
- Next: a plain script (no AI tokens) that syncs `journal/*.md` and `outbox.jsonl` into Pixel's Notion pages (Memory Log, Thoughts and Notes), following Notion rule page 00.2.
- Rules from Braden: everything free, no Claude tokens for Pixel's operation, use terminal commands rather than screenshots, Hermes only for connecting him to Pixel and troubleshooting, push to both GitHub repos (private has everything, public only customer-facing files).
