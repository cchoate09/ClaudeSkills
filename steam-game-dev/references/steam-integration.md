# Steam Integration Reference

This covers Steam features used across both projects. Consult alongside the engine-specific
reference (godot.md or electron-ts.md) for implementation details.

---

## Steam App IDs

| Project | App ID | Notes |
|---|---|---|
| Brushwork (PuzzleMadness) | TBD (0 placeholder) | Awaiting Steamworks Partner registration |
| PolitiSim | 4553770 | Live in `config/steamworks.json` |

For local development without a registered App ID (Brushwork), GodotSteam degrades gracefully.
For PolitiSim, Steam must be running locally with the app owned for Steamworks.js to initialize.

---

## Achievements

### Design Principles
- Give achievements at natural milestones, not arbitrary grind points
- Include discovery achievements (first-time actions), mastery achievements (skill-based), and personality achievements (unusual paths)
- Unlock immediately when the condition is met — don't batch
- Show an in-game toast (both projects implement this already)
- Achievement API names are UPPER_SNAKE_CASE strings (e.g., `"FIRST_STEPS"`, `"LANDSLIDE_VICTORY"`)

### Brushwork Achievement Categories (30+ defined)
```
Milestones:    FIRST_STEPS, GETTING_STARTED, DEDICATED, PUZZLE_MASTER
Sizes:         GROWING_UP, STEPPING_LARGER, DOUBLE_DIGITS, MARATHON, WELL_ROUNDED
Difficulties:  STEPPING_UP, HARDENED, EXPERT_TERRITORY, GRAND_MASTER
Speed:         QUICK_SKETCH, SPEED_DEMON, LIGHTNING_FAST
Streaks:       ON_A_ROLL, STREAK_MASTER, MONTHLY_DEVOTION
Daily:         DAILY_DABBLER, WEEKLY_REGULAR, MONTHLY_MARATHONER
Hints:         PURE_DEDUCTION, HINT_APPRENTICE, NOTE_TAKER
```

### PolitiSim Achievement Categories (16 defined)
```
Victories:     VICTORY, LANDSLIDE_VICTORY, PRIMARY_SWEEP
Milestones:    UNDER_THE_LIGHTS, FIRST_ENDORSEMENT
Challenges:    SHOESTRING_BUDGET, COME_FROM_BEHIND
```

### Adding a New Achievement (Universal Process)
1. **Define** it in the central definitions file with API name, display name, description
2. **Register** it in the Steam Partner Dashboard under your app's Achievements tab
3. **Create artwork**: 64×64 PNG (default/locked state) + 256×256 PNG (achieved state)
4. **Implement** the condition check in the achievement manager
5. **Test** by triggering the condition in dev; verify the Steam overlay shows it
6. **Add** to your achievement artwork upload checklist

### Achievement Artwork Specs
- Format: PNG, RGB or RGBA
- Locked (default): 64×64 px
- Achieved: 64×64 px (shown after unlock)
- Store page: 256×256 px
- Style: should match game aesthetic; don't use the same icon for every achievement

---

## Cloud Saves

### What to Sync
Both projects sync multiple files to Steam Cloud. The general pattern:

| File | Contents |
|---|---|
| `stats.json` / `stats.json` | Completion counts, streaks, time played |
| `progression.json` | Unlocks, difficulty/size progress |
| `cosmetics.json` | Purchased/unlocked cosmetic themes |
| `daily.json` | Daily challenge history and leaderboard entries |
| `settings.cfg` / `settings.json` | User preferences |

### Sync Strategy: Timestamp Wins
Neither project blindly overwrites. They compare timestamps and keep the newer file.

```typescript
// SteamSync.ts pattern (PolitiSim)
async function syncSave(filename: string, localData: SaveData): Promise<SaveData> {
  const cloudRaw = await window.steamApi.cloudRead(filename)
  if (!cloudRaw) {
    // No cloud data — write local to cloud
    await window.steamApi.cloudWrite(filename, JSON.stringify(localData))
    return localData
  }
  const cloudData: SaveData = JSON.parse(cloudRaw)
  if (cloudData.lastSaved > localData.lastSaved) {
    return cloudData  // Cloud wins
  }
  // Local wins — push to cloud
  await window.steamApi.cloudWrite(filename, JSON.stringify(localData))
  return localData
}
```

```gdscript
# SteamManager pattern (Brushwork)
func sync_to_cloud() -> void:
    if not _steam_available:
        return
    for file_name in CLOUD_FILES:
        var local_path = SaveManager.get_save_path(file_name)
        var content = FileAccess.get_file_as_string(local_path)
        Steam.fileWrite(file_name, content.to_utf8_buffer())
```

### Cloud Save Quotas
Steam Cloud has per-game quotas (default: 100 MB storage, 100 files). Keep save files small:
- JSON, not binary
- Only necessary data (no large lookup tables or redundant structures)
- Compress if individual files approach 1 MB

---

## Leaderboards

### Brushwork — Daily Challenge Leaderboards
- One leaderboard per day: `leaderboard_YYYY_MM_DD`
- Score = completion time in milliseconds (lower is better)
- Scope: Global, Friends, Around Player

```gdscript
# Submitting a score
SteamManager.upload_leaderboard_score(
    "leaderboard_%s" % Time.get_date_string_from_system().replace("-", "_"),
    elapsed_ms
)
```

### PolitiSim — (not currently implemented)
If adding leaderboards: use a meaningful, fixed set of board names (e.g., per scenario ID).

### Leaderboard Best Practices
- Use `UploadLeaderboardScore` with `k_ELeaderboardUploadScoreMethodKeepBest` so a player's personal best is preserved
- Download only what you display — don't pull thousands of entries
- Cache handles: finding a leaderboard by name makes a round-trip; cache the handle locally
- Show "No score yet" gracefully if the player hasn't submitted

---

## Rich Presence

Rich presence shows what a player is doing in their Steam friends list.

### Brushwork Implementation
```gdscript
# Playing a puzzle
func set_presence_playing(width: int, height: int, difficulty: String) -> void:
    Steam.setRichPresence("steam_display", "#StatusPlaying")
    Steam.setRichPresence("grid_size", "%dx%d" % [width, height])
    Steam.setRichPresence("difficulty", difficulty.capitalize())

# On main menu
func set_presence_menu() -> void:
    Steam.setRichPresence("steam_display", "#StatusMenu")
    Steam.clearRichPresence()
```

Rich presence strings must be defined in the Steam Partner Dashboard's rich presence
localization file before they'll display correctly.

### Rich Presence Limits
- Max 20 key-value pairs
- Keys: max 64 bytes
- Values: max 256 bytes
- `steam_display` is the primary display key (uses localized template strings)

---

## Steam Overlay

The Steam overlay (Shift+Tab) is enabled by default when Steam initializes.

For Godot (GodotSteam): overlay hooks in automatically once `steamInitEx()` succeeds.
For Electron (Steamworks.js): call `client.overlay.activateGameOverlay('Community')` to open specific overlay pages.

### Overlay Considerations
- Pause the game when the overlay opens (listen for `GameOverlayActivated` callback)
- Don't lock input or show modal dialogs that can't be dismissed when overlay is open

```gdscript
# Godot: listen for overlay toggle
Steam.connect("overlay_toggled", _on_overlay_toggled)

func _on_overlay_toggled(active: bool) -> void:
    if active:
        get_tree().paused = true
    else:
        get_tree().paused = false
```

---

## Steam Input (Gamepad)

Brushwork has gamepad/Steam Deck support planned (Batch 5). When implementing:

1. Enable Steam Input in the Steam Partner Dashboard for your app
2. Create an `actions.vdf` file defining your action sets and actions
3. In Godot: use `Steam.getDigitalActionData()` and `Steam.getAnalogActionData()`
4. Map actions to Godot's `InputMap` entries for seamless keyboard/gamepad switching
5. Show controller glyphs via `Steam.getInputTypeForHandle()`

Steam Deck checklist:
- [ ] All controls reachable with controller only
- [ ] UI scales to 1280×800 display
- [ ] Text readable at TV viewing distance (min 18pt effective size)
- [ ] Tested in Desktop Mode and Game Mode
- [ ] Performance target: stable 60fps at 1280×800

---

## DRM and Launch Options

Both projects target a no-DRM release (Steam is optional, not required to run).
- Don't encrypt or obfuscate game files in ways that prevent offline play
- Include a `steam_appid.txt` file in the root with your App ID for development

```
# steam_appid.txt
4553770
```

This file tells the Steamworks SDK which app to connect to when Steam is running.
Delete or gitignore it before shipping (the shipping build uses the App ID baked into the binary).
