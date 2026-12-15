# Cultivate v0.2 — development notes

## Run locally
Open index.html from the extracted project folder in a browser. No build step, dependency, account or server required. Alternatively serve the directory using `python3 -m http.server 8000`.

## Deploy to GitHub Pages
Upload the contents of this folder to the existing repository root (not the folder itself or ZIP). Retain the main/root Pages configuration. No Jekyll configuration required. All asset paths are relative. Keep v0.1 release unchanged.

## Source structure
- index.html: accessible page shell and branding
- assets/styles.css: responsive visual system
- assets/favicon.svg: brand mark
- js/resources.js: sample resources, weekly sequence and fictional cohort fixture
- js/app.js: navigation, interaction state, event capture and exports

## Changes from v0.1
Public landing page, consistent brand, mobile bottom navigation, mentor and PST portals retained, trend chart with data table, filterable event log, knowledge-check and survey metrics, deduplicated simulated survey completion, modular source.

## Data boundaries
Fictional cohort metrics are fixed and independent of in-memory interaction events. Export includes all events, even when the display is filtered. Updated check-ins are separate events; current role-week counts reflect the latest response. Views, reviews, correct answers and reported enactment are not equivalent. All state resets on refresh. No backend, authentication, network tracking or real research questionnaires. Role switching is not access control.

## Future research requirements
Before any participant use: confirm institutionally approved hosting, IP, HREC and school approvals; implement server-side access control, consent/withdrawal, validated event capture, identifier mapping, data retention and backups. Integrate REDCap only with approved server-side credentials. Final content, dose and progression criteria depend on Studies 1 and 2. Test accessibility, security and usability.
