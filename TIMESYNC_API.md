# TimeSync HTTP API Reference

**Version:** Defined by the installed TimeSync release (see [Versioning](#versioning)).

TimeSync exposes a **local HTTP API** while Railroader is running. This document is the **supported integration surface** for third-party mods, overlays, automation scripts, and desktop tools.

There is **no** stable in-process C# API on `TimeSync.dll`. All integration is over HTTP.

---

## Table of contents

1. [Prerequisites](#prerequisites)
2. [Integration model](#integration-model)
3. [Base URL and discovery](#base-url-and-discovery)
4. [Protocol conventions](#protocol-conventions)
5. [Endpoint reference](#endpoint-reference)
   - [Configuration](#configuration)
   - [Game time](#game-time)
   - [Timetable (in-game)](#timetable-in-game)
   - [Timetable (Operations Manager file)](#timetable-operations-manager-file)
   - [Timetable (apply to simulator)](#timetable-apply-to-simulator)
   - [Locomotives](#locomotives)
   - [Cargo](#cargo)
   - [Signals](#signals)
   - [CTC board and controls](#ctc-board-and-controls)
   - [Switch lists](#switch-lists)
   - [Bundled web UI](#bundled-web-ui)
6. [Versioning](#versioning)

---

## Prerequisites

| Requirement | Detail |
|-------------|--------|
| Mod installation | TimeSync installed under the game **Mods** folder (`TimeSync.dll` and companion files from the release). |
| Runtime | Railroader running with TimeSync loaded so the embedded HTTP listener is active. |

If TimeSync is not loaded or the listener failed to start, clients cannot connect; there is no fallback service.

---

## Integration model

- **Do not** reference or ship against `TimeSync.dll` from your mod assembly. Distributing only your own DLL is expected.
- **Do** call the REST-style routes documented below using `GET`, `POST`, `DELETE`, and browser preflight `OPTIONS`.
- **Request bodies** (where specified): JSON, `Content-Type: application/json; charset=utf-8`.

**Common client stacks**

| Environment | Typical API |
|-------------|-------------|
| Unity / UMM mod | `UnityWebRequest`, `HttpClient` |
| Browser / overlay | `fetch` |
| Automation | `curl`, PowerShell `Invoke-RestMethod` |

---

## Base URL and discovery

**Default**

```http
http://127.0.0.1:8080
```

The listening port is configurable. After installation or config changes, call **`GET /api/config`** and use the returned `port` to build `http://127.0.0.1:{port}`.

If the player enabled external/LAN access in TimeSync configuration, the host may be a LAN address instead of `127.0.0.1`. Client applications should allow a configurable base URL.

---

## Protocol conventions

| Topic | Behavior |
|-------|----------|
| Success payloads | JSON (`Content-Type: application/json`) for all `/api/*` routes |
| `GET /` | Serves HTML (Operations Manager), not JSON |
| CORS | `Access-Control-Allow-Origin: *` |
| Allowed methods | `GET`, `POST`, `DELETE`, `OPTIONS` |
| Main-thread work | Many handlers marshal onto the **game main thread**. Avoid high-frequency polling on heavy routes. |
| Timeouts | Busy game state may delay responses; some routes return **HTTP 504** if work does not complete in time |
| Errors | Many routes return `{ "success": false, "error": "..." }` or `{ "error": "..." }` with **400** / **504** as documented per route |

---

## Endpoint reference

### Configuration

#### `GET /api/config`

Returns the effective HTTP port, a URL hint, and the loaded TimeSync configuration object.

**Response example**

```json
{
  "port": 8080,
  "url": "http://localhost:8080/",
  "timestamp": "2026-04-17T14:30:45",
  "config": { }
}
```

The `config` object mirrors `TimeSyncConfig.json` property names (e.g. `Port`, `EnableLogging`, `AllowExternalAccess`).

---

#### `POST /api/config`

Replaces and persists TimeSync configuration.

| | |
|---|---|
| **Body** | Full `TimeSyncConfig` JSON (same shape as `config` from `GET /api/config`) |
| **Success** | `{ "success": true, "message": "..." }` |

**Note:** Changing `Port` or `AllowExternalAccess` may restart the HTTP listener after the response. Clients should re-fetch `GET /api/config`.

---

### Game time

#### `GET /api/time`

Read-only snapshot of simulated clock state.

**Response example**

```json
{
  "hours": 14,
  "minutes": 30,
  "seconds": 45,
  "totalSeconds": 52245,
  "timestamp": "2026-04-17T14:30:45",
  "isPaused": false
}
```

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

#### `GET /api/timetable`

Exports the **active in-game** timetable as nested trains and stops (read-only).

**Success example**

```json
{
  "success": true,
  "timestamp": "2026-04-17T14:30:45",
  "trains": [
    {
      "train": "P001",
      "class": "1F",
      "westbound": true,
      "stops": [
        {
          "station": "Sylva",
          "stationCode": "SYL",
          "departs": "06:00",
          "arrives": null
        }
      ]
    }
  ]
}
```

| | |
|---|---|
| **Errors** | May return `{ "error": "..." }` without `success: true` |
| **Caching** | Responses may be cached briefly inside TimeSync |

---

#### `GET /api/timetable-debug`

Diagnostic export (subset of trains, additional string fields) for troubleshooting timetable serialization.

---

### Timetable (Operations Manager file)

These routes operate on **`user-timetable.json`**, the flat timetable file used by the Operations Manager web UI. They do **not** read or write the in-game simulator schedule unless combined with [`POST /api/timetable/apply`](#post-apitimetableapply).

#### `GET /api/timetable/user`

**Response example**

```json
{
  "success": true,
  "entries": [],
  "updated": "2026-04-17T12:00:00.0000000Z",
  "path": "…"
}
```

`entries` is an array of stop objects; empty if no file has been saved.

---

#### `POST /api/timetable/user`

Persists the flat timetable file.

| | |
|---|---|
| **Body** | JSON array of stops, or `{ "entries": [ … ] }` |
| **Success** | HTTP **200**, `{ "success": true, "count": <n>, "path": "…" }` |
| **Validation** | HTTP **400**, `{ "success": false, "error": "…" }` |

**Stop object — required fields**

| Field | Type | Notes |
|-------|------|--------|
| `train` | string | Train identifier |
| `station` | string | Stop name |
| `departs` | string | `HH:MM` |

**Optional:** `arrives`, `class` (`1F` / `2F` / `3F` / `1P`), `westbound` (boolean), `stationCode` (string).

---

#### `DELETE /api/timetable/user`

Deletes the saved flat timetable file if present.

**Response:** `{ "success": true, … }`.

---

### Timetable (apply to simulator)

#### `POST /api/timetable/apply`

Applies a timetable to the **running game** via the same path as the in-game editor (`TimetableController.SetCurrent` / `SetTimetable`).

**Prerequisites**

- Company Settings → Features → Operations → **Timetable** enabled for the save.
- Caller must be permitted to invoke `SetTimetable` (e.g. Officer-level access under multiplayer rules).
- Stops must resolve to **valid station codes** for the loaded route (`stationCode` from `GET /api/timetable`, or normalized station names).

**Body (one of)**

1. JSON array of flat stops (same as `POST /api/timetable/user`), or  
2. `{ "entries": [ … ] }`, or  
3. `{ "document": "<Markroader timetable text>" }` — full document format (advanced).

Flat stops are converted to per-train line format (`TRAIN W 1F: STN 6:00, …`) before validation.

| | |
|---|---|
| **Success** | HTTP **200**, `{ "success": true, "message": "…", "trains": <n> }` |
| **Failure** | HTTP **400**, `{ "success": false, "error": "…" }` |
| **Timeout** | HTTP **504** if main-thread work does not finish in time |

Multiplayer behavior follows the base game message pipeline.

---

### Locomotives

#### `GET /api/locomotives`

Returns all locomotives currently tracked by `TrainController`.

**HTTP:** `200` on success. **504** if main-thread work exceeds the server timeout. Error payloads include `error` and `locomotives: []`.

**Response (root)**

| Field | Type | Description |
|-------|------|-------------|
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

Returns interlockings, signals, block occupancy, and panel control metadata for the loaded save.

**Response (root)**

| Field | Type | Description |
|-------|------|-------------|
| `interlockingCount` | integer | Length of `interlockings` |
| `interlockings` | array | Interlocking records (see below) |
| `gameTime` | string | Current simulated time (`HH:mm`) or `undefined` |
| `timestamp` | string | Wall-clock time of the response |
| `message` | string | Optional status when no data is available |
| `error` | string | Present on failure |

**`interlockings[]` element**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Interlocking identifier |
| `displayName` | string | Interlocking label |
| `currentDirection` | string | Active direction enum name |
| `signals` | array | Signals on this interlocking |
| `signals[].id` | string | Signal identifier |
| `signals[].aspect` | string | Current aspect |
| `signals[].direction` | string | Signal direction |
| `blocks` | array | Track blocks on this interlocking |
| `blocks[].id` | string | Block identifier |
| `blocks[].isOccupied` | boolean | Occupancy state |
| `panelGroups` | array | Panel knobs, buttons, and switch names |
| `panelGroups[].switchKnob` | string \| null | Switch knob ID |
| `panelGroups[].switchState` | string \| null | Current switch knob state |
| `panelGroups[].signalKnob` | string \| null | Signal knob ID |
| `panelGroups[].signalState` | string \| null | Current signal knob state |
| `panelGroups[].codeButton` | string \| null | Code button ID |
| `panelGroups[].switches` | string[] | Associated switch object names |

Recommended client polling interval: ≥ 3 seconds, or refresh on user action.

---

#### `POST /api/ctc/signal/{signalId}/aspect`

Sets signal aspect.

```json
{ "aspect": "Stop" }
```

Accepted values include `Stop`, `Approach`, `Clear`, aliases `RED` / `YELLOW` / `GREEN`, and numeric forms where supported.

---

#### `POST /api/ctc/interlocking/{interlockingId}/direction`

Sets interlocking direction.

```json
{ "direction": "Left" }
```

Values: `Left`, `Right`, `None`, or integer codes accepted by the game.

---

#### `POST /api/ctc/interlocking/{interlockingId}/code`

Applies panel code entry for an interlocking.

**Body:** JSON; may include `{ "direction": "Left" }` or other panel-specific fields.

---

#### `POST /api/ctc/interlocking/{interlockingId}/switchset`

Sets a switch control.

**Body:** `setting`: `Normal`, `Reversed`, boolean, or `0` / `1`; optional `index` for multi-switch controls.

---

#### `POST /api/ctc/knob/{knobId}`

Sets a numeric panel knob.

```json
{ "value": 0 }
```

---

#### `POST /api/ctc/button/{buttonId}`

Activates a CTC panel button (`buttonId` from the board JSON).

---

### Switch lists

#### `GET /api/switchlist`

Returns in-game switch lists keyed by train crew.

**Response (root)**

| Field | Type | Description |
|-------|------|-------------|
| `success` | boolean | Whether the export completed |
| `timestamp` | string | Wall-clock time of the response |
| `switchListCount` | integer | Length of `switchLists` |
| `switchLists` | array | Per-crew lists (see below) |
| `error` | string | Present when `success` is false |

**`switchLists[]` element**

| Field | Type | Description |
|-------|------|-------------|
| `trainCrewId` | string | Crew identifier |
| `trainCrewName` | string | Crew display name |
| `carCount` | integer | Number of cars on the list |
| `entries` | array | Cars on the list (see below) |

**`entries[]` element**

| Field | Type | Description |
|-------|------|-------------|
| `carId` | string | Car identifier |
| `displayName` | string | Display name |
| `carName` | string | Same as `displayName` in current export |
| `carType` | string | Car type |
| `destination` | string | Waybill destination label |
| `currentLocation` | string | Current or nearest area label |
| `completed` | boolean | Waybill completed |
| `waybillText` | string | Waybill string form |
| `hasWaybill` | boolean | Whether a waybill is attached |
| `waybillDeadline` | string \| null | Deadline when exposed by reflection |

---

#### `POST /api/switchlist/{action}`

Mutates switch lists. `{action}` is **case-insensitive**.

| Action | Request body | Effect |
|--------|--------------|--------|
| `add` | `{ "trainCrewId": "<id>", "carIds": ["id1", "id2"] }` | Add cars to the crew list |
| `remove` | `{ "trainCrewId": "<id>", "carIds": ["id1"] }` | Remove cars |
| `clear` | `{ "trainCrewId": "<id>" }` | Clear the crew list |
| `addunspotted` | `{ "trainCrewId": "<id>" }` | Add unspotted freight per game ops rules |
| `addundelivered` | `{ "trainCrewId": "<id>" }` | Add undelivered cars |
| `removedelivered` | `{ "trainCrewId": "<id>" }` | Remove delivered / at-destination cars |
| `addarea` | `{ "trainCrewId": "<id>", "areaId": "<id>" }` | Add in-area cars with incomplete waybills; response includes `addedCount` |

**Response:** JSON with `success` and `message`, `error`, and/or action-specific counts.

---

### Bundled web UI

#### `GET /`

**Content-Type:** `text/html`. Serves the bundled Operations Manager web application.

---

## Versioning

The route set and JSON field definitions match the installed TimeSync assembly version. Clients must ignore unknown JSON properties on parse. Integrators should declare a minimum TimeSync version when relying on fields introduced after an initial release (for example `crewId`, `crewName`, CTC `blocks`).
