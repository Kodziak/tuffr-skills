# Tuffr MCP tools

The server lists only the tools the athlete's access allows. Each tool's own description and input schema are the authority; this page is the map.

## Read access

| Job                | Tools                                                                                                                                                      |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Who the athlete is | `get_athlete_summary`, `get_races_and_goals`, `get_race_results`                                                                                           |
| The plan           | `get_current_plan`, `list_routines` (stored gym routines)                                                                                                  |
| What they did      | `get_recent_activities`, `get_strength_history`, `get_weekly_review`                                                                                       |
| Body and fitness   | `get_metric_history`, `get_thresholds`, `get_training_numbers`                                                                                             |
| Race prep          | `get_race_week_guidance` (taper for the number 1 race), `split_stations` (Duet station split), `search_race_catalog` (Polish race catalogue)               |
| Context            | `get_weather`, `get_methodology` (Tuffr's coaching knowledge base by topic), `get_data_sources` (connected, readable and withheld sources with the reason) |

## Read and write access

| Job                    | Tool                     | Effect                                                                      |
| ---------------------- | ------------------------ | --------------------------------------------------------------------------- |
| Add a session          | `create_planned_session` | Directly in the plan, synced to calendar and devices                        |
| Change a session       | `update_planned_session` | Only the fields given change; `segments` replace all parts                  |
| Delete a session       | `delete_planned_session` | Removes it from the plan, calendars and devices. Confirm first              |
| Send to a watch        | `send_session_to_device` | Default target: Garmin, then Apple Watch, Intervals.icu only without either |
| Log a done gym workout | `log_strength_session`   | Saved like a finished workout in the app; catalogue exercise names only     |
| Propose a block        | `propose_training_block` | A proposal the athlete applies or rejects in the Coach tab                  |

Each write sends the athlete a push naming your client and the session.

## Withheld data

`get_data_sources` returns a reason per withheld source:

- `strava_terms`: Strava data never goes to any AI.
- `garmin_policy`: Garmin device data never reaches an MCP client.
- `unknown_origin`: data whose device brand is unknown (some Intervals.icu wellness) is held back.
- `not_opted_in`: WHOOP, until the athlete turns it on for this connection in the app.
- `partner_data`: a Duet partner's data.

An activity missing from the results is not proof the athlete skipped a session.
