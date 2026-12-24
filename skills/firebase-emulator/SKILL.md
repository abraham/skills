---
name: firebase-emulator
description: 'Use a demo- Firebase project ID with the Local Emulator Suite for local development and Firebase-dependent tests, including CI. Use when configuring Firebase emulators or when local app or test code uses a real Firebase project.'
license: MIT
---

# Firebase demo projects for development and tests

Use a `demo-` project ID such as `demo-my-app` with the Firebase Local Emulator Suite. It does not need to exist in the Firebase console and has no live resources. The prefix does not connect SDKs to emulators; configure each service explicitly.

## Procedure

1. Pick one `demo-` project ID. Use the exact same ID in the Firebase CLI, app SDK configuration, server code, and test harness. Use the project's existing configuration mechanism to keep these values in sync.
2. Configure the required emulators in `firebase.json`. Pass `--project` explicitly in the local dev and test scripts so they do not depend on the active Firebase CLI project or a `.firebaserc` alias:

   ```sh
   firebase emulators:start --project demo-my-app
   firebase emulators:exec --project demo-my-app "npm test"
   ```

   Replace `npm test` with the repo's Firebase-dependent test command. Use `emulators:exec` in CI too: it starts the emulators before running the tests and stops them afterward.

3. In development and tests, initialize the SDK with the demo project ID and connect each Firebase service in use to its emulator before the first request. Use the SDK's emulator connection methods or, for Admin SDKs, the documented service-specific host variables (such as `FIRESTORE_EMULATOR_HOST`). Use the host and port reachable from the app or test process. Use local placeholder values for any additional SDK fields required by the emulator setup, not production credentials.
4. Keep production initialization and deploy targets unchanged. If the local setup is missing or an emulator is unavailable, fail rather than falling back to a live Firebase project.

## Verify

- Run a local Firebase read or write and confirm it appears in the Emulator Suite UI for the chosen project. If the UI is empty despite successful requests, compare the SDK and CLI project IDs first.
- Run the Firebase-dependent tests via `emulators:exec` without production credentials. Check that the tests report a failure, not a live-service fallback, if a required emulator is unavailable.

See Firebase's [Local Emulator Suite setup guide](https://firebase.google.com/docs/emulator-suite/install_and_configure) and [firebase/firebase-tools#9090](https://github.com/firebase/firebase-tools/issues/9090) for the project ID mismatch example.
