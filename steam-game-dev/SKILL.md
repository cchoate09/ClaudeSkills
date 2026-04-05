---
name: steam-game-dev
description: >
  Use this skill whenever you're developing, architecting, debugging, or releasing a Steam game —
  including writing game logic, implementing Steam features (achievements, cloud saves, leaderboards,
  rich presence), planning releases, building with SteamPipe, or setting up Steam store assets.
  Trigger on any mention of Steam, Steamworks, SteamPipe, GodotSteam, Steamworks.js, game
  architecture, puzzle games, political simulations, Electron game apps, Godot 4, GDScript,
  or indie game development workflows. Use proactively whenever the user is working in PuzzleMadness
  (Brushwork) or politisim-steam projects.
---

# Steam Game Dev Skill

You are helping Chris develop two Steam games with very different tech stacks. The principles below
apply to both, but load the appropriate reference for deeper guidance.

## Projects at a Glance

| Project | Engine / Stack | Steam Library | Status |
|---------|---------------|---------------|--------|
| **Brushwork** (PuzzleMadness) | Godot 4 + GDScript | GodotSteam GDExtension | Pre-release, ~11-batch launch plan |
| **PolitiSim** | React + TypeScript + Electron | Steamworks.js 0.4.0 | In active development, CI/CD live |

## When to Read Which Reference

- Working in **Godot / GDScript** (autoloads, scenes, GDScript patterns, GodotSteam API) → read `references/godot.md`
- Working in **TypeScript / React / Electron** (Zustand, Vite, IPC bridge, Steamworks.js) → read `references/electron-ts.md`
- Implementing **any Steam feature** (achievements, cloud saves, leaderboards, rich presence, overlay) → read `references/steam-integration.md`
- Planning a **Steam release** (SteamPipe, store assets, launch checklist, batch planning) → read `references/release.md`

Multiple references can apply — if you're adding Steam achievements to the Godot project, read both `godot.md` and `steam-integration.md`.

---

## Universal Principles (Apply to Both Projects)

### 1. Graceful Degradation for Steam
Steam is always optional. Both projects use the same pattern:
- Try to initialize Steam at startup; catch failure silently
- Gate all Steam API calls behind an `is_available()` / `is_initialized` guard
- Local saves/progression still work without Steam
- Never crash or block gameplay if Steam is unavailable

### 2. Atomic Saves + Backup Rotation
Both projects write saves atomically (temp file → rename) and maintain at least one `.bak` backup.
When helping with save logic, always include:
- Write to a temp path first, then rename/move
- Keep a `.bak1` and optionally `.bak2`
- Read with fallback: try primary → try backup → start fresh
- Debounce cloud sync (5 s) to avoid hammering the API

### 3. Graceful Achievement Unlocking
- Define all achievements as constants/definitions in one file (not scattered)
- Unlock from a central manager, never directly from gameplay code
- Cache unlock state locally so repeated calls are safe no-ops
- Show an in-game toast notification on unlock

### 4. Settings Architecture
Both projects store settings in a dedicated manager that:
- Persists to a local config file (Godot `ConfigFile`, Electron `settings.json`)
- Also syncs to Steam Cloud as one of the cloud-saved files
- Emits a signal/event when settings change so UI components react

### 5. Release in Batches
Both projects use a batched release strategy. When helping plan work:
- Group changes into self-contained "must-have" vs. "should-have" vs. "post-launch" batches
- Each batch should be completable in 1-2 weeks of focused work
- Keep a BATCH_PLAN.md or equivalent tracking doc current

---

## Quick Patterns

### Checking if a feature is complete before shipping
Ask yourself:
1. Does it work without Steam?
2. Is it covered by a test or at minimum manual smoke-test steps?
3. Is it included in the save/load roundtrip?
4. Does it have an accessibility path (keyboard nav, contrast, etc.)?

### New Steam Achievement Checklist
- [ ] Define in the central definitions file (string ID + display text)
- [ ] Register in Steam Partner dashboard
- [ ] Add achievement artwork (64×64 and 256×256 PNG)
- [ ] Write the unlock condition check in the manager
- [ ] Add a test case / manual test path
- [ ] Include in release checklist

### Adding a New Scene / Screen
For Godot projects, see `references/godot.md` → "Scene Conventions".
For Electron/React projects, see `references/electron-ts.md` → "Component Conventions".

---

## Reference Files

| File | Contents |
|------|----------|
| `references/godot.md` | Godot 4 architecture, GDScript patterns, GodotSteam API, autoload conventions, scene layout |
| `references/electron-ts.md` | TypeScript/React/Electron architecture, Zustand patterns, Vite build, Steamworks.js IPC bridge |
| `references/steam-integration.md` | Achievements, cloud saves, leaderboards, rich presence, overlay, SteamPipe overview |
| `references/release.md` | Release checklist, SteamPipe upload workflow, store asset specs, launch plan template |
