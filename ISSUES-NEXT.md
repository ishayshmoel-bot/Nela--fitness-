# Next engineering sprint

## Sprint 1 — make the core reliable
- [ ] Fix and test set entry for weighted, bodyweight, and timed exercises.
- [ ] Add undo for set completion and accidental exercise removal.
- [ ] Add visible local-save state and explain local-only storage.
- [ ] Test backup export/import on a clean browser profile.
- [ ] Validate workout progression and weekly stats with a small test dataset.

## Sprint 2 — visual/product polish
- [ ] Consolidate CSS tokens and remove legacy duplicate theme rules.
- [ ] Test light/dark Sunset Premium on 320 px, 360 px and large-text settings.
- [ ] Improve first-run onboarding and empty states.
- [ ] Add accessible labels and keyboard/focus behavior to every control.
- [ ] Replace remote image dependencies with licensed assets/fallbacks.

## Sprint 3 — Android / Health Connect
- [ ] Build and install the Android wrapper.
- [ ] Verify Health Connect provider availability and permission rationale.
- [ ] Implement read steps and exercise sessions only where needed.
- [ ] Implement exercise-session write with duplicate protection.
- [ ] Add sync status, last sync, errors, retry and disconnect.
- [ ] Verify Samsung Health → Health Connect → NELA on a Samsung phone.

## Release gate
- [ ] Resolve age policy and nutrition features for minors.
- [ ] Review privacy policy, consent, deletion and data retention.
- [ ] Verify Firebase rules or remove unused cloud-account UI.
- [ ] Run real-device QA and record the tested device/OS/browser versions.
