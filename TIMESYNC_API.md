
[3 lines collapsed]

TimeSync exposes a **local HTTP API** while Railroader is running. This document is the **supported integration surface** for third-party mods, overlays, automation scripts, and desktop tools.
There is **no** stable in-process C# API on `TimeSync.dll`. Integrate exclusively over HTTP, the same way the bundled Operations Manager web UI does.
There is **no** stable in-process C# API on `TimeSync.dll`. All integration is over HTTP.
---

[129 lines collapsed]

}
```
Suitable for periodic polling at modest intervals (e.g. 1–5 seconds).
**Response fields**
| Field | Type | Description |
|-------|------|-------------|
| `hours` | integer | Simulated hour (0–23) |
| `minutes` | integer | Simulated minute |
| `seconds` | integer | Simulated second |
| `totalSeconds` | integer | Seconds since midnight in simulated time |
| `timestamp` | string | Wall-clock time of the response (`yyyy-MM-ddTHH:mm:ss`) |
| `isPaused` | boolean | Whether simulation time is paused |
Recommended client polling interval: 1–5 seconds.
---
### Timetable (in-game)

[124 lines collapsed]

#### `GET /api/locomotives`
Snapshot of locomotive-oriented data from the running simulation.
Returns all locomotives currently tracked by `TrainController`.
Each element of `locomotives` includes standard fields (`id`, `number`, `displayName`, `isIdle`, `speed`, `controls`, `position`, etc.) plus:
**HTTP:** `200` on success. **504** if main-thread work exceeds the server timeout. Error payloads include `error` and `locomotives: []`.
**Response (root)**
| Field | Type | Description |
|-------|------|-------------|
| `crewId` | string \| null | Assigned train crew ID (`trainCrewId` on the car), or null |
| `crewName` | string \| null | Display name from `PlayersManager.NameForTrainCrewId`, or null |
| `locomotiveCount` | integer | Length of `locomotives` |
| `locomotives` | array | Locomotive records (see below) |
| `gameTime` | string | Current simulated time string from the game |
| `timestamp` | string | Wall-clock time of the response |
**`locomotives[]` element (success path)**
| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Car / locomotive identifier |
| `number` | string | Road number (`Ident.RoadNumber`) |
| `roadName` | string | Road name placeholder when not resolved |
| `displayName` | string | In-game display name |
| `crewId` | string \| null | Assigned train crew ID, or null |
| `crewName` | string \| null | Crew display name, or null |
| `isIdle` | boolean | Locomotive idle state |
| `hasFuel` | boolean | Fuel availability |
| `speed` | number | Speed in mph (absolute value) |
| `condition` | number | Condition rating from the simulation |
| `estimatedMilesToOverhaul` | number | Derived estimate from condition |
| `wheelState` | string | Enum name of wheel state |
| `isDerailed` | boolean | Derailment flag |
| `currentTractiveEffort` | number | Current tractive effort |
| `ratedTractiveEffort` | number | Rated tractive effort |
| `tractiveEffortPercent` | number | Percent of rated effort in use |
| `controls` | object \| null | Cab control snapshot (null if unavailable) |
| `controls.throttle` | number | Abstract throttle |
| `controls.reverser` | number | Abstract reverser |
| `controls.trainBrakeSetting` | number | Train brake setting |
| `controls.locomotiveBrakeSetting` | number | Locomotive brake setting |
| `controls.horn` | number | Horn control |
| `controls.bell` | boolean | Bell state |
| `position` | object | World position |
| `position.x` | number | X coordinate |
| `position.y` | number | Y coordinate |
| `position.z` | number | Z coordinate |
| `timestamp` | string | Wall-clock time for this record |
**`locomotives[]` element (partial failure path)**
When per-locomotive processing fails, the entry may contain only `id`, `number`, `crewId`, `crewName`, `error`, and `timestamp`.
---
### Cargo
#### `GET /api/cargo`
JSON summary of cars, waybills, and cargo-related state for active operations tracking.
Returns non-locomotive cars on the map that have an active waybill.
**Response (root)**
| Field | Type | Description |
|-------|------|-------------|
| `success` | boolean | Whether the export completed |
| `timestamp` | string | Wall-clock time of the response |
| `cargoCount` | integer | Length of `cargo` |
| `cargo` | array | Cargo entries (see below) |
| `error` | string | Present when `success` is false |
**`cargo[]` element**
| Field | Type | Description |
|-------|------|-------------|
| `cargoId` | string | Ops car identifier |
| `type` | string | Car type |
| `origin` | string | Waybill origin label |
| `destination` | string | Waybill destination label |
| `shipper` | string | Same as `origin` in current export |
| `consignee` | string | Same as `destination` in current export |
| `currentLocation` | string | Current ops position label |
| `status` | string | `Delivered`, `At Destination`, or `In Transit` |
| `completed` | boolean | Waybill completed flag |
| `atDestination` | boolean | Car spotted at destination |
| `hasWaybill` | boolean | Always true for exported rows |
| `carName` | string | Display name |
| `waybillText` | string | String form of the waybill |
| `timestamp` | string | Wall-clock time for this record |
---
### Signals
#### `GET /api/signals`
JSON listing of signals (aspects, locations). Use **low-frequency** polling.
Returns non-intermediate CTC signals in the loaded scene.
**HTTP:** **504** on main-thread timeout.
**Response (root)**
| Field | Type | Description |
|-------|------|-------------|
| `signalCount` | integer | Length of `signals` |
| `signals` | array | Signal records (see below) |
| `gameTime` | string | Current simulated time string |
| `timestamp` | string | Wall-clock time of the response |
| `error` | string | Present on failure |
**`signals[]` element**
| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Signal identifier |
| `displayName` | string | Panel / signal name |
| `location` | string | Location label |
| `type` | string | Signal category (e.g. `Interlocking`) |
| `aspect` | string | Current aspect name |
| `aspectValue` | integer | Numeric aspect value |
| `direction` | string | Signal direction enum name |
| `controllable` | boolean | Whether the signal accepts CTC commands |
| `position` | object | World position (`x`, `y`, `z`) |
| `timestamp` | string | Wall-clock time for this record |
Recommended client polling interval: ≥ 3 seconds.
---
### CTC board and controls
#### `GET /api/ctc`
Full CTC board document for dispatcher-style UIs.
Returns interlockings, signals, block occupancy, and panel control metadata for the loaded save.
Each item in `interlockings` may include:
**Response (root)**
| Field | Description |
|-------|-------------|
| `blocks` | `{ "id": string, "isOccupied": boolean }[]` — block occupancy for that interlocking (additive; optional for legacy clients) |
| Field | Type | Description |
|-------|------|-------------|
| `interlockingCount` | integer | Length of `interlockings` |
| `interlockings` | array | Interlocking records (see below) |
| `gameTime` | string | Current simulated time (`HH:mm`) or `undefined` |
| `timestamp` | string | Wall-clock time of the response |
| `message` | string | Optional status when no data is available |
| `error` | string | Present on failure |
Prefer low-frequency polling or explicit user-driven refresh.
**`interlockings[]` element**
| Field | Type | Description |
