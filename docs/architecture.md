# Presizion -- Architecture Document

## 1. System Overview

Presizion is a client-side-only static web application for presales engineers to size refreshed server clusters based on existing cluster metrics. There is no backend, no API, and no server-side logic. All calculations run entirely in the browser.

- **Framework**: React 19 + TypeScript (strict mode), built with Vite 8
- **Styling**: Tailwind CSS 4 + shadcn/ui component primitives
- **State management**: Zustand 5 (multiple independent stores)
- **Form handling**: React Hook Form 7 + Zod 4 validation schemas
- **Charts**: Recharts 2
- **Deployment**: Static files served from a `/presizion/` base path (configured in `vite.config.ts`), suitable for GitHub Pages or any static web server

The application has zero runtime server dependencies. File imports (RVTools, LiveOptics) are parsed client-side using the `@e965/xlsx` library and JSZip.

## 2. Data Flow

The core data model follows a three-entity pipeline where results are always derived, never stored:

```mermaid
flowchart LR
    A[OldCluster\ninput] --> C[computeScenarioResult]
    B[Scenario\ninput] --> C
    C --> D[ScenarioResult\nderived]
```

### Entities

| Entity | Role | Where defined |
|--------|------|---------------|
| `OldCluster` | Current environment metrics (vCPUs, pCores, VMs, disk, server config, utilization) | `src/types/cluster.ts` |
| `Scenario` | Target server configuration + sizing assumptions (cores, RAM, disk per server, ratios, headroom) | `src/types/cluster.ts` |
| `ScenarioResult` | Computed output: server counts per constraint, limiting resource, utilization metrics | `src/types/results.ts` |

### Derive-on-read pattern

`ScenarioResult` is never stored in any Zustand store. It is computed on demand by the `useScenariosResults` hook, which reads `currentCluster` from `useClusterStore`, `scenarios[]` from `useScenariosStore`, and `sizingMode`/`layoutMode` from `useWizardStore`, then maps each scenario through `computeScenarioResult()`. Every React render that calls this hook gets fresh results derived from current state.

Similarly, `VsanCapacityBreakdown` is never stored. The `useVsanBreakdowns` hook (`src/hooks/useVsanBreakdowns.ts`) reads the same three stores, computes `ScenarioResult` internally, then maps each scenario through `computeVsanBreakdown()`. It returns one `VsanCapacityBreakdown` per scenario, providing CPU/Memory/Storage breakdown rows for capacity charts and PDF/PPTX reports.

## 3. Layer Architecture

The application is organized into four layers with strict dependency rules: each layer may only import from layers below it.

```mermaid
flowchart TD
    UI["UI Layer\nsrc/components/\nwizard shell, steps, cards"]
    State["State Layer\nsrc/store/ (Zustand stores)\nsrc/hooks/ (derived state hooks)"]
    Calc["Calculation Layer\nsrc/lib/sizing/\nformulas, constraints, defaults"]
    Persist["Persistence + Utility Layer\nsrc/lib/utils/ (persistence, export, clipboard, import parsers)\nsrc/schemas/ (Zod validation schemas)"]

    UI -->|reads from / dispatches to| State
    State -->|calls into| Calc
    Calc -->|uses| Persist
```

### Layer responsibilities

- **UI Layer**: Presentational React components. No inline calculations. Components read state via Zustand hooks and dispatch actions via store methods.
- **State Layer**: Zustand stores hold mutable application state. The `useScenariosResults` and `useVsanBreakdowns` hooks bridge state and calculation layers.
- **Calculation Layer**: Pure functions that compute server counts and utilization metrics. No React imports, no side effects, no state access.
- **Persistence + Utility Layer**: localStorage read/write, URL hash encoding/decoding, CSV/JSON/PDF/PPTX export builders, file import parsers, Zod schemas for form validation, chart capture utilities.

## 4. Store Architecture

Five independent Zustand stores, each with a single responsibility:

### useClusterStore (`src/store/useClusterStore.ts`)

Holds the `OldCluster` object representing the existing environment metrics entered in Step 1.

| Action | Purpose |
|--------|---------|
| `setCurrentCluster(cluster)` | Replace cluster data (after form submit or file import) |
| `resetCluster()` | Reset to empty initial state (all zeros) |

### useScenariosStore (`src/store/useScenariosStore.ts`)

Holds the `Scenario[]` array for Step 2. Initialized with one default scenario.

| Action | Purpose |
|--------|---------|
| `addScenario(overrides?)` | Append a new scenario with defaults, optionally overridden |
| `duplicateScenario(id)` | Clone a scenario with a new UUID and "(copy)" suffix |
| `removeScenario(id)` | Delete a scenario by ID |
| `updateScenario(id, partial)` | Merge partial updates into a scenario |
| `setScenarios(scenarios)` | Replace entire list (used by session import/restore) |
| `seedFromCluster(cluster)` | Propagate avg VM sizes from imported cluster data to all scenarios |

### useWizardStore (`src/store/useWizardStore.ts`)

Controls wizard navigation and global sizing parameters.

| State | Purpose |
|-------|---------|
| `currentStep` (1, 2, or 3) | Active wizard step |
| `sizingMode` | CPU formula selection: `vcpu`, `specint`, `aggressive`, `ghz` |
| `layoutMode` | Disk constraint toggle: `hci` (disk counted) or `disaggregated` (disk excluded) |

### useThemeStore (`src/store/useThemeStore.ts`)

Manages light/dark/system theme preference. Persists to `localStorage` under the key `presizion-theme`. Applies the `dark` CSS class to `document.documentElement` immediately on change.

### useImportStore (`src/store/useImportStore.ts`)

Holds intermediate state during file import: raw parsed data grouped by scope (cluster/datacenter), scope labels, and the currently active scope selection. When `setActiveScope` is called, it aggregates the selected scopes and pushes the result into `useClusterStore`.

## 5. Component Hierarchy

The application renders a single-page 3-step wizard:

```text
App
  WizardShell
    ThemeToggle
    SizingModeToggle (sizing mode + layout mode selectors)
    StepIndicator (step 1/2/3 progress)
    |
    +-- Step 1: Step1CurrentCluster
    |     CurrentClusterForm (react-hook-form + Zod validation)
    |     DerivedMetricsPanel (computed preview metrics)
    |     FileImportButton --> ImportPreviewModal (scope selection)
    |     ScopeBadge (active scope indicator)
    |
    +-- Step 2: Step2Scenarios
    |     Tabs (one tab per scenario)
    |       ScenarioCard (react-hook-form per scenario)
    |       ScenarioResults (live preview of sizing result)
    |     "Add Scenario" button
    |
    +-- Step 3: Step3ReviewExport
          ComparisonTable (side-by-side scenario comparison)
          SizingChart (Recharts bar chart)
          CoreCountChart (Recharts chart)
          CapacityStackedChart (stacked bar chart per scenario)
          MinNodesChart (constraint comparison chart per scenario)
          Export buttons: Copy Summary, Download CSV, Download JSON, Download PDF, Download PPTX, Share
```

### Wizard navigation

- Step 1 form submit advances to Step 2 via `useWizardStore.nextStep()`
- Step 2 has a "Next: Review & Export" button
- Steps 2 and 3 have a "Back" button
- `StepIndicator` renders a visual progress bar
- `useBeforeUnload` warns the user before navigating away when past Step 1

## 6. Calculation Engine

All sizing logic lives in `src/lib/sizing/`. It is split into five files:

### formulas.ts -- Pure math functions

Six standalone functions, each computing the server count required by a single constraint:

| Function | Formula ID | When used |
|----------|-----------|-----------|
| `serverCountByCpu` | CALC-01 | `sizingMode === 'vcpu'` (default) |
| `serverCountBySpecint` | CALC-SPECint | `sizingMode === 'specint'` |
| `serverCountByCpuAggressive` | CALC-01-AGG | `sizingMode === 'aggressive'` |
| `serverCountByGhz` | CALC-01-GHZ | `sizingMode === 'ghz'` |
| `serverCountByRam` | CALC-02 | Always active |
| `serverCountByDisk` | CALC-03 | Active when `layoutMode === 'hci'` |

Each function receives raw numeric parameters and returns `Math.ceil(...)`. No intermediate rounding is performed.

### constraints.ts -- Orchestrator

`computeScenarioResult(cluster, scenario, sizingMode, layoutMode)` is the single public entry point. It:

1. Computes `headroomFactor = 1 + headroomPercent / 100`
2. Computes `coresPerServer = socketsPerServer * coresPerSocket`
3. Resolves effective VM/vCPU counts (scaled when `targetVmCount` overrides `totalVms`)
4. Dispatches to the appropriate CPU formula based on `sizingMode` (CALC-01)
5. Computes RAM-limited count (CALC-02) with optional utilization right-sizing
6. Computes disk-limited count (CALC-03), or 0 in disaggregated mode
7. Determines the limiting resource (CALC-05): whichever constraint yields the highest count. Tie-breaking priority: cpu/specint/ghz > ram > disk
8. Adds HA reserve servers (CALC-04): 0, 1, or 2 extra servers
9. Applies `minServerCount` floor pin
10. Computes utilization metrics (CALC-06): achieved vCPU:pCore ratio, VMs/server, CPU/RAM/disk utilization percentages

The returned `ScenarioResult` is `Object.freeze()`-d to enforce immutability.

### vsanConstants.ts -- vSAN overhead data and type definitions

Defines `VsanFttPolicy` (union of `'mirror-1' | 'mirror-2' | 'mirror-3' | 'raid5' | 'raid6'`), `FttPolicySpec` (multiplier, minNodes, label), `VsanCompressionFactor`, and the `FTT_POLICY_MAP` constant. Also exports default overhead constants: `VSAN_METADATA_OVERHEAD_RATIO` (0.02), `VSAN_DEFAULT_SLACK_PERCENT` (25), `VSAN_DEFAULT_CPU_OVERHEAD_PCT` (10), `VSAN_DEFAULT_MEMORY_PER_HOST_GB` (6). No sizing logic -- only data.

### vsanFormulas.ts -- vSAN storage pipeline and overhead functions

Pure functions for the vSAN storage computation pipeline:

| Function | Purpose |
|----------|---------|
| `computeVsanStorageRaw` | 5-step pipeline: compression, swap, FTT multiplier, metadata, slack (VSAN-09 invariant: compression BEFORE FTT) |
| `computeVsanEffectiveGhzPerNode` | Effective GHz after vSAN CPU overhead (VSAN-06) |
| `computeVsanEffectiveRamPerNode` | Effective RAM after vSAN memory overhead (VSAN-07) |
| `serverCountByVsanStorage` | Server count for vSAN storage constraint, enforcing FTT policy minimum node floor |

All functions accept numeric parameters and return unrounded values except `serverCountByVsanStorage`, which applies `Math.ceil` and `Math.max(count, minNodes)`.

### vsanBreakdown.ts -- Capacity breakdown computation

`computeVsanBreakdown(cluster, scenario, result)` produces a `VsanCapacityBreakdown` with three `ResourceBreakdown` rows (CPU, Memory, Storage) and a `minNodesByConstraint` record. The CAP-06 invariant holds for every row: `required + spare + excess === total`. Used by the `useVsanBreakdowns` hook and by PDF/PPTX export functions. The `StorageBreakdown` extends `ResourceBreakdown` with vSAN-specific fields: `usableRequired`, `swapOverhead`, `metadataOverhead`, `fttOverhead`, `rawRequired`, `slackSpace`.

### defaults.ts -- Industry-standard constants

Provides `createDefaultScenario()` which returns a fully populated `Scenario` with sensible defaults (2-socket / 16-core / 512 GB RAM / 10 TB disk, 4:1 vCPU ratio, 20% headroom, no HA reserve). Default hardware profile is based on the Dell PowerEdge R660 with Intel Xeon Gold 6526Y processors.

## 7. Persistence

### localStorage (automatic)

- **Storage key**: `presizion-session`
- **Auto-save**: `main.tsx` subscribes to all three primary stores (`useClusterStore`, `useScenariosStore`, `useWizardStore`). Every state change triggers `saveToLocalStorage()` synchronously.
- **Boot restore**: On application load (before React mounts), `main.tsx` reads from localStorage and hydrates all stores.
- **Schema validation**: `persistence.ts` uses a Zod `sessionSchema` to validate stored data on read. Malformed or outdated sessions are silently discarded (returns `null`).

### URL hash encoding (shareable sessions)

- `encodeSessionToHash(data)` serializes `SessionData` to a base64url-encoded JSON string
- `decodeSessionFromHash(hash)` reverses the encoding and validates with Zod
- **Boot priority**: URL hash takes precedence over localStorage. If a hash is present at boot, it is decoded and used; the hash is then cleared via `history.replaceState()` so subsequent refreshes use localStorage.
- **Share button**: Step 3 generates a shareable URL containing the full session state in the hash fragment and copies it to the clipboard.

### Session data shape

```typescript
interface SessionData {
  cluster: OldCluster;
  scenarios: Scenario[];
  sizingMode: SizingMode;   // 'vcpu' | 'specint' | 'aggressive' | 'ghz'
  layoutMode: LayoutMode;   // 'hci' | 'disaggregated'
}
```

## 8. File Import Pipeline

The import system (`src/lib/utils/import/`) supports three source formats:

| Format | File types | Parser |
|--------|-----------|--------|
| RVTools | `.xlsx` | `rvtoolsParser.ts` |
| LiveOptics | `.xlsx`, `.csv` | `liveopticParser.ts` |
| Presizion JSON | `.json` | `jsonParser.ts` |

The `importFile()` entry point:

1. Validates the file (size, extension, magic bytes)
2. Auto-detects the format via `formatDetector.ts`
3. Dispatches to the appropriate parser
4. Returns a `ClusterImportResult` with parsed metrics and optional scope data

When multiple scopes (clusters/datacenters) are detected, `useImportStore` holds the raw data and `scopeAggregator.ts` combines selected scopes before pushing into `useClusterStore`.

A `columnResolver.ts` module handles column name normalization across different tool versions and languages.

## 9. Validation Architecture

Form validation uses Zod schemas (`src/schemas/`) integrated with React Hook Form via `@hookform/resolvers`:

- `currentClusterSchema` -- validates Step 1 cluster input. Required fields: `totalVcpus`, `totalPcores`, `totalVms` (non-negative integers). Optional fields for server config, utilization percentages, and benchmark scores.
- `scenarioSchema` -- validates Step 2 scenario input. All server spec fields are required positive numbers. Default values for ratio, headroom, and HA reserve are imported from `defaults.ts`.

Both schemas use `z.preprocess()` to convert HTML form string values to numbers, rejecting empty strings as validation errors rather than silently coercing to zero.

## 10. Export Capabilities

Step 3 provides six export actions:

| Action | Module | Output |
|--------|--------|--------|
| Copy Summary | `clipboard.ts` | Plain-text summary to clipboard |
| Download CSV | `export.ts` | RFC 4180-compliant CSV file |
| Download JSON | `export.ts` | Pretty-printed JSON (schema v1.1 with metadata) |
| Download PDF | `exportPdf.ts` | Multi-page A4 sizing report with charts and tables |
| Download PPTX | `exportPptx.ts` | Wide-layout PowerPoint presentation with slides per scenario |
| Share | `persistence.ts` | URL with base64url-encoded session in hash fragment |

All export functions receive cluster, scenarios, and results as parameters. CSV and JSON builders are pure. PDF and PPTX exports are async -- they lazy-load their heavy dependencies (`jsPDF`/`jspdf-autotable` for PDF, `pptxgenjs-plus` for PPTX) via dynamic `import()` to keep them out of the main bundle. Both accept a `chartRefs` record to capture Recharts SVG charts as PNG data URLs via `chartCapture.ts`, and use `logoDataUrl.ts` to render the Presizion logo onto the title page.

### Supporting export modules

| Module | Purpose |
|--------|---------|
| `chartCapture.ts` | Converts Recharts SVG elements to 2x-resolution PNG data URLs via XMLSerializer + Canvas |
| `logoDataUrl.ts` | Renders the Presizion logo as a Canvas-drawn PNG data URL (no external image dependency) |
| `config.ts` | Holds external URL constants (`STORE_PREDICT_URL`, `SPEC_SEARCH_API_URL`, `SPEC_SEARCH_WEB_URL`) for links in the UI |
| `specLookup.ts` | Fetches SPECrate2017 benchmark results from the spec-search GitHub Pages static JSON API; `cpuModelToSlug` converts CPU model strings to URL-safe slugs |
| `useSpecLookup.ts` | React hook wrapping `fetchSpecResults` with loading/error/results state management |
| `SpecResultsPanel.tsx` | Reusable panel displaying SPEC benchmark matches (vendor, system, base score, cores, chips) with one-click auto-fill of `specintPerServer`; shared between Step 1 and Step 2 |

## 11. Key Design Principles

1. **Derive-on-read**: `ScenarioResult` is never cached in state. It is recomputed from `OldCluster` + `Scenario` on every render via `useScenariosResults()`. This eliminates stale-data bugs and keeps stores minimal.

2. **Functional first**: All sizing functions are pure -- no side effects, no mutations, no state access. The `ScenarioResult` object is frozen after creation.

3. **No `any`**: TypeScript strict mode is enforced. Interfaces define object shapes; type aliases define unions and function signatures.

4. **Immutable state updates**: Zustand stores use spread-based immutable updates. No direct mutation of state objects.

5. **Separation of concerns**: Calculations are centralized in `src/lib/sizing/` and never inlined in components. UI components are purely presentational over the store and hook outputs.

6. **Schema-driven validation**: Zod schemas are the single source of truth for input validation. They are shared between form validation and persistence deserialization.

7. **Fail-safe persistence**: All localStorage and URL hash operations are wrapped in try/catch. Corrupted or incompatible sessions are silently discarded rather than crashing the application.

8. **Single responsibility stores**: Each Zustand store owns one concern (cluster data, scenarios, wizard navigation, theme, import buffer). Stores are composed at the hook/component level, not nested.

## 12. Per-VM Exclusions (v2.7)

**Pure engine** — `src/lib/utils/import/exclusions.ts` exports `compileNamePattern` (glob→regex, ReDoS-safe), `isExcluded` (short-circuits on manual overrides → name pattern → exact names → power state), and `applyExclusions(grouped, rules)` returning `{ filteredByScope, stats }`. Manual override lists hold `${scopeKey}::${name}` composite keys so duplicate VM names across clusters can be targeted individually. All functions are pure; no store access.

**Aggregation** — `aggregateVmRows` recomputes `totalVcpus`, `totalVms`, `totalDiskGb`, and `avgRamPerVmGb` from the kept subset. `recomputeCluster` in `useImportStore` re-aggregates on rules changes while preserving ESX-derived fields (pCores, server config, utilization percentages) that do not belong to VM rows.

**Store split** — `useExclusionsStore` (persisted to localStorage) holds only the `ExclusionRules` object. `useImportStore.vmRowsByScope` (session-only) holds the raw `VmRow[]` per scope. This split is mandated by ADR-021: rules are small and re-applicable to fresher imports; raw rows would blow the ~8 KB URL-hash ceiling.

**UI placements** — inline step 2 of the Import Preview modal (`VmExclusionPanel` with virtualized per-row list), and a summary card at the top of Step 1 with an Edit dialog.
