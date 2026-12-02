# V Video Compressor example

This Flutter app uses the local compressor plugin on Android and iOS. Its
interface uses standalone `material_ui`. It uses `image_picker` to select a
video, `video_trimmer` for the crop screen's trim controls, and `gal` to save
outputs to the gallery.

## Run on a device

Use Flutter 3.50 or newer with Dart 3.14 through 3.x, Android API 24 or newer,
or iOS 15 or newer. From this directory, run:

```sh
flutter pub get
flutter devices
flutter run -d <physical-device-id>
```

Choose a video to view its metadata and thumbnail. Select a quality preset,
watch compression progress, and save the result or cancel an active export.
Use **Crop Compression** for the trim, crop, and rotation controls. Android
reports Media3 progress, with an estimate when Media3 cannot supply progress.

## Verify

```sh
flutter analyze
flutter test
flutter test integration_test/plugin_integration_test.dart -d <physical-device-id>
```

The widget tests cover the sample interface. The device suite uses bundled
video fixtures to check native crop, encoding, and playback output.

The Android example uses Gradle 9.5, Android Gradle Plugin 9.3.1, and Kotlin
Gradle Plugin 2.4.20. Android CI uses JDK 21 for lint.

On Android, run the plugin unit tests and lint for the plugin and example
modules from `example/android`.

```sh
./gradlew :v_video_compressor:testDebugUnitTest :v_video_compressor:lintDebug :app:lintDebug
```

The module-qualified lint tasks avoid an upstream Media3 opt-in diagnostic
in `video_trimmer` 6.0.0.
