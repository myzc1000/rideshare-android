# driver identity check for Android

A small Android project (Kotlin) for this. Confirms the driver who starts a rideshare shift.

The driver takes a selfie at shift start, matched to the account photo, with liveness on.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Setup

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## A few caveats

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Related

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Happy to take fixes — open an issue if something looks off.
