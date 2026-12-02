# NELA — QA / Product Review

Review date: 2026-12-02  
Scope: static review of the supplied HTML and the Android starter. JavaScript syntax was checked with Node.js. No physical-device, browser-interaction, accessibility, performance, or Android build test was run.

## Fixed in this repository snapshot

- Added the missing `manifest.webmanifest` referenced by the HTML.
- Added a basic `sw.js` app-shell service worker so registration no longer points to a missing file and basic offline shell caching is available when hosted over HTTPS.
- Updated the document title and app metadata to NELA.
- Added an authoritative Sunset Premium token layer at the end of the CSS to override conflicting legacy purple/blue theme tokens.
- Kept Health Connect messaging explicit: the bridge is not a full sync engine.

## Issues to address before release

### P0 — trust, privacy and data integrity

1. **Health Connect is not a sync implementation.** The Kotlin bridge requests permissions only. Implement actual read/write operations, time ranges, duplicate detection, sync history, disconnect/revoke handling, and error states before advertising sync.
2. **Local-only storage.** Workout records live in `localStorage`. There is no tested multi-device backup or cloud sync. Clearly communicate this and retain export/restore.
3. **Firebase is unconfigured.** Code paths exist, but a user-facing cloud account feature must remain unavailable until Firebase config, auth rules, Firestore rules, recovery and deletion flows are tested.
4. **Age policy is inconsistent and the nutrition defaults are adult placeholders.** The app terms say under-16 users need parent/guardian consent, while the privacy text says the service is intended for ages 16+. The nutrition profile starts with an example adult profile (age 30, height 175 cm, weight 75 kg), which can mislead users if mistaken for their own data. Resolve the intended age policy, make sample values unmistakably examples or blank by default, and keep weight/calorie-target features disabled for minors unless reviewed by qualified professionals and guardians.
5. **Privacy/legal review needed.** The app contains nutrition/body-data flows and health permissions. Minimize collected data, explain purpose/retention/deletion, and review age eligibility and store policies before publishing.

### P1 — product quality

6. **Legacy CSS accumulation.** Several theme definitions and hard-coded gradients have accumulated. The final token layer now aligns the main palette, but the next engineering step should consolidate CSS into one token block and remove obsolete overrides.
7. **Exercise illustration is schematic.** The current SVG body is a stylized muscle map, not a medically precise anatomical illustration. Label it as an illustrative guide and validate muscle mappings with a qualified source.
8. **Research content disclaimer.** The app itself says some study names were written from memory. Verify every reference against primary literature or remove unverified citations before presenting the section as evidence-based.
9. **Rest timer notifications.** The current notification path depends on a service-worker message and browser notification permission. Background timers are not guaranteed to fire reliably on mobile browsers. Test on target devices and avoid promising reliable background alerts until implemented with platform scheduling.
10. **External assets.** Fonts and exercise photography depend on external providers. Offline mode will cache the app shell only; remote fonts/images may be unavailable offline. Add licensed local fallbacks and document image licenses.
11. **Small-screen QA.** Check the bottom navigation, workout set-entry grid, dialogs, and Health Connect card on 320–360 px screens and with large system text.

### P2 — usability and conversion

12. Add a short first-run onboarding that explains the main value in under 20 seconds and lets users skip optional profile fields.
13. Make the main action on the home screen unambiguous: resume workout if active, otherwise start today's workout.
14. Improve empty states with a single next action; avoid empty charts that look like broken features.
15. Add undo for accidental set completion/deletion and confirm destructive actions with a clear summary.
16. Add visible save status and a backup reminder without nagging.
17. Add accessibility labels, keyboard/focus checks, color-contrast checks and reduced-motion testing.

## Automated checks run

- Both inline JavaScript blocks pass `node --check`.
- ZIP/package structure check is performed separately before delivery.

## Not tested

- Actual user journeys in Chrome/Samsung Internet.
- Android Gradle build and Health Connect provider availability.
- Samsung Health → Health Connect → NELA data flow.
- Offline behavior on a real phone.
- Firebase authentication, authorization and data isolation.
- Exercise prescriptions, nutrition calculations or medical accuracy.
