# 🪟 Window Advisor for Home Assistant

Tells you **when to open or close your windows** for the coolest, most
comfortable rooms — per room, and for the whole home.

It's **dew-point aware**, so it only ever says "open" when the outside air is
both **cooler *and* drier** than the room. No more opening a window to cool down
and ending up with a muggy room instead.

> Cooling-focused. **Requires Home Assistant 2024.11+** (template blueprints).
> Works with any temperature/humidity sensors and any `weather.*` entity.

---

## What you get

| Blueprint | What it does |
|---|---|
| **Room** | One sensor per room with state `open` / `close` / `hold` and a plain-English `reason`. Install once per room. |
| **Summary** | One whole-home sensor: a headline like *"Ventilate now — open: Bedroom, Study"* and lists of which rooms to open/close. Auto-discovers your rooms. |
| **Notify** | Mobile push when a recommendation changes, with quiet hours and "only ping me for X" filtering. |

Everything is driven by two kinds of switch you control:

- a **Master** toggle (turns the whole system on/off), and
- an optional **per-room** toggle (mute one room without touching the rest).

Set up once, then manage day-to-day just by flipping switches on a dashboard.

---

## Install

### 1. Import the blueprints (one click each)

[![Import the Room blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fhazzahex%2Fha-window-advisor%2Fmain%2Fblueprints%2Fwindow_advisor_room.yaml)
&nbsp;**Room**

[![Import the Summary blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fhazzahex%2Fha-window-advisor%2Fmain%2Fblueprints%2Fwindow_advisor_aggregate.yaml)
&nbsp;**Summary**

[![Import the Notify blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fhazzahex%2Fha-window-advisor%2Fmain%2Fblueprints%2Fwindow_advisor_notify.yaml)
&nbsp;**Notify**

<details>
<summary>Or via HACS</summary>

HACS → ⋮ → **Custom repositories** → add this repo with category **Blueprint**,
then download "Window Advisor". The three blueprints appear under
**Settings → Automations & Scenes → Blueprints**.
</details>

### 2. Create the Master switch

**Settings → Devices & Services → Helpers → + Create Helper → Toggle**, name it
e.g. `Window Advisor – Master`. Optionally add one toggle per room too.
(There's a ready-made `packages/window_advisor_helpers.yaml` if you prefer YAML.)

### 3. Add one Room sensor per room

The Room blueprint is a **template** blueprint, so it's added in your config.
For each room, add a block under `template:` in `configuration.yaml` (or a file
you `!include`):

```yaml
template:
  - use_blueprint:
      path: window_advisor_room.yaml
      input:
        room_name: Bedroom
        indoor_temp: sensor.bedroom_temperature
        indoor_humidity: sensor.bedroom_humidity
        weather_entity: weather.forecast_home
        # optional but recommended if your weather entity has no humidity:
        outdoor_humidity_override: sensor.outdoor_humidity
        master_enable: input_boolean.window_advisor_master
        room_enable: input_boolean.window_advisor_bedroom   # optional
        window_contact: binary_sensor.bedroom_window         # optional
    name: Bedroom window advice
    unique_id: window_advice_bedroom
```

Repeat the `- use_blueprint:` block for each room. Then **Developer Tools →
YAML → Reload Template Entities** (or restart).

### 4. Add the Summary (once) and Notify (per sensor)

- **Summary**: another `template:` block using `window_advisor_aggregate.yaml`,
  with `master_enable` as its only (optional) input.
- **Notify**: **Settings → Automations → + → From blueprint → Window Advisor –
  Notify**, pick the advice sensor and your phone.

### 5. (Optional) Dashboard

Drop `examples/dashboard_window_advisor.yaml` into a manual card and adjust the
entity IDs.

---

## How it decides

For each room it converts temperature + humidity into a **dew point** (Magnus
formula), then:

```
open   →  outside is cooler AND drier than the room, room above target,
          and (if known) the window is currently closed
close  →  the room is comfortable but a window is open, OR outside has turned
          warmer/more humid while a window is open
hold   →  not worth acting yet (inside the dead-bands, at target, or outdoor
          humidity is unknown)
```

**Dead-bands** stop the advice flip-flopping: by default outside must be ≥1.5°
cooler *and* ≥1.0° drier (dew point) before "open" appears. Once a room reaches
your **target temperature** *and* **dew-point ceiling**, it stops nagging you to
open up.

### Tuning (all optional, sensible defaults)

| Setting | Default | Meaning |
|---|---|---|
| Target indoor temperature | 24° | Stop advising "open" at/below this |
| Comfort dew-point ceiling | 16° | Above ~18° feels muggy |
| Temperature dead-band | 1.5° | How much cooler outside must be |
| Dew-point dead-band | 1.0° | How much drier outside must be |
| Temperature unit | Auto | `Auto` reads your indoor sensor's unit; or force °C/°F |

---

## Notes & limitations

- **Outdoor humidity:** many weather integrations (e.g. Met.no) don't publish a
  live humidity value. If yours doesn't, set the **outdoor humidity override**
  to a real sensor — otherwise the room plays it safe and stays on `hold`.
- **Units:** thresholds and maths use one unit per room (auto-detected from the
  indoor sensor). Mixing a °F indoor sensor with a °C weather entity isn't
  handled in this version — keep a room's sources in one unit.
- **Anti-flap:** the current version uses dead-bands only. A future trigger-based
  variant will add a minimum dwell time that also survives restarts.
- **Season:** cooling only for now. Heating mode, sun/window-direction, per-room
  targets and actuator control are on the roadmap (see `CHANGELOG.md`).

---

## Verify it works

Use **Developer Tools → Template** and the snippets in
[`examples/template_editor_tests.md`](examples/template_editor_tests.md) to check
the dew-point maths and the open/close/hold logic against known values before
relying on it.

## License

[MIT](LICENSE).
