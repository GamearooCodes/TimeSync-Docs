# TimeSync HTTP API

This document is the **only** supported integration surface for other Railroader mods, overlays, and desktop tools that want to talk to **TimeSync**.

---

## What you need from the player

1. **TimeSync** must be installed under Railloader’s mods folder (the usual `TimeSync.dll` + companion files from the TimeSync release).
2. **Railroader** must be running with TimeSync loaded so its **local HTTP server** is listening.

If TimeSync is not running, every request below will fail to connect.

---

## You do not reference `TimeSync.dll`

Distributing **only your mod’s DLL** is normal. Your mod does **not** add an assembly reference to `TimeSync.dll` and there is **no** stable public C# API exported for you to call.

Integration is **HTTP only**: send `GET` / `POST` / `DELETE` (and `OPTIONS` for browsers) to the TimeSync base URL, same as a web page would.

Typical clients:

- **C# (Unity / UMM mod):** `UnityEngine.Networking.UnityWebRequest` or `System.Net.Http.HttpClient`
- **Browser / overlay:** `fetch`
- **Scripts:** `curl`, PowerShell `Invoke-RestMethod`, etc.

Use JSON request bodies where noted (`Content-Type: application/json`, UTF-8).

---

## Base URL and port

Default base URL:

`http://127.0.0.1:8080`

The port may differ if the player changed it in TimeSync’s JSON config.

**Discover the port:** `GET /api/config` (see below). Use the returned `port` (or equivalent) to build `http://127.0.0.1:{port}`.

If the player enabled LAN binding in TimeSync, they may use your machine’s LAN IP instead of `127.0.0.1`; your tool must allow configuring the host.

---

## General rules

- **Responses** are JSON with `Content-Type: application/json` unless you call `GET /` (HTML).
- **CORS:** `Access-Control-Allow-Origin: *` for browser-based clients.
- **Allowed methods** (for CORS preflight): `GET`, `POST`, `DELETE`, `OPTIONS`.
- Many routes run work on the **game main thread** inside TimeSync. Avoid hammering heavy endpoints every frame; prefer modest intervals or user-driven actions.
- **Timeouts:** if the game is busy, some routes may take up to a few seconds or return `504` on timeout.

---

## Endpoints

### `GET /api/config`

**Purpose:** Effective HTTP port, URL hint, and TimeSync’s loaded configuration object.

**Response (shape):**

```json
{
  "port": 8080,
  "url": "http://localhost:8080/",
  "timestamp": "2026-04-17T14:30:45",
  "config": { }
}
```

The `config` object uses the same property names as TimeSync’s JSON config file (e.g. `Port`, `EnableLogging`, `AllowExternalAccess`, …).

---

### `POST /api/config`

**Purpose:** Replace and persist TimeSync’s configuration.

**Body:** JSON object with the same properties as `config` from `GET /api/config` (full `TimeSyncConfig` shape).

**Response:** `{ "success": true, "message": "..." }` on success.

**Note:** Changing `Port` or `AllowExternalAccess` may cause TimeSync to restart its HTTP listener after the response completes. Clients should call `GET /api/config` again.

---

### `GET /api/time`

**Purpose:** Game time snapshot for clocks and logic.

**Response (shape):**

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

Safe to poll regularly; keep your own interval reasonable.

---

### `GET /api/timetable`

**Purpose:** **In-game** timetable as nested trains and stops (read-only from the simulator).

**Response (success shape):**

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

**Errors:** may return `{ "error": "..." }` without `success: true`.

Responses may be **cached briefly** inside TimeSync; not every call reflects a brand-new game evaluation.

---

### `GET /api/timetable-debug`

**Purpose:** Small diagnostic JSON (limited trains, extra string fields) for troubleshooting timetable export issues.

---

### `GET /api/timetable/user`

**Purpose:** Load the **saved flat timetable** used by the Operations Manager web UI (`user-timetable.json`). This is **not** the in-game timetable and does **not** modify the simulator schedule.

**Response (shape):**

```json
{
  "success": true,
  "entries": [],
  "updated": "2026-04-17T12:00:00.0000000Z",
  "path": "…"
}
```

`entries` is an array of stop objects (see `POST` below). If nothing was saved yet, `entries` is empty.

---

### `POST /api/timetable/user`

**Purpose:** Save the flat timetable file used by the web UI.

**Body:** either a **JSON array** of stops, or `{ "entries": [ … ] }`.

**Each stop (required):**

| Field | Type | Required |
|-------|------|----------|
| `train` | string | yes |
| `station` | string | yes |
| `departs` | string (`HH:MM`) | yes |

**Optional:** `arrives`, `class` (`1F` / `2F` / `3F` / `1P`), `westbound` (boolean), `stationCode` (string).

**Success:** HTTP `200`, body `{ "success": true, "count": <number>, "path": "…" }`.

**Validation failure:** HTTP `400`, body `{ "success": false, "error": "…" }`.

---

### `DELETE /api/timetable/user`

**Purpose:** Delete the saved flat timetable file on disk (if it exists).

**Response:** `{ "success": true, … }`.

---

### `POST /api/timetable/apply`

**Purpose:** Apply a timetable to the **running game** (the same data path as the in-game timetable editor: `TimetableController.SetCurrent` / `SetTimetable`).

**Prerequisites (typical failures if missing):**

- Company Settings → Features → Operations → **Timetable** must be enabled for the current save.
- The calling player must be allowed to send `SetTimetable` (Officer-level access in multiplayer rules).
- Stop rows must resolve to **valid station codes** for the loaded route (use `stationCode` from `GET /api/timetable`, or station display names that match the game after normalization).

**Body:** one of:

1. **JSON array** of flat stops (same shape as `POST /api/timetable/user`), or  
2. `{ "entries": [ … ] }`, or  
3. `{ "document": "<full Railroader timetable text>" }` — raw Markroader timetable lines (advanced).

Flat stops are converted into Railroader’s per-train line format (`TRAIN W 1F: STN 6:00, …`) before validation.

**Success:** HTTP `200`, body `{ "success": true, "message": "…", "trains": <number> }`.

**Failure:** HTTP `400`, body `{ "success": false, "error": "…" }` (parse/validation/authorization). The server may return **HTTP `504`** if the main thread does not finish within a few seconds.

**Note:** In multiplayer, behaviour follows the base game: non-host clients still send the `SetTimetable` message through the normal game pipeline when appropriate.

---

### `GET /api/locomotives`

**Purpose:** JSON snapshot of locomotive / fleet style data from the running game.

Each entry in `locomotives` includes existing fields plus:

| Field | Type | Description |
|--------|------|-------------|
| `crewId` | string or `null` | Assigned train crew ID from the game (`trainCrewId` on the car), or `null` if unassigned |
| `crewName` | string or `null` | Display name from `PlayersManager.NameForTrainCrewId`, or `null` if unknown/unassigned |

Other fields (`id`, `number`, `displayName`, `isIdle`, `speed`, `controls`, `position`, etc.) are unchanged.

---

### `GET /api/cargo`

**Purpose:** JSON summary of cars / waybills / cargo-oriented state.

---

### `GET /api/signals`

**Purpose:** JSON listing signals (aspects, locations). Prefer **low frequency** polling.

---

### `GET /api/ctc`

**Purpose:** Full CTC board JSON for dispatcher-style UIs.

Each object in `interlockings` may include:

| Field | Description |
|--------|-------------|
| `blocks` | Array of `{ "id": string, "isOccupied": boolean }` for CTC blocks on that interlocking (additive; safe to ignore in older clients) |

Prefer **low frequency** polling or explicit refresh.

---

### `POST /api/ctc/signal/{signalId}/aspect`

**Purpose:** Set a signal aspect.

**Body (JSON):**

```json
{ "aspect": "Stop" }
```

`aspect` may be `Stop`, `Approach`, `Clear` (aliases `RED`, `YELLOW`, `GREEN` are accepted), or a numeric form where the game supports it.

---

### `POST /api/ctc/interlocking/{interlockingId}/direction`

**Purpose:** Set interlocking direction.

**Body (JSON):**

```json
{ "direction": "Left" }
```

`direction`: `Left`, `Right`, `None`, or integer codes accepted by the game.

---

### `POST /api/ctc/interlocking/{interlockingId}/code`

**Purpose:** Enter / apply panel code for an interlocking.

**Body (JSON):** optional `{ "direction": "Left" }` (or other supported fields) depending on panel behavior.

---

### `POST /api/ctc/interlocking/{interlockingId}/switchset`

**Purpose:** Set a switch knob / switchset.

**Body (JSON):** includes `setting`: `Normal`, `Reversed`, or boolean / `0` / `1` as supported; optional `index` for multi-switch controls.

---

### `POST /api/ctc/knob/{knobId}`

**Purpose:** Set a numeric knob.

**Body (JSON):**

```json
{ "value": 0 }
```

---

### `POST /api/ctc/button/{buttonId}`

**Purpose:** Press a CTC panel code button (identifier in the board JSON).

---

### `GET /api/switchlist`

**Purpose:** Current switch list data for crews/cars (shape is JSON for the bundled web UI).

---

### `POST /api/switchlist/{action}`

**Purpose:** Mutate switch lists. `{action}` is case-insensitive.

| `action` | Body (JSON) | Behavior |
|----------|-------------|----------|
| `add` | `{ "trainCrewId": "<id>", "carIds": ["id1", "id2"] }` | Add cars to that crew’s list |
| `remove` | `{ "trainCrewId": "<id>", "carIds": ["id1"] }` | Remove cars from list |
| `clear` | `{ "trainCrewId": "<id>" }` | Clear that crew’s list |
| `addunspotted` | `{ "trainCrewId": "<id>" }` | Add unspotted freight (per TimeSync logic) |
| `addundelivered` | `{ "trainCrewId": "<id>" }` | Add undelivered cars |
| `removedelivered` | `{ "trainCrewId": "<id>" }` | Remove delivered / at-destination cars |
| `addarea` | `{ "trainCrewId": "<id>", "areaId": "<id>" }` | Adds every car **currently in** that ops `areaId` (same geometry as the game’s area zones) that has an **incomplete waybill**, to the given crew’s switch list (same filter as in-game “request waybills for area”). Response includes `addedCount` (may be `0`). |

**Response:** JSON with `success` and `message` / `error` / counts depending on action.

---

### `GET /`

**Purpose:** Optional bundled **Operations Manager** HTML UI. API-only clients can ignore this route.

---

## Versioning

The URL paths and JSON fields above are defined by the **TimeSync** release the player installed. If you depend on a specific route or field, state the minimum TimeSync version in your own mod’s readme when you ship.
