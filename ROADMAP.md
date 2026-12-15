# Civic AI — Development Roadmap

This roadmap is a commitment tracker, not a claim that the listed work is already complete. Mark an item complete only after implementation and a basic test.

## Stage 1 — Stabilize the prototype
- [ ] Review the citizen complaint submission flow.
- [ ] Verify complaint data is stored and retrieved correctly.
- [ ] Verify citizen dashboard displays only the appropriate user's reports.
- [ ] Verify administrator dashboard can review reports.
- [ ] Verify status updates persist and appear to citizens.
- [ ] Record reproducible test steps and screenshots.

## Stage 2 — Complete AI-assisted classification
- [ ] Document what AI classification currently does.
- [ ] Identify which parts are implemented and which remain incomplete.
- [ ] Define complaint categories and sample inputs.
- [ ] Test classification on representative examples.
- [ ] Record incorrect predictions and limitations.
- [ ] Avoid presenting AI output as authoritative without human review.

## Stage 3 — Improve reliability and security
- [ ] Validate all user inputs on the backend.
- [ ] Review authentication and authorization.
- [ ] Ensure passwords are securely hashed; never commit secrets.
- [ ] Add safe error handling and useful logs.
- [ ] Test invalid, missing and unexpected inputs.

## Stage 4 — Documentation and release
- [ ] Add setup instructions after confirming the actual project configuration.
- [ ] Add screenshots from the current working build.
- [ ] Document environment variables using a safe `.env.example`.
- [ ] Update the feature-status table.
- [ ] Tag a prototype release only when it can be reproduced.

## Progress log

| Date | What changed | Evidence / notes |
|---|---|---|
| 2026-12-15 | Public documentation starter prepared | Initial public commitment |

Add a new row whenever meaningful work is completed.
