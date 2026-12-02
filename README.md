# NELA Android + Health Connect starter

This is a native Android WebView wrapper for the current NELA web app, with the first Health Connect permission bridge.

## What is included
- NELA HTML bundled as an Android asset.
- Native Android Activity and JavaScript bridge named `NelaHealthConnect`.
- Explicit permission request for step reading, exercise-session reading, and exercise-session writing.
- No broad/background access and no automatic health-data upload.

## What is not finished yet
- The permission bridge is a starting point, not a complete sync engine.
- Step aggregation, exercise-session import/export, deduplication, conflict handling, sync history, and user-controlled disconnect still need implementation and device testing.
- This project has not been built or tested on a physical Samsung phone in this environment.

## Build
Open this folder in Android Studio, allow Gradle sync, then build and install the app on a test device. Health Connect must be available on the device. Grant only the permissions you actually want NELA to use.

## Samsung Health
Samsung Health can share supported records with Health Connect when the user enables the connection and grants permissions in Samsung Health and Health Connect. Samsung Health remains the source for Galaxy Watch data; synchronization timing depends on Samsung Health and the watch.

## Important
Before public release, review privacy policy, age requirements, data deletion, Play Console Health Connect declarations, and all permissions. Never request health data that NELA does not use. Do not treat Health Connect as a live sensor stream.
