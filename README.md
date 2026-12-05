# unlocktool

Android application build configuration for the customized MiUnlockApp.

## Branding and login
- Launcher name: `unlocktool`
- Android application ID: `com.unlocktool.app`
- App gate password: `salehi`
- The login gate is shown again whenever the activity leaves the foreground.

## Build
Open the **Actions** tab and run **Build unlocktool APK**. The workflow checks out the upstream application source, applies the tracked login and branding patch, builds a debug-signed APK, and publishes it as the `unlocktool-apk` artifact.

The password gate is a basic local barrier, not strong security. A fixed password embedded in an APK can be extracted or bypassed by reverse engineering.

Upstream source: https://github.com/Matvel007/MiUnlockApp

Build workflow configured in GitHub Actions.
