# Cultivate v0.3.1 — User experience refinement

## Design decisions
- Keep the mentor and PST experiences distinct; the latter is measurement-only in the proposed intervention design.
- Display current fictional account and placement week consistently, with an active-week marker rather than a completion score.
- Group review and knowledge check in one resource journey; show recorded activity and invite reflection, not compliance. No points, streaks or rewards.
- Put practical mentoring guidance and example language first; make the theoretical rationale expandable.
- Use a single-column phone resource layout, larger touch targets, visible keyboard focus, labelled controls, native radio inputs, reduced-motion support and compact icon-plus-text navigation.
- Group researcher metrics by exposure/receipt, enactment and measurement completeness. Preserve the underlying formulas and denominators. Tables can scroll independently of the page.

## Research invariants
The resource content, schema version (0.3.0), intervention version (demo-0.3), research model, cohort allocation, questions, response options, and CSV columns are unchanged. The application release is v0.3.1; export filenames reflect that release. Changing week from a resource view returns to the toolkit, so a new resource access is deliberate. Viewing a resource is not proof of reading or enactment. Labels indicate synthetic session records, not validated measures or assessment.

## Verification
Chromium tested using the self-contained rendered version: mentor review, incorrect then correct knowledge check, revised check-in retaining superseded event, PST not-applicable response, baseline/post completion for both roles, comparison navigation without intervention toolkit, three CSV downloads (11 raw events, 24 scheduled participant-weeks and 6 survey-status rows in the scripted scenario), and current metric values. Portal and navigation layouts were checked at 320, 390, 768 and 1440 CSS pixels for document-level horizontal overflow. No JavaScript errors were observed in the tested flow. JavaScript syntax checked separately. Modular GitHub deployment, Safari/VoiceOver, formal accessibility conformance and participant usability have not been verified. No live research data or authentication.
