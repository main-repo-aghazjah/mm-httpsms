# MenuMania Gateway — Android

This is MenuMania's working fork of the upstream httpSMS Android client. Upstream attribution and the AGPL-3.0 license remain in the repository.

## Android identity

The final Android application ID is `httpsms.menumania.gateway`. The Gradle namespace and Kotlin package remain `com.httpsms`; Android application ID and source namespace are separate settings.

## Local Firebase configuration

Firebase configuration is specific to the MenuMania environment and must not be committed.

1. Create or select a Firebase project owned by MenuMania.
2. Register an Android app with the exact application ID `httpsms.menumania.gateway`.
3. Enable Firebase Cloud Messaging.
4. Download its `google-services.json` into `android/app/google-services.json`.
5. Keep the file local; it is ignored by `android/.gitignore`.

Do not reuse the upstream Firebase project. The CI placeholder only validates compilation; it cannot provide working FCM registration or push delivery.

## Build

Use the JDK version required by the checked-in Gradle and Android Gradle Plugin versions:

```bash
cd android
bash ./gradlew assembleDebug
```

The current CI compiles a debug variant but does not publish an APK. Release signing must use protected secrets and must never be committed.

## Server connection

The selected MenuMania production API hostname is `https://httpsms.menumania.ir`.

The app intentionally has no upstream API URL default. Do not treat this hostname as live until DNS, TLS, the production API deployment, and compatibility checks are complete. The server must implement the compatible httpSMS API endpoints used by the app. Until deployment is verified, enter a reachable HTTPS API base URL manually for testing.

## Before operational release

- Confirm the final application ID and app display name.
- Configure MenuMania-owned Firebase and verify FCM end to end.
- Confirm the self-hosted API compatibility and public HTTPS endpoint.
- Configure release signing and backup the signing key securely.
- Run physical-device tests for SMS send/receive, delivery events, heartbeats, and webhook flows.
- Decide whether MenuMania wants a telemetry provider; no upstream Sentry DSN is retained.
