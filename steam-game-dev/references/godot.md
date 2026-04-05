# Godot 4 Reference — Brushwork (PuzzleMadness)

## Project Layout

```
PuzzleMadness/
├── autoload/          # Global singletons — loaded in project.godot
├── scenes/            # .tscn files, organized by feature
│   └── <feature>/     # e.g., game/, settings/, stats/
├── scripts/           # Pure-logic GDScript (no scene deps)
│   ├── puzzle/        # Generation, solving, verification
│   ├── progression/   # Unlocks, stats, achievements
│   ├── cosmetics/     # Themes, palettes
│   └── tools/         # Dev utilities (validators, bank builders)
├── assets/            # Art, audio, fonts, shaders
├── resources/         # .tres theme files
├── data/              # JSON data files (fallback puzzle bank)
└── docs/              # Planning docs (batch plan, release plan)
```

## Autoload / Singleton Conventions

All global managers live in `autoload/` and are registered in `project.godot`. The naming convention is `<Domain>Manager` with a GDScript `class_name` that matches:

| Autoload Name | File | Responsibility |
|---|---|---|
| `GameManager` | `game_manager.gd` | Scene transitions, current puzzle state |
| `SaveManager` | `save_manager.gd` | Read/write save files, cloud sync debounce |
| `SteamManager` | `steam_manager.gd` | GodotSteam facade — achievements, leaderboards, cloud, rich presence |
| `SettingsManager` | `settings_manager.gd` | User preferences, emits `settings_changed` signal |
| `AudioManager` | `audio_manager.gd` | Music crossfade, SFX pooling |
| `DailyChallengeManager` | `daily_challenge_manager.gd` | Daily puzzle scheduling, streaks |
| `TransitionManager` | `transition_manager.gd` | Ink-wash scene transitions |
| `AchievementNotification` | `achievement_notification.gd` | Toast display on achievement unlock |

**Adding a new autoload:**
1. Create `autoload/<name>_manager.gd` with `extends Node` and `class_name <Name>Manager`
2. In `Project Settings → Autoload`, add it with the singleton name
3. Emit signals for any state changes so scenes can react without direct coupling

## GDScript Patterns

### Naming Conventions
```gdscript
class_name PuzzleData        # PascalCase for class names
var cell_state: int = 0      # snake_case for variables
const CELL_SIZE_BASE = 64    # UPPER_CASE for constants
func _on_puzzle_completed(): # _on_ prefix for signal handlers
func _private_helper():      # leading underscore for private
static func create() -> PuzzleData:  # static constructors
```

### Type Hints — Always Use Them
```gdscript
var cells: Array[CellState] = []
func solve(puzzle: PuzzleData) -> SolveResult:
    pass
```

### Signal-Based Communication
Scenes communicate via signals, not direct references. This keeps scenes decoupled:
```gdscript
# In the emitter:
signal puzzle_completed(time_ms: int, hints_used: int)
emit_signal("puzzle_completed", elapsed, hint_count)

# In the subscriber (after get_node or $reference):
puzzle_grid.puzzle_completed.connect(_on_puzzle_completed)
```

Core signals in the project:
- `GameManager.scene_changed`
- `SettingsManager.settings_changed`
- `SteamManager.achievement_unlocked(api_name)`
- `DailyChallengeManager.streak_updated(current, longest)`

### Undo/Redo Pattern (PuzzleData)
```gdscript
# Start a batch (for drag operations)
puzzle_data.begin_batch()
for cell in dragged_cells:
    puzzle_data.set_cell(cell, new_state)
puzzle_data.end_batch()

# Undo
puzzle_data.undo()
# Redo
puzzle_data.redo()
```

### Error Handling
```gdscript
# Use push_error / push_warning, not print
if not file.open(path, FileAccess.READ) == OK:
    push_error("Failed to open save file: %s" % path)
    return null
```

## Scene Conventions

### Scene File Organization
Each feature gets its own subfolder under `scenes/`:
```
scenes/
├── main_menu/
│   └── main_menu.tscn         # + main_menu.gd
├── game/
│   ├── game.tscn              # + game.gd (composer scene)
│   ├── grid/
│   │   ├── puzzle_grid.tscn   # Grid container
│   │   └── cell.tscn          # Individual cell
│   ├── hud/
│   │   └── hud.tscn
│   ├── completion_overlay.tscn
│   └── pause_overlay.tscn
```

### Adding a New Scene
1. Create `scenes/<feature>/<name>.tscn` and `scenes/<feature>/<name>.gd`
2. The `.gd` script should `extends Control` (or appropriate node)
3. Wire up any autoload signals in `_ready()`
4. Register any transitions through `TransitionManager`

### Scene Transitions
```gdscript
# Via GameManager
GameManager.go_to_scene("res://scenes/game/game.tscn")

# With data passed
GameManager.selected_width = 7
GameManager.selected_height = 7
GameManager.selected_difficulty = "medium"
GameManager.go_to_scene("res://scenes/game/game.tscn")
```

## Puzzle System

### Data Flow
```
User selects puzzle → GameManager sets width/height/difficulty
→ game.tscn loads → puzzle_repository.gd acquires puzzle
→ PuzzleGrid displays → cell.gd handles input
→ PuzzleData records state (with undo/redo)
→ completion check → nurikabe_solver.gd verifies
→ StatsTracker updates → SteamManager unlocks achievements
```

### PuzzleRepository Routing
```gdscript
# puzzle_repository.gd tries in order:
# 1. Curated bank (hand-crafted puzzles)
# 2. Runtime generation (nurikabe_generator.gd)
# 3. Fallback bank (data/fallback_puzzle_bank.json)
var puzzle = PuzzleRepository.get_puzzle(width, height, difficulty)
```

### Difficulty Config
Difficulty affects generator parameters:
| Difficulty | Island size bias | Black cell density | Timeout |
|---|---|---|---|
| Easy | Larger islands | Lower | 2s |
| Medium | Mixed | Medium | 2s |
| Hard | Smaller | Higher | 2s |
| Expert | Minimal | High | 2s |

## Save System

```gdscript
# save_manager.gd — atomic write pattern
func _write_json_file(path: String, data: Dictionary) -> bool:
    var temp_path = path + ".tmp"
    var file = FileAccess.open(temp_path, FileAccess.WRITE)
    if not file:
        return false
    file.store_string(JSON.stringify(data, "\t"))
    file.close()
    # Rotate backups
    if FileAccess.file_exists(path + ".bak1"):
        DirAccess.rename_absolute(path + ".bak1", path + ".bak2")
    if FileAccess.file_exists(path):
        DirAccess.rename_absolute(path, path + ".bak1")
    # Atomic rename
    DirAccess.rename_absolute(temp_path, path)
    return true
```

Cloud sync is debounced — `SaveManager` sets a 5-second timer after any save and calls `SteamManager.sync_to_cloud()` once it fires.

## GodotSteam Integration

### Initialization (steam_manager.gd)
```gdscript
func _ready() -> void:
    if not Engine.has_singleton("Steam"):
        push_warning("GodotSteam not available — running without Steam")
        _steam_available = false
        return
    var init = Steam.steamInitEx(false)  # false = don't restart if not running
    if init["status"] != Steam.STEAM_API_INIT_RESULT_OK:
        _steam_available = false
        return
    _steam_available = true
    Steam.connect("user_achievement_stored", _on_achievement_stored)
```

### Achievement Unlock
```gdscript
# From anywhere:
SteamManager.unlock_achievement("FIRST_STEPS")

# In steam_manager.gd:
func unlock_achievement(api_name: String) -> void:
    if not _steam_available or _unlocked_cache.has(api_name):
        return
    Steam.setAchievement(api_name)
    Steam.storeStats()
    _unlocked_cache[api_name] = true
    emit_signal("achievement_unlocked", api_name)
    AchievementNotification.show(api_name)
```

### Leaderboard Pattern
```gdscript
# Upload score
SteamManager.upload_leaderboard_score("leaderboard_2026_04_05", time_ms)

# In steam_manager.gd — handle is cached per board name:
func upload_leaderboard_score(board_name: String, score: int) -> void:
    if not _steam_available:
        return
    if _leaderboard_handles.has(board_name):
        _do_upload(_leaderboard_handles[board_name], score)
    else:
        Steam.findLeaderboard(board_name)
        _pending_uploads[board_name] = score
        # _on_leaderboard_find_result fires → cache handle → upload
```

### Rich Presence
```gdscript
Steam.setRichPresence("steam_display", "#StatusPlaying")
Steam.setRichPresence("grid_size", "7x7")
Steam.setRichPresence("difficulty", "Hard")
# Clear on main menu:
Steam.setRichPresence("steam_display", "#StatusMenu")
```

## Accessibility Checklist (Already in Project)

- Colorblind filter modes: deuteranopia, protanopia, tritanopia
- UI scale: 80% – 150%
- Reduced motion mode (disables tween animations)
- High contrast mode
- Custom keybinding (undo, redo, reset view)

When adding new UI elements, verify they respect all four of these settings.

## Shader Files

| File | Purpose |
|---|---|
| `watercolor_bg.gdshader` | Animated watercolor background (main menu, game) |
| `ink_fill.gdshader` | Cell fill animation when marking black |
| `paper_overlay.gdshader` | Parchment texture layered on top |
| `transition.gdshader` | Ink-wash wipe used between scenes |

To use a shader on a node: assign a `ShaderMaterial` resource in the inspector and set the `.gdshader` path.

## Dev Tools

Located in `scripts/tools/`, these are in-editor scripts run from the Godot script editor:

| Script | Usage |
|---|---|
| `puzzle_batch_validator.gd` | Stress-tests generator across all size/difficulty combos |
| `curated_bank_builder.gd` | Generates and writes the curated bank |
| `fallback_bank_builder.gd` | Builds fallback_puzzle_bank.json |
| `runtime_bank_capture.gd` | Captures live-generated puzzles to bank |
| `curated_bank_audit.gd` | Validates every curated puzzle has a unique solution |

Run them by opening the script and pressing the "Run" button (▶) in the top-right of the script editor.
