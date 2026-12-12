# A Android take on policy signup check

A small Android project (Kotlin) for this. Verifies the applicant during an insurance signup.

The applicant records a selfie that is matched to their ID before the policy is bound.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Build and run

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Gotchas

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Related

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Rough edges are mine; let me know and I'll patch them.
