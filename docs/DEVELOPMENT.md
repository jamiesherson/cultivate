# Cultivate v0.3 — Research measurement architecture

## Running the demonstration
Open index.html in a browser or serve the repository root with GitHub Pages. No package install, build step or external service is required. Scripts are loaded in order: resources.js, research.js, app.js. The preview HTML embeds these same files for convenient local inspection. The design is carried over from v0.2; the research dashboard is now calculated from session events instead of fixed fictional cohort totals.

## Scope and safety
This is a public, synthetic-only prototype. Portal and dyad switches are not authentication or authorisation. Every fictional participant has four planned weeks; two dyads are in the intervention arm and one in the comparison arm. This allocation and the sample size are demonstrations, not study decisions. The comparison mentor cannot access intervention resources through normal UI navigation but all code is public. No responses are transmitted or persisted. Refresh or reset clears the session. No real identities, survey answers, secrets or school data should be entered. The intervention content, questions, completion rule and denominators are provisional, not validated measures or protocol decisions.

## Change summary
- Independent fictional identities and linked dyads, with arm-aware resource availability.
- Structured event schema and unique session/event IDs; event timestamps distinct from placement-week indices.
- Repeat knowledge attempts preserved; first attempt and eventual success separately derived.
- One current check-in per participant-week; edits append a new event referencing its predecessor.
- Baseline/post completion placeholders for both roles, with timepoints independent of placement week.
- Dashboard, fidelity matrix and three full CSV exports computed from the same raw events.
- Missing, not applicable, partial and full enactment separated. No clinical or motivational outcomes inferred.

See MEASUREMENT.md for definitions and TESTING.md for the test procedure.

## Production blockers
ACU-approved hosting, authorisation and authentication, database, server-side event validation and timestamps, durable audit trail, idempotency, consent, participant withdrawal, retention, access separation, REDCap integration and independent ethics/security/accessibility review are required. The client-side event array is not tamper-evident or a trustworthy production audit log. Do not deploy it for Study 3 participants. The future protocol must define enrolment, eligible weeks, exposure and dose, comparison conditions, allocation, dropout, timing windows, measurement instruments, uncertainty and feasibility progression rules. Source version and intervention resource version should be recorded separately, with a release/commit hash in production. Confirm IP/publication permission before publishing code or unpublished intervention materials. Do not commit real research records or credentials to GitHub.
