# Login

A modern, Jetpack Compose-based Android library that provides a polished, animated login screen UI. Designed for seamless integration into existing Android applications, it features a looping video background, glassmorphism design elements, smooth entrance animations, and a simulated authentication flow that generates and persists a session UUID.

## Features
- **Material 3 Compose UI**: Fully themed with dynamic color support (Android 12+) and system-aware dark/light modes.
- **Video Background**: ExoPlayer-powered, muted, looping video background for immersive visuals.
- **Micro-interactions**: Custom `bounceClick()` modifier for tactile button feedback and `glassmorphism()` for frosted glass panels.
- **Animated States**: Staggered entrance animations, loading indicators, and error state slides.
- **Simulated Auth Flow**: Generates a random UUID, persists it to `SharedPreferences`, and triggers a callback.
- **Library-Ready**: Configured for Maven publishing with sources and javadoc jars.

## Architecture & Key Files
The project uses a multi-module Gradle structure:

| Path | Purpose |
|------|---------|
| `app/build.gradle.kts` | Library module configuration, dependencies, and GitHub Packages publishing setup. |
| `app/src/main/java/market/femi/Login.kt` | Core UI logic. Contains the `Login()` composable, `VideoBackground()`, and custom modifiers. |
| `app/src/main/java/market/femi/ui/theme/Theme.kt` | `LoginTheme` composable wrapping Material 3 color/typography schemes. |
| `app/demo/build.gradle.kts` | Demo application module that depends on `:app` to showcase the library. |
| `app/demo/src/main/java/studio/femi/demo/MainActivity.kt` | Demo entry point demonstrating how to consume the `Login` composable. |
| `settings.gradle.kts` | Root configuration. Includes `:app` and `:app:demo` modules. |

## Installation
Add the library to your app's `build.gradle.kts` (or `build.gradle`) dependencies:

```kotlin
dependencies {
    implementation("io.github.femimarket:android-login:<version>")
}
```

Ensure your project's `settings.gradle.kts` includes the GitHub Packages repository or your preferred Maven repository hosting the artifact.

## Usage
Wrap your content in the provided `LoginTheme` and call the `Login` composable. Provide a callback for when the simulated authentication completes.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            LoginTheme {
                Login(
                    onContinue = {
                        // Handle successful auth (e.g., navigate to home screen)
                    }
                )
            }
        }
    }
}
```

## Building & Running
1. Open the project in Android Studio.
2. Sync Gradle files.
3. Run the `app:demo` configuration to preview the UI on an emulator or device.
4. Build the library artifact:
   ```bash
   ./gradlew :app:assembleRelease
   ```

## Publishing
The library is configured to publish to GitHub Packages. To publish:
1. Set the `libraryVersion` property in `gradle.properties` (e.g., `libraryVersion=1.0.0`).
2. Provide credentials via `gradle.properties` (`gpr.user` and `gpr.key`) or environment variables (`GITHUB_ACTOR` and `GITHUB_TOKEN`).
3. Run:
   ```bash
   ./gradlew :app:publishReleasePublicationToGitHubPackagesRepository
   ```

## Important Notes & Conventions
- **Video Resource**: The library expects a looping video file named `login_loginloop` in the library's `res/raw/` directory (`R.raw.login_loginloop`). Ensure this asset is present when building or consuming the library.
- **Authentication Simulation**: The `Login` composable simulates a network delay of 1.2 seconds, generates a UUID, and saves it to `SharedPreferences` under the key `idToken` in a file named `femi_prefs`. Replace this logic with your actual authentication provider.
- **SDK Targets**: The project compiles against API 36 (Android 16) and supports a minimum SDK of 24 (Android 7.0).
- **Custom Modifiers**: `bounceClick()` and `glassmorphism()` are exported as extension functions on `Modifier` in `Login.kt` for easy reuse in consumer apps.
- **Debug vs Release**: Debug builds include Compose tooling and test manifests. Release builds disable minification by default but include standard ProGuard rules.