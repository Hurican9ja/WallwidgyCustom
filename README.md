# WallwidgyCustom

A fast, resumable custom wallpaper index pipeline compatible with [`not-ayan/custom_index`](https://github.com/not-ayan/custom_index) and **Wallwidgy_Android**.

Your source folder (`D:\Downloads\MWalls`) is strictly **read-only** — originals are never modified, moved, or deleted.

## Quick Start

1. **Add ONE Gemini API key** from [Google AI Studio](https://aistudio.google.com/app/apikey) to `.env`:
   ```env
   GEMINI_API_KEYS=AIzaSy...
   ```
   *(Because `main.py` packs 8 resized thumbnails per API request, **1,788 wallpapers = ~224 requests**, which fits inside ONE single free-tier Gemini Flash-Lite key's 500 requests/day limit. You can still add comma-separated keys from separate projects if you want automatic rotation.)*

2. **Check the model name on your key:**
   ```powershell
   .\.venv\Scripts\python.exe main.py --check-models
   ```
   If needed, update `GEMINI_MODEL` in `.env`.

3. **Run a 1-request test (8 wallpapers):**
   ```powershell
   .\.venv\Scripts\python.exe main.py --limit 8
   ```
   Inspect `index.json`, `main/`, and `cache/`.

4. **Index the full archive (resumable anytime):**
   ```powershell
   .\.venv\Scripts\python.exe main.py
   ```
   Press `Ctrl+C` anytime to pause — progress is saved after every batch in `processed_files.db`. Running the same command again picks up right where it left off.

5. **Push to a public GitHub repo & plug into Wallwidgy:**
   ```powershell
   git add .
   git commit -m "Add custom wallpaper index"
   git remote add origin https://github.com/<your-username>/WallwidgyCustom.git
   git push -u origin main
   ```
   Raw index URL:
   ```text
   https://raw.githubusercontent.com/<your-username>/WallwidgyCustom/refs/heads/main/index.json
   ```

## Useful Commands
- `.\.venv\Scripts\python.exe main.py --scan` — Read-only stats (formats, sizes, portrait/landscape, duplicates, API call estimate)
- `.\.venv\Scripts\python.exe main.py --check-models` — Verify which Flash/Flash-Lite models your key supports
- `.\.venv\Scripts\python.exe main.py --limit 8` — Test 1 batch end-to-end
- `.\.venv\Scripts\python.exe main.py --rebuild-index` — Regenerate `index.json` from SQLite without API calls
- `.\.venv\Scripts\python.exe main.py --source .\new` — Process future drops from `new/` into the same index
