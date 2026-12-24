# HELLO JARVIS — Android project

This is a native Kotlin Android starter app with a dark/cyan JARVIS-style interface, Android Text-to-Speech, speech input, basic spoken commands, web search, and launching selected installed apps.

## Build an APK
1. Install Android Studio on a computer.
2. Open this `HelloJarvis` folder as an existing project.
3. Install Android SDK Platform 35 and accept the Gradle/Android plugin prompts.
4. Wait for Gradle sync.
5. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
6. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Important current limitations
- This project has not been compiled or device-tested in this environment.
- It is not yet a full conversational AI: connect a secure backend to an AI provider for intelligent responses. Do not put a private API key directly in the APK.
- The app currently listens after the microphone button is tapped. An always-on “Hello Jarvis” wake word requires a separate wake-word engine and a carefully designed foreground-service/notification and battery strategy; it is not included in this first build.
- Android chooses available speech voices. The app requests a suitable installed English male voice when one is exposed by the device; otherwise it uses the system voice with a lower pitch. Install an English male voice in Android Text-to-Speech settings if available.
- App launch commands are provided for YouTube, WhatsApp, Chrome, Maps, Camera, Settings, and Gmail, subject to package availability on the device.

## Requirements
- Android Studio with JDK 17
- Android SDK 35
- Android 8.0 (API 26) or later

## Optional cloud build (no Android Studio on your phone)
You can upload this project to a GitHub repository, then open **Actions → Build JARVIS APK → Run workflow**. When the workflow finishes, open its run and download the `hello-jarvis-debug-apk` artifact. GitHub account access and internet are required. This workflow is provided but has not been run from this environment.
