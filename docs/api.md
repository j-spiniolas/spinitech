# AE MultiSensor API

HTTP, mDNS, and MQTT interface for third-party integrators. Firmware behavior is the source of truth.

## Identity

| Field | Notes |
| --- | --- |
| manufacturer | `SpiniTech` (fixed) |
| model | `AE MultiSensor` (fixed) |
| unique_id | MAC-derived, stable: `ae-ms` plus 12 hex digits |
| device_name | Set in the web UI |
| room_name | Set in the web UI (required for normal use) |
| units | `imperial` (default) or `metric` |

## Discovery (mDNS)

- Hostname: `ae-ms-{last6mac}.local`
- Services: `_ae-ms._tcp` and `_http._tcp` on port **80**
- TXT records: `mf`, `md`, `id`, `name`, `room`, `fw`

## HTTP

Base URL: `http://<device-ip>/`, `http://ae-ms-{last6mac}.local/`, or over the setup access point `http://192.168.3.1/`

- Single connection: Ethernet is preferred. The stored Wi-Fi network is only joined when Ethernet has no address (after a 10 second boot grace) and is dropped again when Ethernet returns. `GET /api/info` reports `wifi` as `standby` while a stored network is kept in reserve behind Ethernet
- Setup access point: when Wi-Fi is enabled but neither Ethernet nor Wi-Fi has a network, the device broadcasts an open setup access point named `SpiniTech ae-ms-{last6mac}`. Join it and the setup page usually opens on its own, otherwise open `http://192.168.3.1/`. While the access point is up, DNS answers every name with `192.168.3.1` and unknown paths return a redirect to `http://192.168.3.1/`. Once the device joins the configured network the access point shuts down and the device is reachable at `http://ae-ms-{last6mac}.local/` or its assigned IP address. `GET /api/info` reports `ap_ssid` while the access point is up

A Postman collection for these endpoints is in [AE_MultiSensor.postman_collection.json](AE_MultiSensor.postman_collection.json). Import it and set the `baseUrl` collection variable to the device address.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/info` | Device identity, network, firmware, `room_context` (`fan`, `sleep`, `vacation`) |
| `POST` | `/api/room_context` | Apply room context JSON (`fan_on`, `sleep_mode`, `vacation_mode` as `0` or `1`). Forces fan thresholds when `fan_on` is `1`. Samples quiet occupied energy for Occupied-profile tweaks while `sleep_mode` is `1` and occupied. Samples empty-room energy for Empty-profile tweaks while `vacation_mode` is `1` and unoccupied |
| `GET` | `/api/state` | Live sensor state JSON |
| `GET` | `/api/radar` | Raw radar data for tuning: `link`, `hit`, `hit_src` (bit 1 moving hit, bit 2 stationary hit, bit 8 2D target hit), `hit_stats` (fused-tick counters since boot, `uptime_s` in seconds and `ticks` in 100 ms units: `both` both sensors firing, `ld1_only` 1D firing without an in-bounds 2D target, `ld2_only` in-bounds 2D without 1D, `hold` fused hit sustained by the 1D alone, `veto` 1D hits suppressed by an excluded 2D target at matching range, `fallback` fused hits from the 1D persist alone), `engineering`, `moving_cm`, `moving_energy`, `stationary_cm`, `stationary_energy`, `min_energy`, `max_cm`, `ld2450_link`, `ld2450_rx` (UART bytes received from the 2D radar), `ld2450_targets` (up to 3 targets, `x_cm`, `y_cm`, `dist_cm` from the 2D radar, empty until a frame is received; learned empty-room and fan 2D clutter are omitted), `ld2450_boundary`, `ld2450_zones`, `learn_mode` (`idle`, `empty`, `empty_fan`, or `occupied`), `learn_phase` (`idle`, `settle`, or `sample`), `learn_seconds_left`, `fan_active` (`0` or `1`), `overlap_gates` (gate indices where learned fan floor overlaps learned occupied floor), `max_gate`, and per gate (0 to 8, 75 cm each) arrays `move_energy`, `still_energy`, `move_threshold`, `still_threshold` (active thresholds, switching to learned fan thresholds while `fan_active` is `1`). HTTP only, shown in the web UI after pressing and holding Status or Settings for 5 seconds |
| `GET` | `/api/config` | Current configuration JSON |
| `POST` | `/api/config` | Update configuration (JSON body) |
| `GET` | `/api/mqtt/setup` | Push MQTT broker settings via query string |
| `POST` | `/api/reboot` | Reboot the device |
| `POST` | `/api/factory` | Factory reset settings, then reboot |
| `POST` | `/api/lux/reset` | Clear learned lux min/max and relearn |
| `POST` | `/api/presence/learn/point` | Capture the current 2D target as a room-boundary vertex; after 3 points the outline is saved closed |
| `POST` | `/api/presence/learn/empty/start` | Start 15-minute Room Empty learn (15 s settle delay, then per-gate noise histograms and persistent 2D clutter saved to NVS; may be finished early via `/api/presence/learn/finish`). Does not clear `ld2450_boundary`, `ld2450_zones`, or other learned profiles |
| `POST` | `/api/presence/learn/fan/start` | Start 15-minute Room Empty + Fan learn (15 s settle delay, then per-gate fan noise histograms and 2D fan clutter saved to NVS; enables automatic fan-on threshold switching) |
| `POST` | `/api/presence/learn/occupied/start` | Start 15-minute Room Occupied learn (no settle delay; learns per-gate quiet occupied stationary floor and 2D-dropout hold window; fan off gives the cleanest baseline if the room has a ceiling fan) |
| `POST` | `/api/presence/learn/finish` | Finish the active timed learn early and apply/save its captured profile (returns `409` with `error: "too_short"` if fewer than 5 s of samples were captured) |
| `GET` | `/api/presence/learn/status` | Learn session status, learned profile flags, and fan/occupied overlap gates |
| `POST` | `/api/presence/learn/cancel` | Cancel an active learn session without saving |
| `POST` | `/api/presence/learn/reset` | Reset presence area, learned profiles, clutter, and clear `ld2450_zones` and `ld2450_boundary` |
| `POST` | `/update` | OTA firmware upload (multipart `.bin`) |

### `POST /api/config`

Passwords are write-only: `wifi_pass` and `mqtt_pass` are accepted on `POST` but never returned. `GET /api/config` returns `mqtt_pass_set` (`true` when a stored MQTT password exists) so clients can show a placeholder. Omitting a password keeps the stored value.

JSON body may include any subset of config fields. Notable flags:

- `wifi_enabled` (bool) — when false, stored SSID/password are kept
- `mqtt_enabled` (bool)

Presence-related keys (defaults in parentheses):

- `presence_on_ms` (400)
- `presence_off_ms` (20000)
- `presence_max_cm` (`0` = sensor max / unlimited until Learn Point sets it from the furthest outline vertex)
- `presence_min_energy` (15)
- `motion_on_ms` (200)
- `motion_off_ms` (1500)

MQTT publish step keys (defaults in parentheses; `0` publishes on any move):

- `mqtt_lux_step` (5 lx)
- `mqtt_light_step` (5)
- `mqtt_motion` (`false`, omit `motion` from MQTT and its discovery entity until enabled)
- `mqtt_distance` (`false`, omit `distance_cm` and `distance_in` from MQTT until enabled)
- `mqtt_distance_step_cm` (10 cm, used only when `mqtt_distance` is `true`)
- `mqtt_temp_step` (1, in the preferred unit, degrees F when `units` is `imperial` and degrees C when `metric`)
- `mqtt_humidity_step` (1%)
- `temp_offset_c` (-5.28, degrees C added to the raw temperature; negative lowers the reading, factory default covers typical enclosure heat from the 2D radar, about -9.5 F)
- `humidity_offset_pct` (-10.5, percent points added to dew-point-corrected humidity; negative lowers the reading, factory default covers enclosure moisture bias)
- `ld2450_zones` (up to 8 exclusion zones, each `{"p": [[x, y], ...]}` with 3 to 12 polygon points in cm from the sensor, placed by clicking points on the 2D map including inside a closed room outline; click a segment to insert a point, double-click a vertex to remove it; a 2D target inside one never counts as presence; the older `{x1, y1, x2, y2}` rectangle form is still read)
- `ld2450_boundary` (`{"p": [[x, y], ...], "closed": 0|1}` with 1 to 16 points in cm, the room outline from Learn Point, adjustable on the 2D map; click a segment to insert a point, double-click a vertex to remove it (the sensor at `[0, 0]` stays); the first vertex is the sensor at `[0, 0]`; `closed` is 1 when there are at least 3 points, connected in outline order, each new Learn Point splits the outline edge in that person's direction from the sensor, so only the wall they are on is pulled; a 2D target outside a closed outline never counts as presence; `presence_max_cm` does not clip 2D targets; capturing a point or dragging the outline also updates `presence_max_cm` to the furthest point for 1D gates, and until then `presence_max_cm` stays 0, sensor max)
- `mount_height_cm` (0 = unset, sensor mounting height in cm; ceiling mount only, the max distance check for 2D targets uses floor distance converted from the slant range)
- `mount_type` (0 wall, 1 ceiling; ceiling uses `mount_height_cm` and places the sensor at the center of a square map; wall uses a rectangle map with a symmetrical range circle and the sensor on an edge)
- `map_rot` (0 to 3, 90° counterclockwise steps of the 2D map; wall mount stays a centered rectangle as it rotates, 2:1 then 1:2; ceiling stays square with the sensor in the center)
- `temp_slope` (0, multiplied by the gap between the board temperature and the raw temperature, then subtracted)

Also accepts identity (`device_name`, `room_name`, `units`), Wi-Fi, and MQTT fields as exposed by `GET /api/config`.

### `GET /api/mqtt/setup`

Query parameters:

| Param | Description |
| --- | --- |
| `enable` | `1` / `true` / `on` to enable MQTT; other values disable |
| `server` | Broker as `host` or `host:port` |
| `user` | Optional username |
| `pass` | Optional password |

Example: `/api/mqtt/setup?enable=1&server=192.168.1.10:1883&user=&pass=`

### `GET /api/info`

Includes `room_context`: a JSON array of supported room-context types. Current firmware reports `["fan","sleep","vacation"]`.

### `POST /api/room_context`

JSON body may include any of these keys:

| Field | Notes |
| --- | --- |
| `fan_on` | `0` or `1`. When `1`, forces learned fan thresholds (`fan_active`). When `0`, forces fan-off thresholds. Until this key is posted, fan-on is inferred from the 2D/1D fan signature if an Empty + Fan profile exists |
| `sleep_mode` | `0` or `1`. While `1` and occupancy is confirmed, the device samples quiet occupied stationary energy. The sample commits when sleep clears or occupancy drops, and may move each Occupied still gate by at most ±5 from the Occupied-learn snapshot (not stacked per commit). It does not create Occupied, does not change `hold_ms`, and skips gates that were not already occupied-learned. A timed learn in progress is not sampled |
| `vacation_mode` | `0` or `1`. While `1` and occupancy is clear, the device samples empty-room moving and stationary energy at 1 Hz. The sample commits when vacation clears or occupancy appears, after at least 10 minutes of samples, and may move each Empty still/move gate by at most ±5 from the Empty-learn snapshot (not stacked per commit). It does not create Empty, does not change Empty + Fan or `hold_ms`, skips sampling while a fan is on or a timed learn is in progress, and will not raise Empty still into the Occupied floor |

Returns `{ok, fan_on, sleep_mode, vacation_mode}`. `400` when the body is not JSON.

### Presence learn status

`GET /api/presence/learn/status` returns JSON including:

- `mode` — `idle`, `empty`, `empty_fan`, or `occupied`
- `phase` — `idle`, `settle` (15 s leave-room delay), or `sample`
- `seconds_left` — countdown for the current phase
- `elapsed_s`, `samples` — elapsed seconds and 10 Hz engineering ticks captured so far
- `failed` — `1` if the last timed learn finished with too few usable samples and changed nothing
- `learned` — `{empty, empty_fan, occupied}` (`0` or `1`) indicating which independent profiles are stored in NVS
- `overlap_gates` — array of gate indices (`0`–`8`) where the learned Empty + Fan stationary ceiling overlaps the learned Occupied stationary floor
- `hold_ms` — active 2D-dropout hold window in ms (`60000` default, extended up to `300000` by Room Occupied learn)
- `presence_max_cm`, `presence_min_energy`
- `last_learned_max_cm`, `last_learned_min_energy`
- `ok`

`POST /api/presence/learn/point` captures the live 2D person as one vertex of `ld2450_boundary` at the same coordinates shown on the map. The first vertex is the sensor at `[0, 0]` (placed on the first Learn Point if the outline is empty). Run Room Empty first so empty-room 2D clutter is hidden and ignored. Stand still in view, then POST once per corner. Until the outline closes, points are stored in press order. After 3 points the outline is saved closed and later presses insert a vertex on the outline edge in that person's direction from the sensor, so only the wall they are on is pulled, up to 16. Until a person point exists, `presence_max_cm` stays 0 (sensor max). A 2D target outside a closed outline never counts as presence. `presence_max_cm` is set from the furthest 2D point for 1D gates; 2D is not clipped by `presence_max_cm`. Returns `{ok, n, closed, x_cm, y_cm}` on success. If no 2D person is seen, `ok` is false and `error` is `no_target`. Other `error` values: `busy` (a timed learn is running), `full` (16 points already), `too_close` (within 20 cm of an existing point). The outline can still be dragged on the map; click a teal segment to insert a pull point. `GET /api/radar` includes `ld2450_boundary` and `ld2450_zones` so live map clients stay in sync.

`POST /api/presence/learn/reset` restores the default gate sensitivity profile and open max range, clears all three learned profiles and saved 2D clutter, and clears `ld2450_zones` and `ld2450_boundary`.

The three 15-minute timed learns build per-gate 101-bin histograms at 10 Hz (can be ended early after at least 5 s of sampling via `POST /api/presence/learn/finish`; `POST /api/presence/learn/cancel` discards without saving). None of them clear `ld2450_boundary`, `ld2450_zones`, or the other two profiles:

- `POST /api/presence/learn/empty/start` — waits 15 s while the room is left (freezing `occupancy`), then samples up to 15 minutes of empty-room per-gate moving/stationary histograms (`p95`) and persistent empty-room 2D clutter (saved to NVS, omitted from `ld2450_targets`, ignored by Learn Point, treated as excluded for 2D veto). Pulls in outer gates whose empty moving `p95` stays above 50 without widening a tighter existing limit.
- `POST /api/presence/learn/fan/start` — waits 15 s (freezing `occupancy`), then samples up to 15 minutes with the room empty and ceiling fan running (`p95` per gate plus persistent 2D fan points saved to NVS). At runtime, when the fan's 2D or moving-gate signature is seen (`fan_active: 1`, held 15 s), active per-gate thresholds switch to the fan profile on affected gates and fall back to the tighter empty/occupied thresholds when the fan is off.
- `POST /api/presence/learn/occupied/start` — starts immediately without freezing `occupancy`, sampling up to 15 minutes while people are in the room (sleeping or sitting still). For the cleanest sleep baseline, fan off is best if the room has a ceiling fan. Records each active gate's `p15` stationary floor so thresholds land cleanly in the gap between empty noise and quiet occupancy, and extends the 2D-dropout hold window (`hold_ms`, up to 300 s) based on observed 2D blind streaks. When LD2410 engineering data is valid, 1D detection evaluates each in-range gate `0..max_gate` directly against its active per-gate threshold rather than clipping mid-gate on the summary distance.

### Lux learning

`POST /api/lux/reset` clears learned lux min/max.

Ongoing learning uses an EMA of lux:

- **Min** expands downward after a 30 s hold at any time
- **Max** expands upward after a 30 s hold only while EMA is in the upper half of the learned span
- **Max decay** applies a small EMA pull toward live lux only after EMA stays below max by 12% of span for 30 minutes during those bright periods; dim/night clears the decay stamp

## MQTT

Connects only when `mqtt_enabled` is true and a broker host is set (web UI or `/api/mqtt/setup`).

| Topic | Payload |
| --- | --- |
| `SpiniTech/ae-ms/{id}/state` | JSON state (same fields as `/api/state` except `radar_*`), published on change (`lux`/`light`/`temperature`/`humidity` only on the configured step move, `distance` only when `mqtt_distance` is true and then only on its step move, `motion` only when `mqtt_motion` is true) at most every 500 ms and at least every 30 s |
| `SpiniTech/ae-ms/{id}/availability` | `online` / `offline` |

`{id}` is the device `unique_id`.

When MQTT discovery is enabled in config (`mqtt_ha_discovery`), the device may also publish discovery documents under a standard discovery topic prefix for compatible consumers.

## State JSON

Published on `/api/state` and the MQTT state topic.

| Field | Type / notes |
| --- | --- |
| `occupancy` | `0` or `1` (filtered confirm-on / hold-off) |
| `presence` | `0` or `1` (same filter as occupancy) |
| `motion` | `0` or `1` (shorter confirm/clear) |
| `temperature` | Preferred temperature in device `units` |
| `units` | `imperial` or `metric` |
| `temperature_c` | °C |
| `temperature_f` | °F |
| `temperature_raw_c` | Uncorrected sensor temperature °C (HTTP only) |
| `chip_temp_c` | Board (ESP32-S3) temperature °C (HTTP only) |
| `humidity` | Relative humidity % |
| `humidity_avg` | EMA baseline humidity % |
| `humidity_event` | `0` or `1` on-device humidity-sense event |
| `distance_cm` | cm |
| `distance_in` | inches |
| `lux` | Raw illuminance (lx; whole lx on MQTT, 0.1 lx on HTTP) |
| `light` | `0`–`100` scaled to learned lux min/max |
| `lux_min` | Learned lux envelope min |
| `lux_max` | Learned lux envelope max |
| `radar_raw` | `0` or `1` pre-filter radar hit (HTTP only) |
| `radar_energy` | `0`–`100` pre-filter energy (HTTP only) |
| `radar_distance_cm` | Pre-filter distance cm (HTTP only) |
| `presence_max_cm` | Soft max distance used by the filter (HTTP only) |
| `presence_min_energy` | Soft min energy used by the filter (HTTP only) |
| `fan_on` | `0` or `1`, last applied room-context fan hint (`0` until a context POST arrives) |
| `sleep_mode` | `0` or `1`, last applied room-context sleep hint |
| `vacation_mode` | `0` or `1`, last applied room-context vacation hint |

Preferred display follows `units` (imperial: °F and inches; metric: °C and cm). HTTP state always includes both temperature and distance scales plus preferred `temperature`. MQTT omits `distance_cm` and `distance_in` unless `mqtt_distance` is true.

Temperature is corrected as `raw + temp_offset_c - temp_slope * (chip_temp_c - raw)`. `temp_offset_c` defaults to -5.28 (about -9.5 F, so enclosure heat from the 2D radar lowers the reading); `temp_slope` defaults to 0. Humidity is corrected to match by keeping the dew point of the raw readings and recomputing relative humidity at the corrected temperature, then adding `humidity_offset_pct` (defaults to -10.5, percent points; negative lowers the reading, covers enclosure moisture bias).

`humidity_event` uses on-device rate-of-change and EMA baseline logic (gap hold, dwell, drop-from-peak clear). `humidity_avg` is the live EMA baseline.

Presence filtering: software `presence_max_cm` / `presence_min_energy` plus on/off delays sit on top of 1D radar gate configuration learned from Learn Empty. Learn Point sets the 2D room outline and updates `presence_max_cm` from the furthest captured point. `presence_max_cm` does not clip 2D targets. With a closed outline, occupancy turns on from a 2D target inside the outline (or 5 s of 1D-only hits), the 1D radar holds it while a still person drops out of the 2D list, and a 1D hit within 75 cm of an excluded or clutter 2D target does not hold it. Without a closed outline, either radar can trigger.

## Advanced settings in the web UI

The presence tuning and MQTT publish step keys are also editable in the web UI. They are hidden by default, along with the raw presence data card on the Status page. Pressing and holding the **Status** or **Settings** tab for 5 seconds reveals them.

Once shown:

- **Presence** (Settings page) holds the presence and motion timing, max distance, and min energy, plus the distance publish step
- **Lux** (Settings page) holds the lux and light publish steps
- **Climate** (Settings page) holds the temperature and humidity publish steps

| UI label | Config key | What it does |
| --- | --- | --- |
| On Delay (ms) | `presence_on_ms` | Time radar hits must persist before `presence` and `occupancy` turn on, hits separated by less than 1 s count as one run |
| Off Delay (ms) | `presence_off_ms` | Time the room must stay quiet before `presence` and `occupancy` turn off |
| Max Distance | `presence_max_cm` | Sensor max (`0`) until Learn Point / outline vertices exist, then the furthest vertex. Shown on the Presence card. Also in the hold-to-reveal Presence fields. Setting it cuts off the radar gates beyond the value and restores default sensitivity to gates that come back. Shown in feet when `units` is `imperial`, cm when `metric`, stored in cm. `0` is sensor max / unlimited |
| Min Energy | `presence_min_energy` | Detections weaker than this (0–100) are ignored |
| Motion On (ms) | `motion_on_ms` | Time radar hits must persist before `motion` turns on |
| Motion Off (ms) | `motion_off_ms` | Time without hits before `motion` turns off |
| Report Motion to MQTT | `mqtt_motion` | Disabled (default) omits `motion` from the MQTT state and the discovery entity. Enabled publishes it. HTTP state still includes `motion` |
| Report Distance to MQTT When It Changes By | `mqtt_distance`, `mqtt_distance_step_cm` | Off (default) omits `distance_cm` and `distance_in` from MQTT. A step publishes distance after it moves by that amount. HTTP state still includes distance |
| Report Lux to MQTT When It Changes By | `mqtt_lux_step` | Minimum lux change (lx) before a new `lux` is published to MQTT |
| Report Light to MQTT When It Changes By | `mqtt_light_step` | Minimum change in `light` (0–100) before a new value is published to MQTT |
| Report Temperature to MQTT When It Changes By | `mqtt_temp_step` | Minimum temperature change before new `temperature` / `temperature_c` / `temperature_f` values are published to MQTT. In the preferred unit, shown in F when `units` is `imperial` and C when `metric` |
| Temperature Offset | `temp_offset_c` | Fixed correction added to the raw temperature (default -5.28 C, about -9.5 F). Negative lowers the reported temperature. Shown in F when `units` is `imperial` and C when `metric`, stored in C |
| Humidity Offset | `humidity_offset_pct` | Fixed correction added to the dew-point-corrected humidity (default -10.5, percent points). Negative lowers the reported humidity |
| Report Humidity to MQTT When It Changes By | `mqtt_humidity_step` | Minimum change in `humidity` (%) before new `humidity` / `humidity_avg` values are published to MQTT |

The five publish steps affect MQTT only. `GET /api/state` always returns live values at 0.1 resolution. A step of `0` ("Any amount") publishes every change. Distance reporting is Off by default, which omits distance from MQTT. When enabled, distance steps are listed in inches when `units` is `imperial` (1, 2, 4, 8, 20 in, stored as 3, 5, 10, 20, 50 cm) and in cm when `metric` (1, 5, 10, 20, 50). Lux steps are 1, 2, 5, 10, 20 lx, light steps are 1, 2, 5, 10, 20, temperature steps are 0.5, 1, 2 in the preferred unit, and humidity steps are 1, 2, 3, 5%.

Every setting in the web UI saves automatically a moment after it is changed, and a short status message appears under the field. The one exception is Wi-Fi, which applies when **Save & Connect** is pressed because it reconnects the device. Presence values that are not valid (for example a delay of 0) are not saved.
