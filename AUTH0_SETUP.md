# Auth0 Android setup

## Auth0 application settings

In the Auth0 Dashboard, open the Native application associated with this Android app and confirm:

- Application type: **Native**
- Token endpoint authentication method: **None**
- Allowed callback URL: `com.auth0.samples://dev-hfi6yqha71yqoizx.us.auth0.com/android/com.auth0.samples/callback`
- Allowed logout URL: `com.auth0.samples://dev-hfi6yqha71yqoizx.us.auth0.com/android/com.auth0.samples/callback`

The callback and logout URL must match the values in the Dashboard exactly. The scheme is lowercase and must remain `com.auth0.samples` unless you update both the app configuration and Dashboard allowlists.

## App configuration

The project is configured with:

- Domain: `dev-hfi6yqha71yqoizx.us.auth0.com`
- Client ID: `AFcGXLbBhkJ76ksjNNxLQJzBFOZ0GwC0`
- Application ID: `com.auth0.samples`
- Manifest placeholders: `auth0Domain` and `auth0Scheme`, read from `strings.xml`
- SDK dependency: Auth0 Android `3.21.3`
- Minimum SDK: 24

The Auth0 SDK contributes the callback intent filter through its merged manifest using the configured manifest placeholders. Do not add a second competing callback intent filter unless you intentionally replace the SDK-managed setup.

## Build and test locally

1. Install Android Studio and Android SDK Platform 35.
2. Open the repository root in Android Studio and allow Gradle sync to finish.
3. Connect an Android API 24+ device or start an emulator.
4. Run `./gradlew testDebugUnitTest assembleDebug` from the repository root.
5. Run the app on the device. Select **Sign Up** or **Log In**, complete Universal Login in the browser, and confirm the app returns to the signed-in screen.
6. Select **Log Out** and confirm the app clears the saved credentials and returns to the signed-out screen.

## Important boundaries

The client ID and domain are intended to be present in a native app. Do not place a client secret, Management API token, or private signing key in `strings.xml`, Gradle files, source code, or GitHub Actions variables for this client. Use a backend for confidential operations.

A successful CI build does not prove that the Auth0 tenant allowlists or live browser callback work. Complete the sign-up/login/logout device test after the Dashboard settings have been verified.
