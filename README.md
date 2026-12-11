# WaveNet

WaveNet is an Android-first Flutter communication app exploring resilient communication across internet and nearby-device networks. It brings messaging, voice-call, broadcast, contact discovery, and emergency-oriented screens into one mobile client, with native Android services supporting mesh discovery and routing experiments.

## Why WaveNet

Internet access can be unavailable, unreliable, or disrupted during travel and emergencies. WaveNet is intended to explore how nearby devices and multiple transport paths can help people communicate when ordinary connectivity is limited. Mesh availability and delivery depend on compatible devices, permissions, radio support, and the current implementation; this project should be treated as an evolving prototype rather than a guaranteed emergency service.

## What is included

- Flutter UI for onboarding, sign-in, chats, calls, broadcasts, discovery, profiles, and safety-oriented flows.
- Android native mesh components for Bluetooth and Wi-Fi Aware discovery/transport, routing, message storage, and background service integration.
- Firebase Authentication, Cloud Firestore, and Firebase Cloud Messaging integration for online account and notification features.
- Local persistence and QR/contact utilities.

Some screens and services are experimental or require live backend configuration and device-to-device testing. Internet-backed features require a correctly configured Firebase project. Nearby/offline operation requires compatible Android hardware, runtime permissions, and a functioning transport path.

## Requirements

- Flutter SDK compatible with the Dart constraint in `pubspec.yaml` (Dart 3.x).
- Android SDK and a supported Android device/emulator.
- A Firebase project configured for the Android application ID `com.wavenet.wavenet` for authentication, Firestore, and messaging features.

## Run locally

```bash
flutter pub get
flutter run
```

Configure Firebase for your own project before relying on backend features. Replace/regenerate platform Firebase configuration with FlutterFire (`flutterfire configure`) and add the matching Android `google-services.json` as required by the Android Gradle setup. Do not commit private signing keys or production credentials.

## Build an Android APK

```bash
flutter build apk --release
```

For a distributable production release, configure a private release keystore and signing configuration in your local environment. The APK attached to project releases should include its version and build type in the filename. Debug-signed builds are for testing and cannot be treated as a production signing identity.

## How the project works

1. `lib/main.dart` initializes Firebase and notifications, configures system UI, and launches the Flutter app.
2. Flutter screens under `lib/screens/` provide the user-facing flows.
3. Dart services under `lib/services/` coordinate authentication, chat, calls, local storage, notifications, discovery, and routing.
4. Android-specific mesh and background components live under `android/app/src/main/kotlin/com/wavenet/wavenet/`; Flutter communicates with native functionality through platform channels and plugins.
5. Firebase provides cloud-backed account, data, and push-notification capabilities where configured; nearby transports are intended to support local communication paths.

## Permissions

Depending on the features used, Android may request Bluetooth, nearby devices/Wi-Fi, location, camera (QR scanning), microphone (voice calls), and notification permissions. Grant only the permissions needed for the feature you use. Android version and hardware affect which nearby transports are available.

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE). Keep the copyright and permission notice in copies or substantial portions of the software.

## Contributing

Issues and pull requests are welcome. Please include device/Android version and steps to reproduce for transport or connectivity issues. Avoid including credentials, personal data, or private signing material in reports.
