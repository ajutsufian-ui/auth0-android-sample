# AJUT Auth0 Android Starter

This repository is a standalone Android starter configured for the AJUT Auth0 Native application. It is separate from the Python `ajut-ai-platform` repository.

## Configuration

- Android application ID: `com.auth0.samples`
- Auth0 domain: `dev-hfi6yqha71yqoizx.us.auth0.com`
- Auth0 SDK: `com.auth0.android:auth0:3.21.3`
- Minimum Android API: 24
- Callback scheme: `com.auth0.samples`

The app uses Auth0 Universal Login, sign-up and login entry points, encrypted credential storage through `SecureCredentialsManager`, session restoration, and logout. See [AUTH0_SETUP.md](AUTH0_SETUP.md) for the required Auth0 Dashboard settings and local build steps.

## Build

Open this repository in Android Studio, allow Gradle sync, then run the `app` configuration on an emulator or Android device.

```bash
./gradlew testDebugUnitTest assembleDebug
```

The GitHub Actions workflow runs the same checks on pushes and pull requests.

## Security

The Android client ID and Auth0 domain are public application configuration. Never add an Auth0 client secret, Management API token, or other server credential to this Android app or its repository. Configure allowed callback and logout URLs in the Auth0 Dashboard as described in `AUTH0_SETUP.md`.
