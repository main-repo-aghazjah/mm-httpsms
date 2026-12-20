# Android build and local configuration

This is MenuMania's working fork of the upstream httpSMS Android client. The upstream project and its AGPL-3.0 notices remain attributed in the repository.

## Firebase configuration

The Firebase project configuration is environment-specific and is intentionally not committed.

1. Create or select a Firebase project owned by MenuMania.
2. Register an Android application using the final `applicationId` configured in `app/build.gradle.kts`.
3. Enable Firebase Cloud Messaging for that project.
4. Download the matching `google-services.json` and place it at `android/app/google-services.json`.
5. Do not commit this file. It is ignored by `android/.gitignore`.

Do not reuse the upstream project's Firebase project configuration. The Android app requires a valid FCM registration token for its login flow and sends that token to the configured API server.

## Build

Use Android Studio with the JDK version required by the Gradle/Android Gradle Plugin versions in this repository, or run:

```bash
./gradlew assembleDebug
```

The CI workflow creates a temporary placeholder Firebase config solely to verify compilation. It does not publish an APK and does not produce an installable or operational MenuMania build.

## Connecting to a self-hosted server

The login screen accepts an HTTPS server URL. Enter the MenuMania API base URL there; the app sends its API requests and FCM token registration to that server. The default upstream URL is not a MenuMania deployment endpoint.

## Release requirements

Before distributing a release:
- finalize the Android package/application ID and app branding;
- use MenuMania-owned Firebase configuration and verify FCM delivery end to end;
- remove or replace upstream telemetry endpoints such as the Sentry DSN;
- configure release signing outside the repository and protect signing secrets;
- test SMS send/receive, delivery events, heartbeats, and webhook flows against the self-hosted API.
