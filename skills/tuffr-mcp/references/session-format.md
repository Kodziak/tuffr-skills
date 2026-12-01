# Planned session format

Fields of `create_planned_session` and `update_planned_session`. The tool schema is the authority when this page and the schema differ.

## Required to create

- `date`: `YYYY-MM-DD` in the athlete's own time zone (`get_athlete_summary` returns it).
- `sport`: `run`, `ride`, `swim`, `weight` (gym), `row`, `walk`, `hike`, `fitness_race` (runs and stations, the HYROX format) or `brick` (bike then run).
- `name`: up to 120 characters. HYROX may appear in a name; IRONMAN, 70.3 and Roxzone may not.

## Optional

- `time`: `HH:mm` local start, no offset. A session keeps this clock time when the athlete travels to another zone. Leave it out for an all-day session. On update, `all_day: true` removes the time.
- Content, exactly one of:
  - `description`: plain text, or Intervals.icu workout step syntax.
  - `routine`: the exact name of a stored gym routine from `list_routines`, for a `weight` session. `note` adds a short line to it.
  - `segments`: the parts of a `brick` or `fitness_race` session.

## Intervals.icu step syntax

One step per line, each starting with `- `:

```
- 10m Z1 ramp
- 4x5m Z4 3m Z1
- 10m Z1
```

Durations (`30s`, `10m`, `1h`), distances (`1km`, `400m`) and zones (`Z1` to `Z5`) work as in Intervals.icu. Read `get_thresholds` before using paces or power so the zones fit the athlete.

## Segments

An ordered list, up to 32 parts. A new list replaces every existing part.

- Endurance part: `{ "kind": "endurance", "sport": "run" | "ride" | "swim" | "row" | "walk", "steps": "- 30m Z2" }`.
- Station part (`fitness_race` only): `{ "kind": "station", "station": "...", "amount": 1000, "loadKg": 152 }`. Stations: `ski_erg`, `sled_push`, `sled_pull`, `burpee_broad_jump`, `row`, `farmers_carry`, `sandbag_lunges`, `wall_balls`. `amount` is metres, reps or calories as the station counts; `loadKg` is optional.

A brick needs at least 2 endurance parts:

```json
[
  { "kind": "endurance", "sport": "ride", "steps": "- 60m Z2" },
  { "kind": "endurance", "sport": "run", "steps": "- 20m Z3" }
]
```

## Logging a gym workout

`log_strength_session` takes `date`, `time`, `duration_minutes`, optional `planned_session_id` and `note`, and `exercises`: each with a catalogue `name` and `sets`, either a list of `{ reps, weight_kg, duration_seconds, distance_m, kind }` or a number of identical sets with `reps` and `weight_kg` on the exercise. `kind` is `work` (default), `warmup`, `drop` or `failure`. Weights are kilograms. An unknown exercise name is refused with the closest matches: pick one with the athlete.
