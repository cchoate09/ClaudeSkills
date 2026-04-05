# Electron + TypeScript Reference — PolitiSim

## Project Layout

```
politisim-steam/
├── src/
│   ├── App.tsx                  # Root component — tab/route switching
│   ├── components/              # 23 React UI components
│   ├── core/                    # 28+ pure game logic modules (no React deps)
│   ├── store/                   # Zustand state stores
│   │   ├── gameStore.ts         # All game state (400+ lines)
│   │   └── settingsStore.ts     # UI settings and preferences
│   └── types/                   # Shared TypeScript interfaces
├── public/
│   ├── electron/
│   │   ├── main.cjs             # Electron main process (window creation)
│   │   ├── preload.cjs          # IPC bridge exposed to renderer
│   │   └── steam.cjs            # Steam API calls (Steamworks.js)
│   └── mods/                    # Scenario JSON data + MODDING_GUIDE.md
├── config/
│   └── steamworks.json          # appId, depotId, storeItemId
├── scripts/                     # Build + Steam upload scripts
├── tests/                       # Node.js built-in test runner
├── docs/                        # Steam release checklists
├── vite.config.ts               # Bundle chunk strategy
└── package.json                 # npm scripts (see below)
```

## Architecture Overview

```
Renderer (React + Vite)         Electron Main Process
┌──────────────────────────┐    ┌────────────────────────────┐
│ App.tsx                  │    │ main.cjs                   │
│  └─ <View /> components  │    │  └─ BrowserWindow          │
│      └─ useGameStore()   │◄──►│                            │
│      └─ useSettingsStore │    │ preload.cjs (IPC bridge)   │
│                          │    │  window.steamAPI.unlock()  │
│ core/ (no React)         │    │  window.steamAPI.cloudRead │
│  └─ SimulationEngine.ts  │    │  window.steamApi.cloudWrite│
│  └─ ElectionMath.ts      │    │                            │
│  └─ Achievements.ts      │    │ steam.cjs (Steamworks.js)  │
│  └─ SteamSync.ts         │    │  Steam.activateAchievement │
│  └─ ...                  │    │  Steam.cloud.readFile()    │
└──────────────────────────┘    └────────────────────────────┘
```

## State Management (Zustand)

All game state lives in `src/store/gameStore.ts`. Components access it via the `useGameStore` hook.

```typescript
// Accessing state in a component
import { useGameStore } from '../store/gameStore'

const MyComponent = () => {
  const { candidate, rivals, budget, advanceWeek } = useGameStore()
  return <button onClick={advanceWeek}>Next Week</button>
}
```

**Key state domains in `gameStore.ts`:**
- Campaign resources: `budget`, `stamina`, `trust`, `momentum`
- Player identity: `candidate` (name, ideology, party)
- Game phase: `phase` ('primary' | 'convention' | 'general' | 'ended')
- Rivals: `rivals[]` (AI candidates with own strategies)
- Week tracking: `currentWeek`, `currentDate`
- Completion: `electionResults`, `isGameOver`

**Adding new state:**
1. Add the field to the store's `State` interface in `gameStore.ts`
2. Add an action (setter) to the `Actions` interface
3. Implement the action in `create()`
4. Initialize in `resetGame()`

```typescript
// Pattern for adding a new field
interface State {
  newField: string
}
interface Actions {
  setNewField: (val: string) => void
}
// In create():
setNewField: (val) => set({ newField: val }),
```

**Settings store:**
```typescript
import { useSettingsStore } from '../store/settingsStore'
const { musicVolume, setMusicVolume } = useSettingsStore()
```

## Core Module Conventions

Files in `src/core/` contain pure TypeScript logic — no React imports, no Zustand imports.
They receive data as arguments and return results. The store calls them.

```typescript
// GOOD — pure function in core/
export function calculateDelegateShare(
  candidate: Candidate,
  stateData: StateData,
  spendingBonuses: SpendingBonuses
): number { ... }

// The store calls core/ functions in actions:
// In gameStore.ts action:
advanceWeek: () => set((state) => {
  const newDelegates = calculateDelegateShare(state.candidate, ...)
  return { delegateCount: newDelegates }
})
```

**Core module map:**
| File | Role |
|---|---|
| `SimulationEngine.ts` | Weekly turn processing, rival AI |
| `ElectionMath.ts` | Ideology scoring, turnout, bonuses |
| `PrimaryRules.ts` | Delegate math per state |
| `ElectionNight.ts` | General election outcome |
| `CampaignStrategy.ts` | Media channels, donor blocs, spending |
| `FieldOperations.ts` | Field offices, volunteers, surrogates |
| `DebateData.ts` | Debate scheduling, outcomes, standing |
| `ConventionData.ts` | Delegate voting rounds |
| `EndorsementData.ts` | Endorsement roster, weekly resolution |
| `EventModal.ts` | Random events, crises, opportunities |
| `OppositionResearch.ts` | Research commissioning and release |
| `Achievements.ts` | Achievement catalog and unlock checks |
| `SteamSync.ts` | Cloud save timestamp comparison |
| `ScenarioContent.ts` | Rival profiles, VP candidates, event decks |
| `ScenarioImport.ts` | Community scenario loading |
| `ScenarioValidation.ts` | JSON schema validation for mods |
| `StateIdentity.ts` | State demographics and action multipliers |
| `VoiceManager.ts` | Audio/voice playback |

## Component Conventions

### File Structure
Each component is a `.tsx` file. Larger components have a paired `.css` file:
```
src/components/
├── CandidateCreator.tsx      # Player setup
├── CandidateCreator.css
├── PrimaryElectionView.tsx   # Main primary screen
├── GeneralElectionView.tsx
├── USAMap.tsx                # D3 + React Simple Maps
├── AnalyticsDashboard.tsx
├── CampaignHQView.tsx
├── StateActionPanel.tsx
├── DebateScreen.tsx
├── ElectionNightScreen.tsx
├── EndGameScreen.tsx
└── EventModal.tsx            # Random event overlay
```

### Adding a New Screen
1. Create `src/components/<ScreenName>.tsx`
2. Add lazy import in `App.tsx`:
   ```typescript
   const ScreenName = lazy(() => import('./components/ScreenName'))
   ```
3. Add a route/tab condition in `App.tsx`'s render logic
4. Pass props from `useGameStore()` rather than prop-drilling

### Lazy Loading Pattern (App.tsx)
```typescript
import { lazy, Suspense } from 'react'
const HeavyComponent = lazy(() => import('./components/HeavyComponent'))

// In JSX:
<Suspense fallback={<div>Loading...</div>}>
  <HeavyComponent />
</Suspense>
```

## Electron IPC Bridge

The preload script (`public/electron/preload.cjs`) exposes a safe API to the renderer:

```javascript
// preload.cjs
contextBridge.exposeInMainWorld('steamApi', {
  unlockAchievement: (apiName) => ipcRenderer.invoke('steam:unlock', apiName),
  cloudRead: (filename) => ipcRenderer.invoke('steam:cloud:read', filename),
  cloudWrite: (filename, data) => ipcRenderer.invoke('steam:cloud:write', filename, data),
  getPlayerName: () => ipcRenderer.invoke('steam:player:name'),
})
```

```typescript
// In renderer code (TypeScript):
declare global {
  interface Window {
    steamApi: {
      unlockAchievement: (apiName: string) => Promise<void>
      cloudRead: (filename: string) => Promise<string | null>
      cloudWrite: (filename: string, data: string) => Promise<void>
      getPlayerName: () => Promise<string>
    }
  }
}

// Usage:
await window.steamApi.unlockAchievement('VICTORY')
```

### Adding a New IPC Handler
1. Add the handler in `public/electron/main.cjs`:
   ```javascript
   ipcMain.handle('steam:my-action', async (event, arg) => {
     return steamModule.myAction(arg)
   })
   ```
2. Implement in `public/electron/steam.cjs`
3. Expose via `contextBridge` in `preload.cjs`
4. Declare type in renderer TypeScript

## Steamworks.js Integration

```javascript
// public/electron/steam.cjs
const { steamworks } = require('steamworks.js')
const client = steamworks.init(4553770)  // App ID from config/steamworks.json

// Achievements
function unlockAchievement(apiName) {
  try {
    client.achievement.activate(apiName)
  } catch (e) {
    console.warn('Achievement unlock failed:', e.message)
  }
}

// Cloud saves
function cloudRead(filename) {
  try {
    return client.cloud.readFile(filename)
  } catch {
    return null
  }
}

function cloudWrite(filename, data) {
  try {
    client.cloud.writeFile(filename, data)
  } catch (e) {
    console.warn('Cloud write failed:', e.message)
  }
}
```

## Build System

### Key npm Scripts
```bash
npm run dev               # Vite dev server (http://localhost:5173)
npm run build             # TypeScript + Vite production build → dist/
npm run electron:dev      # Vite + Electron in dev mode (hot-reload)
npm run electron:build    # Package Electron app (unsigned)
npm run electron:build:release  # Signed release build → release/
npm run electron:smoke:packaged # Smoke-test the packaged build
npm run release:verify    # Full pipeline: build + smoke + readiness
npm run lint              # ESLint check
npm test                  # Node.js built-in test runner
npm run steampipe:prepare # Stage content for SteamPipe
npm run steampipe:upload  # Upload to Steam
```

### Vite Bundle Chunking (vite.config.ts)
The project splits bundles manually to keep initial load fast:
- `map-stack` — D3, React Simple Maps (geographic rendering)
- `recharts-stack` — Recharts (election night charts)
- `framework` — React, ReactDOM
- `vendor` — everything else (lodash, zustand, etc.)

When adding a large library, consider whether it belongs in a new manual chunk.

### TypeScript Config
Three tsconfig files exist (composite project):
- `tsconfig.json` — references the others
- `tsconfig.app.json` — renderer source (strict mode, bundler module resolution)
- `tsconfig.node.json` — build scripts and Electron main (CommonJS)

## Testing

Tests live in `tests/` and use Node.js's built-in `--test` flag (no Jest/Vitest).

```typescript
// tests/my-feature.test.ts
import { describe, it } from 'node:test'
import assert from 'node:assert'
import { myFunction } from '../src/core/MyModule'

describe('myFunction', () => {
  it('returns expected result', () => {
    assert.strictEqual(myFunction(input), expected)
  })
})
```

Run with: `npm test`

**Existing test coverage:**
- Campaign economy, debate flow, opposition research
- Primary calendar and delegate math
- Rival AI consistency, scenario validation
- Steam Cloud sync logic, store roundtrip serialization
- Voice manifest generation

When adding a new core module, add a corresponding test file.

## Scenario / Modding System

Scenarios are JSON files in `public/mods/<scenario-name>/`:
```
public/mods/
├── manifest.json              # List of all scenario IDs + metadata
└── road-to-2024/
    ├── scenario.json          # Scenario metadata
    └── states.json            # State demographics, delegates, multipliers
```

The `ScenarioImport.ts` + `ScenarioValidation.ts` modules handle loading and validating these.
See `public/mods/MODDING_GUIDE.md` for the full JSON schema.

## CI/CD (GitHub Actions)

`.github/workflows/ci.yml` runs on every push/PR:
1. `npm ci` — install dependencies
2. `npm run lint` — ESLint
3. `npm test` — all tests
4. `npm run build` — Vite build
5. `npm run release:verify` — package + smoke test
6. Upload release artifact to GitHub

The pipeline targets Windows (`windows-latest`) with Node.js 24.
