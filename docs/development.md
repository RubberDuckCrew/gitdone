# Development

## Setup

1. [Install Flutter](https://docs.flutter.dev/install) in the version from [`pubspec.yaml`](../pubspec.yaml) and [set up Android development](https://docs.flutter.dev/platform-integration/android/setup). With [mise](https://mise.jdx.dev/), `mise install` installs the right Flutter version.
2. Install the NDK version from [`build.gradle.kts`](../android/app/build.gradle.kts) in the SDK Manager of Android Studio.
3. Install the dependencies with `flutter pub get`.
4. Connect a device or start an emulator and run the app with `flutter run`.

Release builds are only signed in the CI. To build one locally, skip the signing:

```bash
flutter build apk -PskipSigning=true
```

## Checks

These checks run on every pull request:

```bash
dart format .
flutter analyze
flutter test
```

To get a build of the app for a pull request, add the label "⚗️ Request Build". The files are then linked in a comment.

## Architecture

The app follows the MVVM pattern with [`provider`](https://pub.dev/packages/provider):

- `lib/core/`: Models, GitHub access, settings and utilities
- `lib/ui/<feature>/`: One folder per feature with its view (`*_view.dart`) and view model (`*_view_model.dart`)
- `lib/ui/_widgets/`: Widgets shared by several features

Log with the [`Logger`](../lib/core/utils/logger.dart) class instead of `dart:developer` or `print`. The log levels are described there.

## App icons

The icons are generated with IconKitchen. The links below contain all settings except the image.

1. Open the settings for the [normal icon](https://icon.kitchen/i/H4sIAAAAAAAAAx2NsQrDMAxE%2F%2BW6ZmmhS9b%2BQIdspYOCZMfUjoLttJSQf48cBOLucdxt%2BFJcpaDfwJQ%2FwyRJ0DuKRTo4P%2FwXswiJvKCBJzGH2bd81QX9vUMOfqqnGrVWTaeM4hrbDfqHRs3Wcrld28FgUl5jm32BZs4a2NqDFvs%2FGfHeD6UAKtyZAAAA), upload [`gitdone.svg`](../assets/icons/app/gitdone.svg) and download the ZIP file.
2. Do the same for the [monochrome icon](https://icon.kitchen/i/H4sIAAAAAAAAAx2OsQrDMAxE%2F0Vds7TQxWt%2FoEO20sFBsmNqR8GWW0rIv0cKAnE6Hqfb4OtzpwZuA%2FT1M85UCFzwudEAIY7%2FVU9IxUcCM54eMS3ReOEV3H2AmuIsp5pYhMspMwXzdjXjgzNXTbncrjaaI%2FYGwUntpEhh7NlKvMAvWDmhMomb7h9N8N4PbjEePacAAAA%3D) with [`gitdone-monochrome.svg`](../assets/icons/app/gitdone-monochrome.svg).
3. Replace the `ic_launcher.png` files of the normal ZIP file with the ones from the monochrome ZIP file.
4. Copy the content of its `res` folder to `android/app/src/main/res`. Keep the existing `values` and `values-night` folders.
