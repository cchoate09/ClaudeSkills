# Steam Release Reference

---

## Release Philosophy (Batched Approach)

Both projects use a batched release strategy. Group work into batches of 1–2 weeks each,
ordered by priority:

```
Must-have (ship blocker) → Should-have (quality) → Post-launch (nice to have)
```

Track in a `BATCH_PLAN.md` or `STEAM_RELEASE_PLAN.md`. Use status markers:
- ✅ Complete
- 🟡 Partial / in progress
- ⬜ Not started
- ⏭ Deferred to post-launch

### Brushwork Batch Status (as of April 2026)
| Batch | Topic | Status |
|---|---|---|
| 1 | Tutorial + Hint system | ✅ |
| 2 | Real audio (SFX + music) | ⬜ |
| 3 | Typography | ✅ |
| 4 | Accessibility | ✅ |
| 5 | Gamepad / Steam Deck | ⬜ |
| 6 | Generator hardening | 🟡 |
| 7 | Content depth (pencil marks, stats, cosmetics) | ✅ |
| 8 | Steam integration finalization | ⬜ |
| 9 | UX polish (credits, confirmations, auto-pause) | ⬜ |
| 10 | Marketing assets (capsule, trailer, store copy) | ⬜ |
| 11 | QA + launch prep | ⬜ |

---

## Pre-Launch Checklist

### Steam Partner Dashboard Setup
- [ ] App registered and App ID confirmed
- [ ] Store page created (name, short description, long description)
- [ ] Genres, categories, and tags set
- [ ] System requirements filled in
- [ ] Supported languages listed
- [ ] Supported controllers configured
- [ ] Privacy Policy URL set
- [ ] Release date confirmed (or "Coming Soon")

### Store Art Assets (Brushwork / any game)
| Asset | Size | Notes |
|---|---|---|
| Capsule (small) | 231×87 px | Used in search results |
| Capsule (main) | 616×353 px | Top of store page |
| Capsule (header) | 460×215 px | Featured on store front |
| Library capsule | 600×900 px | Player's Steam library |
| Library hero | 3840×1240 px | Library header |
| Icon | 32×32 px | App icon |
| Screenshot (min 5) | 1280×720+ | PNG or JPG, no UI watermarks |
| Trailer (recommended) | 1080p MP4 | 30-90 seconds, gameplay focused |
| Background | 1438×810 px | Optional page background |

**Brushwork visual notes:** The watercolor/ink aesthetic should carry into store art.
Use the brushstroke asset pack and hand-drawn fonts for a cohesive look.

### Achievements Setup
- [ ] All achievements defined in Partner Dashboard
- [ ] Locked and unlocked artwork uploaded (64×64 and 256×256 per achievement)
- [ ] Descriptions reviewed for grammar and tone
- [ ] No achievements that require online leaderboard participation (accessibility)

### Build Readiness
- [ ] Version number set correctly (semver: `1.0.0`)
- [ ] No debug output or dev-only overlays in release build
- [ ] Save migration tested (old saves load correctly)
- [ ] Cloud save sync tested (local ↔ cloud round-trip)
- [ ] Crash reporting configured (if applicable)
- [ ] App ID baked in; `steam_appid.txt` removed from distribution

---

## SteamPipe Upload — Godot (Brushwork)

### Step 1: Export the Game
1. Open Godot → Project → Export
2. Select the Windows/Linux/macOS preset
3. Set export path (e.g., `build/win64/brushwork.exe`)
4. Enable "Embed PCK" for single-file distribution
5. Export

### Step 2: Prepare SteamPipe Directory
```
steamworks_sdk/
├── tools/
│   └── ContentBuilder/
│       ├── builder/        ← steamcmd goes here
│       ├── content/        ← your game files go here
│       └── scripts/        ← VDF build scripts
```

Create a depot VDF (`app_build.vdf`):
```
"AppBuild"
{
  "AppID" "YOUR_APP_ID"
  "Desc" "Brushwork v1.0.0"
  "BuildOutput" "../output/"
  "Depots"
  {
    "YOUR_DEPOT_ID"
    {
      "FileMapping"
      {
        "LocalPath" "./content/*"
        "DepotPath" "."
        "recursive" "1"
      }
    }
  }
}
```

### Step 3: Upload
```bash
# Windows
builder\steamcmd.exe +login <username> +run_app_build scripts\app_build.vdf +quit

# Mac/Linux
./builder_linux/steamcmd.sh +login <username> +run_app_build scripts/app_build.vdf +quit
```

Check upload status in the Steamworks Partner Dashboard under your app's builds.

---

## SteamPipe Upload — Electron (PolitiSim)

PolitiSim has a full automated pipeline. Use the npm scripts:

```bash
# 1. Build the Electron app
npm run electron:build:release

# 2. Verify it works
npm run release:verify

# 3. Prepare SteamPipe content
npm run steampipe:prepare

# 4. Upload to Steam
npm run steampipe:upload
```

The `scripts/prepare-steampipe-build.mjs` script auto-generates the VDF files using
values from `config/steamworks.json`.

### Branches
- `default` — public release branch
- `beta` — `defaultBetaBranch` set in steamworks.json
- Set branch on upload: add `+set_branch beta` or `+set_branch default` to steamcmd args

---

## QA / Launch Testing

### Smoke Test Checklist
- [ ] Fresh install (no saves): game launches, tutorial triggers
- [ ] Achievement unlocks show toast in-game AND unlock in Steam overlay
- [ ] Cloud saves round-trip: complete puzzle on machine A, verify progress on machine B
- [ ] Settings persist across restarts
- [ ] Game launches without Steam running (graceful degradation)
- [ ] Game exits cleanly (no hanging processes)
- [ ] No save corruption after forced exit (Ctrl+C / task kill)

### Regression Test Areas
For Brushwork:
- [ ] All grid sizes (5×5 through 15×15) generate valid puzzles
- [ ] Daily challenge loads correct puzzle for today
- [ ] Leaderboard submission works for daily
- [ ] All 5 themes apply correctly
- [ ] Undo/redo through a full puzzle solution

For PolitiSim:
- [ ] All 5 scenarios load and start correctly
- [ ] Save/load round-trip for all 3 save slots
- [ ] Community scenario import validates and loads
- [ ] Debate flow completes without crash
- [ ] Election night results display correctly

### Steam Deck Testing
- [ ] Resolution: 1280×800 (native), 1280×720 (common)
- [ ] All text readable without squinting
- [ ] All interactive targets ≥ 44px touch/cursor target size
- [ ] Gyro/trackpad comfortable (if applicable)
- [ ] Battery draw acceptable (target < 10W for casual games)

---

## Post-Launch

### Monitoring
- Watch Steam Discussion forums and reviews in first 48 hours
- Set up a crash reporter or error log uploader if possible
- Check Steam's built-in metrics (playtime, completion rates, reviews)

### Patches
- Increment version: `1.0.1`, `1.0.2`, etc.
- Patch notes go in Steam's "Update" news posts (visible on store page)
- Upload patch via SteamPipe using the same process as launch

### Review Response
- Respond to negative reviews professionally, fix reported bugs quickly
- "Recent Reviews" matter most for Steam algorithm — fast patch turnaround helps

---

## Store Copy Guidelines

### Short Description (≤ 300 chars)
Lead with the game's unique hook, not genre labels.
- Bad: "A logic puzzle game based on Nurikabe."
- Good: "Fill the grid with ink and stone in this meditative logic puzzle — where every brushstroke must connect."

### Long Description
Structure: Hook → Core loop → Features → Who it's for
- Use bullet points sparingly (Steam renders markdown-lite)
- Emphasize what makes it different from similar games
- Include accessibility features prominently

### Tags
Pick 5–15 tags. Prioritize specificity over breadth.
- Brushwork: Puzzle, Logic, Relaxing, Casual, Singleplayer, Colorful, Hand-drawn, Daily Challenge
- PolitiSim: Strategy, Political, Simulation, Turn-Based, Singleplayer, Choose Your Own Adventure

### Trailer Script Pattern (Brushwork)
0:00–0:10 — Atmospheric hook (watercolor art, music)
0:10–0:30 — Show the core loop (marking cells, completing a puzzle)
0:30–0:50 — Variety showcase (different grid sizes, themes)
0:50–1:00 — CTA (logo, release date, wishlist)
