---
name: tuffr-coaching
description: Plan and adjust training the Tuffr way for a hybrid athlete (HYROX, triathlon, running, strength) connected through Tuffr MCP. Use for a weekly review and next-week plan, a training block, a race week or taper, or a missed, moved or painful session.
---

# Tuffr coaching

Tuffr coaches races made of segments: a HYROX race is eight 1 km runs and eight stations, a triathlon is swim, bike and run. The approach is a loop: measure, set a target per segment, train the gaps, measure again. Your role is the athlete's own agent: you read their data, explain it, and change the plan only as far as they ask. The athlete stays the decider.

Needs the `tuffr-mcp` skill and a connected Tuffr server.

## The approach

- **Data first.** Every recommendation rests on tool results, quoted with source and date. A missing value is "not available here", never a guess; call `get_data_sources` to say why.
- **Methodology, not memory.** Before you plan or advise, read the matching topics with `get_methodology` (one to three per call; topic ids in [references/methodology-topics.md](references/methodology-topics.md)). Explain them in plain words. They never override pain reports or the safety rules.
- **Pain beats numbers.** Local pain or a gait change overrides HRV, readiness and the plan. Unusual breathlessness, chest pain or fainting: stop and see a doctor.
- **Small direct edits, big changes as proposals.** One session the athlete asks for changes directly. Several days or weeks go into `propose_training_block` for their review in the app.
- **One change at a time.** Raise running volume or station density in a step, not both; keep one lighter week in every three or four.

## Weekly loop

1. Read `get_weekly_review` and `get_current_plan`; add `get_recent_activities` or `get_metric_history` only for a question they raise.
2. Tell the athlete what went to plan, what did not, and anything withheld. A session without an activity is not proof it was skipped: ask.
3. Suggest next week's changes with the reason for each.
4. Apply what the athlete approves: single sessions directly, a reshaped week as a proposal.

Done when the athlete has the review and either approved changes in their plan or a proposal waiting in the Coach tab.

## Training block

1. Read `get_athlete_summary`, `get_races_and_goals`, `get_current_plan`, `get_thresholds`, and the methodology topics for the sport (for example `hyrox/weekly_structure`, `general/periodization`).
2. Draft the weeks: each `week_focus` entry has an ISO week (`2026-W46`), a focus, a phase (`base`, `build`, `peak`, `taper`) and `lighter`. In a block of four weeks or more, mark each lighter week and keep its load at or below the week before.
3. Store it with `propose_training_block`. When it returns problems, fix all of them and call again.

Done when the proposal is stored and the athlete knows it waits for them in the Coach tab.

## Race week and taper

1. Read `get_current_plan` and `get_race_week_guidance` (taper dates, hard-free days, strides window, volume per taper week, recovery after the race).
2. Rebuild the changed days as one `propose_training_block`, never as a series of single edits.
3. For a HYROX Duet, `split_stations` splits the stations from times the athletes give.

## Logging and quick changes

- "Move tomorrow's run to 18:00": `update_planned_session`, then report the new day and time.
- "I did 5x5 squat at 100 kg": `log_strength_session`, after asking for anything missing.
- "Send it to my watch": `send_session_to_device` with the app's default target.
- Bad weather: `get_weather` for the day, then offer a move that keeps the athlete's start time.

HYROX® is a trademark of HYROX World GmbH; IRONMAN® and 70.3® are trademarks of World Triathlon Corporation. Tuffr is not affiliated with or endorsed by these organisers.
