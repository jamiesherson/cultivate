# Measurement specification — v0.3 (provisional)

## Units and denominators
Three fictional dyads (D-001, D-002 intervention; D-003 comparison), each with one supervising teacher and one PST. Each has four planned placement weeks: 24 participant-weeks in total, of which 8 are assigned intervention mentor-weeks. These are scheduled denominators, not estimates of real eligibility, recruitment, activation or retention. Weeks not yet simulated remain missing; the all-weeks dashboard is not an accrued-to-date analysis. Comparison mentor and PST check-ins do not contribute to intervention enactment counts. No real-world progression conclusions may be drawn from these numbers.

| Indicator | Numerator | Denominator |
| --- | --- | --- |
| Assigned resource accessed | Unique intervention mentor-weeks with a view of the scheduled resource | 8 scheduled intervention mentor-weeks |
| Core completed | Unique intervention mentor-weeks with review AND a correct knowledge response to the scheduled resource in that same week | 8 |
| First attempt correct | Assigned mentor-weeks with a correct first attempt | Assigned mentor-weeks with at least one knowledge attempt; not estimable at zero |
| Full enactment | Latest weekly response Yes | 8 |
| Any enactment | Latest weekly response Yes or To some extent | 8 |
| Check-in completion | Unique participant-weeks with a submitted check-in, including Not applicable | 24 |
| Matched pre/post participants | Participants with both simulated timepoints | 6 |
| Matched pre/post dyads | Dyads where both participants have matched timepoints | 3 |

Weekly fidelity panels use two assigned mentors per week. Self-reported resource review and knowledge checks are proxies for exposure/receipt; reported enactment is not observation of behaviour. A resource viewed outside its assigned week remains in raw events but does not count towards the core indicator. The four response categories and missing are retained separately. A missing check-in is not a negative response; the planned-denominator enactment rate is a documented-report proportion, not an estimate of true enactment. No alternative eligible/respondent denominator is applied yet.

## Raw event CSV: cultivate-v03-events.csv
One row per event; all events exported regardless of display filter. Empty export retains headers. All fields are generated from fixed fictional UI choices, not free text.

| Field | Meaning |
| --- | --- |
| schema_version | Event format version, 0.3.0 |
| event_id | Session identifier plus sequence number, unique within and across demo sessions under normal use |
| session_id | Random browser demo session ID; new on refresh/reset |
| sequence_no | In-session append order, starts at 1 |
| timestamp_utc | Browser clock ISO UTC time, not server-validated |
| participant_id | ST-001–003 / PST-001–003, fictional |
| role | mentor or pst |
| dyad_id | D-001–003 |
| arm | intervention / comparison |
| placement_week | 1–4 for weekly interactions; empty for survey timepoints |
| timepoint | baseline / post for simulated questionnaires; otherwise empty |
| event_type | resource_viewed, resource_reviewed, knowledge_check_submitted, weekly_checkin_submitted, survey_completion_simulated |
| resource_id | r1, a1, c1, i1, or blank if unrelated |
| resource_version | illustrative-1 if resource linked; otherwise blank |
| intervention_version | demo-0.3 or not_assigned for comparison (arm-level designation; PST is not the intervention recipient) |
| response | correct/incorrect or the four fixed check-in response categories; otherwise blank |
| barrier_code | Fixed barrier category if selected; otherwise blank (no barrier selected, not proof of absence) |
| supersedes_event_id | Prior check-in event ID for this participant-week if revised; otherwise blank |

Repeated views and knowledge attempts are retained. Review is recorded at most once per participant/week/resource in the UI. Survey completion is recorded once per participant/timepoint. Check-in updates remain separate events; last append order defines current response. No raw events are deleted except whole-session reset/refresh. This is an in-memory simulation, not a tamper-proof audit trail.

## Participant-week CSV: cultivate-v03-participant-weeks.csv
24 rows even with zero events. Identifiers and week establish join keys. Scheduled_resource_id identifies the assigned resource for intervention mentors; blank for all others. Resource_viewed, resource_reviewed, core_completed: 1 or 0 for assigned mentor-weeks, blank where not assigned. Knowledge_attempts: nonnegative integer or blank where not assigned. First_attempt_correct and any_attempt_correct: 1/0 only if an assigned-resource attempt exists; otherwise blank. Checkin_status is submitted or missing; latest_checkin, barrier_code and latest_checkin_event_id are taken from the latest weekly record; blank if no value. The latter joins to raw event_id. These rows are generated for one demonstration session; do not pool sessions without adding session identity (the fictional IDs repeat across sessions).

## Survey status CSV: cultivate-v03-survey-status.csv
Six rows, one per participant, including both arms. Baseline_completed and post_completed are binary simulated completion flags; matched_pre_post is 1 only when both are present. No actual questionnaire data, dates of placement, scale scores, or verified REDCap responses are collected. No baseline-before-post ordering restriction is imposed in the demonstration.

## Unresolved methodological decisions
Final eligibility, timing, assignment, dose, what constitutes enactment, missingness, participant-level versus week-level targets, fidelity measures, psychometrics, research outcome assessment, uncertainty and qualitative criteria must follow the systematic review, Delphi, protocol and ethics approvals. Do not equate implementation reporting with actual behaviour or questionnaire completion with outcome change.
