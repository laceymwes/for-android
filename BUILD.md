# Building Stoat for Android

## Building a Release APK

To build a production-ready APK for distribution:

```bash
./gradlew :app:assembleRelease
```

The APK will be generated at: `app/build/outputs/apk/release/app-release.apk`

## Prerequisites

### 1. Configuration File

Create a `stoatbuild.properties` file in the project root directory with the following properties:

```properties
sentry.dsn=YOUR_SENTRY_DSN
build.flavour_id=YOUR_FLAVOUR_ID
build.debug.app_name=Stoat Debug
```

Alternatively, set these as environment variables:
- `RVX_SENTRY_DSN`
- `RVX_BUILD_FLAVOUR_ID`
- `RVX_DEBUG_APP_NAME`

### 2. Signing Configuration

For release builds, you need to configure APK signing. Add the following to your `~/.gradle/gradle.properties`:

```properties
STOAT_RELEASE_STORE_FILE=/path/to/your/keystore.jks
STOAT_RELEASE_STORE_PASSWORD=your_keystore_password
STOAT_RELEASE_KEY_ALIAS=your_key_alias
STOAT_RELEASE_KEY_PASSWORD=your_key_password
```

Then update `app/build.gradle.kts` to reference these properties in the signing configuration.

## Build Features

The release build includes:
- Code minification and obfuscation (ProGuard)
- Resource shrinking
- Optimized for production use

## Alternative: Building an App Bundle

For Google Play Store distribution, build an Android App Bundle instead:

```bash
./gradlew :app:bundleRelease
```

The bundle will be located at: `app/build/outputs/bundle/release/app-release.aab`
